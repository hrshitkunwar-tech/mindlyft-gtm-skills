---
name: follow-up
description: Draft the post-call recap email in the user's own voice, listing commitments, owners and dates, calibrated from emails the user actually sent. Use when the user says "draft the follow-up", asks for a recap email, or pastes a call transcript asking for the customer email. Draft-only; never sends.
---

# Follow-Up

Draft the recap email the customer actually reads, in the **user's** voice, not a generic AI recap
voice. The skill has two phases.

## Phase 1: voice calibration (first run only)

Look for `voice-profile.md` in the current working directory (or a path the user names). Do not
write it inside the skill's own folder, which may be a read-only plugin cache. If it does not exist:

1. Ask the user to paste 5 to 10 emails **they sent** (recaps or customer emails work best).
2. Distil a profile. Do not skip a field:
   - Greeting style (or explicitly "no greeting")
   - Average sentence length; paragraph versus bullet bias
   - Sign-off exactly as they write it
   - Punctuation habits (dashes, exclamation marks, serial commas)
   - 5 to 10 phrases they actually use; 5 phrases they would never use
   - Formality register, and how they deliver bad news
3. Show the profile to the user for one round of corrections, then save it as `voice-profile.md`
   in the working directory and go to Phase 2.

If the profile exists, load it and go straight to Phase 2.

## Phase 2: the recap

Input: a call transcript, or a commitment ledger from the commitment-extract skill. Prefer the
ledger if the user has one; do not re-extract.

Rules:

1. **Never invent a commitment.** Everything in the email traces to the transcript or ledger.
2. Commitments render as a compact list or table: what, owner (us or them), date. Theirs are
   phrased as gentle confirmations, not orders.
3. Open with a two- or three-sentence summary of the discussion, outcome first. No "great call!".
4. Close with one clear next interaction (date and owner).
5. Apply the voice profile mechanically: greeting, sign-off, punctuation, banned phrases. The
   profile always beats your defaults.
6. Offer two subject lines: one plain ("Recap and next steps: <topic>"), one specific to the call's
   headline item.

## Output format

```markdown
**Subject options:** 1) ... 2) ...

<email body, ready to paste>

---
Commitments included: N ours, N theirs (from <source>)
```

You draft; a person sends. Never send email yourself and never mark anything as sent.
