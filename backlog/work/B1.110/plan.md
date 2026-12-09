# B1.110 plan — Metrics miss the E8–E11 14-day CFR re-checks and the rows last read on 2026-10-30 (tooling, no §)

Approach: tier 0, no advice. Re-measure each row with a command written into its "How collected" cell and rewrite
only the cells that change, in place, unaligned: `docs/metrics.md` is union-merged and in `.prettierignore` (B1.97),
so no row is re-padded or added twice. Each window starts where the reading it replaces ended, "after #41" (PR numbers
above 41; CI runs created after #41's merge), so no PR or run falls between two readings (review r2 #1), and it is
never written as the old date, so the card's Test (`grep -c '2026-10-30'` → 0) holds (review r1 #1). A reading below
target stays as read; E7 b2's verdict cell says whether a CFR above 0 is a second miss or the possible false positive
below. Beyond the card's Acceptance, and stated for the lead's approval (review r1 #5): the other CFR cells whose 14-day
windows also closed without a reading (parallel batches 6 and 7, row 24 and note 85; E7 b1, b2) are read with the same
command; E7's mechanical 1/6 (#354 shares `todo-form.tsx` with B7.5 #323) is recorded with that file overlap named as
a possible false positive, its verdict unchanged, and a follow-up card is named only if the lead wants it judged.
Comments posted by `scripts/agent/review-pr.sh` (marker `<!-- review-pr:`) are machine review, never counted as human
comments (review r1 #7). Rows 23, 25–27 (parallel lead time, throughput, wait, deviations; dated 2026-11-02) are not
stale under the card and stay. Session (dev-lead) writes `docs/metrics.md`. Risk tier: low.

## Files

| File                    | Change                                                                                                                          | Why        |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| `docs/metrics.md`       | rows 10, 12–14, 16–22 (Current, Date, How collected); CFR: row 24, parallel batches 6–7, E7–E11 rows 99–104, notes 85, 118, 127 | Acceptance |
| `backlog/work/B1.110/*` | plan, review, pr-body                                                                                                           | pipeline   |

## Interfaces touched

None (no code, script, env or CI change).

## Verification

Run on `origin/main` on the measuring day; each row's cell names its command and window ("after #41").

| Row                                      | Command and rule                                                                                                                                                                                                                                                                                        |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CFR cells                                | `scripts/metrics/change-failure-rate.sh B8.1 B8.2 B8.3 B9.1 B9.2 B9.3`, `… B10.1 … B11.3`, `… B7.1 … B7.6`, `… B1.28 B1.29 B1.20`, `… B1.31 B1.32 B1.33`                                                                                                                                                |
| 10, 14, 17 human comments, design rounds | `gh pr list --state merged --limit 500 --json number,reviews,comments`, PRs with `.number > 41`; a comment holding `<!-- review-pr:` is left out                                                                                                                                                        |
| 12 repeated mistakes a rule covered      | `docs/mistake-log.md`: a repeat (Seen > 1 or an "Again <date>") seen after #41's merge, of a row whose prevention names a rule, hook or script that existed before the repeat; "none yet" rows do not count (review r1 #2)                                                                              |
| 13 multi-file PRs with an approved plan  | the same `gh pr list … --json number,files,body`: ≥ 2 files and a `Plan approved by` or D-27 line, or a filing or closing lane PR (`planning.md`); any other PR, a D-n PR such as #399 included, is a miss (review r1 #4)                                                                               |
| 16 shared-state incidents                | `docs/mistake-log.md` rows tagged `shared-state`                                                                                                                                                                                                                                                        |
| 18 lint / type / secret findings in CI   | `gh run list --workflow ci.yml --status failure --created <week> --limit 1000 --json databaseId,createdAt` one week at a time, the first slice from #41's merge time (no window holds 1000), then `gh run view <id> --json jobs` per red run: failed `lint`, `typecheck`, `semgrep` jobs (review r1 #3) |
| 19 QA round trips                        | card PRs after #41 with a lead change request after ready (the per-card table's rule)                                                                                                                                                                                                                   |
| 20 criteria covered                      | `scripts/ci/check-ac-coverage.sh` (exit 0) and its count over shipped sections                                                                                                                                                                                                                          |
| 21 mutation score                        | the latest `mutation` job on `main` (`gh run view --log`), not a local Stryker run                                                                                                                                                                                                                      |
| 22 cards without a second plan round     | `Rounds:` in every `work/<card>/plan.md`                                                                                                                                                                                                                                                                |

Then: `grep -c '2026-10-30' docs/metrics.md` → 0 (the card's Test); `scripts/ci/check-backlog.sh` OK (no row twice);
`git diff --stat` shows only `docs/metrics.md` and `backlog/work/B1.110/`; `git diff --word-diff` touches no row
outside the Files list; CI green. mutation: CI only, no src/lib or src/actions change.

## Work breakdown

| Step | Role     | Produces                              | Commit                                            |
| ---- | -------- | ------------------------------------- | ------------------------------------------------- |
| 1    | dev-lead | CFR cells, row 24, rows 99–104, notes | `docs(metrics): B1.110 14-day CFR re-checks`      |
| 2    | dev-lead | rows 10, 12–14, 16–22                 | `docs(metrics): B1.110 re-measure the stale rows` |
| 3    | reviewer | diff review (≤ 3)                     | `docs(backlog): B1.110 review pass N`             |

Plan review: no blocking finding, round 3 (third round allowed by the lead; the reviewer's verdict line reads "Waiting
on human" by its role rule for a third round) · Plan approved by: lead, 2026-12-09 · Rounds: 1 (plan rounds 2–3: review r1 findings
1–7, r2 finding 1)
