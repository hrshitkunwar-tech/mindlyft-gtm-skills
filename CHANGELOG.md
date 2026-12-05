# Changelog

## 2026-12-05

### Added

- Claude Code plugin marketplace: `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json` (plugin `mindlyft-gtm-skills`, version 1.1.0). Install with `claude plugin marketplace add hrshitkunwar-tech/mindlyft-gtm-skills`.
- `ai-writing-fingerprints`: structural de-slop pass for drafts that read as AI-written, citing the StoryScope paper (arXiv 2604.03136).
- `commitment-extract`: call transcript to a two-way commitment ledger with a verbatim quote per row.
- `follow-up`: recap email drafted in the user's own voice from a transcript or ledger. Draft-only.
- `crm-update`: evidence-backed Salesforce or HubSpot field proposals and a notes entry. Draft-only.
- `ticket-draft`: one engineering ticket per issue raised on a call, with verbatims and open questions. Draft-only.
- `account-pulse`: pre-QBR sweep matching promises to evidence that they shipped. Read-only.

### Changed

- `free-claim-audit`: seven more failure modes (headline versus FAQ, platform terms, closed programmes, untraceable tools, gated credits, layered licences, posts that contradict their own screen) and three pre-flight checks (programme still open, chance baseline for prediction demos, second-hand quotes are not evidence).
- README: lists all nine skills, adds marketplace install instructions and a "What these skills will never do" section.

## Initial release

- `cold-email-that-books`, `free-claim-audit` (with `scripts/fca.sh`), `offer-validation-and-pricing`.
