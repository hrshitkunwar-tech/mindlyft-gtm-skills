# mindlyft-gtm-skills

Three Claude skills for the GTM jobs people rush.

Writing a cold email that gets a reply. Checking whether a "free" tool is actually free. Working out what to sell and how to argue its price. Each skill is one `SKILL.md` with frontmatter, so it works anywhere Claude skills load. They draft and check. None of them sends, posts or touches your CRM.

## Quickstart

```bash
npx skills add hrshitkunwar-tech/mindlyft-gtm-skills --skill cold-email-that-books
```

Or clone and copy the folders you want:

```bash
git clone https://github.com/hrshitkunwar-tech/mindlyft-gtm-skills.git
cp -r mindlyft-gtm-skills/skills/cold-email-that-books "$HOME/.claude/skills/"
```

Then ask your agent for a cold email to a named prospect. The skill loads on its own.

## What's in it

- **[cold-email-that-books](skills/cold-email-that-books/SKILL.md)**: B2B cold email and short sequences built to earn one reply. Targets on fresh triggers, covers deliverability basics, and says which prospecting habits to refuse.
- **[free-claim-audit](skills/free-claim-audit/SKILL.md)**: ten ways a "free" or "open-source" claim fails, plus `fca.sh OWNER/NAME`, a one-command check of a GitHub repo's identity, licence and README cost lines. Needs `bash`, `curl` and `python3`. Set `GITHUB_TOKEN` to raise rate limits.
- **[offer-validation-and-pricing](skills/offer-validation-and-pricing/SKILL.md)**: check demand from competitor reviews and proof that someone already pays, then match the price argument to the price point.

## What it won't do

- **Send anything.** The cold email skill drafts. A person reviews and sends each email, and the skill says never to wire it to auto-send.
- **Chase open rates.** Apple Mail Privacy Protection fakes opens. The skill measures replies and booked calls.
- **Make up evidence.** The pricing skill wants real review quotes with sources. A complaint it cannot quote is one it made up, so re-run it with the reviews attached.
- **Give legal advice.** free-claim-audit reads the licence file and flags risks. Before you redistribute or host something for others, ask a lawyer.
- **Pick your price.** It tells you which argument fits a price point. The number is yours.

## How it works

Your agent reads each skill's `name` and `description` and loads the body only when a task matches, so having all three installed costs almost nothing until one is needed. `fca.sh` calls the public GitHub API and raw file URLs, and nothing else.

## Contributing

Issues and pull requests are welcome. If a rule in a skill gave you a bad result, open an issue with the case that broke it. That is more useful than a new rule.

MIT, see [LICENSE](LICENSE). Built at [Mindlyft](https://mindlyft.io). What we ship for customers is at [mindlyft.io/customers](https://mindlyft.io/customers).
