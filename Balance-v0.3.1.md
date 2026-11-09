**RELEASE v0.3.1: simulator run on the tagged code. All figures are simulator output, not static estimates.**

# Balance v0.3.1: 60 s vs training dummy

- Release tag: `v0.3.1`, commit `fec03dbe0c7e59ccb306547877d87f7849374192`.
- `ENGINE_VERSION`: `reborn-0.3.0` (unchanged).
- Run date: 2026-11-09. Node 24.22.0, npm 11.19.1, detached worktree at the tag, `npm ci`.
- Scenario, loadout rules, model and limits are the same as in [[Balance v0.3.0|Balance-v0.3.0]] (60 s, dummy, R = 0.4 s, 90 loadouts).

## Result: identical to v0.3.0

Both search outputs are byte-for-byte identical to the v0.3.0 run, compared after parsing the JSON (`results` arrays equal as JSON strings, plus `evaluated` and `pairs`):

| Output | Rows | Identical to v0.3.0 |
|---|---|---|
| `top100.json` (deduplicated top 100) | 100 | yes |
| `all.json` (every loadout/policy pair, `--no-dedupe`) | 56,661 | yes |

Search size: 9,749 policies, 56,661 (loadout, policy) pairs, 507 distinct behaviours, as before. So every table on the v0.3.0 page holds unchanged for v0.3.1. Headline: best set Fireball + Afterburn + Living Bomb + any fourth Fire spell with Haste, Haste > Living Bomb (if not active) > Afterburn (after 4+ Fireballs in 10 s) > Fireball, 8.34 DPS under pressure (8.344833), 11.06 plain; default loadout 6.57 (rank 166, last of 15 Fire sets); without Haste 7.53 (-9.7%).

## Why

`git diff --stat v0.3.0 v0.3.1 -- packages/engine` shows one line in `packages/engine/package.json` (the version). The release is Arena-only.

## Reproduce

```sh
git clone https://github.com/Moharu/magus-reborn.git magus-v031 && cd magus-v031
git checkout --detach v0.3.1          # fec03dbe0c7e59ccb306547877d87f7849374192
npm ci
npm run -s sim:search -- --top 100 --jobs 2 --duration 60 --reaction 0.4 > top100.json
#   stderr: simulated 9749 policies covering 56661 (loadout, policy) pairs over 90 loadouts in 37.4s with 2 job(s)
npm run -s sim:search -- --top 100000 --no-dedupe --jobs 2 --duration 60 --reaction 0.4 > all.json
```
