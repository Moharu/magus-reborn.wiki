**Superseded by [[Balance v0.1.0|Balance-v0.1.0]], the release run on tag v0.1.0. Its results are identical to this page.**

**PRE-RELEASE, simulator run on dev 27bdeec, not a tagged release**

# Balance dev 27bdeec: 60 s vs training dummy

- Source: `origin/dev` @ `27bdeeced8b45e6e1eb8ec60e79c4ad0b4e5dabb` (merge of [PR #51](https://github.com/Moharu/magus-reborn/pull/51), the rotation search).
- Run date: 2026-11-06.
- Scenario: one caster against a passive dummy, 60 s, enemy reaction time R = 0.4 s, all simulator defaults.
- Search size: 25,493 (loadout, policy) pairs from up to 6 of the 7 damage-relevant spells, folding to 490 distinct behaviours.
- All figures are simulator output unless a line says otherwise. Nothing here is a static estimate.

## Reproduce

```sh
git worktree add --detach /path/to/wt 27bdeec
cd /path/to/wt
npm ci
npm run sim:search -- --size 6 --top 10
```

The full 490-row list behind the reference tables below comes from `--top 100000`. Its first 10 rows are identical to the `--top 10` run.

To spot-check a row, put its `loadout` and `policy` from the search JSON into a file and run the direct simulator. `sim` is a workspace script, so it needs `-w`, and the input path should be absolute because the script runs from `packages/engine`.

```sh
npm run sim -w @magus/engine -- /abs/path/input.json
```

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

Direct runs of rows 1 to 5 match the search exactly on plain DPS, DPS under pressure, risk, both damage totals and every interrupt.

## Top rotations

Ranked by DPS under pressure. A rotation is a priority list: whenever the caster is free, it starts the first spell from the left whose condition holds.

- **DPS under pressure**: damage per second while the enemy counters casts as described under Model.
- **Plain DPS**: damage per second with no Counterspell in the fight.
- **Risk**: plain DPS minus DPS under pressure. Lower means the rotation loses less to Counterspell. It can be negative.
- **Countered**: how many Counterspells landed in 60 s, and on what.

Values are rounded to 2 decimals, so a risk can differ by 0.01 from the difference of the rounded columns.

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

### What the top 5 actually cast

Casts are completed releases, with damage in brackets. Countered casts are not counted. Rotations with a Meteor held for Counterspell run a different spell mix in each column, because in the plain run there is no Counterspell and the hold is always satisfied.

| # | Plain total | Plain casts | Pressured total | Pressured casts |
|---|---|---|---|---|
| 1 | 509.79 | Living Bomb 5x (117.79), Meteor 14x (392), Haste 5x (0) | 458.15 | Ignite 9x (119.7), Living Bomb 5x (114.45), Meteor 8x (224), Haste 5x (0) |
| 2 | 448 | Meteor 16x (448) | 455.7 | Ignite 9x (119.7), Living Bomb 3x (84), Meteor 9x (252), Haste 3x (0) |
| 3 | 557.66 | Fireball 12x (67.2), Ignite 11x (124.49), Afterburn 18x (279.3), Living Bomb 4x (86.67) | 452.05 | Fireball 12x (67.2), Ignite 9x (114.65), Afterburn 12x (186.2), Living Bomb 3x (84) |
| 4 | 555.15 | Fireball 12x (67.2), Ignite 11x (122.36), Afterburn 18x (279.3), Living Bomb 4x (86.29), Haste 4x (0) | 450.32 | Fireball 12x (67.2), Ignite 9x (112.92), Afterburn 12x (186.2), Living Bomb 3x (84), Haste 3x (0) |
| 5 | 510.87 | Living Bomb 4x (90.87), Meteor 15x (420) | 444.87 | Ignite 18x (218.26), Living Bomb 5x (114.61), Meteor 4x (112) |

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

Rank is the position among the 490 distinct behaviours, by DPS under pressure.

Best DPS under pressure when a spell is left out of the loadout:

| Without | Best DPS under pressure | Rotation |
|---|---|---|
| Living Bomb | 6.51 | Meteor (only while enemy Counterspell is down) > Ignite (below 6 Ignites) > Haste > Combustion |
| Ignite | 7.15 | Afterburn (after 4+ Fireballs in 10 s) > Haste > Living Bomb (if not active) > Fireball |
| Meteor | 7.53 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball |
| Haste | 7.53 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball |
| Combustion | 7.53 | Afterburn (after 4+ Fireballs in 10 s) > Living Bomb (if not active) > Ignite (below 3 Ignites) > Fireball |
| Fireball | 7.64 | Living Bomb (if not active) > Haste > Meteor (only while enemy Counterspell is down) > Combustion (at 3+ Ignites) > Ignite |
| Afterburn | 7.64 | Living Bomb (if not active) > Haste > Meteor (only while enemy Counterspell is down) > Combustion (at 3+ Ignites) > Ignite |

## Model

- The dummy holds the engine's real Counterspell. It is ready at 0 s and again 11.7 s after each use.
- A cast can be countered R = 0.4 s after it starts, if it is still in progress. Instants and casts shorter than R cannot be countered.
- In each ready window the dummy counters the most valuable cast. A window opens at the first cast worth countering and lasts one cooldown (11.7 s). Ties go to the earliest cast.
- An interrupt costs the cast's progress plus the 3 s lockout.
- A cast's value is its own release damage only, measured by forking the engine at the release with the caster idle afterwards. That includes the DoTs it applies and Combustion's read of existing Ignites. It does not include the cost of the lockout to later casts, or any setup value, such as a Fireball feeding Afterburn.

### Limits

- The counterspeller's own cost is ignored: it can't cast while countering, and that isn't modelled.
- There is no fake-casting yet ([#43](https://github.com/Moharu/magus-reborn/issues/43)).
- "Top" means best within the fixed rule menus, with each spell listed once. It is not a proof of the best possible play. Rules like `ignite [< 3] > combustion > ignite`, or other thresholds, are not searched.
- The dummy knows the whole fight in advance. It always picks the highest-value cast of the window, so a rotation can steer where its Counterspell goes in a way that a real opponent may not follow.
- A counter can only land exactly R after a cast starts. A cast that started before Counterspell came ready, with start + R earlier than the ready moment, cannot be countered at all, even if it is still in progress when Counterspell comes ready (`measure` in `packages/engine/src/sim/index.ts`). See the observations.
- The dummy never fights back, so defensive spells and the caster's own survival don't show up. A 6-slot loadout fills spare slots with non-damage spells.

## Observations

These report what the numbers show. They are not recommendations; balance decisions belong to the owner.

1. **The top is tight.** Rows 1 to 5 sit within 3% of each other under pressure (7.64 to 7.41), and rows 1 to 3 within 1.4%. Plain DPS spreads more widely over the same rows (7.47 to 9.29). Two families share the top: Living Bomb with a held Meteor and an Ignite filler, and Living Bomb with Fireball, Afterburn and Ignite.
2. **Living Bomb is in all top 10 rows.** Leaving it out has the largest effect of any spell: the best rotation without it reaches 6.51, 15% below row 1. Leaving out Fireball or Afterburn changes nothing at the top, since row 1 uses neither, and leaving out Meteor, Haste or Combustion leaves row 3 (7.53) as the best option.
3. **Combustion is never released in the top 10.** Seven of the 10 rows list it, and none of them releases it, plain or under pressure. In those rows it takes 2 or 3 of the 3 Counterspells. Row 1 with Combustion removed from its loadout and policy falls from 7.64 to 6.82 under pressure (11% lower) with the same plain DPS, so in this model its contribution is drawing the Counterspell away from other casts. The first row that does release Combustion under pressure is rank 11, at 7.30. This depends on the modelled enemy always countering the highest-value cast.
4. **Held-Meteor rows benefit from a timing gap in the model.** The enemy can only counter exactly R after a cast starts, and `enemyCounterspellOnCooldown` lets a Meteor start just before Counterspell comes ready. In row 1, Counterspell lands at 6.9 s and comes ready at 18.6 s. A Meteor starts at 17.8 s, so its only counter moment is 18.2 s, before the ready moment. It then stays in progress until 21.4 s and lands. The same happens to the Meteor that starts at 37.5 s (ready at 38.3 s). That is 2 of row 1's 8 pressured Meteors, or 56 of its 458.15 damage, and rows 2, 6, 7 and 8 show 3, 2, 1 and 2 such Meteors. Rows 5 and 9 have none. Rows 3, 4 and 10 show the same pattern only on Fireballs. The size of the effect on DPS has not been measured, because it would need a simulator change.
5. **Afterburn does not consume its Fireballs.** With 4 Fireballs in the last 10 s it deals 2.1 + 3.5 x 4 = 16.1 in 1.1 s, or 14.6 damage per cast second, for as long as they stay in the lookback. In row 3's plain run, 18 Afterburns follow 12 Fireballs and deal 279.3 of the 557.66 total. The best plain rotation in the search reaches 10.26 this way, then drops to 6.91 under pressure (rank 35 of 490, risk 3.35), losing 7 of its 16 Afterburns.
6. **Risk is not always like for like.** For rotations with a held Meteor, the plain and pressured runs cast different spells. Row 2 is Meteor only when plain and a four-spell mix under pressure, which is why its risk is negative (-0.13). Rows 1 and 5 likewise cast no Ignite at all in the plain run.
7. **Counterspells land less often than the cooldown allows.** At 11.7 s the cooldown would allow about 5 in 60 s. The top 10 rows take 3 or 4, with gaps of roughly 12 to 27 s, because the dummy waits up to a full window for its best target.
8. **A 60 s average is far longer than a 100 HP duel.** `MAX_HP` is 100. Direct `simulate` runs on rows 1 to 5, with the duration stepped by 0.5 s from 5 s up, first reach 100 damage at these times, with the enemy re-planned for each duration:

    | # | Plain | Under pressure |
    |---|---|---|
    | 1 | 12.5 s | 18 s |
    | 2 | 14.5 s | 16.5 s |
    | 3 | 13.5 s | 19.5 s |
    | 4 | 13.5 s | 20 s |
    | 5 | 12.5 s | 17.5 s |

    This ignores defensive spells. The order differs from the 60 s ranking: row 2 is fastest under pressure.

## Cast timeline for a row

The Meteor start times in observation 4 come from replaying a row through the engine with the interrupts the simulator reported. The replay reproduces the row's pressured total (458.15 for row 1), and also reproduced the pressured totals of all top 10 rows. It is a scratch script and not part of the repo. Save it as `packages/engine/timeline.ts`, run it, and delete it afterwards.

<details>
<summary>timeline.ts</summary>

```ts
// run from packages/engine: npx tsx timeline.ts input.json output-of-sim.json
import fs from 'fs'
import { Battle } from './src/battle'
import { conditionHolds, toRule } from './src/sim/policy'
const input = JSON.parse(fs.readFileSync(process.argv[2], 'utf8'))
const out = JSON.parse(fs.readFileSync(process.argv[3], 'utf8'))
const hits = new Set<number>(out.pressure.interrupts.map((i: any) => Math.round(i.atSeconds * 20)))
const rules = input.policy.map(toRule).map((r: any) => ({ ...r, index: input.loadout.indexOf(r.spell) }))
const b = new Battle({ name: 'C', spells: input.loadout }, { name: 'D', spells: ['SPELL_COUNTERSPELL'], hp: 1e6 })
const seen = new Set<number>()
for (;;) {
    const g = b.state.gameTick
    const p = b.state.player1
    if (hits.has(g)) {
        console.log(`${g / 20}s Counterspell lands`)
        b.startCast('player2', 0)
    }
    if (p.cast === null || g >= p.castStartingTick! + p.spells[p.cast].castTime) {
        if (p.cast !== null) b.stopCast('player1', p.cast)
        for (const { spell, when = [], index } of rules) {
            if (!when.every((c: any) => conditionHolds(b.state, 'player1', 'player2', c))) continue
            if (b.startCast('player1', index)) break
        }
    }
    if (p.cast !== null && !seen.has(p.castStartingTick!)) {
        seen.add(p.castStartingTick!)
        console.log(`${p.castStartingTick! / 20}s starts ${input.loadout[p.cast]}`)
    }
    b.drainEvents()
    if (g >= 1200) break
    b.tick()
    b.drainEvents()
}
console.log('pressured total', 1e6 - b.state.player2.hp, 'reported', out.pressure.totalDamage)
```

</details>

```sh
npm run --silent sim -w @magus/engine -- /abs/path/input.json > /abs/path/output.json
cd packages/engine && npx tsx timeline.ts /abs/path/input.json /abs/path/output.json
```
