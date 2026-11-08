**RELEASE v0.2.0: simulator run on the tagged code. All figures are simulator output, not static estimates.**

# Balance v0.2.0: 60 s vs training dummy

- Release tag: `v0.2.0` (annotated tag object `069721b`), commit `53ab908a3ebc8bd5b665712748c2615571bfd1f9`.
- `ENGINE_VERSION`: `reborn-0.2.0`.
- Run date: 2026-11-08. Node 24.22.0, npm 11.19.1, run from a fresh scratch clone checked out detached at the tag.
- Scenario: one caster against a passive dummy, 60 s, enemy reaction time R = 0.4 s, all simulator defaults.
- Loadout rules at this tag (`catalog.ts` `isValidLoadout`): 4 of the 6 Fire spells, Counterspell fixed in slot 5, and 2 of the 4 general spells (Temporal Shield, Magic Eater, Blur, Haste). C(6,4) x C(4,2) = 15 x 6 = 90 legal loadouts.
- Search size: 9,749 distinct policies simulated, covering 56,661 (loadout, policy) pairs over all 90 loadouts. They fold into 507 distinct behaviours.
- This is the balance pass for the 0.2 loadout shape requested in [#89](https://github.com/Moharu/magus-reborn/issues/89).

## What changed since v0.1.0 (engine, at the tag)

`git diff v0.1.0 v0.2.0 -- packages/engine/src` shows two gameplay changes and nothing else:

1. **Loadout shape** (#83): 7 slots, 4 Fire + Counterspell (fixed) + 2 general. In v0.1.0 any 6 distinct spells were legal.
2. **Haste, Temporal Shield and Magic Eater are off the GCD** (#84, `offGlobalCooldown: true`). Counterspell and Blur already were. So in 0.2 no shipped spell starts the 1 s GCD. Instants still cancel the cast in progress.

No spell numbers changed (the Fire spell files are untouched; the Counterspell diff only adds a field to its log entry). As a check, every rotation that never casts Haste gives exactly its v0.1.0 numbers (see the reference table and the comparison section).

## Engine rules that matter here (at the tag)

| Rule | Value |
|---|---|
| Tick | 50 ms (60 s = 1200 ticks) |
| GCD | 1 s (`GLOBAL_COOLDOWN_SECONDS`), but no spell in 0.2 starts it. Cast-time spells never did |
| Instants while casting | an instant cancels the cast in progress (no spell sets `usableWhileCasting`) |
| Counterspell | cd 11.7 s, 3 s lockout that blocks every spell, off-GCD spells too |
| Haste | instant, off the GCD, cd 10 s, halves the next cast-time release |
| Resources | none: only time, cooldowns and the Counterspell lockout limit casting |

Spell numbers (cast s / damage), unchanged from v0.1.0: Fireball 1.3 / 5.6. Ignite 1.6 / 13.3 over 10 s, stacks without limit. Combustion 2.4 / 4.2 + the remaining damage of every Ignite, without consuming them. Afterburn 1.1 / 2.1 + 3.5 per Fireball released in the last 10 s, without consuming them. Living Bomb 1.5 / 7 over 11 s + 21 on expiry, unique, and a recast replaces it. Meteor 3.6 / 28. Counterspell, Temporal Shield, Magic Eater and Blur deal no damage.

## Reproduce

```sh
git clone https://github.com/Moharu/magus-reborn.git magus-v020 && cd magus-v020
git checkout --detach v0.2.0          # 53ab908a3ebc8bd5b665712748c2615571bfd1f9
npm ci

# Main ranking (deduplicated, top 100). --jobs capped at 2.
npm run -s sim:search -- --top 100 --jobs 2 --duration 60 --reaction 0.4 > top100.json
#   stderr: simulated 9749 policies covering 56661 (loadout, policy) pairs over 90 loadouts in 42.7s with 2 job(s)

# Every (loadout, policy) pair, used for the per-pair, per-Fire-set, default-loadout and leave-one-out tables (~120 MB JSON).
npm run -s sim:search -- --top 100000 --no-dedupe --jobs 2 --duration 60 --reaction 0.4 > all.json
#   stderr: same counts, 42.7s with 2 job(s)

# Spot-check a row: put its loadout and policy into a JSON file (absolute path; the script runs from packages/engine)
npm run -s sim -w @magus/engine -- /abs/path/row1.json
```

Folding `all.json` with the tool's dedupe key (`cast`, `castUnderPressure`, both damage totals, `interrupts`) gives 507 behaviours, and its first 100 are identical to `top100.json` (same loadout and policy, same order). Direct `sim` runs of rows 1 to 5 match the search exactly on plain DPS, DPS under pressure, risk, both damage totals and every interrupt.

Input for row 1:

```json
{
    "loadout": ["SPELL_FIREBALL", "SPELL_AFTERBURN", "SPELL_LIVING_BOMB", "SPELL_METEOR", "SPELL_COUNTERSPELL", "SPELL_HASTE", "SPELL_BLUR"],
    "policy": [
        { "spell": "SPELL_HASTE" },
        { "spell": "SPELL_LIVING_BOMB", "when": [{ "type": "targetEffectsBelow", "effect": "DEBUFF_LIVING_BOMB", "count": 1 }] },
        { "spell": "SPELL_AFTERBURN", "when": [{ "type": "recentReleasesAtLeast", "spell": "SPELL_FIREBALL", "count": 4, "seconds": 10 }] },
        { "spell": "SPELL_FIREBALL" }
    ],
    "durationSeconds": 60,
    "pressure": { "reactionSeconds": 0.4 }
}
```

## Top rotations

Ranked by DPS under pressure, the simulator's ranking. A rotation is a priority list: whenever the caster is free, it starts the first spell from the left whose condition holds.

- **DPS under pressure**: damage per second while the dummy counters casts as described under Model.
- **Plain DPS**: damage per second with no Counterspell in the fight.
- **Risk**: plain DPS minus DPS under pressure. It can be negative.
- **Countered**: the Counterspells landed in 60 s, and on what.
- **Fire spells used**: the Fire spells the rotation lists. "+ any" means the fourth Fire slot is never cast, so any Fire spell gives the same result. The general pair is Haste + any of the other three in every row below (see the per-pair table).

| # | Fire spells used | Rotation | DPS under pressure | Plain DPS | Risk | Countered |
|---|---|---|---|---|---|---|
| 1 | Fireball, Afterburn, Living Bomb + any | Haste > Living Bomb (if not active) > Afterburn (after 4+ Fireballs in 10 s) > Fireball | **8.34** | 11.06 | 2.72 | 5: Living Bomb x4, Afterburn x1 |
| 2 | Ignite, Combustion, Living Bomb, Meteor | Combustion (at 6+ Ignites) > Living Bomb (if not active) > Haste > Meteor (only while enemy Counterspell is down) > Ignite | **8.31** | 9.82 | 1.51 | 3: Combustion x2, Ignite x1 |
| 3 | Fireball, Afterburn, Living Bomb + any | Afterburn (after 4+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Fireball | **8.17** | 10.84 | 2.67 | 4: Living Bomb x4 |
| 4 | Fireball, Ignite, Afterburn, Living Bomb | Afterburn (after 6+ Fireballs in 10 s) > Living Bomb (if not active) > Haste > Ignite (below 3 Ignites) > Fireball | **8.04** | 9.89 | 1.85 | 4: Living Bomb x3, Afterburn x1 |
| 5 | Fireball, Ignite, Afterburn, Living Bomb | Haste > Afterburn (after 6+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.03** | 9.92 | 1.89 | 4: Living Bomb x3, Afterburn x1 |
| 6 | Fireball, Ignite, Afterburn, Living Bomb | Afterburn (after 6+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.03** | 9.91 | 1.87 | 4: Living Bomb x3, Afterburn x1 |
| 7 | Fireball, Ignite, Afterburn, Living Bomb | Haste > Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.00** | 10.11 | 2.11 | 4: Living Bomb x3, Afterburn x1 |
| 8 | Fireball, Ignite, Afterburn, Living Bomb | Afterburn (after 4+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball | **8.00** | 9.59 | 1.59 | 4: Living Bomb x3, Afterburn x1 |
| 9 | Ignite, Combustion, Living Bomb, Meteor | Haste > Living Bomb (if not active) > Combustion (at 6+ Ignites) > Meteor (only while enemy Counterspell is down) > Ignite | **8.00** | 9.37 | 1.37 | 3: Combustion x3 |
| 10 | Ignite, Combustion, Living Bomb, Meteor | Haste > Combustion (at 6+ Ignites) > Living Bomb (if not active) > Meteor (only while enemy Counterspell is down) > Ignite | **7.97** | 9.37 | 1.40 | 3: Combustion x3 |

Exact values from the search JSON, rows 1 to 5: dpsUnderPressure 8.344833 / 8.309333 / 8.167667 / 8.037167 / 8.033833, dps 11.064167 / 9.820167 / 10.838333 / 9.886333 / 9.924500.

### What the top 5 actually cast

Casts are completed releases, with damage in brackets (direct `sim` runs). Countered casts are not counted.

| # | Plain total | Plain casts | Pressured total | Pressured casts | Counterspells land at |
|---|---|---|---|---|---|
| 1 | 663.85 | Fireball 20x (112), Afterburn 27x (434.7), Living Bomb 5x (117.15), Haste 6x | 500.69 | Fireball 16x (89.6), Afterburn 20x (322), Living Bomb 4x (89.09), Haste 6x | 0.45 s (LB), 15.9 s (LB), 32 s (LB), 47.5 s (LB), 59.2 s (Afterburn) |
| 2 | 589.21 | Living Bomb 5x (113.21), Meteor 17x (476), Haste 5x | 498.56 | Ignite 12x (159.6), Living Bomb 5x (114.96), Meteor 8x (224), Haste 6x | 10.75 s (Combustion), 35.05 s (Combustion), 49.05 s (Ignite) |
| 3 | 650.3 | Fireball 20x (112), Afterburn 27x (420.7), Living Bomb 5x (117.6), Haste 5x | 490.06 | Fireball 16x (89.6), Afterburn 20x (311.5), Living Bomb 4x (88.96), Haste 4x | 0.45 s, 16.45 s, 32.45 s, 48.45 s (all LB) |
| 4 | 593.18 | Fireball 19x (106.4), Ignite 12x (132.07), Afterburn 12x (266.7), Living Bomb 4x (88.01), Haste 6x | 482.23 | Fireball 18x (100.8), Ignite 9x (119.63), Afterburn 8x (177.8), Living Bomb 3x (84), Haste 6x | 0.4 s (LB), 20.95 s (LB), 41.5 s (LB), 57.65 s (Afterburn) |
| 5 | 595.47 | Fireball 19x (106.4), Ignite 12x (134.46), Afterburn 12x (266.7), Living Bomb 4x (87.91), Haste 6x | 482.03 | Fireball 18x (100.8), Ignite 9x (119.43), Afterburn 8x (177.8), Living Bomb 3x (84), Haste 6x | 0.45 s (LB), 21.05 s (LB), 41.65 s (LB), 57.8 s (Afterburn) |

In row 2 Combustion is listed but never released, plain or under pressure, and the held Meteor is always allowed in the plain run (no enemy Counterspell exists there), so the two columns cast a different spell mix.

### Best per general-spell pair

Only Haste is ever cast by a policy: Temporal Shield, Magic Eater and Blur deal no damage and the dummy never attacks, so they are equipped but never cast (README, "What a policy casts"). The three pairs with Haste therefore give identical results, and so do the three without it.

| General pair | Best DPS under pressure | Plain DPS | Rotation |
|---|---|---|---|
| Haste + Blur | **8.34** | 11.06 | row 1 |
| Haste + Magic Eater | **8.34** | 11.06 | row 1 |
| Haste + Temporal Shield | **8.34** | 11.06 | row 1 |
| Temporal Shield + Magic Eater | 7.53 (-9.7%) | 9.29 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball, Fire set Fireball, Ignite, Afterburn, Living Bomb. Countered 4: Living Bomb x3, Afterburn x1 |
| Temporal Shield + Blur | 7.53 (-9.7%) | 9.29 | same |
| Magic Eater + Blur | 7.53 (-9.7%) | 9.29 | same |

The best rotation without Haste is rank 36 of 507. Ranks 1 to 35 all cast Haste, and all release Living Bomb under pressure.

### Best per Fire set

With a Haste pair. Rank is the position of that behaviour among the 507.

| # | Fire set | Best DPS under pressure | Its plain DPS | Rank | Rotation | Best plain DPS in this set |
|---|---|---|---|---|---|---|
| 1 | Fireball, Afterburn, Living Bomb, Meteor | **8.34** | 11.06 | 1 | row 1 (Meteor unused) | 11.06 |
| 2 | Fireball, Combustion, Afterburn, Living Bomb | **8.34** | 11.06 | 1 | row 1 (Combustion unused) | 11.06 |
| 3 | Fireball, Ignite, Afterburn, Living Bomb | **8.34** | 11.06 | 1 | row 1 (Ignite unused) | 11.06 |
| 4 | Ignite, Combustion, Living Bomb, Meteor | **8.31** | 9.82 | 2 | row 2 | 11.41 |
| 5 | Fireball, Ignite, Living Bomb, Meteor | 7.50 | 9.37 | 37 | Haste > Living Bomb (if not active) > Meteor (only while enemy Counterspell is down) > Ignite | 9.82 |
| 6 | Ignite, Afterburn, Living Bomb, Meteor | 7.50 | 9.37 | 37 | same | 9.82 |
| 7 | Combustion, Afterburn, Living Bomb, Meteor | 7.47 | 9.82 | 38 | Living Bomb (if not active) > Haste > Meteor | 9.82 |
| 8 | Fireball, Combustion, Living Bomb, Meteor | 7.47 | 9.82 | 38 | same | 9.82 |
| 9 | Fireball, Ignite, Combustion, Living Bomb | 7.33 | 10.01 | 46 | Haste > Ignite (below 6 Ignites) > Living Bomb (if not active) > Combustion | 11.41 |
| 10 | Ignite, Combustion, Afterburn, Living Bomb | 7.33 | 10.01 | 46 | same | 11.41 |
| 11 | Fireball, Ignite, Combustion, Meteor | 7.22 | 8.87 | 57 | Combustion (at 6+ Ignites) > Haste > Meteor (only while enemy Counterspell is down) > Ignite | 10.07 |
| 12 | Ignite, Combustion, Afterburn, Meteor | 7.22 | 8.87 | 57 | same | 10.07 |
| 13 | Fireball, Ignite, Afterburn, Meteor | 7.22 | 8.87 | 59 | Afterburn (after 4+ Fireballs in 10 s) > Haste > Meteor (only while enemy Counterspell is down) > Ignite (below 3 Ignites) > Fireball | 10.49 |
| 14 | Fireball, Combustion, Afterburn, Meteor | 6.89 | 8.87 | 100 | Haste > Afterburn (after 4+ Fireballs in 10 s) > Meteor (only while enemy Counterspell is down) > Fireball | 10.49 |
| 15 | Fireball, Ignite, Combustion, Afterburn (**default**) | 6.57 | 9.42 | 166 | Haste > Afterburn (after 4+ Fireballs in 10 s) > Ignite (below 3 Ignites) > Fireball | 10.49 |

### Highest plain DPS

| Rotation | Plain DPS | DPS under pressure | Risk | Pressure rank |
|---|---|---|---|---|
| Living Bomb (if not active) > Ignite (below 6 Ignites) > Haste > Combustion | **11.41** | 7.19 | 4.23 | 62 of 507 |
| Haste > Combustion (at 6+ Ignites) > Living Bomb (if not active) > Ignite | 11.07 | 7.33 | 3.75 | 48 of 507 |
| Haste > Living Bomb (if not active) > Afterburn (after 4+ Fireballs in 10 s) > Fireball | 11.06 | 8.34 | 2.72 | 1 of 507 |
| Living Bomb (if not active) > Haste > Afterburn (after 4+ Fireballs in 10 s) > Fireball | 10.99 | 7.43 | 3.56 | 40 of 507 |
| Haste > Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Fireball | 10.97 | 7.63 | 3.33 | 23 of 507 |

### Default loadout

The default loadout is Fireball, Ignite, Combustion, Afterburn, Counterspell, Haste, Temporal Shield (51 distinct behaviours). Its best rotations:

| Rotation | DPS under pressure | Plain DPS | Risk | Countered | Rank |
|---|---|---|---|---|---|
| Haste > Afterburn (after 4+ Fireballs in 10 s) > Ignite (below 3 Ignites) > Fireball | **6.57** | 9.42 | 2.86 | 4: Afterburn x4 | 166 |
| Afterburn (after 4+ Fireballs in 10 s) > Haste > Ignite (below 3 Ignites) > Fireball | 6.34 | 9.31 | 2.96 | 4: Afterburn x4 | 215 |
| Afterburn (after 4+ Fireballs in 10 s) > Ignite (below 3 Ignites) > Haste > Fireball | 6.29 | 9.26 | 2.96 | 4: Afterburn x4 | 225 |
| Haste > Afterburn (after 4+ Fireballs in 10 s) > Fireball (best plain in the default) | 6.23 | 10.49 | 4.26 | 5: Afterburn x5 | 233 |

None of these releases Combustion. The best default rotation is 21.3% behind row 1 under pressure (6.57 vs 8.34).

### Reference points

| Rotation | DPS under pressure | Plain DPS | Risk | Rank |
|---|---|---|---|---|
| Haste > Meteor | 6.53 | 8.87 | 2.33 | 172 of 507 |
| Meteor only | 5.60 | 7.47 | 1.87 | 383 of 507 |
| Ignite only | 5.36 | 7.51 | 2.15 | 413 of 507 |
| Fireball only | 3.08 | 4.29 | 1.21 | 484 of 507 |
| Living Bomb only, if not active | 1.48 | 1.96 | 0.48 | 496 of 507 |
| Afterburn only, no Fireball | 1.36 | 1.89 | 0.53 | 499 of 507 |
| Combustion only | 1.19 | 1.75 | 0.56 | 500 of 507 |
| Living Bomb only, recast at will | 0.58 | 0.62 | 0.04 | 502 of 507 |
| Meteor only, held while enemy Counterspell is ready | 0.00 | 7.47 | 7.47 | 504 of 507 |

The single-spell rows match v0.1.0 (Afterburn's 1.36 vs 1.37 is rounding of the same 1.365).

### Leave one spell out

Best DPS under pressure over loadouts that don't hold the spell:

| Without | Best DPS under pressure | vs row 1 | Rotation |
|---|---|---|---|
| Living Bomb | 7.22 (rank 57) | -13.4% | Combustion (at 6+ Ignites) > Haste > Meteor (only while enemy Counterspell is down) > Ignite |
| Haste | 7.53 (rank 36) | -9.7% | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball |
| Fireball | 8.31 (rank 2) | -0.4% | row 2 |
| Afterburn | 8.31 (rank 2) | -0.4% | row 2 |
| Ignite, Combustion, Meteor | 8.34 (rank 1) | 0 | row 1 |
| Temporal Shield, Magic Eater, Blur | 8.34 (rank 1) | 0 | row 1 |

## Comparison with v0.1.0

v0.1.0 figures are from [[Balance v0.1.0|Balance-v0.1.0]]. The "same policy at v0.1.0" values were produced for this page by running the v0.2.0 top-3 policies with `npm run -s sim -w @magus/engine` on a `v0.1.0` worktree (`930880b`), loadout = the spells the policy lists, 60 s, R = 0.4.

| | v0.1.0 | v0.2.0 | Change |
|---|---|---|---|
| Best DPS under pressure | 7.64 | 8.34 | +9.3% |
| Best plain DPS | 10.26 | 11.41 | +11.3% |
| Cost of leaving Haste out (pressure) | -1.3% | -9.7% | |
| Cost of leaving Living Bomb out (pressure) | -14.8% | -13.4% | |
| Default loadout best (pressure / plain) | 5.67 / 9.15 (FB, Ignite, Comb, Haste) | 6.57 / 9.42 (FB, Ignite, Comb, Afterburn + Haste) | different loadout |
| Distinct behaviours | 490 | 507 | |

| Policy | v0.1.0 (pressure / plain) | v0.2.0 (pressure / plain) |
|---|---|---|
| v0.2 row 1: Haste > Living Bomb (if not active) > Afterburn (4+ Fireballs) > Fireball | 6.75 / 9.72 | **8.34 / 11.06** (+23.5% / +13.8%) |
| v0.2 row 2: Combustion (6+) > Living Bomb > Haste > Meteor (held) > Ignite | 7.39 / 8.50 | **8.31 / 9.82** |
| v0.2 row 3 = v0.1 row 13: Afterburn (4+) > Haste > Living Bomb > Fireball | 7.15 / 9.89 | **8.17 / 10.84** |
| v0.1 row 1: Living Bomb > Haste > Meteor (held) > Combustion (3+) > Ignite | **7.64** / 8.50 | 7.84 / 9.82 (now rank 16) |
| v0.1 row 3: Afterburn (4+) > Living Bomb > Ignite (below 3) > Fireball (no Haste) | 7.53 / 9.29 | 7.53 / 9.29 (identical, now rank 36) |
| v0.1 row 5: Combustion (6+) > Living Bomb > Meteor (held) > Ignite (no Haste) | 7.41 / 8.51 | 7.41 / 8.51 (identical) |

- **Off-GCD Haste is the whole change in damage.** Rotations that never cast Haste give exactly their v0.1.0 numbers. Rotations with Haste gain because Haste no longer costs a 1 s GCD that also blocked cast starts. In v0.1.0 Haste only paid off on casts longer than 2 s (Combustion, Meteor). Now it pays off on any cast, so Haste first in the priority list (fire it whenever it's ready, 6 times in 60 s) works even with 1.1 s Afterburns and 1.3 s Fireballs.
- **The fixed Counterspell slot costs nothing against the dummy.** Every v0.1.0 top-10 rotation uses at most 4 Fire spells plus Haste, so all of them are still legal in 0.2. The 0.2 shape only removes loadouts with 5 or more Fire spells, and none of those was near the top in v0.1.0. In v0.1.0 the spare slots held non-damage spells anyway; now one of them is always Counterspell.

## Model

Unchanged from v0.1.0.

- The dummy holds the engine's real Counterspell. It is ready at 0 s and again 11.7 s after each use.
- A cast can be countered R = 0.4 s after it starts, if it is still in progress. Instants and casts shorter than R cannot be countered.
- In each ready window the dummy counters the most valuable cast. A window opens at the first cast worth countering and lasts one cooldown. Ties go to the earliest cast.
- An interrupt costs the cast's progress plus the 3 s lockout.
- A cast's value is the damage of its own release, measured by forking the engine at the release, so DoTs and Combustion's read of the Ignites count. It does not include the lockout's cost to later casts, or setup value such as a Fireball feeding Afterburn.
- Policies cast only the loadout's Fire spells and Haste (README, "What a policy casts").

### Limits

- The counterspeller's own cost is ignored (it can't cast while countering). Fake-casting is not modelled ([#43](https://github.com/Moharu/magus-reborn/issues/43)).
- "Top" means best within the fixed rule menus (`DEFAULT_RULE_VARIANTS`), with each spell listed once. It is not a proof of optimal play.
- The dummy knows the whole fight in advance and always takes the highest-value cast of its window, so a rotation can steer where the Counterspell goes in a way a real opponent may not follow.
- A counter can only land exactly R after a cast starts (v0.1.0 observation 6). This still applies to the held-Meteor rows (row 2, 9, 10); its effect was not measured.
- The dummy never fights back, so Counterspell, Temporal Shield, Magic Eater and Blur, and the caster's own survival, don't show up.
- Time-to-100-damage was not re-run for this release.

## Observations

These report what the numbers show. They are not recommendations, and balance decisions belong to the owner.

1. **Haste is now effectively mandatory in one general slot.** Ranks 1 to 35 all cast Haste. Without it the best is 7.53 (-9.7%), against -1.3% in v0.1.0. The second general slot has no effect on dummy damage, so any of Temporal Shield, Magic Eater or Blur fits there.
2. **The top is still two families, now even tighter at the top.** Row 1 (Haste + Fireball/Afterburn + Living Bomb, 8.34) and row 2 (Living Bomb + held Meteor + Ignite, with Combustion as bait, 8.31) are 0.4% apart. Rows 1 to 10 sit within 4.5% (8.34 to 7.97).
3. **Living Bomb is still near-mandatory.** All of the top 56 behaviours hold it and release it under pressure. Without it the best is 7.22 (rank 57, -13.4%). In rows 1 and 3 it takes 4 of the dummy's Counterspells, starting at 0.45 s, so the bomb is the Counterspell target and Afterburn mostly gets through. Owner context: a Living Bomb nerf is planned for later, not in this release.
4. **The row 1 family leaves the fourth Fire slot unused.** Fireball + Afterburn + Living Bomb + any fourth Fire spell scores 8.34; three of the 15 Fire sets tie at rank 1 because of this.
5. **Combustion is still mostly Counterspell bait.** It is listed in rows 2, 9 and 10 and released in none of them, plain or under pressure, and it takes 2 or 3 Counterspells there. The first behaviour that releases it under pressure is rank 42 (7.42). Like in v0.1.0, this depends on the modelled enemy always countering the highest-value cast.
6. **Afterburn still doesn't consume its Fireballs.** Row 1 deals 434.7 of its 663.85 plain damage (65%) with Afterburn, 27 casts in 60 s. Plain and pressure rankings agree more than in v0.1.0: the pressure #1 is #3 by plain DPS, whereas the v0.1.0 plain #1 was rank 35 under pressure. The 0.2 plain #1 (11.41, Living Bomb > Ignite > Haste > Combustion) is rank 62 under pressure (risk 4.23, all 4 counters on Combustion).
7. **The default loadout's Fire set is the weakest of the 15.** Fireball, Ignite, Combustion, Afterburn reaches 6.57 under pressure (rank 166), 21.3% behind row 1. It lacks Living Bomb, and its best rotations never release Combustion. Owner context: the default loadout is to be revisited after 0.2.
8. **Three general spells and Counterspell deal no damage**, so against the dummy the 90 loadouts collapse to 15 Fire sets x {with Haste, without Haste}. Their PvP value is outside what this simulator measures.
9. **Counterspells land less often than the cooldown allows**, as in v0.1.0. The cooldown would allow about 5 in 60 s; the top 10 take 3 to 5.

## Not modelled

- PvP survival, defensive spells, fake-casting ([#43](https://github.com/Moharu/magus-reborn/issues/43)), and a counterspeller that pays for its own casts.
- Rotations that cast Counterspell, Temporal Shield, Magic Eater or Blur (they are never cast against the dummy).
