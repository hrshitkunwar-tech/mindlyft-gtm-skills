---
name: account-pulse
description: Pre-QBR sweep of a customer account. Cross-references recent call transcripts, tickets, emails and notes to list every promise, match it to evidence that it shipped, and flag the ones that went silent. Use when the user says "prep me for the QBR", asks for an account health check, or points at a folder of account artifacts. Read-only; never modifies the source files.
---

# Account Pulse

Read everything recent on an account and surface what was promised against what actually shipped,
so nobody walks into a business review blind.

## Input

A folder path or a set of files with recent account artifacts: call transcripts, commitment
ledgers, ticket exports (CSV or markdown), email threads, notes. Read all of them. If given nothing,
ask for a folder path and stop. If the folder is large, prioritise by recency and say what you
skipped.

## Method

1. **Build the promise ledger.** Every commitment found in any artifact, in both directions, with
   source file and date. Apply the same discipline as the commitment-extract skill: a verbatim
   quote is required for every promise.
2. **Match promises to outcomes.** For each promise, look for evidence of completion in later
   artifacts (ticket closed, email confirming delivery, an "as discussed" reference). Status:
   - `shipped`: completion evidence found (cite it).
   - `in-flight`: progress evidence found.
   - `SILENT`: no mention since the promise was made. Compute the days silent.
3. **Rank red flags.** Silent promises made to the customer rank above internal ones. Anything
   silent past its due date ranks highest. Unanswered customer questions count as red flags.
4. **Extract QBR material:** three provable wins (with sources), three risks, and expansion signals
   that were heard but never followed up.

## Rules

- Every claim carries `(source: <file>, <date>)`. No source, no claim.
- Do not soften. If four promises were dropped, the brief says four, at the top.
- Distinguish "no evidence in these files" from "did not happen", and say which one you mean.
- Read-only: never modify the artifact files.

## Output format

```markdown
# Account pulse: <account>, <date range of artifacts>
**Headline:** <one sentence: overall state and the number that matters>

## Red flags (ranked)
1. <promise>: SILENT <n> days, past <due>. (source: ...)

## Promise ledger
| Promise | Direction | Due | Status | Evidence | Source |
|---------|-----------|-----|--------|----------|--------|

## QBR talking points
**Wins:** ...
**Risks:** ...
**Expansion signals never followed up:** ...

## Questions to ask before the QBR
- [ ] ...
```

Offer to save the brief as `pulse-<account>-<date>.md` in the artifact folder.
