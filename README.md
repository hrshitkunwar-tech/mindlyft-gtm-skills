# mindlyft-gtm-skills

Claude skills for the go-to-market and customer-facing jobs people rush.

Writing a cold email that gets a reply. Checking whether a "free" tool is actually free. Working out what to sell and how to argue its price. Editing a draft so it stops reading as AI-written. Turning a customer call into a commitment ledger, a recap email, CRM updates and engineering tickets, and checking before a QBR which promises went silent.

Each skill is one `SKILL.md` with frontmatter, so it works anywhere Claude skills load. The repo is also a Claude Code plugin marketplace. The skills draft and check. None of them sends, posts or writes to your CRM.

## Install

As a Claude Code plugin:

```bash
claude plugin marketplace add hrshitkunwar-tech/mindlyft-gtm-skills
claude plugin install mindlyft-gtm-skills@mindlyft-gtm-skills
```

Inside a Claude Code session the same thing is `/plugin marketplace add hrshitkunwar-tech/mindlyft-gtm-skills`, then `/plugin install mindlyft-gtm-skills@mindlyft-gtm-skills`.

With the skills CLI, all skills or one:

```bash
npx skills add hrshitkunwar-tech/mindlyft-gtm-skills
npx skills add hrshitkunwar-tech/mindlyft-gtm-skills --skill commitment-extract
```

Or clone and copy the folders you want:

```bash
git clone https://github.com/hrshitkunwar-tech/mindlyft-gtm-skills.git
cp -r mindlyft-gtm-skills/skills/commitment-extract "$HOME/.claude/skills/"
```

Then ask your agent for the job, for example "extract the commitments from this transcript". The matching skill loads on its own.

## Skills

Outbound and offers:

- **[cold-email-that-books](skills/cold-email-that-books/SKILL.md)**: B2B cold email and short sequences built to earn one reply. Targets on fresh triggers, covers deliverability basics, and says which prospecting habits to refuse.
- **[offer-validation-and-pricing](skills/offer-validation-and-pricing/SKILL.md)**: checks demand from competitor reviews and proof that someone already pays, then matches the price argument to the price point.
- **[free-claim-audit](skills/free-claim-audit/SKILL.md)**: seventeen ways a "free" or "open-source" claim fails, plus `fca.sh OWNER/NAME`, a one-command check of a GitHub repo's identity, licence and README cost lines. Needs `bash`, `curl` and `python3`. Set `GITHUB_TOKEN` to raise rate limits.
- **[ai-writing-fingerprints](skills/ai-writing-fingerprints/SKILL.md)**: a structural edit pass for drafts that read as AI-written, based on the StoryScope paper's finding that narrative structure alone separates human from AI fiction.

Post-call execution:

- **[commitment-extract](skills/commitment-extract/SKILL.md)**: turns a call transcript into a ledger of who owes what to whom by when, with a verbatim quote and timestamp per row.
- **[follow-up](skills/follow-up/SKILL.md)**: drafts the recap email in your own voice, calibrated once from emails you sent.
- **[crm-update](skills/crm-update/SKILL.md)**: proposes Salesforce or HubSpot field changes and a notes entry from a call, each change backed by a quote.
- **[ticket-draft](skills/ticket-draft/SKILL.md)**: writes one engineering ticket per issue raised on a call, with customer verbatims, suggested severity and open questions.
- **[account-pulse](skills/account-pulse/SKILL.md)**: pre-QBR sweep of an account's calls, tickets and emails that matches each promise to evidence it shipped and flags the silent ones.

## What these skills will never do

- **Send anything.** No skill sends an email, a message or a recap. The cold email and follow-up skills draft; a person reviews and sends each one.
- **Post anything.** No skill publishes to a social network, a blog or a forum.
- **Write to your systems.** crm-update proposes field values to paste; ticket-draft produces a ticket to file. Neither touches the CRM or the tracker, and account-pulse never modifies the files it reads.
- **Make up evidence.** Commitments, CRM changes and ticket details must trace to a quote from the transcript. The pricing skill wants real review quotes with sources. Anything without a source is marked as inferred or left out.
- **Chase open rates.** Apple Mail Privacy Protection fakes opens. The cold email skill measures replies and booked calls.
- **Give legal advice.** free-claim-audit reads the licence file and flags risks. Before you redistribute or host something for others, ask a lawyer.
- **Pick your price.** The pricing skill tells you which argument fits a price point. The number is yours.

## How it works

Your agent reads each skill's `name` and `description` and loads the body only when a task matches, so having all of them installed costs little until one is needed. `fca.sh` calls the public GitHub API and raw file URLs, and nothing else. No other skill runs code or makes network calls.

The plugin manifest is in `.claude-plugin/plugin.json` and the marketplace catalogue in `.claude-plugin/marketplace.json`. Check both with `claude plugin validate --strict .`.

## Contributing

Issues and pull requests are welcome. If a rule in a skill gave you a bad result, open an issue with the case that broke it. That is more useful than a new rule. See [CHANGELOG.md](CHANGELOG.md) for what changed.

MIT, see [LICENSE](LICENSE).

Built by Mindlyft: https://mindlyft.io/r/gh

## Licence

MIT, see [LICENSE](LICENSE). The Mindlyft name and logo are not covered by the licence.
