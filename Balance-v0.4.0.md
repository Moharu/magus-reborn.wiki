**RELEASE v0.4.0: simulator run on the tagged code. All figures are simulator output, not static estimates.**

# Balance v0.4.0: 60 s vs training dummy, Fire and Frost

- Release tag: `v0.4.0`, commit `c495b3fec52119821cc3ec0efdae977553d67a28`.
- `ENGINE_VERSION`: `reborn-0.4.0`.
- Run date: 2026-11-09. Node 24.22.0, npm 11.19.1, detached worktree at the tag, `npm ci`.
- Scenario: one caster against a passive dummy, 60 s, enemy reaction time R = 0.4 s, all simulator defaults. Same model as [[Balance v0.3.0|Balance-v0.3.0]].
- First release with Frost. Loadout shape per element: 4 of that element's 6 spells, Counterspell fixed, 2 of 4 general spells. 90 legal loadouts per element.
- Frost numbers (`packages/engine/src/spells/frost/numbers.ts`, with the #167 rebalance): Frostbolt 1.5 s / 4.5 (+1 Chilling), Glacier 3.5 s / 17 (+3 Chilling), Frost Bomb 1.5 s / 3 pulses of 11 every 4 s, Ice Spear 2 s / 5 + 6.5 per Chilling stack spent (max 5 stacks), Icy Touch on-GCD instant / 2 (+6 on a Frost Fever target), costs 1 Chilling, Frost Fever 1 s / 12 over 12 s.

## Fire: identical to v0.3.1

Fire is unchanged. Both Fire search outputs on this tag (`--element fire`, top 100 and every one of the 56,661 pairs) are identical to the v0.3.1 outputs, compared after parsing the JSON (`results`, `evaluated`, `pairs` all equal). So every Fire table on [[Balance v0.3.0|Balance-v0.3.0]] and [[Balance v0.3.1|Balance-v0.3.1]] holds as is. `git diff v0.3.1 v0.4.0 -- packages/engine/src/spells` adds only the new `frost/` files; no Fire spell file changed. The simulator did change (Frost support in `sim/policy.ts`, `sim/search.ts`, `scripts/sim-search.ts`), and it made no difference to any Fire number.

Fire headline: best set Fireball + Afterburn + Living Bomb + any fourth Fire spell, with Haste: Haste > Living Bomb (if not active) > Afterburn (after 4+ Fireballs in 10 s) > Fireball, **8.34** DPS under pressure (8.344833), 11.06 plain. Default Fire set 6.57 (rank 166, last of 15). Without Haste 7.53 (-9.7%).

## Frost

Search size: 27,089 distinct policies, 110,793 (loadout, policy) pairs over 90 loadouts, folding into 1,071 distinct behaviours (Fire has 507). Frost has 6 spells, 15 four-spell sets, like Fire.

### Top rotations

Ranked by DPS under pressure. Plain DPS = no Counterspell. Risk = plain minus pressure.

| # | Frost spells used | Rotation | DPS under pressure | Plain DPS | Risk | Plain total | Pressured total | Countered |
|---|---|---|---|---|---|---|---|---|
| 1 | Frost Bomb, Glacier, Ice Spear + any | Frost Bomb (if not active) > Haste > Ice Spear (at 5 Chilling) > Glacier | **8.44** | 9.92 | 1.48 | 595.00 | 506.50 | 4: Ice Spear x4 |
| 2 | same | Frost Bomb (if not active) > Ice Spear (at 5 Chilling) > Haste > Glacier | **8.44** | 9.92 | 1.48 | 595.00 | 506.50 | 4: Ice Spear x4 (different timing) |
| 3 | Frost Fever, Frost Bomb, Glacier, Ice Spear | Frost Fever (if not active) > Frost Bomb (if not active) > Haste > Ice Spear (at 5 Chilling) > Glacier | **8.38** | 10.05 | 1.66 | 602.75 | 502.90 | 4: Ice Spear x4 |
| 4 | same | Frost Bomb (if not active) > Frost Fever (if not active) > Haste > Ice Spear (at 5) > Glacier | **8.33** | 10.43 | 2.10 | 626.00 | 500.00 | 4: Ice Spear x4 |
| 5 | same | Haste > Frost Bomb (if not active) > Frost Fever (if not active) > Ice Spear (at 5) > Glacier | **8.33** | 10.43 | 2.10 | 626.00 | 500.00 | 4: Ice Spear x4 |
| 6 | same | Haste > Frost Bomb > Ice Spear (at 5) > Frost Fever (if not active) > Glacier | 8.33 | 10.13 | 1.79 | 607.50 | 500.00 | 4: Ice Spear x4 |
| 7 | same | Haste > Ice Spear (at 5) > Frost Bomb > Frost Fever > Glacier | 8.33 | 9.89 | 1.56 | 593.50 | 500.00 | 4: Ice Spear x4 |
| 8 | Frostbolt, Glacier, Frost Bomb, Ice Spear | Ice Spear (at 5) > Frost Bomb (if not active) > Haste > Glacier | 8.26 | 9.55 | 1.29 | 573.00 | 495.50 | 4: Ice Spear x4 |
| 9 | Frost Fever, Frost Bomb, Glacier, Ice Spear | Frost Fever > Frost Bomb > Ice Spear (at 5) > Haste > Glacier | 8.25 | 10.21 | 1.96 | 612.80 | 495.20 | 4: Ice Spear x4 |
| 10 | Frostbolt, Glacier, Frost Bomb, Ice Spear | Haste > Frost Bomb (if not active) > Ice Spear (at 5) > Glacier | 8.16 | 9.82 | 1.66 | 589.00 | 489.50 | 4: Ice Spear x4 |

Exact values, rows 1 to 3: 8.441667 / 9.916667, 8.441667 / 9.916667, 8.381667 / 10.045833. Rows 1 to 10 span 8.44 to 8.16 (3.4%). In rows 1 and 2 the Counterspells land at 7.2, 19.4, 32.35, 52.6 s (row 1) and 7.2, 19.4, 31.6, 51.1 s (row 2), all on Ice Spear: Ice Spear is the Counterspell target.

### Best per general-spell pair

| General pair | Best DPS under pressure | Plain DPS | Rank | Rotation |
|---|---|---|---|---|
| Haste + Blur / Magic Eater / Temporal Shield | **8.44** | 9.92 | 1 | row 1 |
| Any two of Temporal Shield, Magic Eater, Blur | 7.77 (-8.0%) | 9.25 | 32 | Frost Fever (if not active) > Frost Bomb (if not active) > Ice Spear (at 5) > Glacier, set Glacier, Frost Bomb, Ice Spear, Frost Fever. Countered 4 |

Ranks 1 to 31 all cast Haste under pressure.

### Best per Frost set

With a Haste pair. Rank = position among the 1,071 behaviours.

| # | Frost set | Best DPS under pressure | Its plain DPS | Rank | Best plain DPS in set |
|---|---|---|---|---|---|
| 1 | Frostbolt, Glacier, Frost Bomb, Ice Spear (**default**) | **8.44** | 9.92 | 1 | 9.92 |
| 2 | Glacier, Frost Bomb, Ice Spear, Frost Fever | **8.44** | 9.92 | 1 | 10.43 |
| 3 | Glacier, Frost Bomb, Ice Spear, Icy Touch | **8.44** | 9.92 | 1 | 9.92 |
| 4 | Glacier, Frost Bomb, Frost Fever, Icy Touch | 7.33 | 8.96 | 82 | 9.12 |
| 5 | Frostbolt, Glacier, Ice Spear, Frost Fever | 7.33 | 9.09 | 86 | 9.18 |
| 6 | Glacier, Ice Spear, Frost Fever, Icy Touch | 7.33 | 9.09 | 86 | 9.18 |
| 7 | Frostbolt, Glacier, Ice Spear, Icy Touch | 7.15 | 8.91 | 107 | 8.91 |
| 8 | Frostbolt, Frost Bomb, Ice Spear, Frost Fever | 7.05 | 8.20 | 122 | 8.24 |
| 9 | Frostbolt, Frost Bomb, Ice Spear, Icy Touch | 6.53 | 8.20 | 246 | 8.20 |
| 10 | Frostbolt, Glacier, Frost Fever, Icy Touch | 6.16 | 7.59 | 348 | 7.59 |
| 11 | Frostbolt, Glacier, Frost Bomb, Frost Fever | 6.04 | 6.88 | 380 | 7.54 |
| 12 | Frostbolt, Frost Bomb, Frost Fever, Icy Touch | 5.84 | 7.45 | 446 | 7.45 |
| 13 | Frostbolt, Glacier, Frost Bomb, Icy Touch | 5.52 | 7.20 | 536 | 7.20 |
| 14 | Frostbolt, Ice Spear, Frost Fever, Icy Touch | 5.32 | 6.59 | 619 | 6.92 |
| 15 | Frost Bomb, Ice Spear, Frost Fever, Icy Touch | 4.18 | 5.42 | 828 | 5.44 |

The top set needs Glacier + Frost Bomb + Ice Spear together. Any set missing one of them drops to 7.33 or lower (rank 82+).

### Default Frost loadout

Frostbolt, Glacier, Frost Bomb, Ice Spear, Counterspell, Haste, Temporal Shield (183 distinct behaviours). It contains the rank 1 rotation, so **the default Frost loadout is rank 1** (8.44). Its best four rotations:

| Rotation | DPS under pressure | Plain DPS | Risk | Rank |
|---|---|---|---|---|
| Frost Bomb (if not active) > Haste > Ice Spear (at 5) > Glacier | **8.44** | 9.92 | 1.48 | 1 |
| Frost Bomb (if not active) > Ice Spear (at 5) > Haste > Glacier | 8.44 | 9.92 | 1.48 | 2 |
| Ice Spear (at 5) > Frost Bomb (if not active) > Haste > Glacier | 8.26 | 9.55 | 1.29 | 8 |
| Haste > Frost Bomb (if not active) > Ice Spear (at 5) > Glacier | 8.16 | 9.82 | 1.66 | 10 |

It never casts Frostbolt in the top rotations, and its best plain DPS (9.92) equals its best pressure rotation's plain figure. The default Fire set, in contrast, is last of 15 (6.57).

### Highest plain DPS

| Rotation | Plain DPS | DPS under pressure | Risk | Pressure rank |
|---|---|---|---|---|
| Frost Bomb (if not active) > Frost Fever (if not active) > Haste > Ice Spear (at 5) > Glacier | **10.43** | 8.33 | 2.10 | 4 of 1,071 |
| Haste > Frost Bomb > Frost Fever > Ice Spear (at 5) > Glacier | 10.43 | 8.33 | 2.10 | 5 |

Plain and pressure rankings agree closely for Frost: the best plain rotation is rank 4 under pressure.

### Leave one spell out

Best DPS under pressure over Frost loadouts that don't hold the spell:

| Without | Best DPS under pressure | vs row 1 | Rank | Rotation / note |
|---|---|---|---|---|
| Glacier | 7.05 | -16.5% | 122 | Frost Fever > Haste > Frost Bomb > Ice Spear > Frostbolt |
| Frost Bomb | 7.33 | -13.2% | 86 | Ice Spear (at 5) > Frost Fever > Haste > Glacier |
| Ice Spear | 7.33 | -13.1% | 82 | Frost Fever > Icy Touch > Haste > Frost Bomb > Glacier |
| Haste | 7.77 | -8.0% | 32 | Frost Fever > Frost Bomb > Ice Spear (at 5) > Glacier |
| Frostbolt, Icy Touch, Frost Fever (each) | 8.44 | 0 | 1 | row 1 |
| Temporal Shield, Magic Eater, Blur (each) | 8.44 | 0 | 1 | row 1 |

### Reference points (Frost)

| Rotation | DPS under pressure | Plain DPS | Rank |
|---|---|---|---|
| Haste > Glacier | 3.97 | 5.38 | 856 of 1,071 |
| Glacier only | 3.40 | 4.82 | 944 |
| Haste > Frostbolt | 2.33 | 3.15 | 1037 |
| Frostbolt only | 2.10 | 3.00 | 1038 |
| Frost Bomb only, if not active | 1.83 | 2.38 | 1044 |
| Ice Spear only | 1.75 | 2.50 | 1046 |
| Frost Fever only (recast at will) | 0.93 | 0.98 | 1051 |
| Frost Bomb only, recast at will | 0.00 | 0.00 | 1068 |
| Icy Touch only | 0.00 | 0.00 | 1070 |

### Reproduce

```sh
git clone https://github.com/Moharu/magus-reborn.git magus-v040 && cd magus-v040
git checkout --detach v0.4.0          # c495b3fec52119821cc3ec0efdae977553d67a28
npm ci
# Frost (deduplicated top 100, then every pair; the second needs --top above the 110,793 pairs, ~210 MB JSON)
npm run -s sim:search -- --element frost --top 100 --jobs 2 --duration 60 --reaction 0.4 > frost-top100.json
#   stderr: simulated 27089 policies covering 110793 (loadout, policy) pairs over 90 loadouts in 39.7s with 2 job(s)
npm run -s sim:search -- --element frost --top 300000 --no-dedupe --jobs 2 --duration 60 --reaction 0.4 > frost-all.json
# Fire (default element), to confirm it matches v0.3.1
npm run -s sim:search -- --element fire --top 100 --jobs 2 --duration 60 --reaction 0.4 > fire-top100.json
npm run -s sim:search -- --element fire --top 100000 --no-dedupe --jobs 2 --duration 60 --reaction 0.4 > fire-all.json
```

Folding `frost-all.json` with the dedupe key (`cast`, `castUnderPressure`, both damage totals, `interrupts`) gives 1,071 behaviours, and its first 100 equal `frost-top100.json` in order. Note for anyone reproducing: with `--top 100000` Frost's all-pairs output is cut at 100,000 of 110,793 rows; I reran with 300,000 and every table above comes from the full run (the truncated run happened to give the same tables).

## Fire vs Frost on the dummy

| | Fire | Frost | Frost vs Fire |
|---|---|---|---|
| Best DPS under pressure | 8.34 | 8.44 | +1.2% |
| Best plain DPS | 11.41 | 10.43 | -8.6% |
| Cost of leaving Haste out | -9.7% | -8.0% | |
| Default set best (pressure) | 6.57 (last of 15) | 8.44 (rank 1) | |
| Distinct behaviours | 507 | 1,071 | |
| Counterspells landed in the best rotation | 5 | 4 | |

On pressure DPS the two elements are within 1.2%. Fire has the higher plain ceiling (11.41 vs 10.43) and loses more of it to the dummy's Counterspell.

## Arena

CI Fire-vs-Frost run: https://github.com/Moharu/magus-reborn/actions/runs/42719890558, which shows Fire 54.8% vs Frost 44.9%. Dummy DPS parity (Frost 8.44 vs Fire 8.34 pressure DPS) does not mean duel parity: the dummy never fights back, and the simulator ignores survival, defensive spells, Magic Eater, Blur and Temporal Shield. Fine-tuning is planned for 0.4.1. The Arena result is not reproduced by this report.

## Model

Unchanged from v0.1.0 to v0.3.1.

- The dummy holds the engine's real Counterspell, ready at 0 s and again 11.7 s after each use.
- A cast can be countered R = 0.4 s after it starts, if still in progress. Instants and casts shorter than R cannot be countered.
- In each ready window the dummy counters the most valuable cast. A window opens at the first cast worth countering and lasts one cooldown. Ties go to the earliest cast.
- An interrupt costs the cast's progress plus the 3 s lockout.
- Cast value = damage of its own release, measured by forking the engine at the release. It does not include setup value such as Chilling stacks a cast builds.
- Policies cast only the loadout's element spells and Haste.

### Limits

- Counterspeller's own cost is ignored; fake-casting is not modelled ([#43](https://github.com/Moharu/magus-reborn/issues/43)).
- "Top" means best within the fixed rule menus (`DEFAULT_RULE_VARIANTS`), not a proof of optimal play. Frost rule menus are the ones in the tagged code; I did not audit them for coverage of every sensible Frost rotation.
- The dummy knows the whole fight in advance and always takes the highest-value cast of its window.
- The dummy never fights back, so survival, defensive spells and every PvP interaction are outside this report.
- Time-to-100-damage was not re-run.

## Observations

These report what the numbers show. Balance decisions belong to the owner.

1. **Dummy parity.** Best pressure DPS is 8.44 (Frost) vs 8.34 (Fire). Rows 1 to 10 span 3.4% for Frost and 4.5% for Fire.
2. **Frost has one dominant build.** Glacier + Frost Bomb + Ice Spear with Haste is rank 1 and needs all three; losing any one costs 13% to 16.5%. The fourth Frost spell is unused (three sets tie at rank 1).
3. **Frostbolt and Icy Touch barely matter against the dummy.** No top-35 rotation casts Icy Touch; the first behaviour that casts it is rank 82 (7.33). The first that casts Frostbolt is rank 23 (7.97). Icy Touch is the on-GCD instant and needs Chilling and a Frost Fever target for its +6 bonus; against this dummy the simulator never finds a rotation where it pays.
4. **Frost Fever is a plain-DPS spell.** It is in 28 of the top 35 rotations and lifts plain DPS from 9.92 to 10.43, but under pressure it adds nothing at the top (8.33 to 8.38 vs 8.44).
5. **Ice Spear is the Counterspell magnet.** All four Counterspells in the top 10 land on Ice Spear (a 2 s cast spending 5 Chilling stacks), the Frost counterpart of Living Bomb for Fire.
6. **Haste is less mandatory in Frost** (-8.0% without it, rank 32) than in Fire (-9.7%), but still ranks 1 to 31 all cast it.
7. **Frost Bomb and Icy Touch have degenerate single-spell loops.** Frost Bomb recast at will deals 0.00 (a recast replaces the running bomb, and a pulse needs 4 s), and Icy Touch alone deals 0.00 (it needs a Chilling stack and nothing builds one). Same pattern as Living Bomb recast at will in Fire (0.58). These are not realistic rotations.
8. **The default Frost loadout is the best Frost set; the default Fire set is the worst Fire set.**

## Not modelled

- PvP survival, defensive spells, fake-casting ([#43](https://github.com/Moharu/magus-reborn/issues/43)), and a counterspeller that pays for its own casts.
- Rotations that cast Counterspell, Temporal Shield, Magic Eater or Blur.
