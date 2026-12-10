Closing lane (`backlog/CLAUDE.md` "Closing a card") for B1.110: `docs/metrics.md` now records the 14-day change
failure rate of every batch whose window had closed without a reading, and re-measures the practice rows last read
before #41, each window starting after #41. Feature PR #402 merged as 8f94451. The checklist is the plan, so there
is no `Plan approved by` line.

Evidence (from #402):

- The card's Test: `grep -c '2026-10-30' docs/metrics.md` 11 → 0.
- 14-day CFR (2026-12-09): E8 0/3, E9 1/3 (#354, the D-44 repair), E10 0/3, E11 0/3, so both D-43 early closes stand;
  E7 b1 0/3, E7 b2 1/3 (#354 shares `src/components/todo-form.tsx` with B7.5 #323, a possible false positive, not
  judged); parallel batches 6 and 7 0/3 each.
- Rows re-measured after #41: comments and reviews 0 on 322 PRs; repeated covered mistakes 1 (probe-only `(red)`
  commit, B1.106 owes the pre-push check); multi-file PRs planned 284/302 (94.0 %); lint/type/secret findings in CI 2
  (24 red of 1054 runs); criteria covered 307/307; mutation 92.91 %; cards with one lead plan round 102/113 (90.3 %).
- Below target, as read: rows 12, 13 and 18.
- Rounds: plan review 3 (the third allowed by the lead), lead 1; diff review 2 passes (round 1: 3 findings, round
  2: clean). vitest 403, e2e 91; no code, mutation: CI only, no src/lib or src/actions change.

Files:

- `backlog/plan/E1-todos.md`: B1.110 `**Status: Done** — 8f94451 (#402)` with the evidence above.
- `backlog/README.md`: Remaining row 151 removed; `~~B1.110~~` in node 151; totals E1 72/1/37/110, total
  114/1/38/153.
- `backlog/work/B1.110/closing-pr-body.md`: this body.

`spec/features-map.md` and `spec/technical-requirements.md` unchanged (tooling, no section). `scripts/ci/check-backlog.sh`
→ OK.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
