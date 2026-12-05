---
name: ai-writing-fingerprints
description: Edit written work so it stops reading as AI-generated at the level detection research actually measures, which is structure, not vocabulary. Grounded in the StoryScope paper (Russell, Rajendhran, Iyyer, Wieting; arXiv 2604.03136), which separates human from AI fiction using discourse-level narrative features alone. Covers the two structural tells (too clean, over-explains), the reported per-model fingerprints, and a de-slop pass to run before a draft ships. Use when drafting or editing posts, emails, blogs, captions or decks; when someone says a draft "sounds like AI"; or when swapping out em dashes and stock words is not fixing it. Draft-only; never posts.
---

# AI Writing Fingerprints

Most editing of AI drafts happens at the surface: strip em dashes, delete "delve", vary sentence
length. That is the wrong layer. The research below says the giveaway is **structure**, and
structure survives a vocabulary swap untouched.

This skill edits drafts. It never posts, publishes or sends anything.

## The evidence

**StoryScope** (Jenna Russell, Rishanth Rajendhran, Mohit Iyyer, John Wieting; arXiv 2604.03136).
Read the paper before quoting any figure below in your own content.

- **Method:** an interpretable feature space of discourse-level narrative features across ten
  dimensions (plot, agents, events, structure, setting, time, perspective and others), built
  without relying on word choice or syntax.
- **Corpus:** 10,272 writing prompts, each answered by one human and five LLMs, for 61,608 stories
  of roughly 5,000 words each, with 304 features extracted per story.
- **Result:** narrative features alone reach **93.2% macro-F1** on human versus AI and **68.4%
  macro-F1** on six-way authorship attribution, keeping over 97% of the performance of models that
  also see stylistic cues. A compact subset of about 30 features carries much of the signal.
- **Geometry:** AI stories cluster together in narrative space; human stories are more varied.

**Precision rule.** The headline number is macro-F1, not accuracy. If you cannot recall which
metric, cite neither and say "the paper reports high separation on narrative features alone".

## The two structural tells

**1. It is too clean.** Uniform paragraph mass, even pacing, tension that never escalates, every
thread resolved. Human writing is lumpy: a three-word paragraph next to a long one, an aside that
goes nowhere, a point made twice because it mattered twice.

**2. It over-explains.** The model assumes the reader needs everything spelled out, so it defines
terms the reader already owns, restates the point after making it, and closes loops the reader
would rather close alone. This is the highest-yield thing to cut.

## Per-model fingerprints

The paper reports that each model fails in its own way. As summarised from the paper:

| Model | Its tell |
|---|---|
| **Claude** | Flat tension, very little escalation, quiet endings |
| **GPT** | Leans on gossip, rumours and dream sequences as narrative drivers |
| **Gemini** | Describes characters purely from the outside; wraps conclusions up too neatly |

Find the row for the model you draft with and treat it as your default failure. For a Claude draft,
that means flat tension and a quiet ending: the piece stops instead of landing. Every piece needs one
beat that escalates and an ending that commits.

## The de-slop pass

Run this before a draft ships.

1. **Find the flat line.** Read only the first sentence of each paragraph. If they could be
   reordered without loss, there is no escalation. Make one paragraph depend on the one before it.
2. **Cut the second explanation.** Find the place where the same point is made twice in different
   words. Delete the weaker one. This alone removes most of the AI smell.
3. **Break the mass.** If every paragraph is three or four lines, make one of them a single line.
4. **Commit the ending.** A quiet, summarising close is a common fingerprint. End on the sharpest
   claim or a real question, never a restatement.
5. **Leave one thread open.** Human writing does not resolve everything. Trust the reader.
6. **Keep a specific.** A number, a name or a date the model could not have invented is the
   cheapest human signal there is. It must be true and sourced.
7. **Load real detail first.** Before drafting in someone's voice, load a file of their real
   stories, failures and specific scenes. Lived detail is the structural fix for "too clean".
8. **Strip invisible characters.** Remove zero-width characters (U+200B to U+200D, U+2060, U+FEFF)
   and Unicode tag characters (U+E0000 to U+E007F) from the final text. Some tools leave them
   behind.

## What this skill does not say

- It does not say to hide text, spin words or run "humanizer" tools. Those attack the surface layer
  the paper deliberately ignored, so they do not move a discourse-level detector.
- It does not license dishonesty about authorship. Do not present AI-assisted work as untouched by
  AI where that matters to the reader, and follow the disclosure rules of the platform you publish
  on.
- Detection research moves. The 93.2% figure comes from one paper on long-form narrative fiction.
  Business writing is a different genre, and short or non-narrative text may behave differently.
  Treat the structural tells as well-evidenced and the exact number as genre-bound.

## How it fits with surface rules

Surface rules (no stock openers, no em dashes, real receipts only) still apply. This skill is the
layer under them. Passing the surface rules while failing on structure is the common case, and it
is why a "clean" draft still reads as synthetic.
