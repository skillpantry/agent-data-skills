# Japan Data Packs for AI Agents — Free Samples

Two data packs that stop AI agents from generating Japanese facts and Japanese
business honorifics **from memory** — and make them read verified data files
instead. Both packs use the open Agent Skills format (`SKILL.md` + JSON data),
so any agent that reads `SKILL.md` files can use them: Claude Code, Codex,
Cursor, Gemini CLI, OpenClaw, and others.

This repository contains the **free samples** of both packs. The full packs are
sold on BOOTH (prices in Japanese yen, charged in yen only).

Shop: https://agent-data.booth.pm/

---

## Why these packs exist

Agents do not lack knowledge about Japan. They fail because they *generate*
facts that should be *looked up*. The errors are silent: the user often cannot
spot them, so they ship.

### Mistakes agents make right now (all covered by the packs)

**Everyday facts**

- Saying January 1, 1989 is "Heisei 1" — it is Showa 64; Heisei starts January 8.
- Reading 3 bottles (3本) as "san-hon" — correct: "san-bon".
- Reading 3rd floor (3階) as "san-kai" — correct: "san-gai" (while 4階 = "yon-kai" is regular).
- Converting 30 tsubo to "about 90 m²" — correct: ≈99.17 m² (1 tsubo = 400/121 m² exactly).
- Using one memorized tatami size and ignoring that Kyoma, Chukyoma, Edoma, and
  Danchima are all different — and that real-estate listings use a 1.62 m² standard.
- Forgetting substitute holidays when a national holiday falls on Sunday — or
  inventing one for Saturday.

**Business Japanese (keigo)**

- Double honorifics: writing ご覧になられる when ご覧になる is already the respectful form.
- Using humble forms (kenjougo) for the *other party's* actions, which lowers
  the very person the sentence is supposed to respect.
- Giving your own boss honorific titles in mail to outsiders, breaking the
  uchi/soto (in-group / out-group) rule.
- Treating 申す and 申し上げる as "more or less humble" versions of each other,
  when the difference is usage, not degree.

---

## Pack 1: Japan Facts Grounding

Era conversion with exact mid-year boundaries, counter words with irregular
readings written out verbatim, all 47 prefectures, traditional and modern
units, and the 16 national holidays as computable rules (including substitute
holidays and citizens' holidays) — plus a self-test set with a validator.

| | Free sample (this repo) | Full pack |
|---|---|---|
| Eras | 5 (full data) | 5 |
| Counters | 5 of 32 | 32, with 1–10 readings |
| Prefectures | — | 47 |
| Units | — | 13 |
| Holiday rules | — | 16 |
| Eval cases | 3 of 14 | 14 + validator |
| SKILL.md | sample edition (included) | full workflow |

- Full pack: https://agent-data.booth.pm/items/9306052 — ¥500 launch price (regular ¥980)
- Free sample on BOOTH: https://agent-data.booth.pm/items/9306034 — ¥0

Sample files: [`skills/japan-facts-grounding/`](skills/japan-facts-grounding/)

## Pack 2: Keigo & Business Japanese

A 30-verb sonkeigo / kenjougo / teineigo conversion table (a `null` means the
form does not exist — never generate it by pattern), 25 NG→OK sentence pairs
graded as outright errors or style preferences with reasons in Japanese and
English, and 8 self-authored business email templates. The workflow starts
from the relationship (outside/inside, senior/peer, first/ongoing), because
the correct keigo depends on it.

| | Free sample (this repo) | Full pack |
|---|---|---|
| Verb conversions | 10 of 30 | 30 |
| NG→OK pairs | 5 of 25 | 25 |
| Email templates | 1 of 8 (request) | 8 |
| Eval cases | 3 of 14 | 14 + validator |
| SKILL.md | sample edition (included) | full workflow |

- Full pack: https://agent-data.booth.pm/items/9306388 — ¥980 launch price (regular ¥1,980)
- Free sample on BOOTH: https://agent-data.booth.pm/items/9306374 — ¥0

Sample files: [`skills/keigo-business-japanese/`](skills/keigo-business-japanese/)

## Bundle

Both full packs together: https://agent-data.booth.pm/items/9306609 — ¥1,280
(regular combined price ¥2,960)

---

## How to use the samples

1. Copy a folder from `skills/` into your agent's skills directory
   (for example `~/.claude/skills/`), or point your agent at the folder.
2. The sample skill is ready to use as-is: each folder contains a `SKILL.md`
   (a reduced sample edition; the full workflow document is in the paid pack).
3. Or skip the skill format entirely: the data files are plain JSON and the
   eval cases are JSONL — read them directly from any tool or prompt.
4. Run the eval cases in `evals/cases.jsonl` against your agent before real
   use, and check how many it gets wrong from memory alone.

Everything is local file reads. No API calls, no runtime cost.

## License

- The samples in this repository are free. Use them in your own agents and
  projects, including commercial ones, and publish outputs made with them.
- Do not redistribute the sample files themselves as a standalone product, and
  do not resell them.
- The full packs are governed by the `TERMS-AND-LICENSE.md` inside each pack:
  same usage rights for your own agents/projects, no redistribution or resale
  of the data files, provided as-is with no warranty of accuracy. Prices are
  charged in Japanese yen only.

---

## Maintainer notes (for the shop operator, not needed by users)

- Layout follows the Agent Skills convention: one folder per skill under
  `skills/<name>/`, and deliberately **no `SKILL.md` at the repository root**
  (a root `SKILL.md` shadows the `skills/` directory in the skills.sh index).
- Each sample folder ships a reduced sample edition as `SKILL.md`, so the
  folders are indexable by skills.sh, SkillsMP, and Skillget, which only
  index folders that contain a `SKILL.md`. The full-length `SKILL.md`
  workflow document remains part of the paid pack.
- Suggested repository topics: `agent-skills`, `claude-skills`, `skill-md`,
  `ai-agents`, `japanese`, `keigo`, `localization`, `mcp` (last one only if an
  MCP wrapper is added later).
- The full packs, prices, and terms live on BOOTH; this repository is the free
  front door, not a mirror of the paid contents.
