Files cards **B1.110**, **B1.111** and **B1.112** through the "Filing a card" lane (`backlog/CLAUDE.md`). The checklist is the plan, so there is no `Plan approved by` line. Filing decides nothing: `dev-lead` plans each card when it is picked, and the lead rules D-46.

The three gaps came out of a read of the repository against the L1–L8 practices it follows (2026-12-09).

- **B1.110** (Tier 0): `docs/metrics.md` schedules the 14-day change-failure re-checks of E8–E11 for 2026-11-30 (lines 118, 127) and records no reading; eleven practice rows are still dated 2026-10-30 (coverage 32/32 over seven sections, now 51 contract files). The L8 verdict (D-29) stays provisional until the re-check lands (D-43).
- **B1.111** (quick, blocked by D-46): `review.yml` has never reviewed a PR; every run logs `HAS_KEY: false` and ends green (run 44251655037). D-26 deferred the key; `work/B1.111/decision-request.md` asks the lead to re-rule it (A an organisation key in a workspace of its own, recommended; D a local pre-merge review under the lead's login, no new credential; C stay deferred; Bedrock is out of scope, lead 2026-12-09).
- **B1.112** (quick): `scripts/worktree-prune.sh` never lists app checkouts under `.claude/worktrees/`; 65 are on disk, the oldest from 2026-10-30. The card lists merged ones and removes none.

Files:

- `backlog/plan/E1-todos.md`: cards B1.110, B1.111, B1.112.
- `backlog/README.md`: totals (E1 70/1/39/110, total 112/1/40/153), nodes S151–S153, Remaining rows 151–153, "Waiting on human" row D-46.
- `backlog/work/B1.111/decision-request.md`: the D-46 options and the recommended one.
- `backlog/work/B1.110/filing-pr-body.md`: this body.

`scripts/ci/check-backlog.sh` → OK.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
