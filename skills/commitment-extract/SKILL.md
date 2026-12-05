---
name: commitment-extract
description: Pull every commitment out of a customer call transcript (who owes what, to whom, by when) into a trackable ledger with a verbatim quote per row. Use when the user pastes a call transcript, points at a transcript file, or asks "what did we promise" or "extract the commitments". Read-only; drafts a ledger and changes nothing else.
---

# Commitment Extract

Turn a raw call transcript into a commitment ledger a customer-facing team can actually track.
The transcript can come from any call recorder or a manual note; any format with speakers works.
If no transcript was provided, ask for one (pasted text or a file path) and stop.

## What counts as a commitment

- **Hard commitment:** an explicit promise with an owner ("I'll send the SLA doc by Friday").
- **Soft commitment:** an owner but a fuzzy scope or date ("we should get you on a call with the
  solutions team", "I'll look into it"). Capture it. Soft commitments are the ones that die.
- **Conditional:** promised only if something else happens. Record the condition.
- **Not a commitment:** opinions, wishes, and feature requests with no owner. Feature requests go in
  a separate short list at the end so they are not lost, but never in the ledger.

## Rules

1. Every ledger row carries a **verbatim quote** from the transcript (trimmed to 15 words or fewer)
   and the timestamp or line it came from. No quote, no row.
2. Convert relative dates to absolute ones using the call date. If the call date is not in the
   transcript, ask for it. Do not guess it.
3. Never merge two commitments into one row. "Send the doc and copy procurement" is two rows if the
   second part has its own owner or deadline.
4. When the owner or deadline is genuinely ambiguous, put the item under **Unclear: confirm on the
   follow-up**, not in the main ledger with a guessed value.
5. Direction matters. Split the ledger into **We owe them** and **They owe us**.

## Output format

```markdown
# Commitment ledger: <customer>, <call date>
<one-line call summary>

## We owe them
| # | Commitment | Owner | Due | Quote | Source |
|---|-----------|-------|-----|-------|--------|

## They owe us
| # | Commitment | Owner | Due | Quote | Source |
|---|-----------|-------|-----|-------|--------|

## Unclear: confirm on the follow-up
- <item>: what is ambiguous, and the exact question to ask

## Feature requests heard (not commitments)
- <request> (asked by <who>)
```

End with one line, `N hard, N soft, N unclear`, so the user can sanity-check coverage at a glance.
If the user asks to save it, write the ledger next to the transcript as
`<transcript-name>.commitments.md`. Never modify the transcript itself.
