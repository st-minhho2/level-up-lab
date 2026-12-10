Closing lane (`backlog/CLAUDE.md` "Closing a card") for B1.112: `scripts/worktree-prune.sh` lists, and never
removes, each clean app checkout under `.claude/worktrees/<name>` with nothing under it, as `[app] … idle` (no commits
beyond the base; the lead chose this group before plan approval) or `[app] … merged` (the `.worktrees/` rules), and
never the checkout it runs in. Feature PR #404 merged as 0174e37. The checklist is the plan, so there is no
`Plan approved by` line.

Evidence (from #404):

- prune-smoke: 15 → 22 probes OK (`/bin/bash` 3.2, compose Postgres; in no CI job). Red at `5a856d99`: 18 of 21,
  FAIL P16 P19 P21. Review pass 1 added P22 (the running checkout is not listed).
- Hand mutants (no clean check, no nested check, any depth, no trailing `/`, no self-exclusion, remove instead of
  list): each fails a probe.
- Real main checkout `--dry-run`: 63 of 65 app checkouts listed (59 idle, 4 merged; 2 detached not listed), 68
  worktrees before and after.
- vitest 403, e2e 91; mutation: CI only, no src/lib or src/actions change.
- Rounds: plan review 2 (round 1: 4 findings, the idle group), lead 1; diff review 2 passes (round 1: 1 finding,
  round 2: clean).
- Not falsified: the `merged (pr #n)` reason in the smoke (its `gh` shim is offline); the real dry-run printed it for
  #376, #377, #342.

Files:

- `backlog/plan/E1-todos.md`: B1.112 `**Status: Done** — 0174e37 (#404)` with the evidence above.
- `backlog/README.md`: Remaining row 153 removed; `~~B1.112~~` in node 153; totals E1 73/1/36/110, total
  115/1/37/153.
- `backlog/work/B1.112/closing-pr-body.md`: this body.

`spec/features-map.md` and `spec/technical-requirements.md` unchanged (tooling, no section). `scripts/ci/check-backlog.sh`
→ OK.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
