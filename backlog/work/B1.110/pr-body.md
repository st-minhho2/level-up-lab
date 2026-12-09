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

pending

## Evidence

- AC met: pending/4
- tier: low
- plan deviations: none
- trace: n/a

## Checklist

- [ ] **Diff matches the approved plan**: no file outside the Files table, no interface outside the list.
- [ ] Red commit precedes the change commit (n/a: tier 0, no code).
- [ ] Every `AC-§.n` of the section is a test title (n/a: no section).
- [ ] No new `eslint-disable` / `@ts-ignore` / `@ts-expect-error`; no protected config change.
- [ ] Migrations reviewed as SQL (n/a).
- [ ] `docs/metrics.md` rows updated in place, none re-padded or added twice.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
