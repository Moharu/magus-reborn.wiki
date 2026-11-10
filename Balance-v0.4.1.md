**RELEASE v0.4.1: simulator run on the tagged code. All figures are simulator output, not static estimates.**

# Balance v0.4.1: 60 s vs training dummy, Fire and Frost

- Release tag: `v0.4.1`, commit `5d1e76f2df32d60bbdb592e521a13c14af40b010`.
- `ENGINE_VERSION`: `reborn-0.4.1`.
- Run date: 2026-11-10. Node 24.22.0, npm 11.19.1, detached worktree at the tag, `npm ci`.
- Scenario, model, loadout shape and limits are the same as [[Balance v0.4.0|Balance-v0.4.0]]: one caster against a passive dummy, 60 s, R = 0.4 s, 90 loadouts per element.

## What changed since v0.4.0

`git diff v0.4.0 v0.4.1 -- packages/engine/src/spells packages/engine/src/sim` shows one balance change and nothing in the simulator:

| Spell | v0.4.0 | v0.4.1 | Issue |
|---|---|---|---|
| Frostbolt damage | 4.5 | 6 | #177 |
| Icy Touch damage | 2 | 3 | #177 |

All other Frost numbers (Glacier 17, Frost Bomb 3 x 11, Ice Spear 5 + 6.5 per stack, Frost Fever 12 over 12 s, Fever bonus 6) are unchanged. The rest of the engine diff (`catalog.ts`, `view.ts`, `protocol.ts`, `types.ts`, `utils.ts`) is non-balance (#174, #175).

## Fire: identical to v0.4.0

Both Fire search outputs on this tag (top 100 and all 56,661 pairs) are identical to the v0.4.0 outputs, compared after parsing the JSON (`results`, `evaluated`, `pairs` all equal). No Fire spell file changed. So every Fire table on [[Balance v0.3.0|Balance-v0.3.0]], [[Balance v0.3.1|Balance-v0.3.1]] and [[Balance v0.4.0|Balance-v0.4.0]] holds as is.

Fire headline: Fireball + Afterburn + Living Bomb + any fourth Fire spell, with Haste: Haste > Living Bomb (if not active) > Afterburn (after 4+ Fireballs in 10 s) > Fireball, **8.34** DPS under pressure (8.344833), 11.06 plain. Default Fire set 6.57 (rank 166, last of 15). Without Haste 7.53 (-9.7%).

## Frost

Search size: 27,089 distinct policies, 110,793 (loadout, policy) pairs, 1,071 distinct behaviours (same counts as v0.4.0). The all-pairs run used `--top 300000` from the start, so it was not cut by the row cap (all 110,793 rows present).

### Headline: the top is unchanged, the middle moved

- The top 16 rows of the deduplicated ranking (same rotation, same loadout, same DPS, damage totals and interrupts) are identical to v0.4.0. Of the top 100 rows, 27 are identical and the rest differ only by the small gains of rotations that cast Frostbolt or Icy Touch.
- Best Frost DPS under pressure is still **8.44** (8.441667), plain 9.92. Best plain DPS still 10.43. Neither Frostbolt nor Icy Touch is in the best rotation, so a damage buff to them cannot move the top.
- The default Frost loadout (Frostbolt, Glacier, Frost Bomb, Ice Spear, Counterspell, Haste, Temporal Shield) is still rank 1 with the same four best rotations (8.44, 8.44, 8.26, 8.16).
- Haste dependence is unchanged: without it, 7.77 (-8.0%, rank 32); ranks 1 to 31 all cast Haste under pressure.
- What the buff did: sets built around Frostbolt and Icy Touch gained 0.2 to 0.6 DPS and climbed 20 to 100 places.

### Top rotations

Same as v0.4.0 for rows 1 to 10. Ranked by DPS under pressure.

| # | Frost spells used | Rotation | DPS under pressure | Plain DPS | Plain total | Pressured total | Countered |
|---|---|---|---|---|---|---|---|
| 1 | Frost Bomb, Glacier, Ice Spear + any | Frost Bomb (if not active) > Haste > Ice Spear (at 5 Chilling) > Glacier | **8.44** | 9.92 | 595.00 | 506.50 | 4: Ice Spear x4 |
| 2 | same | Frost Bomb (if not active) > Ice Spear (at 5) > Haste > Glacier | **8.44** | 9.92 | 595.00 | 506.50 | 4: Ice Spear x4 |
| 3 | Frost Fever, Frost Bomb, Glacier, Ice Spear | Frost Fever (if not active) > Frost Bomb (if not active) > Haste > Ice Spear (at 5) > Glacier | **8.38** | 10.05 | 602.75 | 502.90 | 4: Ice Spear x4 |
| 4 | same | Frost Bomb > Frost Fever > Haste > Ice Spear (at 5) > Glacier | 8.33 | 10.43 | 626.00 | 500.00 | 4: Ice Spear x4 |
| 5 | same | Haste > Frost Bomb > Frost Fever > Ice Spear (at 5) > Glacier | 8.33 | 10.43 | 626.00 | 500.00 | 4: Ice Spear x4 |
| 6 | same | Haste > Frost Bomb > Ice Spear (at 5) > Frost Fever > Glacier | 8.33 | 10.13 | 607.50 | 500.00 | 4: Ice Spear x4 |
| 7 | same | Haste > Ice Spear (at 5) > Frost Bomb > Frost Fever > Glacier | 8.33 | 9.89 | 593.50 | 500.00 | 4: Ice Spear x4 |
| 8 | Frostbolt, Glacier, Frost Bomb, Ice Spear | Ice Spear (at 5) > Frost Bomb > Haste > Glacier | 8.26 | 9.55 | 573.00 | 495.50 | 4: Ice Spear x4 |
| 9 | Frost Fever, Frost Bomb, Glacier, Ice Spear | Frost Fever > Frost Bomb > Ice Spear (at 5) > Haste > Glacier | 8.25 | 10.21 | 612.80 | 495.20 | 4: Ice Spear x4 |
| 10 | Frostbolt, Glacier, Frost Bomb, Ice Spear | Haste > Frost Bomb > Ice Spear (at 5) > Glacier | 8.16 | 9.82 | 589.00 | 489.50 | 4: Ice Spear x4 |

First row that changed is 17: Frost Bomb > Ice Spear (at 5) > Haste > Glacier (only while enemy Counterspell is down) > Frostbolt, now **8.09** (was 8.07, rank 23, now rank 17). It is the first rotation that casts Frostbolt under pressure.

### Best per Frost set (v0.4.0 to v0.4.1)

With a Haste pair. Rank = position among the 1,071 behaviours. Ranks fall for sets whose value did not change, because other behaviours rose past them.

| # | Frost set | DPS under pressure v0.4.0 | v0.4.1 | Rank v0.4.0 | v0.4.1 | Best plain v0.4.1 |
|---|---|---|---|---|---|---|
| 1 | Frostbolt, Glacier, Frost Bomb, Ice Spear (**default**) | 8.44 | **8.44** | 1 | 1 | 9.92 |
| 2 | Glacier, Frost Bomb, Ice Spear, Frost Fever | 8.44 | **8.44** | 1 | 1 | 10.43 |
| 3 | Glacier, Frost Bomb, Ice Spear, Icy Touch | 8.44 | **8.44** | 1 | 1 | 9.92 |
| 4 | Glacier, Frost Bomb, Frost Fever, Icy Touch | 7.33 | 7.67 | 82 | 44 | 9.54 |
| 5 | Frostbolt, Frost Bomb, Ice Spear, Frost Fever | 7.05 | 7.55 | 122 | 57 | 8.95 |
| 6 | Frostbolt, Glacier, Ice Spear, Frost Fever | 7.33 | 7.33 | 86 | 115 | 9.18 |
| 7 | Glacier, Ice Spear, Frost Fever, Icy Touch | 7.33 | 7.33 | 86 | 115 | 9.18 |
| 8 | Frostbolt, Glacier, Ice Spear, Icy Touch | 7.15 | 7.15 | 107 | 135 | 8.91 |
| 9 | Frostbolt, Frost Bomb, Ice Spear, Icy Touch | 6.53 | 7.08 | 246 | 148 | 8.95 |
| 10 | Frostbolt, Glacier, Frost Fever, Icy Touch | 6.16 | 6.54 | 348 | 289 | 8.07 |
| 11 | Frostbolt, Frost Bomb, Frost Fever, Icy Touch | 5.84 | 6.50 | 446 | 306 | 8.32 |
| 12 | Frostbolt, Frost Bomb, Frost Fever, Glacier | 6.04 | 6.04 | 380 | 438 | 7.54 |
| 13 | Frostbolt, Ice Spear, Frost Fever, Icy Touch | 5.32 | 5.84 | 619 | 517 | 7.69 |
| 14 | Frostbolt, Frost Bomb, Glacier, Icy Touch | 5.52 | 5.52 | 536 | 614 | 7.20 |
| 15 | Frost Bomb, Ice Spear, Frost Fever, Icy Touch | 4.18 | 4.18 | 828 | 857 | 5.44 |

The weakest sets are still those missing Glacier or Ice Spear, or Frost Bomb with no Glacier.

### Best per general-spell pair

| General pair | Best DPS under pressure | Plain DPS | Rank |
|---|---|---|---|
| Haste + Blur / Magic Eater / Temporal Shield | **8.44** | 9.92 | 1 |
| Any two of Temporal Shield, Magic Eater, Blur | 7.77 (-8.0%) | 9.25 | 32 |

### Default Frost loadout

Rank 1, 183 distinct behaviours. Best four: Frost Bomb (if not active) > Haste > Ice Spear (at 5) > Glacier 8.44 / 9.92 (rank 1); the same with Haste after Ice Spear 8.44 / 9.92 (rank 2); Ice Spear (at 5) > Frost Bomb > Haste > Glacier 8.26 / 9.55 (rank 8); Haste > Frost Bomb > Ice Spear (at 5) > Glacier 8.16 / 9.82 (rank 10). Identical to v0.4.0.

### Leave one spell out

| Without | v0.4.0 | v0.4.1 | vs row 1 (v0.4.1) | Rank v0.4.1 |
|---|---|---|---|---|
| Glacier | 7.05 | 7.55 | -10.6% | 57 |
| Frost Bomb | 7.33 | 7.33 | -13.2% | 115 |
| Ice Spear | 7.33 | 7.67 | -9.2% | 44 |
| Haste | 7.77 | 7.77 | -8.0% | 32 |
| Frostbolt, Icy Touch, Frost Fever, Temporal Shield, Magic Eater, Blur (each) | 8.44 | 8.44 | 0 | 1 |

The buff narrowed the cost of losing Glacier (-16.5% to -10.6%) and Ice Spear (-13.1% to -9.2%) because the replacement builds lean on Frostbolt and Icy Touch. Frost Bomb is now the most costly Frost spell to leave out.

### Highest plain DPS

10.43 (unchanged): Frost Bomb > Frost Fever > Haste > Ice Spear (at 5) > Glacier and its Haste-first variant, pressure rank 4 and 5, 8.33 under pressure.

### Reference points

| Rotation | Pressure v0.4.0 | Pressure v0.4.1 | Plain v0.4.1 | Rank v0.4.1 |
|---|---|---|---|---|
| Haste > Glacier | 3.97 | 3.97 | 5.38 | 880 |
| Glacier only | 3.40 | 3.40 | 4.82 | 994 |
| Haste > Frostbolt | 2.33 | 3.10 | 4.20 | 1018 |
| Frostbolt only | 2.10 | 2.80 | 4.00 | 1026 |
| Frost Bomb only, if not active | 1.83 | 1.83 | 2.38 | 1044 |
| Ice Spear only | 1.75 | 1.75 | 2.50 | 1046 |
| Frost Fever only | 0.93 | 0.93 | 0.98 | 1051 |
| Frost Bomb only, recast at will | 0.00 | 0.00 | 0.00 | 1068 |
| Icy Touch only | 0.00 | 0.00 | 0.00 | 1070 |

Frostbolt only rose +33% (2.10 to 2.80), matching 6 / 4.5, as expected. Icy Touch alone still deals 0.00 (it needs a Chilling stack, and nothing in a one-spell policy builds one).

## Fire vs Frost on the dummy

| | Fire | Frost |
|---|---|---|
| Best DPS under pressure | 8.34 | 8.44 (+1.2%) |
| Best plain DPS | 11.41 | 10.43 |
| Cost of leaving Haste out | -9.7% | -8.0% |
| Default set best (pressure) | 6.57 (last of 15) | 8.44 (rank 1) |

Same as v0.4.0.

## Arena

CI Fire-vs-Frost run: https://github.com/Moharu/magus-reborn/actions/runs/42746144334 measured Fire 50.7% vs Frost 49.1%, inside the owner's 47 to 53% target (v0.4.0: Fire 54.8% vs Frost 44.9%, [run](https://github.com/Moharu/magus-reborn/actions/runs/42719890558)). That figure is the CI's, not reproduced here. The dummy does not show the move: the best Frost dummy DPS is the same in both releases (8.44), because the top rotation casts neither Frostbolt nor Icy Touch. The release's only Frost balance change is those two buffs; whether they account for the Arena shift is an inference, not something this simulator measures (it has no survival or PvP interaction).

## Reproduce

```sh
git clone https://github.com/Moharu/magus-reborn.git magus-v041 && cd magus-v041
git checkout --detach v0.4.1          # 5d1e76f2df32d60bbdb592e521a13c14af40b010
npm ci
npm run -s sim:search -- --element frost --top 100 --jobs 2 --duration 60 --reaction 0.4 > frost-top100.json
npm run -s sim:search -- --element frost --top 300000 --no-dedupe --jobs 2 --duration 60 --reaction 0.4 > frost-all.json   # ~210 MB; the default cap of 100000 would truncate it
npm run -s sim:search -- --element fire --top 100 --jobs 2 --duration 60 --reaction 0.4 > fire-top100.json
npm run -s sim:search -- --element fire --top 300000 --no-dedupe --jobs 2 --duration 60 --reaction 0.4 > fire-all.json
#   stderr (frost): simulated 27089 policies covering 110793 (loadout, policy) pairs over 90 loadouts in 73.2s with 2 job(s)
```

Folding with the dedupe key (`cast`, `castUnderPressure`, both damage totals, `interrupts`) gives 1,071 Frost behaviours, and the first 100 equal `frost-top100.json` in order.

## Limits

Unchanged: the dummy never fights back; Counterspeller cost, fake-casting ([#43](https://github.com/Moharu/magus-reborn/issues/43)), survival and defensive spells are not modelled; "top" is best within the fixed rule menus; the dummy knows the whole fight in advance. Balance decisions belong to the owner.
