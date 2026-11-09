**RELEASE v0.3.0: simulator run on the tagged code. All figures are simulator output, not static estimates.**

# Balance v0.3.0: 60 s vs training dummy

- Release tag: `v0.3.0`, commit `7f836bf51916deb6e6f893542d539e5009a96545`.
- `ENGINE_VERSION`: `reborn-0.3.0`.
- Run date: 2026-11-09. Node 24.22.0, npm 11.19.1, detached worktree at the tag, `npm ci`.
- Scenario: one caster against a passive dummy, 60 s, enemy reaction time R = 0.4 s, all simulator defaults. Same as [[Balance v0.2.0|Balance-v0.2.0]].
- Loadout rules unchanged: 4 of the 6 Fire spells, Counterspell fixed in slot 5, 2 of the 4 general spells. 90 legal loadouts.
- Search size: 9,749 distinct policies, 56,661 (loadout, policy) pairs, folding into 507 distinct behaviours.

## Headline: the numbers are identical to v0.2.0

Every figure in this report matches [[Balance v0.2.0|Balance-v0.2.0]]: the top 10 rotations (same order, same DPS, same damage totals, same interrupts), the 507 behaviours, the per-pair table, the per-Fire-set table, the default loadout ranks, the leave-one-out table and the reference points. I found no difference to report.

This is expected. `git diff v0.2.0 v0.3.0 -- packages/engine` touches five files and none is a spell, a rule or the simulator:

| File | Change |
|---|---|
| `src/constants.ts` | `ENGINE_VERSION` `reborn-0.2.0` to `reborn-0.3.0` |
| `src/battle.ts` | `snapshot()` now includes `finished` |
| `src/types.ts` | `BattleSnapshot` gets an optional `finished` field |
| `package.json`, `test/winner-tick.test.ts` | version bump, test update |

`src/spells/` and `src/sim/` are untouched. The 0.3.0 changes are outside the engine (Arena, web client UX), so the dummy balance is unchanged by construction, and the run confirms it.

## Reproduce

```sh
git clone https://github.com/Moharu/magus-reborn.git magus-v030 && cd magus-v030
git checkout --detach v0.3.0          # 7f836bf51916deb6e6f893542d539e5009a96545
npm ci

# Main ranking (deduplicated, top 100). --jobs capped at 2.
npm run -s sim:search -- --top 100 --jobs 2 --duration 60 --reaction 0.4 > top100.json
#   stderr: simulated 9749 policies covering 56661 (loadout, policy) pairs over 90 loadouts in 42.4s with 2 job(s)

# Every (loadout, policy) pair, for the per-pair, per-Fire-set, default-loadout and leave-one-out tables (~121 MB JSON).
npm run -s sim:search -- --top 100000 --no-dedupe --jobs 2 --duration 60 --reaction 0.4 > all.json
#   stderr: same counts, 42.4s with 2 job(s)
```

Folding `all.json` with the dedupe key (`cast`, `castUnderPressure`, both damage totals, `interrupts`) gives 507 behaviours; its first 100 match `top100.json` exactly (same policy, same order). Spot-check any row by writing its loadout and policy into a JSON file and running `npm run -s sim -w @magus/engine -- /abs/path/row.json`. The row 1 input is in the v0.2.0 page and is unchanged.

## Top rotations

Ranked by DPS under pressure. A rotation is a priority list: whenever the caster is free, it starts the first spell from the left whose condition holds. Plain DPS = no Counterspell in the fight. Risk = plain minus pressure.

| # | Fire spells used | Rotation | DPS under pressure | Plain DPS | Risk | Plain total | Pressured total | Countered |
|---|---|---|---|---|---|---|---|---|
| 1 | Fireball, Afterburn, Living Bomb + any | Haste > Living Bomb (if not active) > Afterburn (after 4+ Fireballs in 10 s) > Fireball | **8.34** | 11.06 | 2.72 | 663.85 | 500.69 | 5: Living Bomb x4, Afterburn x1 |
| 2 | Ignite, Combustion, Living Bomb, Meteor | Combustion (at 6+ Ignites) > Living Bomb (if not active) > Haste > Meteor (only while enemy Counterspell is down) > Ignite | **8.31** | 9.82 | 1.51 | 589.21 | 498.56 | 3: Combustion x2, Ignite x1 |
| 3 | Fireball, Afterburn, Living Bomb + any | Afterburn (after 4+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Fireball | **8.17** | 10.84 | 2.67 | 650.30 | 490.06 | 4: Living Bomb x4 |
| 4 | Fireball, Ignite, Afterburn, Living Bomb | Afterburn (after 6+ Fireballs in 10 s) > Living Bomb (if not active) > Haste > Ignite (below 3 Ignites) > Fireball | **8.04** | 9.89 | 1.85 | 593.18 | 482.23 | 4: Living Bomb x3, Afterburn x1 |
| 5 | Fireball, Ignite, Afterburn, Living Bomb | Haste > Afterburn (after 6+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.03** | 9.92 | 1.89 | 595.47 | 482.03 | 4: Living Bomb x3, Afterburn x1 |
| 6 | Fireball, Ignite, Afterburn, Living Bomb | Afterburn (after 6+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.03** | 9.91 | 1.87 | 594.41 | 482.03 | 4: Living Bomb x3, Afterburn x1 |
| 7 | Fireball, Ignite, Afterburn, Living Bomb | Haste > Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.00** | 10.11 | 2.11 | 606.78 | 480.17 | 4: Living Bomb x3, Afterburn x1 |
| 8 | Fireball, Ignite, Afterburn, Living Bomb | Afterburn (after 4+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.00** | 9.59 | 1.59 | 575.41 | 480.17 | 4: Living Bomb x3, Afterburn x1 |
| 9 | Ignite, Combustion, Living Bomb, Meteor | Haste > Living Bomb (if not active) > Combustion (at 6+ Ignites) > Meteor (only while enemy Counterspell is down) > Ignite | **8.00** | 9.37 | 1.37 | 562.10 | 480.09 | 3: Combustion x3 |
| 10 | Ignite, Combustion, Living Bomb, Meteor | Haste > Combustion (at 6+ Ignites) > Living Bomb (if not active) > Meteor (only while enemy Counterspell is down) > Ignite | **7.97** | 9.37 | 1.40 | 562.10 | 478.37 | 3: Combustion x3 |

Exact values, rows 1 to 5, DPS under pressure / plain DPS: 8.344833 / 11.064167, 8.309333 / 9.820167, 8.167667 / 10.838333, 8.037167 / 9.886333, 8.033833 / 9.9245. Row 1 Counterspells land at 0.45, 15.9, 32, 47.5 (all Living Bomb) and 59.2 s (Afterburn).

### Best per general-spell pair

Only Haste is ever cast by a policy. Temporal Shield, Magic Eater and Blur deal no damage and the dummy never attacks, so the three pairs with Haste tie, and so do the three without it.

| General pair | Best DPS under pressure | Plain DPS | Rank | Rotation |
|---|---|---|---|---|
| Haste + Blur / Magic Eater / Temporal Shield | **8.34** | 11.06 | 1 | row 1 |
| Any two of Temporal Shield, Magic Eater, Blur | 7.53 (-9.7%) | 9.29 | 36 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball, Fire set Fireball, Ignite, Afterburn, Living Bomb |

Ranks 1 to 35 all cast Haste under pressure.

### Best per Fire set

With a Haste pair. Rank = position among the 507 behaviours.

| # | Fire set | Best DPS under pressure | Its plain DPS | Rank | Best plain DPS in this set |
|---|---|---|---|---|---|
| 1 | Fireball, Afterburn, Living Bomb, Meteor | **8.34** | 11.06 | 1 | 11.06 |
| 2 | Fireball, Combustion, Afterburn, Living Bomb | **8.34** | 11.06 | 1 | 11.06 |
| 3 | Fireball, Ignite, Afterburn, Living Bomb | **8.34** | 11.06 | 1 | 11.06 |
| 4 | Ignite, Combustion, Living Bomb, Meteor | **8.31** | 9.82 | 2 | 11.41 |
| 5 | Fireball, Ignite, Living Bomb, Meteor | 7.50 | 9.37 | 37 | 9.82 |
| 6 | Ignite, Afterburn, Living Bomb, Meteor | 7.50 | 9.37 | 37 | 9.82 |
| 7 | Combustion, Afterburn, Living Bomb, Meteor | 7.47 | 9.82 | 38 | 9.82 |
| 8 | Fireball, Combustion, Living Bomb, Meteor | 7.47 | 9.82 | 38 | 9.82 |
| 9 | Fireball, Ignite, Combustion, Living Bomb | 7.33 | 10.01 | 46 | 11.41 |
| 10 | Ignite, Combustion, Afterburn, Living Bomb | 7.33 | 10.01 | 46 | 11.41 |
| 11 | Fireball, Ignite, Combustion, Meteor | 7.22 | 8.87 | 57 | 10.07 |
| 12 | Ignite, Combustion, Afterburn, Meteor | 7.22 | 8.87 | 57 | 10.07 |
| 13 | Fireball, Ignite, Afterburn, Meteor | 7.22 | 8.87 | 59 | 10.49 |
| 14 | Fireball, Combustion, Afterburn, Meteor | 6.89 | 8.87 | 100 | 10.49 |
| 15 | Fireball, Ignite, Combustion, Afterburn (**default**) | 6.57 | 9.42 | 166 | 10.49 |

### Highest plain DPS

| Rotation | Plain DPS | DPS under pressure | Risk | Pressure rank |
|---|---|---|---|---|
| Living Bomb (if not active) > Ignite (below 6 Ignites) > Haste > Combustion | **11.41** | 7.19 | 4.23 | 62 of 507 |
| Haste > Combustion (at 6+ Ignites) > Living Bomb (if not active) > Ignite | 11.07 | 7.33 | 3.75 | 48 |
| Haste > Living Bomb (if not active) > Afterburn (after 4+ Fireballs in 10 s) > Fireball | 11.06 | 8.34 | 2.72 | 1 |
| Living Bomb (if not active) > Haste > Afterburn (after 4+ Fireballs in 10 s) > Fireball | 10.99 | 7.43 | 3.56 | 40 |
| Haste > Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Fireball | 10.97 | 7.63 | 3.33 | 23 |

### Default loadout

Fireball, Ignite, Combustion, Afterburn, Counterspell, Haste, Temporal Shield (51 distinct behaviours). Ranked last of the 15 Fire sets.

| Rotation | DPS under pressure | Plain DPS | Risk | Countered | Rank |
|---|---|---|---|---|---|
| Haste > Afterburn (after 4+ Fireballs in 10 s) > Ignite (below 3 Ignites) > Fireball | **6.57** | 9.42 | 2.86 | 4: Afterburn x4 | 166 |
| Afterburn (after 4+ Fireballs in 10 s) > Haste > Ignite (below 3 Ignites) > Fireball | 6.34 | 9.31 | 2.96 | 4: Afterburn x4 | 215 |
| Afterburn (after 4+ Fireballs in 10 s) > Ignite (below 3 Ignites) > Haste > Fireball | 6.29 | 9.26 | 2.96 | 4: Afterburn x4 | 225 |
| Haste > Afterburn (after 4+ Fireballs in 10 s) > Fireball (best plain in the default) | 6.23 | 10.49 | 4.26 | 5: Afterburn x5 | 233 |

(Combustion appears in the simulator's policy text but is never released in these, as in v0.2.0.) The best default rotation is 21.3% behind row 1 under pressure (6.57 vs 8.34).

### Reference points

| Rotation | DPS under pressure | Plain DPS | Rank |
|---|---|---|---|
| Haste > Meteor | 6.53 | 8.87 | 172 of 507 |
| Meteor only | 5.60 | 7.47 | 383 |
| Ignite only | 5.36 | 7.51 | 413 |
| Fireball only | 3.08 | 4.29 | 484 |
| Combustion only | 1.19 | 1.75 | 500 |

### Leave one spell out

Best DPS under pressure over loadouts that don't hold the spell:

| Without | Best DPS under pressure | vs row 1 | Rank |
|---|---|---|---|
| Living Bomb | 7.22 | -13.4% | 57 |
| Haste | 7.53 | -9.7% | 36 |
| Fireball or Afterburn | 8.31 | -0.4% | 2 |
| Ignite, Combustion, Meteor, Temporal Shield, Magic Eater, Blur (each) | 8.34 | 0 | 1 |

## Comparison with v0.2.0

v0.2.0 figures are from [[Balance v0.2.0|Balance-v0.2.0]] (commit `53ab908`). I compared every table of that page against this run.

| | v0.2.0 | v0.3.0 | Change |
|---|---|---|---|
| Best DPS under pressure | 8.34 (row 1, off-GCD Haste) | 8.34 (same rotation, 8.344833) | 0 |
| Best plain DPS | 11.41 | 11.41 | 0 |
| Cost of leaving Haste out (pressure) | -9.7% (7.53) | -9.7% (7.53) | 0 |
| Cost of leaving Living Bomb out | -13.4% (7.22) | -13.4% (7.22) | 0 |
| Default Fire set best (pressure / plain) | 6.57 / 9.42, rank 166, last of 15 | 6.57 / 9.42, rank 166, last of 15 | 0 |
| Distinct behaviours | 507 | 507 | 0 |
| Top 10 order and values | see page | identical | 0 |

Nothing moved. All 15 Fire-set rows, all 4 default-loadout rows, the 5 plain-DPS rows and the 5 reference points match to the printed precision.

One nuance about my own tooling, not a difference between releases: a script check for "the first behaviour that does not cast Haste" lands on rank 11 when it looks only at the plain run (Living Bomb > Meteor > Haste > Combustion > Ignite lists Haste but never casts it without pressure). Under pressure it does cast Haste, so the v0.2.0 statement "ranks 1 to 35 all cast Haste" still holds.

## Model

Unchanged from v0.1.0 and v0.2.0.

- The dummy holds the engine's real Counterspell, ready at 0 s and again 11.7 s after each use.
- A cast can be countered R = 0.4 s after it starts, if still in progress. Instants and casts shorter than R cannot be countered.
- In each ready window the dummy counters the most valuable cast. A window opens at the first cast worth countering and lasts one cooldown. Ties go to the earliest cast.
- An interrupt costs the cast's progress plus the 3 s lockout.
- Cast value = damage of its own release, measured by forking the engine at the release.
- Policies cast only the loadout's Fire spells and Haste.

### Limits

- Counterspeller's own cost is ignored; fake-casting is not modelled ([#43](https://github.com/Moharu/magus-reborn/issues/43)).
- "Top" means best within the fixed rule menus (`DEFAULT_RULE_VARIANTS`), not a proof of optimal play.
- The dummy knows the whole fight in advance and always takes the highest-value cast of its window.
- The dummy never fights back, so Counterspell, Temporal Shield, Magic Eater, Blur and the caster's own survival do not show up. Their PvP value is outside this simulator.
- Arena results (evolutionary self-tuning, shipped in this release cycle) are a separate tool and are not covered here.
- Time-to-100-damage was not re-run.

## Observations

These report what the numbers show. Balance decisions belong to the owner.

1. **Haste is still close to mandatory in one general slot.** Without it the best is 7.53 (-9.7%). The second general slot does not change dummy damage.
2. **Two families at the top.** Row 1 (Haste + Fireball/Afterburn + Living Bomb, 8.34) and row 2 (Living Bomb + held Meteor + Ignite, Combustion as bait, 8.31) are 0.4% apart. Rows 1 to 10 span 8.34 to 7.97.
3. **Living Bomb is still near-mandatory.** The top 56 behaviours all release it under pressure; without it the best is 7.22 (-13.4%). It absorbs 4 of the 5 Counterspells in row 1.
4. **The fourth Fire slot is unused in the row 1 family**, so three Fire sets tie at rank 1.
5. **Combustion is still mostly Counterspell bait.** The first behaviour that releases it under pressure is rank 42 (7.42).
6. **The default loadout's Fire set is the weakest of the 15** (6.57, 21.3% behind row 1). Unchanged since v0.2.0.
7. **Counterspells land less often than the cooldown allows** (about 5 possible in 60 s; the top 10 take 3 to 5).
