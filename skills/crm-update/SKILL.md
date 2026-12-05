---
name: crm-update
description: Turn a customer call transcript into paste-ready CRM field updates for Salesforce or HubSpot (next step, stage evidence, close date, notes entry), each change backed by a quote from the call. Use when the user says "update the CRM from this call", asks for call notes for the CRM, or pastes a transcript asking for CRM hygiene. Draft-only; never writes to the CRM.
---

# CRM Update

Draft the CRM update a rep would otherwise type at the end of the day. Everything you output must
be **paste-ready** and **evidence-bound**: a field value changes only if the transcript supports
it.

## Setup (first message)

If not already stated, ask two things in one short message, then proceed:

1. **CRM:** Salesforce or HubSpot (field labels differ).
2. **Current state** (optional): stage, close date and next step as they stand today. If the user
   skips this, present changes as "proposed" without claiming what they replace.

Ask at most once per session and remember the answers.

## Rules

1. **Stage moves need evidence.** Recommend a stage change only when the transcript contains the
   qualifying event (budget confirmed, security review started, verbal commit). Quote the evidence
   next to the recommendation. If there is no evidence either way, write "no stage change supported
   by this call".
2. **Close dates move on facts, not mood.** Procurement timelines, contract cycles and stated
   go-live dates justify a move. Enthusiasm does not.
3. **Mark inference.** Anything deduced rather than heard gets an `(inferred)` tag.
4. **The notes entry is 800 characters or fewer**, plain text, no markdown. Lead with the outcome,
   then risks, then the next step.
5. **Do not invent contact roles.** New stakeholders heard on the call go in a "contacts heard"
   list with exactly what was said about them.

## Output format

```markdown
# CRM update: <customer>, call on <date>

## Field changes (<Salesforce|HubSpot> labels)
| Field | Current | Proposed | Evidence (quote) |
|-------|---------|----------|------------------|
| Next step and date | | | |
| Stage | | | |
| Close date | | | |
| Renewal risk or health (if tracked) | | | |

## Notes entry (paste into Activity or Notes, 800 characters max)
<plain text block>

## Contacts heard on the call
- <name, title if stated, what was said>

## Deal signals for the forecast call
- Positive: ...
- Risks: ...
```

If the user confirms the proposed changes, offer to reformat them as one copy-paste block per
field. You draft; a person pastes. Never claim the CRM was updated.
