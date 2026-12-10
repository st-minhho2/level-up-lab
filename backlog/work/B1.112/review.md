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

## Plan review (round 2)

Plan at `ad6f0bce`. What I ran, read-only:

- `scripts/next-task.sh --check B1.112` → `[next-task] B1.112: no overlap with any Doing or Review card`
- `scripts/agent/tier.sh backlog/work/B1.112/plan.md` → `medium`
- `git --no-optional-locks status --porcelain` over the 65 real app checkouts → 8.29 s in total, about 0.13 s each,
  with all 65 clean

How round 1 was answered:

| Round 1                    | Answer in the revised plan                                                                                                                                                                                                                                                                               | Result |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| #1 the real-checkout yield | The plan adopts option (b): idle checkouts are listed too, as `[app] <path> idle (no commits beyond <base>; branch <b>)`. It is stated as going beyond the card's Acceptance. The plan expects about 63 of 65: 4 merged and 59 idle, with the 2 detached not listed. That matches my round 1 measurement | pass   |
| #2 the `gh` cost           | The checks run in the order status, then `rev-list --count`, then `gh` only when the branch has commits: 4 `gh` calls today, about 0.8 s each, instead of 63                                                                                                                                             | pass   |
| #3 Postgres                | A Precondition paragraph covers the red step, the green step and the hand mutants, and names what runs without Postgres                                                                                                                                                                                  | pass   |
| #4 one level, no deeper    | P21 adds `D` at `.claude/worktrees/x/deep`, and the mutant "any non-card worktree is an app checkout" is expected to fail P21. I traced this: under that mutant, `D` (merged, clean, no worktree under it) would be listed, and the main checkout is still excluded because every worktree sits under it | pass   |
| note `--no-optional-locks` | It is in the status command                                                                                                                                                                                                                                                                              | pass   |
| note nested worktree       | Not listed (P20): `A` still holds `live-g` after P1–P15, so P20 shows the nested check. Without that check, `A` (`claude/app`, no commits) would be listed as idle                                                                                                                                       | pass   |

| Check                                                                             | Result                                                                                                                                                                                                                               |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| every file in the plan belongs to the section's features (map)                    | pass: the same 3 files plus paperwork; tooling, with no § and no map row                                                                                                                                                             |
| interfaces follow `ts-style.md`; mutations only in actions; Prisma only in lib    | pass (n/a): bash only. The two `[app]` line shapes, the summary and `is_app_checkout` are pasted                                                                                                                                     |
| plan follows `advice.md`'s recommendation or states the deviation                 | pass: "no advice (tier quick)". The deviation from the card (the idle group) is stated with its source                                                                                                                               |
| ≤ 7 criteria, every Then measurable, no banned adjective without a number         | pass: P16–P21 each name the line and its kind, and the summary count is 2                                                                                                                                                            |
| verification lists exact commands with expected numbers                           | pass: `prune-smoke.sh` → 21 ok, 0 FAIL. The red split is P16, P19 and P21's count failing, with P17, P18 and P20 passing. `pnpm test` 403 (I re-ran it in round 1: 403 passed). The real checkout expects about 4 merged and 59 idle |
| work breakdown has skeleton → red → green → map → review with convention subjects | pass for tooling: test → chore → review, as in B1.103–B1.109                                                                                                                                                                         |
| `Lead approves spec` box, ticked only by a human                                  | pass (n/a): there is no spec section. I ticked nothing                                                                                                                                                                               |
| no settled D-n contradicted                                                       | pass: D-19 (no `CONFIG_PROTECTED` path), D-28 (medium), D-27 (interactive card, keeps the lead's gate)                                                                                                                               |
| `next-task.sh --check B1.112` says no overlap                                     | pass: `[next-task] B1.112: no overlap with any Doing or Review card`                                                                                                                                                                 |

Verdict: approved (ready for the lead's gate, not approved for build)

Costs the lead should read before `approve` (not blocking):

- **"idle" means no commits, not unused.** The idle test is clean, no commits beyond the base and no worktree under
  the checkout. A session that is still open but has not committed (the usual state of an app checkout here, since
  the work goes to `.worktrees/`) passes the same test. So an `idle` line can name a live session, unless the
  script runs from inside that checkout. I could not count the live ones: `lsof -d cwd` returned nothing usable.
  The line's parenthetical gives the real test. Either the header or the guide row should say that `idle` does not
  mean the session is closed, or the line should use the parenthetical wording alone.
- **The idle group is not in the card's Acceptance, and the card is not amended.** I could not verify the lead's
  choice ("Liệt kê cả 2 nhóm"): it reached me through the coordinator. The lead's own `Plan approved by:` line is
  what makes it binding. The closing status line should name it.
- **Runtime:** one `git status` per app checkout adds about 8.3 s per run at today's 65 checkouts (measured). The plan
  states the cost without a number.
- **Length:** the plan is 71 lines, against the one-screen limit of about 40 in `planning.md`. Recent tooling plans
  are longer still (B1.108: about 190 lines), so I note this rather than block on it.
- `gh` before the count has no probe, and that is stated. In a merge-commit PR, the head tip is an ancestor of the
  base, so such a checkout reads as `idle` and not `merged (pr #n)`. The repository squash-merges, so the label
  differs only in that case and nothing is removed.

## Diff review (round 1)

Range `origin/main...HEAD` (test `5a856d99`, chore `c0eef6df`). Scope: tooling (`scripts/`), no `src/`, `prisma/`, `e2e/`.

### Command results (last line of each, run by me)

| Command                                    | Last line                                                                                            |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| `pnpm lint`                                | All matched files use Prettier code style!                                                           |
| `pnpm typecheck`                           | `tsc --noEmit` (no error output)                                                                     |
| `pnpm test`                                | Tests 403 passed (403)                                                                               |
| `pnpm test:e2e`                            | 91 passed (2.1m)                                                                                     |
| `scripts/mutation-gate.sh`                 | mutation: CI only, no src/lib or src/actions change                                                  |
| `ci/check-suppressions.sh`                 | OK: no new suppressions                                                                              |
| `ci/check-config-change.sh`                | OK: no protected config changed                                                                      |
| `ci/check-feat-commits.sh`                 | OK: no feat commit touches tests                                                                     |
| `ci/check-ac-coverage.sh`                  | OK: every criterion of a shipped section has a test                                                  |
| `ci/check-spec-sections.sh`                | OK: sections cited: 1 … 53                                                                           |
| `ci/check-features-map.sh`                 | OK                                                                                                   |
| `ci/check-plan-scope.sh`                   | OK: chore/B1.112-app-checkouts stays inside the approved plan of B1.112                              |
| `ci/check-backlog.sh`                      | OK: README matches the cards                                                                         |
| `scripts/verify-red.sh B1.112`             | `::error::no 'test(<pkg>): B1.112 … (red)' commit` (expected: not vitest, no `(red)` marker, B1.106) |
| `next-task.sh --check B1.112`              | [next-task] B1.112: no overlap with any Doing or Review card                                         |
| `prune-smoke.sh` on head (`/bin/bash` 3.2) | [prune-smoke] 21 of 21 ok, 0 FAIL                                                                    |
| `prune-smoke.sh` on `origin/main`'s script | [prune-smoke] 18 of 21 ok, FAIL: P16 P19 P21 (the red, as planned)                                   |
| `git diff --stat origin/main...HEAD`       | 6 files changed, 331 insertions(+), 4 deletions(-)                                                   |

### Hand mutants (copies under `$TMPDIR`, each run through `prune-smoke.sh`)

| Mutant                                                       | Result                    |
| ------------------------------------------------------------ | ------------------------- |
| m1 drop the clean check (`[[ -z "$status" ]] \|\| return 0`) | killed: FAIL P17 P21      |
| m2 drop the nested-worktree check (`grep -qF -- "$path/"`)   | killed: FAIL P20 P21      |
| m3 drop `"$path" != "$ROOT"` in `handle()`                   | **survives: 21 of 21 ok** |
| m4 `is_app_checkout` accepts any depth                       | killed: FAIL P2 P8 P21    |
| m5 nested check without the trailing `/` (self-match)        | killed: FAIL P16 P19 P21  |

### Checklist

| Check                                                                | Result                                                                                                               |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| every Acceptance line has a probe whose check matches it             | pass: Acc. 1 P16; Acc. 2 P17, P18, `--dry-run` in P16/P19; Acc. 3 21/21 under bash 3.2, count 15 → 21                |
| no test weakened after the test commit                               | pass: `git log --first-parent --no-merges 5a856d99..HEAD -- '*.test.*' e2e/ scripts/prune-smoke.sh` empty; no merges |
| every changed file in `plan.md`                                      | pass (check-plan-scope OK)                                                                                           |
| interfaces match the plan (flags, exit codes, line formats, summary) | pass; the only other reader of `[prune] done:` is prune-smoke.sh:238 (prefix match)                                  |
| every plan-stated condition would fail a probe if reverted           | **fail: "not the checkout running the script" (finding 1)**                                                          |
| Zod / Prisma / raw SQL / migration                                   | n/a (no `src/`, `prisma/`)                                                                                           |
| no secret, no suppression                                            | pass                                                                                                                 |
| features map row                                                     | n/a (no §)                                                                                                           |

### Findings

```
[1] KIND: coverage
    WHERE: scripts/worktree-prune.sh:221 (`[[ "$path" != "$ROOT" && -n "$branch" ]] && list_app …`); scripts/prune-smoke.sh:254-288
    DEFECT: the plan's "not the checkout running the script" exclusion has no probe; deleting `"$path" != "$ROOT"` (m3) keeps prune-smoke at 21 of 21.
    TRIGGER: run `worktree-prune.sh --dry-run --no-fetch` from inside a clean app checkout on a branch with no commits beyond the base (probe repo under $TMPDIR, `.claude/worktrees/idle`).
    WRONG BEHAVIOUR: the code under review is right (prints no `[app]` line, summary 0 listed), but m3 prints `[app]   <path> idle (no commits beyond main; branch claude/idle)` for the live session the script runs in, and no probe fails. Plan review r2 accepted the live-session cost of the idle group on the ground that this exclusion holds, and the lead runs the prune from an app checkout (P8's layout), so its regression would go unseen.
    CONFIDENCE: confirmed (ran head and m3 on the probe repo; ran m3 through prune-smoke)
```

Needed: a hardening `test(scripts): B1.112 …` commit in `scripts/prune-smoke.sh` (already in the plan's Files) that runs the
prune from inside `A5` (or `A2`) and checks no `[app]   $A5 ` line and the summary's count one lower. It passes on head and fails on m3.

### The coordinator's five questions (not findings)

- (a) `grep -qF -- "$path/"`: a substring match. A false match needs a registered worktree whose path contains
  `<main>/.claude/worktrees/<name>/` without lying under it, so it would have to be outside the main checkout at a path that
  embeds main's full absolute path. Its only effect is a missing line. m5 shows the trailing `/` is what stops the self-match.
  Related, and also conservative: `WT_PATHS` is read before the loop, so an app checkout is not listed in the run that prunes
  its last nested card worktree, or while a stale nested record remains (under `--dry-run` that lasts until a real run's
  `git worktree prune`). The next run lists it.
- (b) Traced on an unborn-branch app checkout (`checkout --orphan`, clean): `rev-list` fails, `x` ≠ 0, `merged_reason`
  returns 2, so it is not listed and the exit is 0. Two `fatal: ambiguous argument 'refs/heads/claude/orph'` lines go to
  stderr (cosmetic, new only for this rare shape).
- (c) Safe. In `handle()`, the `&&` list is followed by `return 0`, so a false test never ends the function. `list_app` exits
  0 on every path (early `return 0`, final assignment), and its internal `grep … && return 0` is not the last element of its
  list. A run from the app checkout itself (test false) exits 0.
- (d) A failing `git status` means no line: the conservative direction, since nothing is listed that cannot be read.
- (e) Read-only re-count: `git worktree list --porcelain` has 63 app checkouts on a branch and 2 detached (65), and 68 entries
  in all. I did not re-run the 59 idle / 4 merged split [unverified]: the real dry-run fetches and `merge-tree --write-tree`
  writes objects into the shared `.git`, which is outside `$TMPDIR`.

Verdict: back to test-writer

Riskiest unfalsified: the `merged (pr #n)` reason for an app checkout. The smoke's `gh` shim is offline, so P16 reaches only
tree or cherry, and the real-checkout 4-merged count was not re-run by me.

## Diff review (round 2)

New since round 1: `789ade9e test(scripts): B1.112 review pass 1 -- the running app checkout is not listed` (prune-smoke.sh,
+6 lines, P22 only) and `419826c5 chore(scripts): B1.112 review pass 1 -- the guide names P22` (scripts/CLAUDE.md, one row).
`scripts/worktree-prune.sh` is unchanged since `c0eef6df` (`git diff --quiet` and byte-identical to my round 1 copy).

### Command results (last line of each, run by me)

| Command                                    | Last line                                                                                          |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `pnpm lint`                                | All matched files use Prettier code style!                                                         |
| `pnpm typecheck`                           | `tsc --noEmit` (no error output)                                                                   |
| `pnpm test`                                | Tests 403 passed (403)                                                                             |
| `pnpm test:e2e`                            | 91 passed (2.0m)                                                                                   |
| `scripts/mutation-gate.sh`                 | mutation: CI only, no src/lib or src/actions change                                                |
| `ci/check-suppressions.sh`                 | OK: no new suppressions                                                                            |
| `ci/check-config-change.sh`                | OK: no protected config changed                                                                    |
| `ci/check-feat-commits.sh`                 | OK: no feat commit touches tests                                                                   |
| `ci/check-ac-coverage.sh`                  | OK: every criterion of a shipped section has a test                                                |
| `ci/check-spec-sections.sh`                | OK: sections cited: 1 … 53                                                                         |
| `ci/check-features-map.sh`                 | OK                                                                                                 |
| `ci/check-plan-scope.sh`                   | OK: chore/B1.112-app-checkouts stays inside the approved plan of B1.112                            |
| `ci/check-backlog.sh`                      | OK: README matches the cards                                                                       |
| `scripts/verify-red.sh B1.112`             | `::error::no 'test(<pkg>): B1.112 … (red)' commit` (expected: not vitest, B1.106; red shown below) |
| `prune-smoke.sh` on head (`/bin/bash` 3.2) | [prune-smoke] 22 of 22 ok, 0 FAIL                                                                  |
| `prune-smoke.sh` on `origin/main`'s script | [prune-smoke] 18 of 22 ok, FAIL: P16 P19 P21 P22                                                   |
| `git diff --stat origin/main...HEAD`       | 6 files changed, 425 insertions(+), 4 deletions(-)                                                 |

### Hand mutants, re-run against the 22-probe smoke

| Mutant                                           | Result                             |
| ------------------------------------------------ | ---------------------------------- |
| m1 drop the clean check                          | killed: FAIL P17 P21 P22           |
| m2 drop the nested-worktree check                | killed: FAIL P20 P21 P22           |
| m3 drop `"$path" != "$ROOT"` (round 1 finding 1) | **killed: 21 of 22 ok, FAIL: P22** |
| m4 `is_app_checkout` accepts any depth           | killed: FAIL P2 P8 P21 P22         |
| m5 nested check without the trailing `/`         | killed: FAIL P16 P19 P21 P22       |

### Checklist

| Check                                                      | Result                                                                                                                                                                                                                                                                                                                                     |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| round 1 finding 1 resolved                                 | pass. P22 runs the prune from A5 (`prune "$A5" --dry-run`, run dir = A5), checks no `[app]   $A5 ` line, A2 still `merged (`, and count 1. Only m3 fails it                                                                                                                                                                                |
| no test weakened                                           | pass. `789ade9e` only adds lines (P22 and its header line). P1–P21 are unchanged. No merges since `5a856d99`                                                                                                                                                                                                                               |
| hardening commit shape                                     | pass. `test(scripts): B1.112 review pass 1 -- …`, without the `(red)` marker, as `backlog/CLAUDE.md` asks                                                                                                                                                                                                                                  |
| every changed file in `plan.md`                            | pass (check-plan-scope OK)                                                                                                                                                                                                                                                                                                                 |
| guide matches the smoke                                    | pass. The `scripts/CLAUDE.md` row says P1–P22 and the header lists P22                                                                                                                                                                                                                                                                     |
| every plan-stated condition would fail a probe if reverted | pass for m1–m5. Detached (`-n "$branch"`) is unprobed. Dropping it would send an empty branch into `merged_reason`, and in the usual case that prints no line. I did not falsify the unusual case, where `git cherry <base> ""` reads the running checkout's HEAD. Even then only an extra line is at stake, never a removal. Not blocking |
| no secret, no suppression; Zod/Prisma/SQL/map              | pass; n/a                                                                                                                                                                                                                                                                                                                                  |

### Findings

None blocking. The notes for round 1 (a)–(e) still hold, since the script is unchanged.

Verdict: ready for PR

Riskiest unfalsified: the `merged (pr #n)` reason for an app checkout. The smoke's `gh` shim is offline, so P16 reaches only
tree or cherry, and the real checkout's 4 merged / 59 idle split was not re-run by me [unverified].
