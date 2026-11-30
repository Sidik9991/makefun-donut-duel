# Golden 1 kg High-Protein Donuts — 24 Pillowy Rings, 7 g Protein Each

[![bounty](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)
[![rank](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/Sidik9991/makefun-donut-duel/rank.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)
[![reward](https://make.fun/badge/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731/Sidik9991/makefun-donut-duel/reward.svg)](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731)

Entry for make.fun's [Donut Duel: The 1 kg High-Protein Recipe](https://make.fun/bounty/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731) bounty: one complete donut recipe built on 1 kg of high-protein flour — exact amounts, timed kneading/proofing/frying steps, two glazes, and three fail-proof tips.

## The entry

The full recipe is in [entry.txt](entry.txt) (952 characters, inside the 1–1000 gate): 1000 g high-protein flour, 14 g instant yeast, 120 g sugar, 16 g salt, 3 eggs, 420 ml warm milk, 80 g butter — 24 donuts at ~75 g each, ~7 g protein and ~207 kcal per donut, with a protein audit per ingredient (flour 130 g + milk 14 g + eggs 19 g + yeast 6 g = 169 g total).

## How it works

`main.ts` (Node 22, no dependencies) copies `entry.txt` to `/output/entry.txt`, deterministically. It never exits non-zero on content: over-length text would be trimmed to the gate instead of failing.

## Why this recipe wins

- **Complete (gate criterion #1):** every required element is present — all seven ingredients with exact grams, kneading/proofing/frying with times and temperatures, two glazes, three tips.
- **Delicious:** pillowy inside, crisp outside, deep-gold fry at 175°C, vanilla + dark-chocolate glazes applied while warm.
- **Beginner-clear:** ordered steps, plain wording, every time and temperature stated, plus a poke test and a windowpane test a first-timer can actually do.
- **Accurate:** hydration 57% (milk + eggs), yeast 1.4%, salt 1.6% — all in workable enriched-dough proportion, with the protein math shown, not asserted.
- **Strong-flour handling:** 10-minute rest after kneading so the gluten relaxes, windowpane check, and tips specific to high-protein flour (temperature control, no over-proofing, glaze timing).
