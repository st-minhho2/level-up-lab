Closing lane (`backlog/CLAUDE.md` "Closing a card") for B1.111: `scripts/agent/review-pr.sh <pr>` runs the `reviewer`
agent read-only (`--tools Read,Grep,Glob`) on a detached checkout of a same-repository PR's head whose `.claude/` and
instruction files are the base's, and posts its `BLOCKING: <n>` findings once per head sha (D-46 option D). Feature
PR #400 merged as 5ead6c4. The checklist is the plan, so there is no `Plan approved by` line.

Evidence (from #400):

- review-pr-smoke: 23 probes OK (`/bin/bash` 3.2; bash 5 in CI `guards`, green on 772f55f). Red at `20f0adc4`: 17 of
  17 FAILED; review pass 1 probes 3 of 22 FAILED at `4f11b9f2`; pass 2 probes 1 of 23 FAILED at `ce71eab7`.
- Hand mutants (fork check, CLEAN posts, marker, head re-read, Bash tool, `.claude` restore, result line only): each
  fails its probe.
- vitest 403 before and after; mutation: CI only, no src/lib or src/actions change.
- Rounds: plan review 2 (round 1: Stop hook, exit codes, CI step, `CLAUDE.md` restore), lead 1; diff review 3 passes
  (round 1: 3 findings, round 2: 1, round 3: clean).
- Not yet verified: one live run. Whether init under `--agent reviewer` lists only Read, Grep and Glob is known only
  after the lead's first `scripts/agent/review-pr.sh <pr>`; if it lists more, every run exits 2 and posts nothing.

Files:

- `backlog/plan/E1-todos.md`: B1.111 `**Status: Done** — 5ead6c4 (#400)` with the evidence above.
- `backlog/README.md`: Remaining row 152 removed; `~~B1.111~~` in node 152; totals E1 71/1/38/110, total
  113/1/39/153.
- `backlog/work/B1.111/closing-pr-body.md`: this body.

`spec/features-map.md` and `spec/technical-requirements.md` unchanged (tooling, no section). `scripts/ci/check-backlog.sh`
→ OK.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
