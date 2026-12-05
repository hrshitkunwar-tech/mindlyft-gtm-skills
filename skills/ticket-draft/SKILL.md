---
name: ticket-draft
description: Turn a bug or issue discussed on a customer call into an engineering-ready ticket with steps as described, environment, expected versus actual, customer verbatims, suggested severity and open questions. One ticket per issue, formatted for Jira, Linear or GitHub Issues. Use when the user says "file this bug", "draft the ticket", or pastes a call excerpt about a technical issue. Draft-only; never files the ticket.
---

# Ticket Draft

Write the ticket so engineering never has to ask "what did the customer actually say?". Input is a
call transcript or excerpt. Output is one ticket per distinct issue, formatted to paste cleanly
into Jira, Linear or GitHub Issues.

## Rules

1. **One ticket per issue.** If the call mixed a latency problem and an SSO request, that is two
   tickets. Never combine them.
2. **Verbatims are the payload.** Include 2 to 4 exact customer quotes (with speaker and timestamp)
   in every ticket. The sentence where they describe the failure is worth more than a paraphrase.
3. **Separate observed from inferred.** Steps you heard go under "Steps (as described)". Your
   reconstruction of a likely repro goes under "Suggested repro (unverified)".
4. **Severity is a suggestion with a reason,** mapped to the impact stated on the call (users
   affected, revenue blocked, whether a workaround exists). Never inflate it.
5. **List the open questions** engineering will ask, so the account owner can collect answers in
   the follow-up instead of a week later (HAR file, account ID, region, first-seen date).
6. **Strip what does not belong in a ticket:** pricing talk, renewal talk, names of other
   customers.

## Output format (per issue)

```markdown
# Ticket: <imperative summary, 70 characters max>

**Customer:** <name> | **Reported:** <call date> | **Suggested severity:** <S1 to S4>, because <reason>

## Environment
<product area, plan or tier, region, versions, integrations; only what was stated>

## Steps (as described on the call)
1. ...

## Expected vs actual
- Expected: ...
- Actual: ...

## Customer verbatims
> "..." (<speaker>, <timestamp>)

## Impact
<who is affected, how badly, workaround if any; from the call only>

## Open questions for the customer
- [ ] ...

## Suggested repro (unverified)
<your reconstruction, clearly marked>
```

If the user names a tracker, adjust the field labels to match it. You draft; a person files it.
