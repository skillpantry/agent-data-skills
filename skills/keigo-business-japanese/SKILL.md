---
name: keigo-business-japanese
description: "Ground business Japanese honorifics (keigo) in data files instead of recalling them: sonkeigo, kenjougo, and teineigo verb conversions, double-honorific (niju-keigo) mistakes, NG-to-OK sentence pairs, and business email templates for requests, apologies, scheduling, and declines. Free sample edition."
version: 1.0.0-sample
license: MIT
---

# Keigo & Business Japanese — FREE SAMPLE

This is the free sample of the Keigo & Business Japanese Pack. It makes an agent
look honorific forms up in data instead of generating them from memory, which is
where double honorifics and wrong-direction keigo come from.

## Workflow (condensed from the full pack)
1. Establish the relationship first: outside or inside the company, senior or
   peer, first contact or ongoing. Keigo choice is undefined until this is set.
2. Choose the level: teineigo (desu/masu) as the base, sonkeigo for the other
   party's actions, kenjougo for your own side's actions.
3. Look every honorific verb up in `data/keigo_verbs.json` and use the form
   verbatim. A null in the table means the form does not exist for that verb.
   Never generate a missing form by pattern, and never stack a regular pattern
   onto a verb that already has a dedicated irregular form.
4. Check the draft against `data/ng_ok.json`. If it matches an NG pattern,
   rewrite it the way the OK version does.
5. For common scenes, start from a template in `templates/` instead of
   composing the frame from scratch.

## Absolute rules
- No double honorifics (niju-keigo): one honorific device per verb.
- Never use kenjougo for the other party's actions; it lowers the subject.
- Toward outsiders, your own side (boss, colleagues) takes no honorific
  titles and no sonkeigo.

## What this sample covers
- `data/keigo_verbs.json` — 10 of the 30 verbs in the full pack
- `data/ng_ok.json` — 5 of the 25 NG-to-OK pairs, each graded as an outright
  error or a style preference, with reasons in Japanese and English
- `templates/02-request.md` — 1 of the 8 email templates (request)
- `evals/cases.jsonl` — 3 of the 14 self-test cases

## What the full pack adds
- The remaining 20 verbs and 20 NG-to-OK pairs
- 7 more templates: thank-you, apology, scheduling, estimate request, polite
  decline, reminder, invoice/delivery
- The full SKILL.md workflow with scene notes, the remaining 11 eval cases,
  and the validator script

Full pack (BOOTH): https://agent-data.booth.pm/items/9306388
Free sample on BOOTH: https://agent-data.booth.pm/items/9306374
