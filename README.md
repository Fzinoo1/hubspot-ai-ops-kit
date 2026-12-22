# hubspot-ai-ops-kit

Two Make scenarios that sit on top of a HubSpot CRM and use Claude for the parts where a
language model helps, and plain HubSpot filters for the parts where it does not.

Everything here runs against a HubSpot test account filled with invented companies. There is
no real customer data.

| Scenario | What it does | Where Claude is used |
|---|---|---|
| Weekly pipeline briefing | Reads open deals, writes a short briefing, saves it as a HubSpot task | Writing the briefing from figures Make has already counted |
| Data-quality check v2 | Finds records that break five data rules, saves one review task | Only to spot deal names that look like test records |

Neither scenario changes a CRM record. Both leave a task for a person to review.

## Weekly pipeline briefing

![Briefing scenario](screenshots/briefing-scenario.jpg)

1. HubSpot > Make an API Call: search open deals
2. JSON > Transform to JSON
3. Anthropic Claude > Create a Prompt (`claude-haiku-5-5`)
4. JSON > Transform to JSON (escapes the text)
5. HubSpot > Make an API Call: create a task. A filter stops this step if no briefing text came back.

The deal count and total value are worked out by Make (`length()` and `sum()`) and handed to
the model as facts. The prompt tells it not to do its own arithmetic.

Output from the run on 22 December 2026, against the test data:

```
9 open deals, total value 93501.

Closest to closing:
- Brackenridge: route planning dashboard, 18000, close 30 Dec 2026 (contract sent)
- Stonebeck: stock and orders dashboard, 7000, close 31 Oct 2026 (contract sent)
- Fernhill: month-end reporting pack, amount missing, close 8 Jan 2027 (decision maker bought in)

Needs attention:
- Tidewater: tenant enquiry chatbot, close date 14 Nov 2026 is before today.
- Stonebeck: stock and orders dashboard, close date 31 Oct 2026 is before today.
- Oakhaven: second site rollout, close date missing.
- Fernhill: month-end reporting pack, amount missing.
- "test deal do not use": looks like a test record, and its close date is missing.

This briefing was generated automatically from HubSpot and should be checked before it is acted on.
```

Checked against the test data by hand: the count (9) and total (93,501) are right, and all
five problem deals planted in the data are listed. One run only.

**A fault found on the first run.** The first version reported success but saved an empty
task. The model spent its whole 900-token allowance on reasoning and returned no text, and
Make still marked the run green. Fixes: a larger allowance, reading the text block by type
rather than by position, and the filter in step 5.

## Data-quality check

### Version 1: Claude as the rule engine (switched off, kept for comparison)

The first version gave Claude all the records and eight written rules, and created a task for
every breach it reported. The test data has nine known breaches, so its answers could be marked.

| Run | Flags raised | Correct | Wrong | Missed |
|---|---|---|---|---|
| 1 | 10 | 9 | 1 | 0 |
| 2 | 11 | 8 | 3 | 1 |

The wrong flags were not subtle. Run 1 said a close date of 30 December was before 22 December.
Run 2 said an amount of 1 was missing, called two unrelated contacts duplicates, and missed a
company with no domain. The two runs used the same data and the same prompt.

Conclusion: yes/no rules on dates and empty fields should not be given to a language model.
A filter gets them right every time and costs nothing.

### Version 2: rules in HubSpot, Claude for one fuzzy judgement

![Data-quality v2 scenario](screenshots/data-quality-v2-scenario.jpg)

Five HubSpot searches do the exact checks. Claude gets only the list of deal names and one
question: which of these look like test or placeholder records?

| Rule | How it is checked |
|---|---|
| Open deal with a close date in the past | HubSpot filter `closedate LT now` |
| Open deal with no amount | HubSpot filter `amount NOT_HAS_PROPERTY` |
| Open deal with no close date | HubSpot filter `closedate NOT_HAS_PROPERTY` |
| Contact with no email | HubSpot filter `email NOT_HAS_PROPERTY` |
| Company with no domain | HubSpot filter `domain NOT_HAS_PROPERTY` |
| Deal name looks like a test record | Claude, labelled as AI judgement in the task |

Result on the same data: 7 exact flags and 1 AI flag, all 8 correct, none missed. One run.

```
Exact checks (done by HubSpot filters, not by AI):
- Close date in the past, deal still open (2): Tidewater: tenant enquiry chatbot; Stonebeck: stock and orders dashboard
- Amount missing on an open deal (1): Fernhill: month-end reporting pack
- Close date missing on an open deal (2): Oakhaven: second site rollout; test deal do not use
- Contact with no email (1): Vale
- Company with no domain (1): Quillmoor Recruitment

AI judgement (Claude, check before acting):
- Deal names that look like test or placeholder records: test deal do not use
```

Duplicate contacts (rule 6 in version 1) are not in version 2. HubSpot has its own duplicate
tool, and version 1 showed the model could not be trusted with it.

## Test data

Created through the HubSpot API: 8 companies, 10 contacts, 11 deals (9 open), all invented.
Emails use `example.com`. Problems planted on purpose: two overdue deals, one with no amount,
two with no close date, one named "test deal do not use", one contact with no email, one
company with no domain, and one person entered twice.

HubSpot also added its own two sample contacts and created extra companies from the email
domains. That is why the kit reads what is actually in the account and does not assume the
seed list.

## What has and has not been done

Done and checked:
- Both scenarios built in Make and run successfully against the HubSpot test account.
- Briefing output checked by hand against the data.
- Data-quality v1 marked against the known breaches over two runs. v2 marked over one run.

Not done:
- Neither scenario is on a schedule. Both run on demand. Weekly is a one-line change in Make.
- No real CRM, no real users, no measure of time saved.
- Each run adds a new task. There is no check for a task already raised for the same problem.
- v2's AI flag is not verified against the record list before it is written to the task.
- Records beyond the first 100 per search are not read.
