# B1.110 plan — Metrics miss the E8–E11 14-day CFR re-checks and the rows last read on 2026-10-30 (tooling, no §)

Approach: tier 0, no advice. Re-measure with each row's own "How collected" command (no new script) and rewrite only
the cells that change, in place, unaligned: `docs/metrics.md` is union-merged and in `.prettierignore` (B1.97), so no
row is re-padded and no row is added twice. A reading below target stays as read, with its date; it is not fixed
here. A repair the 14-day CFR finds after D-43's early close reopens that batch's verdict (D-43) and is named, not
repaired. Session (dev-lead) writes `docs/metrics.md` (its path guard allows it). Risk tier: low (docs, backlog).

## Files

| File                    | Change                                                                                       | Why        |
| ----------------------- | -------------------------------------------------------------------------------------------- | ---------- |
| `docs/metrics.md`       | rows 10, 12–14, 16–22: Current, Date, How collected; E8–E11 CFR cells, Autonomous CFR, notes | Acceptance |
| `backlog/work/B1.110/*` | plan, review, pr-body                                                                        | pipeline   |

## Interfaces touched

None (no code, script, env or CI change).

## Verification

Each reading is run on `origin/main` at the measuring date, and its command and window are written in the row:

| Row                                        | Command                                                                                                         |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| CFR E8–E9, E10–E11 (14-day)                | `scripts/metrics/change-failure-rate.sh B8.1 B8.2 B8.3 B9.1 B9.2 B9.3`, `… B10.1 B10.2 B10.3 B11.1 B11.2 B11.3` |
| 10 convention comments per PR              | `gh pr list --state merged --limit 500 --json number,reviews,comments` since #41                                |
| 12 repeated mistakes since 2026-10-30      | `docs/mistake-log.md` rows dated after 2026-10-30 with Seen > 1                                                 |
| 13 multi-file PRs with an approved plan    | PR bodies since #41 with ≥ 2 files: `Plan approved by` / D-27 line, or a filing / closing / decision lane       |
| 14, 17 second design round, human comments | the same `gh pr list` read: lead reviews or change requests                                                     |
| 16 shared-state incidents                  | `docs/mistake-log.md` rows tagged `shared-state`                                                                |
| 18 lint / type / secret findings in CI     | `gh run list --workflow ci.yml --limit 1000 --json conclusion,…` since 2026-10-30, failed job names             |
| 19 QA round trips per card                 | card PRs since #74 returned from review (per-card table)                                                        |
| 20 criteria covered                        | `scripts/ci/check-ac-coverage.sh` (exit 0) and the AC count over shipped sections                               |
| 21 mutation score                          | the latest `mutation` job on `main` (`gh run view --log`), not a local Stryker run                              |
| 22 cards without a second plan round       | `Rounds:` in every `work/<card>/plan.md`                                                                        |

Then `scripts/ci/check-backlog.sh` OK (no metrics row twice), `git diff --stat` shows only `docs/metrics.md` and
`backlog/work/B1.110/`, no other row's padding changed (`git diff --word-diff` on untouched rows empty); CI green.
mutation: CI only, no src/lib or src/actions change.

## Work breakdown

| Step | Role     | Produces                         | Commit                                                 |
| ---- | -------- | -------------------------------- | ------------------------------------------------------ |
| 1    | dev-lead | CFR re-check, E8–E11 rows, notes | `docs(metrics): B1.110 14-day CFR re-check of E8–E11`  |
| 2    | dev-lead | rows 10, 12–14, 16–22            | `docs(metrics): B1.110 re-measure the 2026-10-30 rows` |
| 3    | reviewer | diff review (≤ 3)                | `docs(backlog): B1.110 review pass N`                  |

Plan review: pending · Plan approved by: · Rounds: 1
