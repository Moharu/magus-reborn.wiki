**Superseded by [[Balance dev 27bdeec|Balance-dev-27bdeec]]: this static estimate predates the GCD and engine fixes.**

**STATIC ESTIMATE, PRE-SIMULATOR. Computed from code at dev 6b3edf8, not from a simulation.**

# Balance baseline: 60 s vs training dummy

- Source: `origin/dev` @ `6b3edf8` (engine files unchanged since `02767b5`).
- Method: no training-dummy or DPS simulator exists in the repo. Results come from the spell definitions and `battle.ts` rules, worked out by hand. A small summing helper totals hand-written cast lists. It does not search for rotations, so the "best" rotation is the best one found, not proven optimal.
- Scenario: one caster, a passive dummy (never acts, never dies), 60 s = 1200 ticks, a loadout of 6 distinct spells.

## Engine facts verified in code

| Fact | Where | Value |
|---|---|---|
| Tick length | `constants.ts` `GAME_TICK_INTERVAL` | 50 ms (60 s = 1200 ticks) |
| GCD | every spell sets `globalCooldownTicks: 0` (the `DEFAULT_GLOBAL_COOLDOWN = 4` default is never used) | 0: the next cast can start on the tick the previous one releases |
| Cast time | `createSpellState`: `secondsToTicks` = `Math.round(s*20)` | stored in ticks |
| Default loadout | `catalog.ts` `DEFAULT_SPELLS` | Fireball, Ignite, Combustion, Haste, Counterspell, Temporal Shield |
| Loadout rule | `isValidLoadout` | exactly 6, all distinct, any school mix |
| Instants while casting | `startCast` checks only the GCD and cooldown, not `isCasting`. An instant calls `castSpell` and leaves `player.cast` alone | **Yes**: Haste can be pressed mid-cast. Starting another cast-time spell replaces the current cast |
| Haste | the cast is instant, cd 10 s, the buff lasts 60 s; it sets every `castTime` to `ceil(castTime*0.5)` and is consumed by the next **release** of a spell with a cast time | the reduced time is checked at release, so pressing Haste mid-cast speeds up the spell already being cast |
| Ignite | `simpleDebuff`: **stacks without limit**. Deals 13.3/200 per tick on ticks r+1…r+200 | 13.3 total per stack |
| Combustion | 4.2 + Σ remaining Ignite damage (`damage/duration*(start+duration-now)`). **It does not remove the Ignites**, which keep ticking | so Ignite damage is counted twice |
| Living Bomb | `uniqueDebuff`: recasting **replaces** the old bomb, which loses its remaining DoT and its 21 burst. DoT 7/220 per tick; burst 21 on tick r+220 | 28 if it expires |
| Afterburn | 2.1 + 3.5 × Fireball `SPELL_RELEASE`s by the caster in ticks [now−200, now] | without Fireball in the loadout, `findIndex` returns −1 and the spell deals 2.1 |
| DoT past 60 s | out of scope | only damage that lands by tick 1200 counts. Ignite ticks after that are lost; a Living Bomb released after tick 980 never bursts |

## 1. Per-spell table

Cast times are in ticks (seconds). Hasted = `ceil(ticks/2)`.

| Spell | Cast base | Cast hasted | CD | Damage | Dmg / cast-s (base) | Dmg / cast-s (hasted) | Notes |
|---|---|---|---|---|---|---|---|
| Fireball | 26 (1.3) | 13 (0.65) | – | 5.6 | 4.31 | 8.62 | Feeds Afterburn |
| Ignite | 32 (1.6) | 16 (0.8) | – | 13.3 over 10 s | 8.31* | 16.6* | *if the DoT runs out before 60 s. Stacks without limit |
| Combustion | 48 (2.4) | 24 (1.2) | – | 4.2 + remaining Ignites | 1.75 + … | 3.5 + … | Reads Ignites without consuming them. With 3–5 stacks it hits for about 30–40 |
| Afterburn | 22 (1.1) | 11 (0.55) | – | 2.1 + 3.5×Fireballs in last 10 s | 1.9 to ~25 | – | Fireball/Afterburn alternation averages about 9.3 DPS |
| Living Bomb | 30 (1.5) | 15 (0.75) | – | 7 DoT over 11 s + 21 burst = 28 | 18.7* | 37.3* | *once per 11 s at most; a recast deletes the burst |
| Meteor | 72 (3.6) | 36 (1.8) | – | 28 | 7.78 | 15.6 | Largest single hit |
| Haste | instant | – | 10 s | 0 | – | – | Halves the next cast-time release |
| Counterspell | instant | – | 11.7 s | 0 | – | – | Does nothing to a dummy that is not casting |
| Temporal Shield | instant | – | 12 s | 0 | – | – | Self HP restore |
| Magic Eater | instant | – | 18 s | 0 | – | – | Self heal from damage dealt; adds no damage |
| Blur | instant | – | 15 s | 0 | – | – | Cleanse |

## 2. Best rotation and alternatives

### Best: Ignite, Combustion, Living Bomb, Haste + any 2 (e.g. Fireball, Meteor). Total 673.9, 11.23 DPS

Use Haste only on Combustion, pressing it during the Combustion cast. That saves 24 ticks per Haste, which is worth more than the 36 ticks it saves on Meteor because Meteor at hasted speed only beats the Ignite/Combustion engine by about 10.6 damage. Build 3–4 Ignite stacks before each Combustion. Cast Living Bomb about every 11 s, never refreshing it early. Finish with a Combustion that lands just before 60 s, so it reads the Ignite damage that would otherwise tick after the fight ends.

Timeline. `Ch` = hasted Combustion, with Haste pressed at its start tick. Release tick in brackets.

```
L[30] I[62] I[94] I[126] Ch[150]          Haste @126
I[182] I[214] I[246] I[278] C[326] Ch[350] Haste @326
L[380] I[412] I[444] I[476] C[524] Ch[548] Haste @526 (mid-cast)
I[580] I[612] I[644] L[674] C[722] Ch[746] Haste @726
I[778] I[810] I[842] I[874] C[922] Ch[946] Haste @926
L[976] I[1008] I[1040] I[1072] C[1120] Ch[1144] Haste @1126
C[1192]                                     8 ticks idle
```

Damage: Ignite ticks 258.0 + Combustion 303.9 + Living Bomb 112.0 (4 bombs, all burst) = **673.9 over 60 s = 11.23 DPS**.
Breakdown: 20 Ignites, 12 Combustions (6 hasted), 4 Living Bombs, 6 Hastes.

Priority version: (1) Living Bomb if no bomb is active and its burst lands by 60 s. (2) Combustion if Haste is ready (press Haste mid-cast) or if ≥4 Ignites are active. (3) Ignite. (4) Unhasted Combustion as the last cast.

### Alternatives

| # | Loadout (damage-relevant spells) | Rotation sketch | Total | DPS |
|---|---|---|---|---|
| 1 | Ignite, Combustion, Living Bomb, Haste | above | **673.9** | 11.23 |
| 2 | Ignite, Combustion, Haste (**= default loadout's best**; Fireball, Counterspell and Temporal Shield go unused) | `IIII Ch` then `(IIII C Ch)×5`, `Ch C` finish | **648.4** | 10.81 |
| 3 | Ignite, Combustion, Living Bomb, Meteor, Haste (Haste on Meteor instead) | same skeleton, `Mh` in place of `Ch` | 617.4 | 10.29 |
| 4 | Ignite, Combustion, Meteor, Haste (Haste on Meteor, no bomb) | `(Mh IIII C)×6` | 600.5 | 10.01 |
| 5 | Fireball, Afterburn, Haste | `Fh F A F F A F F A F A` ×6 | 537.6 | 8.96 |
| – | Ignite + Combustion, no Haste | `(IIII C)×7` | 526.9 | 8.78 |

The default loadout's best total is 648.4 (10.81 DPS), 3.8% below the best. Swapping Counterspell or Temporal Shield for Living Bomb gives the best loadout.

## 3. Observations

- **Outlier: Combustion.** Combustion deals the remaining Ignite damage without removing the Ignites, so that damage lands twice. This is the strongest effect in the build: Combustion accounts for about 45% (303.9) of the best total. With unlimited Ignite stacking and no GCD, this degenerate loop sets the ceiling. If Combustion is meant to consume Ignites, it is probably overtuned by about 2× in practice.
- **Meteor is not the outlier it looks like.** It is the biggest hit (28), but unhasted it deals 7.8 dmg/s, below the engine's average of about 9.7 dmg/s. Hasted it deals 15.6 dmg/s, but Haste gains more on a Combustion. It only helps when Combustion is not in the loadout.
- **Living Bomb** is the best spell per cast-second (18.7 dmg/s) but is capped at one live bomb. The refresh-replace rule punishes early recasts heavily (–21 burst).
- **Fireball** is filler (4.3 dmg/s) and only matters with Afterburn. Afterburn without Fireball is dead (2.1).
- **Dead against a dummy:** Counterspell, Temporal Shield, Magic Eater and Blur add zero damage. Half of the default loadout is utility.
- **Haste rounding has no effect today.** Every base cast time is an even number of ticks (26, 32, 48, 22, 30, 72), so `ceil(x/2)` rounds nothing. If a future cast time is an odd number of ticks, each hasted cast gets +1 tick (50 ms), which is worth at most about 0.5 damage per Haste. That is negligible.
- Haste can be pressed **mid-cast** and still speeds up the current cast. That makes Haste a free action with no cast time; all of its cost is the 10 s cooldown.
- **Risk (qualitative, not penalized):** the top rotations spend nearly 100% of the fight casting, mostly 1.6 s Ignites and 2.4 s Combustions. In PvP, Counterspell (11.7 s cd) locks the target for 3 s and destroys the cast in progress. Long, unhasted casts such as Meteor (3.6 s) and Combustion (2.4 s) are the prime targets. Living Bomb and Ignite stacks also invite Blur cleanses. A future risk factor would likely close part of the gap between the Ignite/Combustion build and the Fireball/Afterburn build, which uses short casts.

## 4. Assumptions and uncertainties

1. A cast is released the instant it is ready (perfect `stopCast` timing), with no input or network latency.
2. "Within 60 s" means effects and releases on game tick ≤ 1200. Ignite or Living Bomb damage after that is dropped; Combustion counts the remaining Ignite damage at its release tick.
3. Dummy HP is treated as unlimited. In the real engine the dummy has 100 HP, so `winner` would be set and `tick()` would stop. The totals here go beyond 100.
4. The rotations were hand-built and checked against the Haste cooldown (10 s between Haste presses) and Living Bomb spacing (≥ 220 ticks). They were **not** found by an exhaustive search, so a slightly better rotation may exist (estimated gain under 2%).
5. Combustion's damage bypasses `simpleDamage` (it changes `hp` directly). This has no numeric effect here.
6. The Haste buff is removed on the tick **after** the consuming release, by the effect reducer. A cast-time spell started and finished in the same tick after the release is not possible, so this doesn't matter.
7. No resources or mana exist in the engine; nothing limits cast count other than time and cooldowns.

### Reproduce

Each cast's damage: Ignite `13.3*(min(r+200,1200)-r)/200`; Combustion `4.2 + Σ 13.3*(i+200-r)/200` over Ignites `i` with `i+200>r`; Living Bomb `7*(min(r+220,1200)-r)/220 + 21` if `r+220≤1200`. Sum these over the release ticks `r` in the timeline above.
