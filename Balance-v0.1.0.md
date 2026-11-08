**SUPERSEDED by v0.2.0: see [[Balance v0.2.0|Balance-v0.2.0]].**

**RELEASE v0.1.0: simulator run on the tagged code. All figures are simulator output, not static estimates.**

# Balance v0.1.0: 60 s vs training dummy

- Release tag: `v0.1.0` (annotated tag object `22c7003`), commit `930880ba4a68b1c33dc99be114a93b49648d4442`.
- `ENGINE_VERSION`: `reborn-0.1.0`.
- Run date: 2026-11-07. Node 24.22.0, npm 11.19.1, run from a scratch clone checked out detached at the tag.
- Scenario: one caster against a passive dummy, 60 s, enemy reaction time R = 0.4 s, all simulator defaults.
- Loadout rules at this tag (`catalog.ts` `isValidLoadout`): exactly 6 distinct spells from the 11 in the grimoire, with no school or slot-type restriction. This page models only these rules. A separate "4 main + 2 utility" loadout idea is under consideration but is not implemented at this tag, and it is not modelled here.
- Search size: 25,493 (loadout, policy) pairs, using up to 6 of the 7 damage-relevant spells. They fold into 490 distinct behaviours.

## Engine rules that matter here (at the tag)

| Rule | Value |
|---|---|
| Tick | 50 ms (60 s = 1200 ticks) |
| GCD | 1 s, started only by on-GCD instants (Haste, Temporal Shield, Magic Eater). It blocks cast starts too. Cast-time spells never start it. Counterspell and Blur are off the GCD |
| Instants while casting | an instant cancels the cast in progress (no spell sets `usableWhileCasting`) |
| Counterspell | cd 11.7 s, 3 s lockout that blocks every spell |
| Haste | instant, on the GCD, cd 10 s, halves the next cast-time release. Every base cast is an even number of ticks, so the rounding change in #61 changes nothing at 50 ms |
| Resources | none: only time, cooldowns and the GCD limit casting |

Spell numbers (cast s / damage): Fireball 1.3 / 5.6. Ignite 1.6 / 13.3 over 10 s, stacks without limit. Combustion 2.4 / 4.2 + the remaining damage of every Ignite, without consuming them. Afterburn 1.1 / 2.1 + 3.5 per Fireball released in the last 10 s, without consuming them. Living Bomb 1.5 / 7 over 11 s + 21 on expiry, unique, and a recast replaces it. Meteor 3.6 / 28. Counterspell, Temporal Shield, Magic Eater and Blur deal no damage.

## Reproduce

```sh
git clone https://github.com/Moharu/magus-reborn.git magus-v010 && cd magus-v010
git checkout --detach v0.1.0          # 930880ba4a68b1c33dc99be114a93b49648d4442
npm ci

# Main ranking (top 40). --jobs is capped on purpose: the default is min(cores, 16).
npm run sim:search -- --size 6 --top 40 --jobs 3 --duration 60 --reaction 0.4
#   stderr: evaluated 25493 (loadout, policy) pairs in 92.0s with 3 job(s)

# Full list of the 490 distinct behaviours, used for the reference and leave-one-out tables. Its first 40 rows are identical to the run above.
npm run --silent sim:search -- --size 6 --top 100000 --jobs 3
#   stderr: evaluated 25493 (loadout, policy) pairs in 91.2s with 3 job(s)

# Default loadout (Fireball, Ignite, Combustion, Haste + Counterspell, Temporal Shield)
npm run --silent sim:search -- --size 4 --top 5 --jobs 1 --pool fireball,ignite,combustion,haste

# Single-spell reference rows, e.g.
npm run sim -w @magus/engine -- --loadout meteor --duration 60 --reaction 0.4

# Spot-check a search row: put its loadout and policy into a JSON file and use an absolute path (the script runs from packages/engine)
npm run sim -w @magus/engine -- /abs/path/row1.json
```

`npm run sim:search` without `--silent` prints the npm banner to stdout before the JSON. Strip it before parsing.

Input for row 1:

```json
{
    "loadout": ["SPELL_IGNITE", "SPELL_COMBUSTION", "SPELL_LIVING_BOMB", "SPELL_METEOR", "SPELL_HASTE"],
    "policy": [
        { "spell": "SPELL_LIVING_BOMB", "when": [{ "type": "targetEffectsBelow", "effect": "DEBUFF_LIVING_BOMB", "count": 1 }] },
        { "spell": "SPELL_HASTE" },
        { "spell": "SPELL_METEOR", "when": [{ "type": "enemyCounterspellOnCooldown" }] },
        { "spell": "SPELL_COMBUSTION", "when": [{ "type": "targetEffectsAtLeast", "effect": "DEBUFF_IGNITE", "count": 3 }] },
        { "spell": "SPELL_IGNITE" }
    ],
    "durationSeconds": 60,
    "pressure": { "reactionSeconds": 0.4 }
}
```

Direct `sim` runs of rows 1, 2, 3, 4, 5 and 13 match the search exactly on plain DPS, DPS under pressure, risk, both damage totals and every interrupt.

## Top rotations

Ranked by DPS under pressure, the simulator's ranking. A rotation is a priority list: whenever the caster is free, it starts the first spell from the left whose condition holds. The spare loadout slots (up to 6) take non-damage spells, which change nothing against the dummy.

- **DPS under pressure**: damage per second while the dummy counters casts as described under Model.
- **Plain DPS**: damage per second with no Counterspell in the fight.
- **Risk**: plain DPS minus DPS under pressure. It can be negative.
- **Countered**: the Counterspells landed in 60 s, and on what.

| # | Rotation | DPS under pressure | Plain DPS | Risk | Countered |
|---|---|---|---|---|---|
| 1 | Living Bomb (if not active) > Haste > Meteor (only while enemy Counterspell is down) > Combustion (at 3+ Ignites) > Ignite | **7.64** | 8.50 | 0.86 | 3: Combustion x2, Living Bomb x1 |
| 2 | Meteor (only while enemy Counterspell is down) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Haste > Combustion | **7.60** | 7.47 | -0.13 | 3: Combustion x3 |
| 3 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **7.53** | 9.29 | 1.76 | 4: Living Bomb x3, Afterburn x1 |
| 4 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Haste > Ignite (below 3 Ignites) > Fireball | **7.51** | 9.25 | 1.75 | 4: Living Bomb x3, Afterburn x1 |
| 5 | Combustion (at 6+ Ignites) > Living Bomb (if not active) > Meteor (only while enemy Counterspell is down) > Ignite | **7.41** | 8.51 | 1.10 | 3: Combustion x3 |
| 6 | Combustion (at 6+ Ignites) > Living Bomb (if not active) > Haste > Meteor (only while enemy Counterspell is down) > Ignite | **7.39** | 8.50 | 1.11 | 3: Combustion x2, Ignite x1 |
| 7 | Living Bomb (if not active) > Haste > Combustion (at 6+ Ignites) > Meteor (only while enemy Counterspell is down) > Ignite | **7.38** | 8.50 | 1.12 | 3: Combustion x2, Ignite x1 |
| 8 | Combustion (at 6+ Ignites) > Haste > Living Bomb (if not active) > Meteor (only while enemy Counterspell is down) > Ignite | **7.38** | 8.49 | 1.11 | 3: Combustion x2, Ignite x1 |
| 9 | Combustion (at 6+ Ignites) > Living Bomb (if not active) > Meteor (only while enemy Counterspell is down) > Haste > Ignite | **7.35** | 8.51 | 1.17 | 3: Combustion x2, Ignite x1 |
| 10 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Haste > Fireball | **7.31** | 9.24 | 1.93 | 4: Living Bomb x3, Fireball x1 |

Exact values from the search JSON, rows 1 to 5: dpsUnderPressure 7.6358 / 7.5950 / 7.5342 / 7.5053 / 7.4145, dps 8.4965 / 7.4667 / 9.2943 / 9.2525 / 8.5145.

### What the top 5 actually cast

Casts are completed releases, with damage in brackets. Countered casts are not counted.

| # | Plain total | Plain casts | Pressured total | Pressured casts | Counterspells land at |
|---|---|---|---|---|---|
| 1 | 509.79 | Living Bomb 5x (117.79), Meteor 14x (392), Haste 5x | 458.15 | Ignite 9x (119.7), Living Bomb 5x (114.45), Meteor 8x (224), Haste 5x | 6.9 s, 26.6 s, 48.05 s |
| 2 | 448 | Meteor 16x (448) | 455.7 | Ignite 9x (119.7), Living Bomb 3x (84), Meteor 9x (252), Haste 3x | 7.7 s, 27.4 s, 47.1 s |
| 3 | 557.66 | Fireball 12x (67.2), Ignite 11x (124.49), Afterburn 18x (279.3), Living Bomb 4x (86.67) | 452.05 | Fireball 12x (67.2), Ignite 9x (114.65), Afterburn 12x (186.2), Living Bomb 3x (84) | 0.4 s, 21.9 s, 43.4 s, 58.3 s |
| 4 | 555.15 | Fireball 12x (67.2), Ignite 11x (122.36), Afterburn 18x (279.3), Living Bomb 4x (86.29), Haste 4x | 450.32 | Fireball 12x (67.2), Ignite 9x (112.92), Afterburn 12x (186.2), Living Bomb 3x (84), Haste 3x | 0.4 s, 22.1 s, 43.8 s, 58.9 s |
| 5 | 510.87 | Living Bomb 4x (90.87), Meteor 15x (420) | 444.87 | Ignite 18x (218.26), Living Bomb 5x (114.61), Meteor 4x (112) | 11.5 s, 34.7 s, 57.9 s |

In the plain run the dummy has no Counterspell, so a Meteor held for it is always allowed. That is why rows 1, 2 and 5 cast a different spell mix in each column.

### Highest plain DPS

Ranking by plain DPS instead, where no Counterspell exists, gives a different top, made up entirely of Fireball + Afterburn rotations:

| Rotation | Plain DPS | DPS under pressure | Risk | Pressure rank |
|---|---|---|---|---|
| Afterburn (after 6+ Fireballs in 10 s) > Living Bomb (if not active) > Fireball | **10.26** | 6.91 | 3.35 | 35 of 490 |
| Afterburn (after 6+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Fireball | 10.15 | 6.21 | 3.95 | 107 of 490 |
| Afterburn (after 6+ Fireballs in 10 s) > Living Bomb (if not active) > Haste > Fireball | 10.15 | 6.81 | 3.35 | 48 of 490 |
| Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Fireball | 10.00 | 7.10 | 2.90 | 20 of 490 |
| Afterburn (after 4+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Fireball | 9.89 | 7.15 | 2.74 | 13 of 490 |

### Default loadout

The default loadout is Fireball, Ignite, Combustion, Haste, Counterspell and Temporal Shield. Its best rotations, searched over its four damage-relevant spells:

| Rotation | DPS under pressure | Plain DPS | Risk | Countered |
|---|---|---|---|---|
| Combustion (at 6+ Ignites) > Ignite | **5.67** | 8.95 | 3.28 | 4: Combustion x4 |
| Ignite (below 6 Ignites) > Haste > Combustion | 5.60 | 9.15 | 3.55 | 4: Combustion x4 |
| Combustion (at 6+ Ignites) > Haste > Ignite | 5.59 | 8.27 | 2.68 | 4: Combustion x4 |
| Ignite | 5.36 | 7.51 | 2.15 | 5: Ignite x5 |

### Reference points

| Rotation | DPS under pressure | Plain DPS | Risk | Rank |
|---|---|---|---|---|
| Best plain DPS in the search | 6.91 | 10.26 | 3.35 | 35 of 490 |
| Meteor only | 5.60 | 7.47 | 1.87 | 312 of 490 |
| Ignite only | 5.36 | 7.51 | 2.15 | 375 of 490 |
| Fireball only | 3.08 | 4.29 | 1.21 | 466 of 490 |
| Living Bomb only, if not active | 1.48 | 1.96 | 0.48 | 479 of 490 |
| Afterburn only, no Fireball | 1.37 | 1.89 | 0.53 | 480 of 490 |
| Combustion only | 1.19 | 1.75 | 0.56 | 483 of 490 |
| Living Bomb only, recast at will | 0.58 | 0.62 | 0.04 | 484 of 490 |
| Meteor only, held while enemy Counterspell is ready | 0.00 | 7.47 | 7.47 | 487 of 490 |

Rank is the position among the 490 distinct behaviours, by DPS under pressure.

Best DPS under pressure with a spell left out of the loadout:

| Without | Best DPS under pressure | vs row 1 | Rotation |
|---|---|---|---|
| Living Bomb | 6.51 (rank 68) | -14.8% | Meteor (only while enemy Counterspell is down) > Ignite (below 6 Ignites) > Haste > Combustion |
| Ignite | 7.15 (rank 13) | -6.4% | Afterburn (after 4+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Fireball |
| Meteor | 7.53 (rank 3) | -1.3% | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball |
| Haste | 7.53 (rank 3) | -1.3% | same as above |
| Combustion | 7.53 (rank 3) | -1.3% | same as above |
| Fireball | 7.64 (rank 1) | 0 | row 1 |
| Afterburn | 7.64 (rank 1) | 0 | row 1 |

### Time to 100 damage

`MAX_HP` is 100. These direct `simulate` runs on rows 1 to 5 step the duration by 0.5 s from 5 s up, and re-plan the enemy for each duration. The table gives the first duration that reaches 100 damage:

| # | Plain | Under pressure |
|---|---|---|
| 1 | 12.5 s | 18 s |
| 2 | 14.5 s | 16.5 s |
| 3 | 13.5 s | 19.5 s |
| 4 | 13.5 s | 20 s |
| 5 | 12.5 s | 17.5 s |

## Model

- The dummy holds the engine's real Counterspell. It is ready at 0 s and again 11.7 s after each use.
- A cast can be countered R = 0.4 s after it starts, if it is still in progress. Instants and casts shorter than R cannot be countered.
- In each ready window the dummy counters the most valuable cast. A window opens at the first cast worth countering and lasts one cooldown. Ties go to the earliest cast.
- An interrupt costs the cast's progress plus the 3 s lockout.
- A cast's value is the damage of its own release, measured by forking the engine at the release, so DoTs and Combustion's read of the Ignites count. It does not include the lockout's cost to later casts, or setup value such as a Fireball feeding Afterburn.

### Limits

- The counterspeller's own cost is ignored (it can't cast while countering). Fake-casting is not modelled ([#43](https://github.com/Moharu/magus-reborn/issues/43)).
- "Top" means best within the fixed rule menus (`DEFAULT_RULE_VARIANTS`), with each spell listed once. It is not a proof of optimal play.
- The dummy knows the whole fight in advance and always takes the highest-value cast of its window. A rotation can therefore steer where the Counterspell goes in a way a real opponent may not follow.
- A counter can only land exactly R after a cast starts (see observation 6).
- The dummy never fights back, so defensive and utility spells (Counterspell, Temporal Shield, Magic Eater, Blur) and the caster's own survival don't show up. They fill the spare slots.

## Observations

These report what the numbers show. They are not recommendations, and balance decisions belong to the owner.

1. **No change since the pre-release run.** Every gameplay change between dev `27bdeec` and `v0.1.0` (Haste rounding #61, cast and interrupt logging, the deciding-tick fix) leaves dummy damage at 50 ms ticks unchanged. The top 10, the per-cast breakdowns, the reference points, the leave-one-out table and the time-to-100 figures all match [[Balance dev 27bdeec|Balance-dev-27bdeec]] exactly.
2. **The top is tight, with two families.** Rows 1 to 5 sit within 2.9% of each other under pressure (7.64 to 7.41), and rows 1 to 3 within 1.3%. One family is Living Bomb + a held Meteor + Ignite (with Combustion and Haste). The other is Living Bomb + Fireball/Afterburn + Ignite.
3. **Living Bomb is near-mandatory.** It is in all top 10 rows and is released in every one of them under pressure. Without it, the best rotation reaches 6.51 (-14.8%, rank 68), the largest drop for any single spell. Recast at will, it is a trap: each recast replaces the bomb and wipes its 21-damage burst, giving 0.62 DPS.
4. **Combustion is mostly Counterspell bait.** It is listed in 7 of the top 10 and released in none of them, plain or under pressure. In those rows it takes 2 or 3 of the 3 Counterspells. Removing it from row 1 drops row 1 from 7.64 to 6.82 under pressure (-10.7%), with the same plain DPS (Counterspells then land on Living Bomb x3 and Ignite x1). The first row that releases it under pressure is rank 11 (7.30). In the default loadout's best rotation it is countered 4 times out of 4 and never lands under pressure. All of this depends on the modelled enemy always countering the highest-value cast.
5. **Afterburn doesn't consume its Fireballs.** With 4 Fireballs in the lookback, Afterburn deals 16.1 in 1.1 s (14.6 per cast second) for as long as they stay in the window. It drives every top plain-DPS rotation (best 10.26). Those rotations are the most exposed to Counterspell, though: the best plain one falls to 6.91 under pressure (risk 3.35, rank 35). Ranking by plain DPS and ranking by pressure disagree strongly.
6. **Held-Meteor rows benefit from a timing gap in the model.** A counter can only land exactly R after a cast starts, so a Meteor that starts just before the enemy's Counterspell comes ready can't be countered, even though it is still casting when Counterspell is ready. Replaying row 1 through the engine with the reported interrupts reproduces 458.15 and shows two such Meteors. The first starts at 17.8 s, while Counterspell is ready at 18.6 s, so its only counter moment is 18.2 s, and it lands at 21.4 s. The second starts at 37.5 s, with Counterspell ready at 38.3 s. Together they are 56 of row 1's 458.15. Row 2 has three (16.1 s, 35.8 s, 55.5 s, 84 damage), and row 5 has none. The effect on DPS has not been measured, because that would need a simulator change.
7. **A held Meteor on its own scores 0 under pressure.** "Meteor (only while enemy Counterspell is down)" with nothing else never casts: the dummy's Counterspell stays ready because nothing ever baits it. This is a model artefact, not a game bug, but it shows that "held" rules need a bait spell to work.
8. **The default loadout is about 26% behind.** Its best is 5.67 under pressure (9.15 plain), against 7.64 for row 1, and it lacks Living Bomb, the spell whose absence costs the most.
9. **Haste is marginal.** It is on the GCD (1 s, which also blocks cast starts) and it cancels a cast in progress. Halving a cast only gains time net of that 1 s on casts longer than 2 s, which means Combustion and Meteor. Leaving it out costs 1.3% under pressure (7.53, row 3).
10. **Four spells deal no damage.** Counterspell, Temporal Shield, Magic Eater and Blur add nothing against the dummy. The top rows use 4 or 5 damage spells, leaving 1 or 2 slots for them. Their PvP value is outside what this simulator measures.
11. **Counterspells land less often than the cooldown allows.** The cooldown would allow about 5 in 60 s. The top 10 rows take 3 or 4, because the dummy waits up to a full window for its best target.
12. **A 60 s average is far longer than a duel.** The top 5 reach 100 damage in 12.5 to 14.5 s plain and 16.5 to 20 s under pressure. The order differs from the 60 s ranking (row 2 is fastest under pressure).
13. **Minor engine oddity, display only.** A cast started on the same tick as a hasted release briefly carries the hasted cast time: the Haste buff is removed one tick later, at which point the cast time is restored. In row 1 the Meteor that starts at 17.8 s reads 1.8 s at its start tick but releases at 21.4 s (3.6 s), so the damage is correct. The client cast bar was not checked.

## Not modelled

- The "4 main + 2 utility" loadout idea (not implemented at this tag).
- PvP survival, defensive spells, fake-casting, and a counterspeller that pays for its own casts.
