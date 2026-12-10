# B1.112 review

## Plan review (round 1)

Plan at `1eae69a0` (`backlog/work/B1.112/plan.md`). Card `### B1.112` in `backlog/plan/E1-todos.md` governs (tooling,
no §). What I ran, all read-only on the real repository or under `$TMPDIR`:

- `scripts/next-task.sh --check B1.112` → `[next-task] B1.112: no overlap with any Doing or Review card`
- `scripts/agent/tier.sh backlog/work/B1.112/plan.md` → `medium`; no Files path matches `CONFIG_PROTECTED`, so no
  `config-change-approved` label is needed (D-19)
- `pnpm test` → `Tests  403 passed (403)` (the plan's 403 holds)
- `/bin/bash scripts/prune-smoke.sh` on the base → `[prune-smoke] 15 of 15 ok, 0 FAIL`. The compose Postgres was
  running when I ran it at 15:13 (`docker compose ps -q --status running postgres` printed a container id)
- I classified the real main checkout's app checkouts with the script's own rules: `git worktree list --porcelain`,
  `rev-list --count`, `git cherry`, `gh pr list --state merged --head <b>` and
  `git --no-optional-locks status`. I did not run `git merge-tree --write-tree`, because it writes objects and
  guard-bash refuses it. Result: 65 app checkouts. 59 are on a branch with 0 commits beyond `origin/main`, 2 are
  detached, and 4 have commits: `docs/B1.103-card` (pr #376), `docs/B1.104-card` (pr #377), `docs/B1.102-card`
  (pr #342) and `claude/eloquent-bhaskara-cbe81d` (cherry). All 65 are clean, and none holds a nested `.worktrees/`.
  One `gh pr list` call takes 0.81 s.

| Check                                                                             | Result                                                                                                                                                                                                                                                              |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| every file in the plan belongs to the section's features (map)                    | pass: tooling with no § and no map row. The card names the first two files, `scripts/CLAUDE.md` is the scripts guide row, and the rest is paperwork                                                                                                                 |
| interfaces follow `ts-style.md`; mutations only in actions; Prisma only in lib    | pass (n/a): bash only, no `src/`. The flags and exit codes are pasted as unchanged                                                                                                                                                                                  |
| plan follows `advice.md`'s recommendation or states the deviation                 | pass: "no advice (tier quick)" is stated, as in B1.103–B1.109                                                                                                                                                                                                       |
| ≤ 7 criteria, every Then measurable, no banned adjective without a number         | pass: the plan maps to the card's 3 Acceptance bullets, and each of P16–P18 names a measurable outcome                                                                                                                                                              |
| verification lists exact commands with expected numbers                           | fail: the real-checkout `--dry-run` has no expected count ("[count stated in the PR]"), although the count can be measured now (reason 1). Only the green line names the compose Postgres precondition, while the red proof and the mutants also need it (reason 3) |
| work breakdown has skeleton → red → green → map → review with convention subjects | pass for tooling: test → chore → review, the same as B1.103–B1.109. There is no skeleton (bash) and no map row (no §). The subjects follow convention, and the `test(` subject drops `(red)` per B1.106                                                             |
| `Lead approves spec` box, ticked only by a human                                  | pass (n/a): the card has no spec section and no box. I ticked nothing                                                                                                                                                                                               |
| no settled D-n contradicted                                                       | pass: D-19 (no protected config), D-28 (tier medium), D-27 (interactive card, keeps the lead's gate)                                                                                                                                                                |
| `next-task.sh --check B1.112` says no overlap                                     | pass: `[next-task] B1.112: no overlap with any Doing or Review card`                                                                                                                                                                                                |

Verdict: changes requested

1. **The plan does not state what the listing yields on the real checkout, and the yield is small.** By the
   card's own rules (pr, tree, cherry, with no commits beyond the base meaning not merged), the main checkout today
   would print `[app]` lines for 4 of its 65 app checkouts: three by pr #376, #377 and #342, and
   `claude/eloquent-bhaskara-cbe81d` by cherry. The other 59 sit on a branch with 0 commits beyond `origin/main`
   (`merged_reason` returns 2), so they are never listed, and 2 are detached. The plan matches the card's
   Acceptance, but the card's problem ("65 app checkouts … pruning after a merge depends on memory") stays about
   91 % unsolved. The lead has to see this before approving and choose:
   (a) accept the card as written; or
   (b) also list a clean, no-commit app checkout with its own reason (for example
   `[app] <path> no commits beyond origin/main`), which goes beyond the card's Acceptance and needs the card
   amended first.
   The verification bullet should then say "4 `[app]` lines (pr ×3, cherry ×1) as of `bbb45b18`" instead of
   "[count stated in the PR]".
2. **Each run gets about 51 s slower, and the plan does not say so.** Today `merged_reason` calls `gh` only for
   card worktrees. Under the plan it also runs for each of the 63 app checkouts that are on a branch: 63 × 0.81 s
   ≈ 51 s, and most of those calls are for the 59 branches with no commits. The plan should either state this
   cost, or state a deviation from "the same rules", for example: for an app checkout, check
   `rev-list --count` before `gh`. A tip that is already an ancestor of a squash-merging base cannot be the head of
   a squash-merged PR. With that change, `gh` runs for 4 app checkouts instead of 63.
3. **The plan does not say that the build stops without the compose Postgres.** `prune-smoke.sh` exits 1 at its
   preflight ("compose postgres not running") before any probe runs. So step 1's red evidence (P16 and P18 fail,
   P17 passes), step 2's P1–P18 pass and all three hand mutants depend on it. CI runs none of them. Only the
   real-checkout `--dry-run` (it prints "orphan list skipped"), lint, typecheck and `pnpm test` run without it.
   The plan should name the precondition (`docker compose up -d` in the main checkout) on the red bullet too, and
   say that the session stops before step 1 if Postgres is down, rather than committing a red it never ran.
4. **No probe covers the "one level, no deeper" claim of `is_app_checkout`.** Take a mutant where
   `is_app_checkout` returns 0 for every path that is not a card worktree. It survives P16–P18 and P1–P15: the main
   checkout has no commits beyond the base, and the fixture has no merged worktree outside the two layouts. Add
   one to P18, for example a merged worktree at `$M/.claude/worktrees/x/y` or at `$TMP/elsewhere`, and assert it
   is not listed. Also list that mutant with the other three hand mutants.

Costs to state, not blocking:

- The script reads app checkouts that may be live sessions. `git -C <path> status --porcelain` may refresh the
  index and take `index.lock` in such a checkout. `git --no-optional-locks status --porcelain` reads the same
  answer without taking the lock.
- A clean, merged app checkout that holds an unmerged `.worktrees/<slug>` (layout N, gitignored, so `status` does
  not see it) would still be listed as merged. Archiving that checkout would delete the nested directory. I
  measured 0 of 65 such checkouts today, so this is a note for the `[app]` line or the header, not a probe.
