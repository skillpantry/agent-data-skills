---
name: japan-facts-grounding
description: "Ground everyday Japan facts in data files instead of recalling them: Japanese era date conversion (Meiji, Taisho, Showa, Heisei, Reiwa) with exact mid-year boundaries, counter word readings (san-bon, san-gai and other irregulars), prefectures, traditional units (tsubo, tatami), and national holiday rules including substitute holidays. Free sample edition."
version: 1.0.0-sample
license: MIT
---

# Japan Facts Grounding — FREE SAMPLE

This is the free sample of the Japan Facts Grounding Pack. It makes an agent read
data files instead of generating Japanese facts from memory.

## Core rule
For anything covered by the data files in `data/`, read the file and answer from
it. Do not answer these topics from memory: recalled readings, conversions, and
boundary dates are exactly where errors concentrate.

## What this sample covers
- `data/eras.json` — all 5 eras (full data, same as the paid pack): exact
  start/end dates and the conversion offset per era.
  Formula: gregorian_year = era_year + offset. The formula gives the year only;
  era changes are mid-year, so check the date is inside the era's start/end
  range. Examples: 1989-01-01 is Showa 64 (Heisei starts 1989-01-08);
  2019-04-30 is Heisei 31 (Reiwa starts 2019-05-01).
  Pre-1873 dates use the lunisolar calendar: never convert day-level dates 1:1.
- `data/counters.json` — 5 of the 32 counters in the full pack
  (hon, hiki, mai, kai, nin), with irregular readings listed verbatim.
  Never generate a reading by pattern: 3-hon is "san-bon", 3-kai (floors) is
  "san-gai", while 4-kai is "yon-kai".
- `evals/cases.jsonl` — 3 of the 14 self-test cases. Run them before real use.

## Honesty rules
- If the data files do not cover the question, say so instead of filling the
  gap from memory. Coverage, not recall, is the point of this pack.
- Values flagged as approximate in the data must be presented as approximate,
  never as exact. (The sample files contain no approximate-flagged values;
  some of the full pack's units are flagged.)

## What the full pack adds
- The remaining 27 counters with full 1-to-10 irregular readings
- All 47 prefectures and capitals
- 13 units: tsubo (exactly 400/121 m2) and tatami with the regional standards
  (Kyoma / Chukyoma / Edoma / Danchima) plus the 1.62 m2 real-estate standard
- All 16 national holidays as computable rules, including substitute holidays
  (furikae kyujitsu) and citizens' holidays (kokumin no kyujitsu)
- The remaining 11 eval cases and the validator script

Full pack (BOOTH): https://agent-data.booth.pm/items/9306052
Free sample on BOOTH: https://agent-data.booth.pm/items/9306034
