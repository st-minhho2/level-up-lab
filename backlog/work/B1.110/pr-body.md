## Item

B1.110 — Metrics miss the E8–E11 14-day CFR re-checks and the rows last read on 2026-10-30 (tooling, no spec section;
tier 0)

- spec: none — tooling (`docs/metrics.md`; D-29, D-43); no `src/` change, no section
- test: `grep -c '2026-10-30' docs/metrics.md` prints 0, and the E8–E11 rows carry a dated 14-day CFR reading
- acceptance: all four clauses of the card, plus the other closed CFR windows (E7, parallel batches 6–7) the lead
  approved in the plan

## Plan

Copied from `backlog/work/B1.110/plan.md` (plan review round 3, no blocking finding; `Plan approved by: lead,
2026-12-09`; Rounds: 1). See that file for the full text; summary:

Re-measure each stale row with the command written into its "How collected" cell, in place and unaligned
(`docs/metrics.md` is union-merged and in `.prettierignore`). Every window starts "after #41", where the reading it
replaces ended. Comments posted by `scripts/agent/review-pr.sh` are not counted as human comments.

| File                    | Change                                                                                                                          | Why        |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| `docs/metrics.md`       | rows 10, 12–14, 16–22 (Current, Date, How collected); CFR: row 24, parallel batches 6–7, E7–E11 rows 99–104, notes 85, 118, 127 | Acceptance |
| `backlog/work/B1.110/*` | plan, review, pr-body                                                                                                           | pipeline   |

## Map delta

None (no `src/`, no section).

## Review

`/review-loop`: passes 2/3, clean at round 2 (`backlog/work/B1.110/review.md`, "Diff review (round 1–2)").

| Pass | #   | Finding (file:line)                                                                                    | Source   | Kind        | Disposition      | Justification                                                                                |
| ---- | --- | ------------------------------------------------------------------------------------------------------ | -------- | ----------- | ---------------- | -------------------------------------------------------------------------------------------- |
| 1    | 1   | `docs/metrics.md:18` whole-day `--created` ranges share edge days: 3 red runs counted twice (27/1181)  | reviewer | correctness | fix now          | counted once by id: 24 red of 1054 runs (API `total_count`), `guards` 20; the value 2 stands |
| 1    | 2   | `docs/metrics.md:22` B2.5's later `Rounds: 2` line missed (103/113)                                    | reviewer | correctness | fix now          | highest `Rounds` value per plan: 102/113 (90.3 %), still above 90 %                          |
| 1    | 3   | `docs/metrics.md:12` read 0, but the approved rule counts the `(red)` probe-only repeat (#185, #379)   | reviewer | correctness | fix now          | reads 1; `verify-red.sh --auto` existed before the repeat, B1.106 owes the pre-push check    |
| 1    | —   | E7 b2 verdict cell said "not a second miss" while its CFR cell said "not judged"                       | reviewer | note        | fix now          | both cells now read "possible false positive, not judged"                                    |
| 2    | —   | row 13 counts lane PRs #105, #195, #198, #202, #268 as planned on approvals stated in their own bodies | reviewer | note        | no change needed | the rule the lead approved counts a lane PR by its lane; the approvals are the lead's merges |

Untrusted text: none tried to steer.

## Evidence

- AC met: 4/4 (E8–E11 14-day CFR read and dated; the 2026-10-30 rows re-measured with their commands; repeated mistakes counted from the log; only `docs/metrics.md` and `backlog/` change) plus the approved extra CFR cells
- tier: low
- plan deviations: none
- trace: n/a
- card Test: `grep -c '2026-10-30' docs/metrics.md` → 0 (11 before)
- CFR (14-day, 2026-12-09): E8 0/3, E9 1/3 (#354, D-44), E10 0/3, E11 0/3, E7 b1 0/3, E7 b2 1/3 (possible false positive), parallel batches 6 and 7 0/3 each
- `scripts/ci/check-backlog.sh` OK; vitest 403, e2e 91 (reviewer)
- mutation: CI only, no src/lib or src/actions change

## Checklist

- [x] **Diff matches the approved plan**: no file outside the Files table, no interface outside the list.
- [x] Red commit precedes the change commit (n/a: tier 0, no code).
- [x] Every `AC-§.n` of the section is a test title (n/a: no section).
- [x] No new `eslint-disable` / `@ts-ignore` / `@ts-expect-error`; no protected config change.
- [x] Migrations reviewed as SQL (n/a).
- [x] `docs/metrics.md` rows updated in place, none re-padded or added twice.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
