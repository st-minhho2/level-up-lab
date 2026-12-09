Records **D-46**: the pre-merge reviewer outside the author's session is a local review run with the lead's existing Claude login, not the CI workflow. The lead chose option D of `backlog/work/B1.111/decision-request.md` in the filing session: "Chọn D cho D-46". Bedrock was ruled out earlier in the same session: "trong scope này không dùng key bedrock".

Stacked on #398, the B1.110–B1.112 card filing. Merge #398 first.

- `backlog/00-decisions.md`: D-46 under a new "Settled 2026-12-09" heading. A script under `scripts/agent/` runs the `reviewer` agent headless on the lead's machine, on same-repository PRs, with read tools plus one comment command. No new credential: no key secret, no subscription token in CI, no Bedrock. `review.yml` stays as D-26 left it.
- `backlog/README.md`: D-46 struck in row 152's Blocked by; the "Waiting on human" row removed.
- `backlog/plan/E1-todos.md`: B1.111 gets its `Test:` line and an Acceptance under D; Depends on reads ~~D-46~~.
- `backlog/work/B1.111/decision-pr-body.md`: this body.

No spec, src, test or config change. `scripts/ci/check-backlog.sh` → OK.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
