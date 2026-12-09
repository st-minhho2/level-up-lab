# E1 · Todos

### B1.1 · Todo list: list, create, toggle

_F3 F4 F5 · §5_
**Status: Done** — `c7153b2` (#1); 34 unit/component tests, 5 e2e, mutation 78.87 % (actions 71.4, lib 80.7).

- **Spec:** §5 — unchanged
- **Test:** `src/actions/todos.test.ts::AC-5.2: creates the trimmed title as a not-completed todo and revalidates / once` — red because: `createTodoAction` rejected with `NotImplementedError`
- **Acceptance:** AC-5.1 … AC-5.7
- **Tier:** full · **Depends on:** — · **Owner:** Lead · **Size:** M [estimate]
- **Work:** red `61cb3f4`, `7af9887` (mock fix) · green `d99c241` · squash `c7153b2`

### B1.2 · Edit a todo title

_F6 · §6_
**Status: Done** — fc812e3 (#5); 55 unit/component + 9 e2e green, mutation 81.40 % (actions 85.7, lib 80.0); red fa7a3dd, green 78f73f4, hardening 8ac5f37

- **Spec:** §6 — unchanged (section written from `work/B1.2/analysis.md` + `advice.md`)
- **Test:** `src/actions/todos.test.ts::AC-6.2: updates the trimmed title and revalidates / once` — red because: `updateTodoTitleAction` is not exported from `src/actions/todos.ts`
- **Acceptance:** AC-6.1 … AC-6.7
- **Tier:** full · **Depends on:** ~~B1.1~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.2/` — analysis.md (spec-analyst), advice.md (advisor, approach A: schema `createTodoSchema.extend(toggleTodoSchema.shape)`, `findUnique` then `update` with `data: { title }`, icon-only edit button so AC-5.1's row text stays unchanged); plan.md approved 2026-10-28 (rounds 1/1), review.md (plan + diff review, passes 1/3) · squash `fc812e3` (#5)

### B1.3 · Clear completed todos

_F7 (new) · §9_
**Status: Done** — 1ec6cb0 (#8); 63 unit/component + 12 e2e green, mutation 82.22 % (actions 86.4, lib 80.9); red 74c5a3d, green db784ad

- **Spec:** §9 — unchanged (section written from `work/B1.3/analysis.md`)
- **Test:** `src/actions/todos.test.ts::AC-9.1: deletes every completed todo, returns the count and revalidates / once` — red because: `clearCompletedTodosAction` is not exported from `src/actions/todos.ts`
- **Acceptance:** AC-9.1 … AC-9.3
- **Work:** `work/B1.3/` — analysis, advice, plan (rounds 1/1), review (plan + diff, passes 1/3); squash `1ec6cb0` (#8)
- **Tier:** quick · **Depends on:** ~~B1.1~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.3/` (analysis.md)
- **Ruled:** D-10 — button always rendered, disabled while nothing is completed.

### B1.4 · Feedback when a mutation fails

_F8 (new) · §10_
**Status: Done** — b605e3f (#11); 67 unit/component + 12 e2e green, mutation 82.80 % (actions 88.0, lib 80.3); red 025938b, green 0c8db17

- **Spec:** §10 — unchanged (section written from `work/B1.4/analysis.md`)
- **Test:** `src/actions/todos.test.ts::AC-10.1: resolves fieldErrors.form ["Could not save, try again"] when the lib rejects with another error and does not revalidate` — red because: `toggleTodoAction` rethrows a non-`TodoNotFoundError` (`todos.ts` `throw error`), so the awaited promise rejects instead of resolving to `{ ok: false, fieldErrors: { form: [...] } }`
- **Acceptance:** AC-10.1 … AC-10.3
- **Tier:** quick · **Depends on:** ~~B1.1~~ ~~B1.2~~ ~~B1.3~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.4/` — analysis, plan (rounds 1/1), review (plan + diff, passes 1/3); squash `b605e3f` (#11)
- **Ruled:** D-11 — Server Actions never reject for an expected failure; `fieldErrors.form` carries the message.

### B1.5 · Feedback when creating a todo fails

_F8 · §10_
**Status: Done** — e7b3390 (#13); 72 unit/component + 12 e2e green, mutation 82.98 % (actions 88.5, lib 80.9); red 311c8ef, green 73db034, review fixes 933962a, 0e3d738

- **Spec:** §10 — unchanged (amended within D-11 from `work/B1.5/analysis.md`)
- **Test:** `src/actions/todos.test.ts::AC-10.4: resolves fieldErrors.form ["Could not save, try again"] when createTodo rejects and does not revalidate` — red because: `createTodoAction` awaits `createTodo` with no try/catch (`src/actions/todos.ts:26`), so the awaited promise rejects instead of resolving to `{ ok: false, fieldErrors: { form: [...] } }`
- **Acceptance:** AC-10.4 … AC-10.5
- **Tier:** full · **Depends on:** ~~B1.4~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.5/` — analysis, advice, plan (rounds 2/2: A dropped the native POST), review (plan rounds 2, diff passes 3/3, 2 findings fixed); squash `e7b3390` (#13)

### B1.6 · Log swallowed mutation failures

_F9 (new) · §11_
**Status: Done** — f191c34 (#15); 94 unit/component + 12 e2e green, mutation 85.09 % (actions 88.5, lib 84.1, logger 95.0); skeleton 592977a, red 67294c1, green ff66382, review test 51f7399

- **Spec:** §11 — unchanged (section written from `work/B1.6/analysis.md`)
- **Test:** `src/lib/logger.test.ts::AC-11.1: writes one newline-terminated JSON line with level, time, msg, action and error to stderr and nothing to stdout` — red because: `src/lib/logger.ts` does not exist yet; once the skeleton stub throws `NotImplementedError`, `logMutationFailure` throws instead of writing the line
- **Acceptance:** AC-11.1 … AC-11.6
- **Tier:** full · **Depends on:** ~~B1.5~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.6/` — analysis, advice, plan (rounds 1/1), review (plan round 1, diff pass 1/3, 1 coverage finding fixed); squash `f191c34` (#15)
- **Ruled:** D-12 — in-repo stderr JSON logger; name, message, string code, stack; secrets scrubbed; input never logged.

### B1.7 · Kill pre-existing mutation survivors

_F3 F4 F8 · §5 §7 §10_
**Status: Done** — 07f753a (#27); 96 unit/component + 12 e2e green, mutation 88.60 % (actions 100, lib 85.2); hardening 0af8a79 (D-13, no red commit); todos.ts 24:54, 24:96, 46:20 and action-result.ts 18:55 Killed

- **Spec:** §5 — unchanged (§7 and §10 unchanged too; tests only, no section edit)
- **Test:** `src/actions/todos.test.ts::AC-5.3: returns fieldErrors.title ["Title is required"] when the form has no title field and stores nothing` — red because: against Stryker mutant `src/actions/todos.ts` 24:54 (`typeof rawTitle === 'string'` → `true`) the result is `title: ['Invalid input: expected string, received null']`, and against 24:96 (`''` → `"Stryker was here!"`) `createTodo` is called; green against the current code by design (tests-only card, no `(red)` commit; see `work/B1.7/analysis.md` Needs a ruling)
- **Acceptance:** the three survivors above are killed; `pnpm test:mutation` above 85.09 %
- **Tier:** quick · **Depends on:** ~~B1.6~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.7/` — analysis, plan (rounds 1/1), review (plan rounds 2, diff pass 1/3, 0 findings); squash `07f753a` (#27)
- **Ruled:** D-13 — tests-only hardening cards land without `(red)`; red evidence is the mutation report before and after.

### B1.8 · Log the Prisma error code of a failed connection

_F9 · §11_
**Status: Done** — 287c5a4 (#29); 100 unit/component + 12 e2e green, mutation 88.89 % (actions 100, lib 85.7, logger 95.7); pin 098e5e2, red 18c1a2c, green e2cb5b0

- **Spec:** §11 — unchanged (REQ-11.3, AC-11.2 cases (d)–(g) and Function contracts extended under D-14)
- **Test:** `src/lib/logger.test.ts::AC-11.2: records a string errorCode as error.code when the Error has no string code` — red because: `describeError` in `src/lib/logger.ts` reads only `error.code`, so the entry's `error` keys are `name, message, stack` with no `code` (fails on the key-order assertion, not on an import)
- **Acceptance:** AC-11.2 (cases (d)–(g); (a)–(c) stay green)
- **Tier:** quick · **Depends on:** ~~B1.6~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.8/` — decision request, analysis, plan (rounds 1/1), review (plan rounds 2, diff pass 1/3, 1 finding no change needed); squash `287c5a4` (#29)
- **Ruled:** D-14 — the logged `code` is the string `code`, else the string `errorCode`, else absent.

### B1.9 · Redact every form of the database password in logs

_F9 · §11_
**Status: Done** — 5387591 (#31); 106 unit/component + 12 e2e green, mutation 89.47 % (actions 100, lib 86.9, logger 94.9); pin 45dd8c2, red 8039100, green e820652

- **Spec:** §11 — unchanged (REQ-11.4, AC-11.3 cases (c)–(g) and Function contracts extended under D-15)
- **Test:** `src/lib/logger.test.ts::AC-11.3: redacts the decoded and the re-encoded password` — red because: `secretsOf` in `src/lib/logger.ts` returns only the URL and `new URL(url).password` (`p%40ss%2fw`), so `error.message` is `auth p@ss/w, p%40ss%2Fw, [redacted]` instead of `auth [redacted], [redacted], [redacted]` (fails on the message assertion, not on an import)
- **Acceptance:** AC-11.3 (cases (c)–(g); (a), (b) and (f) are green before the change, (c), (d), (e), (g) red)
- **Tier:** quick · **Depends on:** ~~B1.8~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.9/` — analysis, plan (rounds 1/1), review (plan rounds 2, diff pass 1/3, 0 findings); squash `5387591` (#31)
- **Ruled:** D-15 — redaction covers the password decoded and re-encoded and the raw and decoded `password`/`sslpassword` query values, longest first.

### B1.10 · End-to-end proof that a failed create keeps the typed title

_F8 · §10_
**Status: Done** — c850ddb (#33); 106 unit/component + 13 e2e green (e2e/10-mutation-feedback.spec.ts new), mutation 89.47 % unchanged (no src/ change); test ef5725a, red evidence at 9327a03 (D-16 A)

- **Spec:** §10 — unchanged (REQ-10.6 and AC-10.5 already state the behavior; tests only, no section edit)
- **Test:** `e2e/10-mutation-feedback.spec.ts::AC-10.5: a create the database rejects shows 1 alert "Could not save, try again" in the form, keeps "Buy milk" in the box, "Add" enabled and the list unchanged; the next Add saves it once` — red because: green against the current code by design (behavior shipped in B1.5 `e7b3390`; tests-only card, D-13 shape, no `(red)` commit); against `9327a03`'s `src/` (pre-B1.5: `createTodoAction` has no `try`, `TodoForm` reads only `fieldErrors.title`) it fails on the alert-count assertion [unverified]; see `work/B1.10/analysis.md` Needs a ruling
- **Acceptance:** AC-10.5 (end to end, through the real form, Server Action and PostgreSQL); REQ-10.6 "list no new todo"
- **Tier:** quick · **Depends on:** ~~B1.5~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.10/` — analysis, plan (rounds 1/1), review (plan rounds 2, cap reached, fix accepted by the lead; diff pass 1/3, 1 finding out of scope); squash `c850ddb` (#33)
- **Ruled:** D-16 — e2e-only tests-only cards: red evidence against the pre-card `src/`; DDL fault injection through `prisma.$executeRaw` allowed in `e2e/`.

### B1.11 · Redact the database password exactly as written in `DATABASE_URL`

_F9 · §11_
**Status: Done** — 0b2a6d5 (#36); 115 unit/component + 13 e2e green, mutation 89.02 % (actions 100, lib 87.0, logger 91.4); pin dc3ba53, red 58fe164, green 4dfccfa, hardening 50935fb

- **Spec:** §11 — unchanged (REQ-11.4, AC-11.3 cases (h)–(k) and Function contracts extended under D-17)
- **Test:** `src/lib/logger.test.ts::AC-11.3: redacts the userinfo password as written in DATABASE_URL` — red because: `secretsOf` in `src/lib/logger.ts` takes the password only from `new URL(value).password` (`p%C3%A4%40ss`, decoded `pä@ss`), so for `postgresql://app:pä%40ss@db.internal:5432/lab` `error.message` is `auth pä%40ss` instead of `auth [redacted]` (fails on the message assertion, not on an import)
- **Acceptance:** AC-11.3 (cases (h)–(k), all four red before the change; (a)–(g) stay green)
- **Tier:** quick · **Depends on:** ~~B1.9~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.11/` — decision request, analysis, plan (rounds 1/1), review (plan rounds 2, diff pass 1/3, 1 finding fixed by hardening `50935fb`); squash `0b2a6d5` (#36)
- **Ruled:** D-17 — secrets come from both the raw `DATABASE_URL` text and the URL parser, each as written, parsed, decoded and re-encoded.

### B1.12 · `card-status.sh` replaces the whole status paragraph

_tooling · no §_
**Status: Done** — 6ae7be3 (#39); probe backlog/work/B1.12/probe.sh 5/5 PASS (24665de: 4 FAIL); B1.7–B1.11 cleaned (0 added / 23 deleted); no src/ change, mutation 89.02 % unchanged

- **Spec:** none — tooling (`scripts/CLAUDE.md` row "`card-status.sh <id> <Open|Partial|Done> "<evidence>"` rewrites a
  card's status line"); no `src/` change, no section
- **Test:** shell probe on a scratch copy of `backlog/plan/E1-todos.md` — red because: after
  `scripts/card-status.sh B1.10 Done "x"` the card still holds the 5 old continuation lines; expected: the status
  paragraph (the `**Status:` line and every following line up to the first blank line or `- **` line) is exactly
  `**Status: Done** — x`, and every other line of the file is byte-identical
- **Acceptance:** the probe above for a one-line and a multi-line status; the five cards B1.7–B1.11 cleaned (status
  line kept, leftover lines removed); `check-backlog.sh` OK
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.12/` — plan (rounds 1/1), probe.sh, review (plan rounds 2, diff pass 1/3, 1 finding fixed: fixture B9.4); squash `6ae7be3` (#39)

### B1.13 · `worktree-prune.sh` drops the schema of every merged or removed worktree, in every layout

_tooling · no §_
**Status: Done** — 957780e (#46); scripts/prune-smoke.sh 13 of 13 ok (8572cc2's script: 3 of 10, FAIL P1 P2 P3 P4 P7 P8 P10); first real run pruned the card's own worktree and dropped wt_fix_b1_13_prune_every_layout from an app checkout; no src/ change, mutation 89.02 % unchanged; red 175dfb0, green 564e9ac, hardening 3837abc + 0cd8517

- **Spec:** none — tooling (`scripts/CLAUDE.md` row "`worktree-prune.sh` removes merged worktrees, branches,
  schemas; `--schemas`: orphan schemas"); no `src/` change, no section
- **Test:** shell smoke on a throwaway git repo (bare origin, worktrees under `.worktrees/`,
  `.claude/worktrees/<name>/` and `.claude/worktrees/<name>/.worktrees/`) and a throwaway database on the local
  compose server — red because: run from the main checkout or from the `.claude/worktrees/<name>` checkout against
  main's script, a worktree squash-merged on `origin/main` while the local `main` is stale is kept, a nested merged
  worktree is not listed, the schema of a worktree whose directory was deleted stays, an orphan `wt_*` schema is not
  reported, and a worktree with no commits beyond the base is removed
- **Acceptance:** the smoke passes on bash 3.2 from both checkouts: merged worktrees in every layout are removed with
  their schema and branch, compared against `origin/<base>` after a fetch; a worktree whose directory is gone loses
  its schema; a worktree with no commits beyond the base, the current checkout and the app's own
  `.claude/worktrees/<name>` checkouts are never removed (`--all` asks); orphan `wt_*` schemas are reported and
  dropped only with an explicit flag; no database other than the local compose server is touched
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.13/` — plan (rounds 1/1), review (plan rounds 2, cap reached, round-2 fixes accepted by the lead; diff pass 2/3, 2 findings fixed by hardening `3837abc` + `0cd8517`); squash `957780e` (#46)

### B1.14 · `worktree-prune.sh` keeps a branch whose commits net to no change

_tooling · no §_
**Status: Done** — 5400d6a (#50); scripts/prune-smoke.sh 15 of 15 ok (557797e's script: 13 of 15, FAIL P14 P15); prune after merge removed the card's worktree (reason pr #50) and dropped wt_fix_b1_14_prune_keeps_net_empty; no src/ change, mutation 89.02 % unchanged; red cdb93f1, green fbbd9dc

- **Spec:** none — tooling (`scripts/CLAUDE.md` row "`worktree-prune.sh` … removes merged worktrees of every layout
  (vs fetched `origin/main`), branches, schemas"); no `src/` change, no section
- **Test:** new probe in `scripts/prune-smoke.sh` — red because: an M worktree whose branch is a commit plus its
  revert, never on origin, is removed and its branch deleted (reason `tree`); expected: kept with its directory,
  schema and branch, and listed as `[keep]`
- **Acceptance:** the new probe passes, also for a gone directory (branch kept); P1–P13 still pass (a squash-merged
  branch is still removed); `scripts/CLAUDE.md` names the new probe range; `check-backlog.sh` OK
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.14/` — plan (rounds 1/1), review (plan round 1 approved; diff pass 1/3, 0 findings); squash `5400d6a` (#50)

### B1.15 · `docker compose` reaches the one compose server from every checkout

_tooling · no §_
**Status: Done** — 225c4f6 (#52); docker-compose.yml name: level-up-lab; scripts/compose-smoke.sh 6 of 6 ok (6663614's file: 2 of 6, FAIL C2 C3 C4 C5), read-only, no volume/network/container created; no data volume renamed or dropped; no src/ change, mutation 89.02 % unchanged; red 5bf91da, green be8c673

- **Spec:** none — tooling (`scripts/CLAUDE.md` row "`worktree.sh <branch> [base]` … compose PostgreSQL (optional)");
  no `src/` change, no section
- **Test:** shell probe from a `.worktrees/<slug>` and a `.claude/worktrees/<name>` checkout while the main
  checkout's compose Postgres is up — red because: `docker compose ps -q postgres` prints nothing and
  `docker compose config` names the project after the checkout's directory; expected: the advised command lists
  `level-up-lab-postgres-1`, and the advised `up -d` creates no new container, network or volume
  (`docker volume ls` unchanged)
- **Acceptance:** the probe passes from both checkout layouts and from the main checkout; every place that advises
  a compose command (`CLAUDE.md`, `README.md`, `scripts/setup-env.sh`, `scripts/worktree.sh`, the `add-migration`
  skill) reaches the same project; the devcontainer still starts its Postgres; no data volume is renamed or dropped
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.15/` — plan (rounds 1/1, option (a)), review (plan rounds 2, cap reached, round-2 fixes accepted by the lead; diff pass 1/3, 0 findings); squash `225c4f6` (#52)

### B1.16 · Baseline for parallel delivery: lead time and change failure rate per card

_tooling · no §_
**Status: Done** — f53fbf4 (#57); scripts/metrics-smoke.sh 11 of 11 ok (25f66fe: 0 of 10, scripts missing); lead time median 35 min (0.6 h) over 14 cards, B1.1 n/a; change failure rate 1/15 = 6.7 % (#50 → B1.13); no src/ change, mutation 89.02 % unchanged; red 25f66fe, green cb42e66, hardening 2a3f95e + 1b4d382

- **Spec:** none — tooling (`scripts/CLAUDE.md` row to add for `scripts/metrics/`); no `src/` change, no section
- **Test:** shell smoke on a throwaway git repo with a `gh` shim (approval commits, squash merges, fix/revert PRs at
  known times) — red because: `scripts/metrics/lead-time.sh` does not exist, so no per-card value or median is printed
  (red on a missing script, as B1.15 option (b))
- **Acceptance:** `scripts/metrics/lead-time.sh` prints, for each card B1.1–B1.15, the approval time (the later of the
  commit adding `Plan approved by: lead` to `work/<card>/plan.md` and the commit ticking the section's
  `Lead approves spec` box for that card), the squash-merge time of the card's feature PR, the hours between, and the
  median; change failure rate = PRs titled `fix`/`revert` that repair an already-merged card within 14 days
  [estimate] ÷ cards, computed for B1.1–B1.15 by a script or a documented query; `docs/metrics.md` top table gains
  both rows (value, date, how to re-measure); bash 3.2, `git` + `gh` only, no new dependency
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.16/` — plan (rounds 1/1), review (plan rounds 2, cap reached, round-2 fixes accepted by the lead; diff pass 2/3, 3 findings fixed by `2a3f95e` + `1b4d382`); squash `f53fbf4` (#57)

### B1.17 · Plan-scope hook: a card worktree writes only the files of its approved plan

_tooling · no §_
**Status: Done** — 25fee24 (#60); scripts/hook-smoke.sh 284 probes OK (b7fc272: 221 ok, 59 FAIL, scripts missing); plan-scope.sh in settings.json, check-plan-scope.sh in CI guards; no src/ change, mutation 89.02 % unchanged; red b7fc272, green 393aa38, hardening 9e4b64a + 487fe2a + f155633; live check 5 of 5 in a session started at 25fee24: main-thread and code-writer writes outside the plan refused, main-thread test refused, test-writer test allowed (agent_type reaches the hook)

- **Spec:** none — tooling (`.claude/docs/hooks.md` hook table, `scripts/CLAUDE.md`); no `src/` change, no section
- **Test:** new probes in `scripts/hook-smoke.sh` for each worktree layout (`.worktrees/<slug>`,
  `.claude/worktrees/<name>`, nested) — red because: in a worktree on branch `feat/B9.1-x` whose approved plan lists
  only `src/lib/a.ts`, a Write to `src/lib/b.ts` is allowed (exit 0); expected: refused (exit 2) naming the plan
- **Acceptance:** in a card worktree (card id from the branch name) a PreToolUse `Edit|Write|MultiEdit` hook refuses
  a write to a file not listed in the approved `backlog/work/<card>/plan.md` Files table, and every write outside the
  card's work folder while the plan carries no `Plan approved by: lead`; test files (`*.test.ts(x)`, `e2e/`) and
  migrations (`prisma/migrations/`) only through their roles; the filing and closing lanes and non-card checkouts are
  unaffected; probes pass for every layout; `.claude/` change → the PR needs the human-only `config-change-approved`
  label
- **Tier:** quick · **Depends on:** ~~B1.16~~ · **Owner:** Lead · **Size:** M [estimate]
- **Work:** `work/B1.17/` — plan (rounds 1/1; lead chose (a) paperwork allow-list, (A) no skeleton test stubs), review (plan rounds 2, cap reached, round-2 fixes accepted by the lead; diff pass 3/3, 4 findings fixed by `9e4b64a` + `487fe2a` + `f155633`); squash `25fee24` (#60)

### B1.18 · WIP limit: at most three cards in Doing, none sharing a planned file

_tooling · no §_
**Status: Done** — ce47a10 (#63); scripts/next-task-smoke.sh 21 ok on bash 5 and 3.2 (1e16ba4: 1 ok, 15 FAIL); board derived (To do, Doing, Review, Closing), WIP 3 on pick and --claim, --check plan overlap; no src/ change, mutation 89.02 % unchanged; red 1e16ba4, green 06212fd, hardening bbc2d44 + 9db597a + bb7133d

- **Spec:** none — tooling (`backlog/CLAUDE.md`, `scripts/CLAUDE.md`); no `src/` change, no section
- **Test:** shell smoke on a throwaway repo with three cards in Doing — red because: `scripts/next-task.sh` prints a
  fourth card (exit 0) and accepts a card whose plan Files overlap a Doing card's plan Files; expected: both refused
  (exit 1) with the reason
- **Acceptance:** the board shows each remaining card as To do, Doing or Review (`backlog/README.md`, checked by
  `scripts/ci/check-backlog.sh`); `scripts/next-task.sh` refuses a fourth Doing card and refuses a card whose plan
  Files overlap a Doing card's plan Files; `scripts/next-task.sh --list` shows the column; bash 3.2;
  `scripts/next-task.sh` and `scripts/ci/` are protected → the PR needs the human-only `config-change-approved` label
- **Tier:** quick · **Depends on:** ~~B1.17~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.18/` — plan (rounds 1/1; lead chose (b) derived board, not split), review (plan rounds 2, cap reached, round-2 fixes accepted by the lead; diff pass 2/3, 3 findings fixed by `bbc2d44` + `9db597a` + `bb7133d`); squash `ce47a10` (#63)

### B1.19 · Git hooks run in every worktree, or the commit stops

_tooling · no §_
**Status: Done** — 29ee42c (#67); scripts/githooks-smoke.sh 6 of 6 on bash 5, 3.2 and linux (36c0641: 1 ok, 5 FAIL); shared hooks installed with the main checkout binary and assert; no src/ change, mutation 89.02 % unchanged; red 36c0641, green 441b7f6 + 60969be, hardening 7ddc5bd

- **Spec:** none — tooling (`.claude/docs/hooks.md` "Git hooks", `scripts/CLAUDE.md`); no `src/` change, no section
- **Test:** shell probe on a throwaway repo with two worktrees, one installed and then removed — red because: a
  commit from the other worktree (no `node_modules`) succeeds and prints "Can't find lefthook in PATH"; expected: the
  hooks run from any worktree whose own or the main checkout's `node_modules` holds lefthook, and otherwise the
  commit is refused with the reason
- **Acceptance:** after any worktree is pruned, a commit from every remaining worktree layout runs the Lefthook hooks
  or fails loudly; `scripts/require-hooks.sh` cannot pass silently through a skipped hook; `lefthook.yml` / `package.json`
  are protected config → the PR needs the human-only `config-change-approved` label and any dependency change the
  lead's OK
- **Tier:** quick · **Depends on:** ~~B1.18~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.19/` — plan (rounds 1/1; lead chose layout (b), length accepted), review (plan rounds 2, cap reached, round-2 fixes accepted by the lead; diff pass 1/3, ready, 1 finding fixed by `7ddc5bd`); squash `29ee42c` (#67)

### B1.20 · Plan rows with `[ ]` match their own path in the plan-scope hook and guard

_tooling · no §_
**Status: Done** — 07c62cc (#132), scripts/hook-smoke.sh 440 probes OK on /bin/bash 3.2 (f83e5da: 432 ok, 8 FAIL); 24 new probes L1–L6 in each of the 4 worktree layouts; every S1–S15 / C1–C8 probe unchanged; no src/ change, mutation 93.40

- **Spec:** none — tooling (`.claude/docs/hooks.md` plan-scope row); no `src/` change, no section
- **Test:** new probes in `scripts/hook-smoke.sh` — red because: with a plan listing `src/app/[id]/page.tsx`, a
  write to that file is refused (exit 2) and `check-plan-scope.sh` lists it as outside the plan (exit 1); expected:
  allowed (exit 0) by both
- **Acceptance:** both compare a token literally before as a glob, in every worktree layout; every existing probe
  still passes; `.claude/` and `scripts/ci/` are protected → the PR needs the human-only `config-change-approved` label
- **Tier:** quick · **Depends on:** ~~B1.17~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.20/` — plan (review round 2 approved; lead 1), review (diff pass 1/3: 0 findings; 2 out of scope → B1.32, B1.33); squash `07c62cc` (#132)

### B1.21 · Parallel sessions report status: draft PR, a ping when waiting, branches kept current

_tooling · no §_
**Status: Done** — b256d60 (#71); scripts/worktree-smoke.sh 6 of 6 on bash 5 and 3.2 (f05525b: 2 ok, 2 FAIL); draft PR at the gate and ready only on green CI (first run on #71); lead chose (b), no ping hook; no src/ change, mutation 89.02 % unchanged; red f05525b, green 0c0b0f5, hardening b1d5c85 + 146a0df + 1c26654

- **Spec:** none — tooling (`.claude/agents/dev-lead.md`, `.claude/skills/work-next/SKILL.md`, `.claude/docs/git-workflow.md`,
  `scripts/CLAUDE.md`); no `src/` change, no section
- **Test:** `scripts/worktree-smoke.sh` on a throwaway repo — red because: `scripts/worktree.sh feat/B9.1-x` in a
  repo whose local `main` is behind `origin/main` cuts the branch from the stale commit (also when origin is
  unreachable after a fetch)
- **Acceptance:** dev-lead opens a DRAFT PR right after the plan gate (the card's status board) and marks it ready
  only on green CI after merging `origin/main` (no force push); the lead learns a session waits from the desktop
  app's end-of-turn notification (lead's choice (b), no hook), and the wait time is read from git/gh by the
  metrics card; `scripts/worktree.sh` cuts new branches from a freshly fetched `origin/main` by default; protected
  paths → the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.19~~ · **Owner:** Lead · **Size:** M [estimate]
- **Work:** `work/B1.21/` — plan (rounds 2/2; lead chose (b) no ping hook, length accepted; round 2 added tdd-loop and reviewer to Files), review (plan rounds 2, cap reached; diff pass 2/3, 10 findings, 9 fixed by `b1d5c85` + `146a0df` + `1c26654`, 1 out of scope); squash `b256d60` (#71)

### B1.22 · Batch review and the parallel-lane metrics: throughput, lead wait time, uncaught plan deviations

_tooling · no §_
**Status: Done** — 11f50ff (#74); scripts/metrics-smoke.sh 23 of 23 on bash 5 and 3.2 (9a33e93: 11 ok, 7 FAIL); throughput 5.04 for the days of B1.1–B1.15 (D-18 target ≥ 6.56), 6.3 for the B1.16–B1.21 days; wait time gate 1 / PR 1 / upper bound 22 min; uncaught plan deviations 0/19; no src/ change, mutation 89.02 % unchanged; red 9a33e93, green 67215eb, review passes 21c9dc7 + 680d8c0, 2112c9a + c7e5b62, 48c0529, a6ab22c + 8ecfece, 289310f

- **Spec:** none — tooling (`.claude/docs/git-workflow.md`, `docs/metrics.md`, `scripts/CLAUDE.md`); no `src/` change, no
  section
- **Test:** new probes in `scripts/metrics-smoke.sh` on its throwaway repo and `gh` shim — red because: `scripts/metrics/
throughput.sh`, `wait-time.sh` and `plan-deviations.sh` do not exist, so no cards-per-8-hour value, no plan-gate or PR
  wait, and no count of merged files outside an approved plan is printed
- **Acceptance:** `git-workflow.md` documents batch review (the lead reviews plans and PRs in batches, e.g. twice a
  day); throughput per D-18 (cards merged ÷ Σ daily active spans × 8, UTC+7) with its B1.1–B1.21 baseline; session
  wait time for the lead (plan gate = `<card> plan approved` commit − the commit before it; PR = merge − completion of
  the last green `ci` run on the head); plan deviations no hook caught (merged card PRs with a non-paperwork file outside
  the approved plan); each gets a `docs/metrics.md` top-table row with value, date and how to re-measure; bash 3.2,
  `git` + `gh` only
- **Tier:** quick · **Depends on:** ~~B1.21~~ · **Owner:** Lead · **Size:** M [estimate]
- **Work:** `work/B1.22/` — plan (rounds 2/2, cap; lead chose X literal, Y (a), Z bypass counter, length accepted), review (diff passes 3/3, 10 findings fixed; lead rulings (a) on pass-1 [4], no approval counts from #60, and on pass-2 [1], a selection picks whole days); squash `11f50ff` (#74)

### B1.23 · Card sessions run their own PR steps: push, open, label, mark ready

_tooling · no §_
**Status: Done** — 97fb986 (#99); live check over batches 4–7 (12 card sessions): push and ready ran with no refusal, closing PRs open through `scripts/pr-step.sh open` (B1.26, #122); the auto-mode classifier refused `draft` before plan approval in B4.3, B1.24 and B1.29, each ran once after the lead's approve. The lead accepted Done with this note (2026-11-02): the refusal comes from the session classifier, outside the repo

- **Spec:** none — tooling (`.claude/settings.json`, `.claude/docs/hooks.md`); no `src/` change, no section
- **Test:** `scripts/pr-step-smoke.sh` (new) and guard and settings probes in `scripts/hook-smoke.sh` — red because: no
  wrapper exists, `guard-bash.sh` passes a redirect or command substitution in a wrapper call, and `.claude/settings.json`
  allows nothing, so a session's PR steps fall to auto mode's judgement
- **Acceptance:** (plan round 3, lead's choice (B)) `scripts/pr-step.sh` runs exactly `push`, `draft "<title>"` (fixed
  body file `backlog/work/<card>/pr-body.md`) and `ready <n> [--undo]`, on the current card branch only; `guard-bash.sh`
  lets a wrapper call through only as one plain segment from the top level with the tracked, unmodified script;
  `permissions.allow` is exactly `Bash(scripts/pr-step.sh *)`; the 16 deny entries stay; `scripts/pr-step.sh` is
  protected config; dev-lead Loop 5/9 call the wrapper; the next card session runs push, draft and ready with no refusal;
  the PR carries `config-change-approved` (D-19). Labels and the PR body edit stay outside the wrapper
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.23/` — plan (review rounds 2/2, cap; lead chose (B), then approved round 2 with the guard-bash row and its cost), review (diff passes 3/3; 12 findings fixed, pass-3 [1] carried: a suffixed-title length probe); squash `97fb986` (#99)

### B1.24 · guard-bash blocks every forced-push and branch-delete spelling

_tooling · no §_
**Status: Done** — 0d20a6e (#124), scripts/hook-smoke.sh 416 of 416 on bash 3.2 (a9eff38: 41 FAIL; review passes 1–4 added 12 + 2, 10, 4 and 3 red probes); 107 new probes (86 exit-2 with the force-push message, 21 exit-0); what a text check cannot see and the false positives are listed in the guard-bash row of .claude/docs/hooks.md (follow-up B1.30); no src/ change, mutation 93.40

- **Spec:** none — tooling (`.claude/hooks/guard-bash.sh`, `.claude/docs/hooks.md`); no `src/` change, no section
- **Test:** new exit-2 probes in `scripts/hook-smoke.sh`, one per spelling above — red because: `guard-bash.sh` exits 0
  on each today
- **Acceptance:** every spelling above exits 2 with the force-push message; plain `git push`, `git push -u origin
feat/x` and `scripts/pr-step.sh push` (B1.23) still exit 0; the existing force-push probes stay; the PR carries
  `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.24/` — plan (review rounds 2, both changes requested; lead 1), review (diff passes 3/3 plus a pass 4 the lead granted; 22 findings, 20 fixed with red probes first, 2 named out of reach); squash `0d20a6e` (#124)

### B1.25 · verify-red reads escaped quotes in existing test titles

_tooling · no §_
**Status: Done** — e284106 (#114), scripts/verify-red-smoke.sh 6 of 6 on bash 5.2 and 3.2 (6d73ab0: 1 ok, 5 FAIL); B4.2 0118ee5..b5fc079 red for the right reason (was GREEN); 21 of 22 historical red commits unchanged; no src/ change, mutation 93.05 unchanged

- **Spec:** none — tooling (`scripts/verify-red.sh`, a new smoke); no `src/` change, no section
- **Test:** `scripts/verify-red-smoke.sh` (new) on a throwaway worktree — red because: a base test whose title has an
  escaped quote, kept unchanged next to a new failing test, makes `verify-red.sh` exit 1 ("GREEN before implementation")
- **Acceptance:** an existing title with escaped quotes (single, double, backtick) is recognised as old; a new failing
  test still makes the card red; a new passing test still fails the gate; the PR carries `config-change-approved`
  (D-19: `scripts/verify-red.sh`)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.25/` — plan (review rounds 2, lead 1), review (diff pass 1/3, ready; 3 fail-closed findings carried with the plan's out-of-scope items to a follow-up card); squash `e284106` (#114)

### B1.26 · pr-step opens a card closing PR

_tooling · no §_
**Status: Done** — 2930ac4 (#122), scripts/pr-step-smoke.sh 14 of 14 on bash 3.2 (cbaa667: 11 ok, 3 FAIL; R11-R14 cover open on docs/<card>-done|-partial|-card and draft refused there; db5e9b8 pins the committed body); live check: this PR opened with scripts/pr-step.sh open; no src/ change, mutation 93.40

- **Spec:** none — tooling (`scripts/pr-step.sh`, `scripts/pr-step-smoke.sh`, `.claude/agents/dev-lead.md`); no `src/`
  change, no section
- **Test:** new probes in `scripts/pr-step-smoke.sh` — red because: on a `docs/<card>-done` branch whose
  `pr-body.md` holds the feature PR's body, `draft` opens the PR with that body, and no step opens a closing PR from a
  body file the closing lane may write
- **Acceptance:** a closing PR (and a filing PR) opens through the wrapper from a body file that is neither the feature
  PR's `pr-body.md` nor outside its lane's checklist (design set by the plan); `push`, `draft` and `ready` on a card's
  feature branch are unchanged; pr-step-smoke R1–R10 stay green; the PR carries `config-change-approved` (D-19:
  `scripts/pr-step.sh`)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.26/` — plan (review rounds 2, lead 1), review (diff pass 2/3, ready; 2 findings fixed in ba87a93); squash `2930ac4` (#122)

### B1.27 · next-task reads board titles with quote characters

_tooling · no §_
**Status: Done** — 7d419ab (#121), scripts/next-task-smoke.sh 26 of 26 on bash 3.2 (969614b: 21 ok, 5 FAIL; W22-W26 cover a lone ', a lone ", a paired "…" and a backslash in pick, --claim, --check, --list); next-task.sh has no xargs; no src/ change, mutation 93.40

- **Spec:** none — tooling (`scripts/next-task.sh`, `scripts/next-task-smoke.sh`); no `src/` change, no section
- **Test:** a new probe in `scripts/next-task-smoke.sh` — red because: a "Remaining" row whose title holds `'` (and
  one holding `"…"`) makes `scripts/next-task.sh --list` exit 1 with `xargs: unterminated quote` instead of printing
  the board with the title unchanged
- **Acceptance:** pick, `--claim`, `--check` and `--list` work with a lone `'`, a lone `"`, a paired `"…"` and a
  backslash in any title, and `--list` prints the title as written; next-task-smoke W1–W21 stay green; the PR carries
  `config-change-approved` (D-19: `scripts/next-task.sh`)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.27/` — plan (review rounds 1, lead 1), review (diff pass 1/3, ready; 2 findings: 1 fixed in 20448af, 1 no change needed — a tab in a README cell fails prettier); squash `7d419ab` (#121)

### B1.28 · Package guides name the batch 4 modules

_tooling · no §_
**Status: Done** — 7350037 (#130), card Test 2 lines (`src/lib/CLAUDE.md:22`, `:23`; red at 33e7f7d: no match, exit 1), check-spec-sections and check-features-map OK; no code (vitest 202, e2e 43, mutation 93.40 % unchanged)

- **Spec:** none — documentation (`src/components/CLAUDE.md`, `src/lib/CLAUDE.md`); no `src/` code change, no section
- **Test:** `git grep -n -e todo-created -e clear-search src/lib/CLAUDE.md` — red because: no match today
- **Acceptance:** `src/lib/CLAUDE.md` lists `todo-created.ts` (§20) and `clear-search.ts` (§21) with their exports as
  `spec/features-map.md` F18 and F19 name them, and `todo-count.ts` cites §13 and §22; `src/components/CLAUDE.md`
  says a row adds no text content beyond its title and names the §20 `<time>`, the §21 link in
  `todo-search-form.tsx` and the §22 message in `remaining-count.tsx`; both headings cite the sections up to §22;
  `check-spec-sections.sh` and `check-features-map.sh` stay OK
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.28/` (plan, review: plan review 2 rounds, lead rounds 1; diff review 1 of 3 passes, 0 findings)

### B1.29 · verify-red tells new tests from old ones by running the base

_tooling · no §_
**Status: Done** — 263b09a (#131), scripts/verify-red-smoke.sh 14 of 14 on bash 5 and /bin/bash 3.2 (1ae8fbb: 8 ok, 6 FAIL); 8 new probes V7–V14; the 22 historical red commits keep their exit codes (19 x 0, 3 e2e-only x 1) and sorted file lines; no src/ change, mutation 93.40

- **Spec:** none — tooling; no `src/` change, no section
- **Test:** `scripts/verify-red-smoke.sh` gains probes — red because: a new passing test hidden behind an `.each` prefix or a repeated title in another `describe` exits 0 today
- **Acceptance:** an existing test is recognised by running the base's own copy of each test file and comparing the reported titles (full name, describe path included), so no prefix rule remains; the carried escape and `%%` cases pass or fail closed with a probe each; the 22 historical red commits keep their verdicts; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.29/` — plan (review round 1 approved; lead 1), review (diff pass 1/3: 1 finding, the header comment, fixed); squash `263b09a` (#131)

### B1.30 · guard-bash reads shell words before matching a push

_tooling · no §_
**Status: Open** — B1.24 (#124) listed what its regex rules cannot see: a separator inside a quoted argument (`git push -o "a;b" -f`), `${IFS}` between words, and a false block on `git push -u origin "${BRANCH}"` (the `{`); origin/main misses the first two as well (`.claude/docs/hooks.md`, guard-bash row)

- **Spec:** none — tooling; no `src/` change, no section
- **Test:** new probes in `scripts/hook-smoke.sh` — red because: the quoted-separator and `${IFS}` spellings exit 0 and the `"${BRANCH}"` push exits 2 today
- **Acceptance:** `guard-bash.sh` splits a command into shell words (quotes and escapes honoured, no evaluation) before it matches push, delete and force spellings; every B1.24 probe keeps its verdict; the three cases above get the right verdict; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.30/`

### B1.31 · Root and src guides cite the sections their packages implement

_tooling · no §_
**Status: Done** — ae9dcf6 (#137), card Test no match (red at a733c7b: 2 matches), 8 Spec § cells match the guides and module headers, check-spec-sections and check-features-map OK; no code (vitest 202, e2e 43, mutation 93.40 % unchanged)

- **Spec:** none — documentation (`CLAUDE.md`, `src/CLAUDE.md`); no `src/` code change, no section
- **Test:** `git grep -n -e '§3–§6' -e '§3, §4, §5, §6' CLAUDE.md src/CLAUDE.md` — red because: 2 matches today
- **Acceptance:** the `CLAUDE.md` Map and the `src/CLAUDE.md` package table cite, per package, the sections its
  package guide and module headers name (`src/app`, `src/actions`, `src/lib`, `src/components`); the Test command
  has no match; `check-spec-sections.sh` and `check-features-map.sh` stay OK
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.31/` (plan, review: plan review 2 rounds, lead rounds 1; diff review 1 of 3 passes, 0 findings)

### B1.32 · plan-scope reads a Files token as a glob only where the plan says so

_tooling · no §_
**Status: Done** — 12063db (#141), hook-smoke L7–L15 × 4 layouts red at 084bccb (28 FAIL: L7–L10, L12, L13, L15), 476 probes OK at 89ee611 and in CI's `test` job (bash 5); plan_lists in scripts/ci/lib.sh shared by plan-scope.sh and check-plan-scope.sh; every L1–L6, S1–S15, C1–C8 probe unchanged; label config-change-approved; no src/ change (vitest 202, e2e 43, mutation 93.40 % unchanged)

- **Spec:** none — tooling (`.claude/docs/hooks.md` plan-scope row); no `src/` change, no section
- **Test:** new probes in `scripts/hook-smoke.sh` — red because: with a plan listing `src/app/[id]/page.tsx` and
  `src/app/*/layout.tsx`, writes to `src/app/i/page.tsx` and `src/app/a/b/layout.tsx` exit 0 today; expected 2
  (hook) and 1 (`check-plan-scope.sh`)
- **Acceptance:** a token without `*` matches only itself; `*` matches within one path segment and `prisma/migrations/*`
  keeps matching every migration file; every L1–L6, S1–S15 and C1–C8 probe keeps its verdict; the PR carries
  `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.32/` (plan, review: plan review 2 rounds, lead rounds 1; diff review 1 of 3 passes, 0 findings)

### B1.33 · CI runs hook-smoke and its guide row names every probe group

_tooling · no §_
**Status: Done** — 386e867 (#138), card Test grep finds .github/workflows/ci.yml (red at a733c7b: no match); required `test` job step "Every hook probe passes under CI's bash (hook-smoke.sh)" green on the PR, 440 probes OK on bash 5 (68 s job); scripts/CLAUDE.md row names S1–S15, C1–C8, L1–L6; no src/ change (vitest 202, e2e 43, mutation 93.40 % unchanged)

- **Spec:** none — tooling (`.github/workflows/ci.yml`, `scripts/CLAUDE.md`); no `src/` change, no section
- **Test:** `grep -l hook-smoke .github/workflows/*` — red because: no match today; expected `ci.yml`
- **Acceptance:** a CI job runs `scripts/hook-smoke.sh` on every PR and fails on its exit 1; the `scripts/CLAUDE.md`
  row names C1–C8 and L1–L6; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.33/` (plan, review: plan review 2 rounds, lead rounds 1; diff review 1 of 3 passes, 0 findings)

### B1.34 · Package guide headings and the app page header cite the sections their modules name

_tooling · no §_
**Status: Open** — B1.31's plan and diff review (#137, D-25 follow-up): the tables in `CLAUDE.md` and `src/CLAUDE.md`
now cite, per package, the sections its guide rows and module headers name, but the guide headings disagree:
`src/lib/CLAUDE.md:1` reads `(§3–§22)` (no module names §8), `src/components/CLAUDE.md:1` `(§7, §10, §12–§22)` (omits
§6 of `todo-item.tsx` and §9 of `clear-completed-button.tsx`), `src/app/CLAUDE.md:1` `(§7)` (omits §12–§14, §16 of
`page.tsx`); `src/app/page.tsx` cites §9 at line 36 but not in its header; the `CLAUDE.md` Map row `src/components/`
says "client components (`'use client'`)" though `remaining-count.tsx` and `todo-search-form.tsx` are Server Components

- **Spec:** none — documentation (three package guide headings, the `page.tsx` header comment, one Map row); no behavior change, no section
- **Test:** `git grep -n -e '(§3–§22)' -e 'route (§7)' -e '(§7, §10, §12–§22)' -e "client components (\`'use client'\`)" -- src/lib/CLAUDE.md src/app/CLAUDE.md src/components/CLAUDE.md CLAUDE.md` — red because: 4 matches today
- **Acceptance:** each package guide heading cites the same sections as that package's row in `src/CLAUDE.md`; the
  `page.tsx` header comment names §9 (REQ-9.5 placement); the Map row `src/components/` names client and Server
  Components; the Test command has no match; `check-spec-sections.sh` and `check-features-map.sh` stay OK
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.34/`

### B1.35 · A guard checks that the guide tables cite the sections their packages name

_tooling · no §_
**Status: Open** — B1.31's diff review (#137, D-25 follow-up): only the `lib/` cells are caught by a check (B1.31's
grep); in a copy of `ae9dcf6` with `CLAUDE.md:66` (`src/components/`) set back to `§7`, every gate prints OK
(`check-spec-sections.sh`, `check-features-map.sh`, lint, CI), so a stale cite on the `app/`, `actions/` or
`components/` rows of `CLAUDE.md` or `src/CLAUDE.md` merges unnoticed

- **Spec:** none — tooling (`scripts/ci/`, CI `guards` job); no `src/` change, no section
- **Test:** `scripts/ci/check-guide-sections.sh` — red because: no such script today
- **Acceptance:** the script derives, per package (`app`, `actions`, `lib`, `components`), the sections its guide rows
  and module header comments name and exits 1 naming the file and row when a Spec § cell of the `CLAUDE.md` Map or
  the `src/CLAUDE.md` package table differs (probe: `CLAUDE.md` `src/components/` set to `§7`); it prints OK and exits
  0 on `main`; CI `guards` runs it; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.35/`

### B1.36 · hook-smoke's review-gate probe judges "clean" from the gate's own base

_tooling · no §_
**Status: Open** — B1.33's plan review (#138, D-25 follow-up): the review-gate block of `scripts/hook-smoke.sh` calls the
tree clean when `git diff --quiet HEAD` holds and nothing is untracked, but `require-review.sh` diffs from
`review_base` (`git merge-base origin/main HEAD`, `.claude/hooks/review-lib.sh`); in a checkout where `origin/main`
exists and HEAD commits a `src/lib/todos.ts` change on top of it (the shape of CI `guards`' `fetch-depth: 0` checkout of
a feature PR), hook-smoke exits 1 with `FAIL require-review.sh spoke on a clean tree`; a depth-1 checkout (CI `test`)
passes, which is why #138 runs it in `test`

- **Spec:** none — tooling (`scripts/hook-smoke.sh` review-gate block); no `src/` change, no section
- **Test:** `scripts/hook-smoke.sh` in a clone whose HEAD commits a `src/` change on top of `origin/main` — red because:
  exit 1 with that FAIL line today; expected `hook-smoke: N probes OK`
- **Acceptance:** the probe expects silence only when the gate's own base (`review_change_exists`) finds no change, and
  otherwise expects the block for an unrecorded fingerprint; hook-smoke prints OK on a depth-1 and on a full checkout of
  a branch with a committed `src/` change; every S, C, L probe keeps its verdict
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.36/`

### B1.37 · hook-smoke's check-plan-scope probes ignore an exported HEAD_SHA and BASE_SHA

_tooling · no §_
**Status: Open** — B1.33's plan (#138, D-25 follow-up): `cps` in `scripts/hook-smoke.sh` runs `check-plan-scope.sh`
under `env -u GITHUB_HEAD_REF -u GITHUB_BASE_REF` only, and `check-plan-scope.sh` reads `head="${HEAD_SHA:-HEAD}"`;
with `HEAD_SHA` and `BASE_SHA` exported as CI `guards` exports them, the fixture repos get the PR's sha: 18 FAIL
(C1–C4, C6, C7 and L4–L6 in each of 4 layouts, all `exit 128`), so hook-smoke cannot run in `guards` or in a shell that
exported them

- **Spec:** none — tooling (`scripts/hook-smoke.sh` `cps`); no `src/` change, no section
- **Test:** `HEAD_SHA=$(git rev-parse HEAD) BASE_SHA=$(git rev-parse HEAD) scripts/hook-smoke.sh` — red because: exit 1,
  18 FAIL today; expected `hook-smoke: N probes OK`
- **Acceptance:** every probe that runs `check-plan-scope.sh` on a fixture repo unsets `HEAD_SHA` and `BASE_SHA` as
  well; the Test command prints OK; every S, C, L probe keeps its verdict
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.37/`

### B1.38 · pr-step accepts the ci type that commit-msg accepts

_tooling · no §_
**Status: Open** — B1.33 (#138, D-25 follow-up): `scripts/pr-step.sh draft "ci(scripts): B1.33 CI runs hook-smoke"`
exits 3 with `title must read '<type>(<pkg>): B1.33 <summary>[ (§<n>)]'`: `scripts/pr-step.sh:44` allows
`feat|fix|chore|test|docs`, while the `lefthook.yml` commit-msg job accepts `ci` (and build, perf, refactor, style,
revert), so a CI card's squash title cannot carry its commit's type; #138 merged as `chore(scripts)`

- **Spec:** none — tooling (`scripts/pr-step.sh` title rule, `scripts/pr-step-smoke.sh`); no `src/` change, no section
- **Test:** a new probe in `scripts/pr-step-smoke.sh` — red because: `draft "ci(scripts): B9.1 x"` exits 3 today;
  expected 0
- **Acceptance:** `draft` accepts a `ci(<pkg>)` title (the plan states whether the whole commit-msg type list follows);
  the branch-name rule and R1–R14 keep their verdicts; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.38/`

### B1.39 · plan-deviations judges a merged PR's files by the guard's plan_lists rule

_tooling · no §_
**Status: Open** — B1.32 (#141) diff review, out of scope (D-25): `scripts/metrics/plan-deviations.sh:35` still
compares `"$f" == "$p" || "$f" == $p`, so with a plan row `src/app/[id]/page.tsx` a merged PR file
`src/app/i/page.tsx` counts as inside the plan, while `scripts/ci/check-plan-scope.sh` (`plan_lists`, #141) refuses
it; the bypass counter and the guard disagree

- **Spec:** none — tooling (`scripts/metrics/plan-deviations.sh`); no `src/` change, no section
- **Test:** a new probe in `scripts/metrics-smoke.sh` — red because: with a plan row `src/app/[id]/page.tsx` and a PR
  file `src/app/i/page.tsx`, plan-deviations prints `-` for that PR today; expected the file
- **Acceptance:** plan-deviations judges each PR file with `plan_lists` (`scripts/ci/lib.sh`); M1–M25 keep their
  verdicts
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.39/`

### B1.40 · next-task --check reads plan tokens by the plan_lists rule

_tooling · no §_
**Status: Open** — B1.32 (#141) plan and diff review, out of scope (D-25): `scripts/next-task.sh:134`
(`"$a" == "$t" || "$a" == $t || "$t" == $a`) still reads `[ ]`, `?` and a cross-segment `*` as glob syntax, so
plans listing `src/app/[id]/page.tsx` and `src/app/i/page.tsx` are reported as overlapping (a false overlap, on the
safe side), unlike `plan_lists` in the hook and the guard

- **Spec:** none — tooling (`scripts/next-task.sh` `--check`, protected); no `src/` change, no section
- **Test:** a new probe in `scripts/next-task-smoke.sh` — red because: two Doing plans listing `src/app/[id]/page.tsx`
  and `src/app/i/page.tsx` make `--check` exit 1 today; expected 0
- **Acceptance:** a token without `*` overlaps another only when `plan_lists` covers it; the plan states the rule for
  two tokens that both hold `*`; W1–W16 keep their verdicts; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.40/`

### B1.41 · Guides state the plan-token rule and name hook-smoke's L1–L15

_tooling · no §_
**Status: Open** — B1.32 (#141) review, out of scope (D-25): `.claude/agents/dev-lead.md:44` says "backticked repo
paths or globs" without the rule `plan_lists` applies since #141 (only `*` is a wildcard, within one segment; a last
segment `*` covers the directory below); the `scripts/CLAUDE.md` hook-smoke row names "`[ ]` rows L1–L6" while
`scripts/hook-smoke.sh` holds L1–L15; the `.claude/docs/hooks.md` plan-scope row says "a last segment `*`" where the
code needs the segment to be exactly `*`

- **Spec:** none — tooling (`.claude/agents/dev-lead.md`, `scripts/CLAUDE.md`, `.claude/docs/hooks.md`); no `src/`
  change, no section
- **Test:** `grep -c 'L1–L15' scripts/CLAUDE.md` — red because: 0 today; expected 1
- **Acceptance:** the dev-lead Files line states the token rule; the hook-smoke row names L1–L15; the hooks.md row
  says "exactly `*`"; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.41/`

### B1.42 · Spike: a headless dev-lead run keeps the hooks and limits

_tooling · no §_
**Status: Done** — 6561267 (#152), `backlog/work/B1.42/spike.md`: (a) proven — 7 PreToolUse inputs with `agent_type` dev-lead, `plan-scope.sh` and `guard-read.sh` from settings.json fired; (b) proven — the agent's frontmatter `path-guard.sh` blocked `spec/` (frontmatter hooks do fire for `--agent` in 2.1.309 `-p`); (c) proven — `error_max_turns` at `--max-turns 2`, `error_max_budget_usd` at USD 0.01 after USD 0.043 (one-turn overshoot); (d) proven — stream-json per run; 5 of 6 runs, USD 0.53 measured; no src/ change (vitest 202, e2e 43, mutation 93.40 % unchanged)

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** `backlog/work/B1.42/spike.md` records each run (command, exit code, log path, hook evidence) — red because: no headless run has been made
- **Acceptance:** on a throwaway worktree, with the `claude` binary bundled with the desktop app: (a) `settings.json` PreToolUse hooks fire under `claude -p --agent dev-lead` and receive `agent_type`; (b) `path-guard.sh` blocks a write outside the role's scope; (c) `--max-turns` and a budget limit stop the run; (d) the full JSON (stream) log is captured to a file. If (a) or (b) fails the card stops and reports before anything else; no change under `src/`, `.claude/` or `scripts/ci/`
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.42/` (plan, review: plan review 2 rounds + plan round 3, lead rounds 1; diff review 3 of 3 passes, 7 + 1 findings fixed, 1 out of scope → B1.47; spike)

### B1.43 · Agent-task issue template and an eligibility check on the label

_tooling · no §_
**Status: Done** — c2bb060 (#155), `scripts/agent/eligible-smoke.sh` 9 probes OK (E1–E9, also under /bin/bash 3.2), 16 of 16 mutants of `eligible.sh` killed; issue form check OK (4 required fields, no label); live read-only `eligible.sh 1` → exit 1 not labeled; no src/ change (vitest 202 unchanged)

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** `scripts/agent/eligible-smoke.sh` (new) — red because: `scripts/agent/eligible.sh` does not exist
- **Acceptance:** `.github/ISSUE_TEMPLATE/agent-task.yml` asks for the card id, spec section or change, acceptance and out of scope; `scripts/agent/eligible.sh <issue>` exits 0 only when the `agent-ready` label's most recent `labeled` event comes from an actor whose repository permission is write, maintain or admin, and 1 otherwise (with the reason); probes cover a read-only actor, a removed and re-added label and a missing label; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.42~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.43/` (plan, review: plan review 2 rounds, lead rounds 1; diff review 2 of 3 passes, 2 findings fixed; follow-ups B1.48, B1.49)

### B1.44 · Runner: poll agent-ready issues and run dev-lead headless in a sandbox

_tooling · no §_
**Status: Done** — d2c7789 (#163), tier-smoke 9/9 and run-smoke 14/14 (bash 3.2), hook-smoke 476, vitest 202; live: --check-binary verified 2.1.309, run.sh on #166 reached the plan gate (9 turns, USD 0.496); no src/, mutation 93.40 unchanged

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** `scripts/agent/run-smoke.sh` and `scripts/agent/tier-smoke.sh` (new) — red because: `run.sh` and `tier.sh` do not exist
- **Acceptance:** `scripts/agent/tier.sh <plan.md>` prints high, medium or low by D-28; `scripts/agent/run.sh` makes a worktree, runs `claude -p --agent dev-lead` with turn and budget limits and one retry, logs to `~/.level-up-lab/runs/`, comments on the issue when it stops at a gate; the devcontainer whose firewall allows only GitHub, the npm registry and Anthropic moved to B1.58, the launchd job that polls every 15 min to B1.59 (the lead's decision 1 at this card's plan gate); at most 3 open agent PRs; the PR carries `config-change-approved` (D-19); from B1.42's spike (`work/B1.42/spike.md`, "What the runner (B1.44) must do differently"): before a run, `claude auth status --json` must report `loggedIn true`, else the run stops with a clear message (the desktop app's login never reaches a child `claude`); one log per run, `~/.level-up-lab/runs/<issue>/<UTC timestamp>-<pid>.jsonl` (+ `.err`, `.exit`), never shared, and one run per issue at a time (a per-issue lock); `--max-budget-usd` set one turn below what a run may spend (the limit is checked after a turn); the outcome read from the stream's last line, `is_error` first, then `subtype` (`error_max_turns`, `error_max_budget_usd`), never the exit code alone; `--model` pinned (`model: inherit` resolves to the login's default); the tool set given by `--tools` and permissions by `--permission-mode dontAsk` with narrow allow rules (`--allowedTools` only adds to `settings.json`'s allow list, so `Bash(scripts/pr-step.sh *)` stays live), the prompt on stdin, and the run stops when the `init` line's `tools` holds a tool outside the set given plus Grep and Glob (which `--tools` adds); user-level settings, plugins and hooks kept out of the run (`--setting-sources project,local` or a dedicated config, shown by no user-level hook event in the stream), or the reason they stay written in the plan; the binary named per host with its `--version` in the log: the macOS app build or a pinned standalone install on the host, the Linux build (`claude-code-vm`) in the devcontainer, verified there (B1.58); before a new `claude` version is trusted, one smoke run shows `dev-lead`'s frontmatter hooks fire under `-p --agent dev-lead`
- **Tier:** quick · **Depends on:** ~~B1.43~~, ~~B1.45~~, ~~B1.46~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.44/` (plan, review: plan review 2 rounds + plan round 3, lead rounds 2; diff review 3 of 3 passes, 3 + 3 findings fixed, 1 stated in the PR; 6 live runs, USD 0.649; follow-ups B1.60, B1.61)

### B1.45 · Evidence section in the PR and a daily feature map

_tooling · no §_
**Status: Done** — a1f7865 (#154), feature-map-smoke 20 probes OK (bash 3.2.57; 16 OK on bash 5.2.15 before review), vitest 202, e2e 43, mutation 93.40 % (unchanged, no src/); posting to the board by the lead's ruling A is follow-up B1.51

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** `scripts/agent/feature-map-smoke.sh` (new) — red because: `scripts/agent/feature-map.sh` does not exist
- **Acceptance:** the PR template gains an Evidence section (AC met N/N, tier, plan deviations, Playwright trace link); `scripts/agent/feature-map.sh` prints a daily table of agent cards, riskiest first, and posts it to the agent board; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.42~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.45/`

### B1.46 · Layer rules checked in CI with dependency-cruiser

_tooling · no §_
**Status: Done** — 400f105 (#156), scripts/ci/check-layers.sh 0 violations on the merged tree (80 modules/191 deps, 75/139), CI step 2 s in the required lint job; backlog/work/B1.46/probe.sh 14/14 forbidden imports caught and the type-only control passes (1/14 at origin/main before); lockfile +178/-0; no src/ change (vitest 202, e2e 43, mutation 93.40 unchanged)

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** a CI step running `depcruise` — red because: a probe import of `@/lib/prisma` from `src/components/` passes CI today
- **Acceptance:** `dependency-cruiser` added as a dev dependency (lead's approval with the autonomous-delivery plan) with rules for the layers in `CLAUDE.md` "Architecture in one pass"; a CI job fails on a violation; today's tree has none; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.42~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.46/` (plan, probe.sh, review: plan review 2 rounds, lead rounds 1; diff review 1 of 3 passes, 0 findings; follow-up B1.50)

### B1.47 · B1.44's acceptance takes the B1.42 spike findings

_tooling · no §_
**Status: Done** — e37509c (#162), B1.44's Acceptance carries spike findings 1–8: 12/12 grep patterns 0 → 1 over its card, check-backlog OK; no code, no mutation

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** `grep -c` over the B1.44 card for `auth status`, `is_error`, a per-run log name and a per-issue lock — red because: B1.44's Acceptance holds none of them
- **Acceptance:** B1.44's Acceptance adds: an `auth status` check before a run; one log file per run and one run per issue at a time; budget set one turn below the spend limit; the outcome read from `is_error` then `subtype`; `--model` pinned; `init.tools` checked; user settings kept out of the run (or the reason they stay); the binary named per host (macOS app build on the host, Linux build in the devcontainer, verified there). Card text only, through the lead's review; no script change
- **Tier:** 0 · **Depends on:** ~~B1.42~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.47/` (plan, review: plan review 2 rounds + plan round 3, lead rounds 1; diff review 1 of 3 passes, 0 findings)

### B1.48 · CI runs the agent-ready eligibility probes

_tooling · no §_
**Status: Open** — `scripts/agent/eligible-smoke.sh` (B1.43, #155) runs only by hand: `grep -c eligible-smoke .github/workflows/ci.yml` → 0, while `scripts/hook-smoke.sh` has its own step (`.github/workflows/ci.yml:51`); B1.43 left `ci.yml` to B1.46 in the same batch

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** the PR's `ci` run shows the step "9 probes OK" — red because: no CI step runs `scripts/agent/eligible-smoke.sh`
- **Acceptance:** a `test`-job step runs `scripts/agent/eligible-smoke.sh` (needs `jq`, present on the runner image) and fails the job on a failed probe; a deliberately broken copy of `eligible.sh` on a throwaway branch turns the step red; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.43~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.48/`

### B1.49 · Live check of the eligibility rule on a labeled issue

_tooling · no §_
**Status: Done** — 9b16008 (#168); `work/B1.49/live.md` on throwaway issue #169: add/remove/re-add exit 0/1/0, event order held across 3 one-event pages, label delete recorded (safe); label rename fails open (REST events keep the old name) → B1.63; closed issue still labeled exits 0 → B1.64; read-only-author clause not run (no second account); no tests (tooling, no code)

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** `backlog/work/B1.49/live.md` records each command, its exit code and output — red because: no labeled issue has been checked
- **Acceptance:** on a throwaway issue filed by the lead: `eligible.sh` exits 0 after the lead adds `agent-ready`, 1 after removing it, 0 after re-adding it; on an issue filed by a read-only account it exits 1 (author), when the lead has such an account; the events of a label renamed and of a label deleted are recorded; any difference from the rule becomes a fix card. Read-only for the agent: the lead files, labels and closes the issues
- **Tier:** quick · **Depends on:** ~~B1.43~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.49/` (plan, live, review: plan review 2 rounds, lead rounds 1; diff review 1 of 3 passes, 0 findings; follow-ups B1.63, B1.64)

### B1.50 · The client layer rule also stops a component reaching @prisma/client

_tooling · no §_
**Status: Open** — `.dependency-cruiser-client.mjs` (B1.46, #156) targets only `^src/lib/prisma\.ts$` and `node_modules/server-only/`: on 400f105 a `src/lib/probe-db.ts` that imports `@prisma/client` directly, imported by a `src/components/probe.tsx`, passes both cruises of `scripts/ci/check-layers.sh` (82 modules, 193 deps; 77, 141). Today only `src/lib/prisma.ts` imports `@prisma/client` (`backlog/work/B1.46/review.md`, "Diff review (round 1)", observation 3)

- **Spec:** none — tooling (D-27, D-28); no `src/` change, no section
- **Test:** a P16 in `backlog/work/B1.46/probe.sh` style (that probe pair) — red because: `check-layers.sh` exits 0 on it
- **Acceptance:** `components-reach-db-only-through-actions` also targets `node_modules/@prisma/client/` (and `.prisma/client`); the probe pair above fails `check-layers.sh` naming the rule; today's tree still has 0 violations; the type-only control still passes; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.46~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.50/`

### B1.51 · The daily feature map reaches the agent board and its PRs carry a tier

_tooling · no §_
**Status: Open** — `scripts/agent/feature-map.sh` (B1.45, #154) only prints (the lead's ruling A at B1.45's plan gate): nothing runs it daily or publishes it to the agent board (a claude.ai artifact; a headless run has no artifact tool), nothing writes the Evidence `tier:` line it shows (`grep -rn "tier:" scripts/ .claude/` outside `feature-map*` → no output), and unlike `scripts/agent/eligible.sh` it leaves `GH_REPO`/`GH_HOST` set (`backlog/work/B1.45/review.md`, pass 3 note 2)

- **Spec:** none — tooling (D-27, D-28); no `src/` change, no section
- **Test:** `scripts/agent/feature-map-smoke.sh` gains a probe with `GH_REPO` pointing elsewhere — red because: the script honours it
- **Acceptance:** the runner (B1.44) writes `- tier: <tier.sh word>` into each agent PR's Evidence; an attended orchestrator session runs `feature-map.sh` once a day and publishes the table to the agent board (how it is triggered is written down); `feature-map.sh` unsets `GH_REPO` and `GH_HOST`; the PR carries `config-change-approved` when it touches a protected path (D-19)
- **Tier:** quick · **Depends on:** ~~B1.44~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.51/`

### B1.52 · dev-lead fills the PR Evidence section after CI is green

_tooling · no §_
**Status: Open** — the PR template's `## Evidence` (B1.45, #154) has four lines that `scripts/agent/feature-map.sh` reads, but `.claude/agents/dev-lead.md` Loop 5 writes Item, Plan, Map delta and Review only and Loop 9 fills Map delta and Review (`grep -c Evidence .claude/agents/dev-lead.md` → 0), so an agent PR shows "AC met ?" or the template placeholder in the map

- **Spec:** none — tooling (D-27, D-28); no `src/` change, no section
- **Test:** `grep -c Evidence .claude/agents/dev-lead.md` — red because: it prints 0
- **Acceptance:** `dev-lead.md` Loop 5 writes the Evidence section from the template, and Loop 9 fills `AC met` (green / total criteria, a tooling card counting its Acceptance clauses), `plan deviations` (files outside the approved Files table, each with why) and `trace` (the e2e job's `playwright-report` artifact URL, or `n/a`) after CI is green and before the PR is marked ready; the PR carries `config-change-approved` (D-19, `.claude/agents/`)
- **Tier:** quick · **Depends on:** ~~B1.45~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.52/`

### B1.53 · CI runs the feature-map probes

_tooling · no §_
**Status: Open** — `scripts/agent/feature-map-smoke.sh` (B1.45, #154) runs only by hand: `grep -c feature-map .github/workflows/ci.yml` → 0; B1.45 left `ci.yml` to B1.46 in the same batch

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** the PR's `ci` run shows the step "feature-map-smoke: 20 probes OK" — red because: no CI step runs it
- **Acceptance:** a `test`-job step runs `scripts/agent/feature-map-smoke.sh` and fails the job on a failed probe (next to B1.48's eligibility step if that lands first); a deliberately broken copy of `feature-map.sh` on a throwaway branch turns the step red; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.45~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.53/`

### B1.54 · The feature map reads the issue form's card field, warns when it truncates, and folds before it trims

_tooling · no §_
**Status: Open** — `scripts/agent/feature-map.sh` (B1.45, #154) takes the first `B<e>.<n>` in an issue title (`:67`), so a title "Follow-up to B1.42 runner" filed for B1.47 gets B1.42's row although `.github/ISSUE_TEMPLATE/agent-task.yml:13` has a required `card` field; both `gh` lists stop at `--limit 100` (`:29`, `:64`) without a warning; and `:34` trims before it folds control characters, so `- AC met: <SOH><ESC>` prints two blanks instead of `?` (`backlog/work/B1.45/review.md`, pass 1 c1 and c3, pass 3 finding 1)

- **Spec:** none — tooling (D-27, D-28); no `src/` change, no section
- **Test:** three new probes in `scripts/agent/feature-map-smoke.sh` — red because: the title's first id wins, a list of exactly 100 gives no warning, and a control-only value is not `?`
- **Acceptance:** the card id comes from the form's card answer when present, else the title; a list that returns exactly the limit prints a warning on stderr; control characters are folded before trimming, so a value of only control characters prints `?`; every existing probe still passes
- **Tier:** quick · **Depends on:** ~~B1.45~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.54/`

### B1.55 · dev-lead carries an agent-ready card past a reviewed low or medium plan

_tooling · no §_
**Status: Done** — d66fccd (#171); live: run 4 on #184 (B1.66) inside the runner container took the D-27 path — reviewer's approval, `tier.sh` low, `eligible.sh 184 B1.66` exit 0 — and committed `Plan approved by: reviewer (D-27, tier low, issue #184)` itself (e7e9dd0, on PR #200; `work/B1.65/live.md`), which check-plan-scope accepted in #200's CI; 5 of 5. hook-smoke 511, eligible-smoke 11, metrics-smoke 27 on bash 3.2 and 5.2 (red bc11ca9: 18 + 2 + 2 FAIL; d4b1b00: 1 FAIL); vitest 202, playwright 43; no src/ change, mutation 93.40

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** `grep -n agent-ready .claude/agents/dev-lead.md .claude/skills/work-next/SKILL.md` and new probes in `scripts/hook-smoke.sh` — red because: no match, and a plan approved by the reviewer under D-27 is refused by `plan-scope.sh`
- **Acceptance:** in a run started for an `agent-ready` issue (the runner names it), `dev-lead` takes the reviewer's approval, computes the tier with `scripts/agent/tier.sh` and, for low or medium, commits the approval itself (`docs(backlog): <card> plan approved`, a `Plan approved by: reviewer (D-27, tier <t>, issue #<n>)` line) and continues; for high it stops at the gate as today; interactive sessions keep the lead's gate; `plan-scope.sh`, `check-plan-scope.sh`, `plan-files.sh` and the metrics scripts accept the D-27 approval and nothing looser (a probe each); the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.44~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.55/`

### B1.56 · A high-tier gate stop resumes when the lead approves on the issue

_tooling · no §_
**Status: Open** — at a high-tier plan the runner (B1.44) comments on the issue and stops (D-27); nothing turns the lead's approval on the issue back into a run, so every high-tier card would need an interactive session

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** new probes in `scripts/agent/run-smoke.sh` — red because: a gate-stopped issue with a later `approve` comment from a collaborator with write access is not resumed
- **Acceptance:** the lead approves by an issue comment reading exactly `approve` from an actor with write access (the permission rule of `scripts/agent/eligible.sh`), posted after the runner's gate comment; the next poll records the approval on the card's branch (`docs(backlog): <card> plan approved`, the comment's URL as evidence) and resumes the run in the same worktree; a comment by anyone else, or before the gate, is ignored and reported; the stop counts as expected for D-29; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.44~~, B1.55 · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.56/`

### B1.57 · Scripts measure unattended runs and PRs merged with no rework

_tooling · no §_
**Status: Done** — fee6a51 (#181), metrics-smoke 41 ok (M30-M43), githooks-smoke 9 ok (G7-G9), hook-smoke 511; mutation n/a (no src/), 93.40 unchanged

- **Spec:** none — tooling (D-27, D-28, D-29); no `src/` change, no section
- **Test:** new probes in `scripts/metrics-smoke.sh` — red because: `scripts/metrics/unattended.sh` and `scripts/metrics/no-rework.sh` do not exist
- **Acceptance:** `scripts/metrics/unattended.sh [<issue>…]` prints per `agent-ready` issue the label time, the ready time, the human messages in between (issue and PR comments and reviews, the approve comment of an expected gate excepted) and the share; `scripts/metrics/no-rework.sh [<pr>…]` prints per agent PR the commits after ready not made by a run and the lead's change requests, and the share; every commit a run makes is told apart from a human's by a mark the runner adds (for example an `Agent-Run:` trailer), with a probe; `docs/metrics.md` gains the two rows with how to re-measure; the PR carries `config-change-approved` (D-19) if it touches protected paths
- **Tier:** quick · **Depends on:** ~~B1.44~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.57/`

### B1.58 · The runner's devcontainer: a firewall that allows only GitHub, npm and Anthropic, and the Linux claude build

_tooling · no §_
**Status: Done** — b5ce00d (#170), run-smoke 15/15, tier-smoke 9/9, sandbox-probe 7/7 inside the container twice, --check-binary verified 2.1.303; mutation n/a (no src/)

- **Spec:** none — tooling (D-26, D-27); no `src/` change, no section
- **Test:** a probe script run inside the container (new) — red because: from the container today `curl` reaches any host, and `claude --version` is not found
- **Acceptance:** the devcontainer applies an allow-list firewall at start (GitHub, the npm registry, Anthropic; everything else refused, probed both ways); a pinned Linux `claude` build is installed and `scripts/agent/run.sh --check-binary` passes inside; the lead's own login is made inside the container and no credential is baked into the image or the repository; `run.sh` may drop `--permission-mode dontAsk` for `bypassPermissions` only when it detects this firewalled container, never on the host (a probe on the host proves it refuses)
- **Tier:** quick · **Depends on:** ~~B1.44~~ · **Owner:** Lead · **Size:** M [estimate]
- **Work:** `work/B1.58/` (plan review 2 rounds + round 3; diff review 4 passes, 3 + 1 + 0 + 3 findings fixed; 3 live `--check-binary` runs inside, about USD 0.08 each: workspace trust, jq 1.6, verified; follow-ups B1.62, B1.65)

### B1.59 · A launchd job runs the runner's poll every 15 minutes, inside the sandbox

_tooling · no §_
**Status: Open** — B1.44's Acceptance named a launchd job that polls every 15 min; the lead's decision 1 at B1.44's plan gate (`work/B1.44/plan.md`) moved it here, after B1.58, so that no unattended run happens outside the firewalled container. No plist and no installer exist (`git ls-files '*.plist'` → none); until this lands the lead starts `scripts/agent/run.sh` by hand

- **Spec:** none — tooling (D-26, D-27); no `src/` change, no section
- **Test:** `scripts/agent/launchd-smoke.sh` (new) — red because: the plist and its install script do not exist
- **Acceptance:** a LaunchAgent plist (`StartInterval` 900) and an install / uninstall script the lead runs by hand; each tick runs `scripts/agent/run.sh --poll` inside B1.58's container, never on the host; a tick never overlaps the previous one; output goes to `~/.level-up-lab/runs/poll.log`; `plutil -lint` clean
- **Tier:** quick · **Depends on:** ~~B1.44~~, ~~B1.58~~, ~~B1.62~~ (the lead, 2026-11-03: a full run inside the container needs B1.62's engines and browser) · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.59/`

### B1.60 · CI runs the runner and tier probes, under bash 5 as well

_tooling · no §_
**Status: Open** — `scripts/agent/run-smoke.sh` (R1–R14) and `scripts/agent/tier-smoke.sh` (T1–T9) landed with B1.44 (#163), but no CI job runs them (`grep -c 'run-smoke\|tier-smoke' .github/workflows/ci.yml` → 0), and the lead's host has only `/bin/bash` 3.2, so B1.44's "bash 5" lines were never run (`backlog/work/B1.44/review.md`, pass 3)

- **Spec:** none — tooling (D-19); no `src/` change, no section
- **Test:** a CI step running both smokes — red because: no step names them
- **Acceptance:** the `guards` (or `test`) job runs `scripts/agent/run-smoke.sh` and `scripts/agent/tier-smoke.sh` under the CI image's bash 5 with `jq` present; both print their probe count; a failing probe fails the job; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.44~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.60/`

### B1.61 · The runner's deny list spares commit messages, and TERM ends the tools a run started

_tooling · no §_
**Status: Open** — B1.44's diff review pass 3 (`backlog/work/B1.44/review.md`): the deny rule `Bash(git * -c *)` in `scripts/agent/run.sh` also matches `git commit -m "… -c …"`, so a run cannot commit a message holding `-c`; and under `--poll` run.sh sends TERM to the claude pid and exits without waiting, so whether the process trees a run's tools start (`pnpm test`, `pnpm build`) end with it is unverified (the smoke's shim starts no children)

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** new probes in `scripts/agent/run-smoke.sh` — red because: the deny list holds `Bash(git * -c *)`, and no probe gives the shim a child process to outlive a TERM
- **Acceptance:** the deny list blocks `git -c <k>=<v> …` and `git -C <dir> -c …` without blocking a commit message that contains `-c`; a TERM to run.sh in `<issue>` and `--poll` mode leaves no process the run started (probed with a shim that starts a child); the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.44~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.61/`

### B1.63 · The eligibility check matches the agent-ready label by its node id, not its name

_tooling · no §_
**Status: Done** — 58ded5d (#179, with B1.64); eligible-smoke 14 probes OK on bash 5 and 3.2 (red 27f01a0: 7 of 14 FAIL; E12 the rename sequence exited 0), hook-smoke 511 OK (red: S16 low, S16 medium, C9, S28 FAIL); live read-only: REST node_id = GraphQL label id, the script's query with first: 1 and first: 100 on #169 gives the same 6 rows; reviewer mutants all killed but 2 equivalent; mutation 93.40 (unchanged, no src/); the accepted path end to end on a live open agent-ready issue and CI's gh 2.23 are not run (B1.65, B1.67)

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** new probes in `scripts/agent/eligible-smoke.sh` — red because: the script filters events by name, so a fixture whose newest `agent-ready`-named event belongs to another label node exits 0
- **Acceptance:** `eligible.sh` reads the issue's labeled and unlabeled events with their label node ids and decides on the newest event whose id is the id of the `agent-ready` label the issue carries now; the rename sequence above exits 1 (the labeler of `y` has no write), a label deleted and re-created needs a new `labeled` event, and events across pages keep their order; the PR carries `config-change-approved` (D-19, `scripts/agent/` is protected)
- **Tier:** quick · **Depends on:** ~~B1.43~~, ~~B1.55~~ (both change `eligible.sh`; B1.55's change merged in #171) · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.63/` (plan, review, pr-body; one plan and one PR with B1.64, the lead's choice: plan review 2 rounds, lead rounds 1; diff review 1 of 3 passes, 0 findings; follow-up B1.67)

### B1.64 · The eligibility check refuses a closed issue, with or without a card id

_tooling · no §_
**Status: Done** — 58ded5d (#179, with B1.63); eligible-smoke E11 (red 27f01a0: a closed issue without <card> exited 0); live: eligible.sh 169 exits 1 'eligible: #169 is closed'

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** a new probe in `scripts/agent/eligible-smoke.sh` — red because: a closed issue with a valid `agent-ready` history and no `<card>` argument exits 0
- **Acceptance:** `eligible.sh <issue>` exits 1 with `eligible: #<n> is closed` on a closed issue whether or not `<card>` is given, so `run.sh <issue>` refuses it; the PR carries `config-change-approved` (D-19, `scripts/agent/` is protected)
- **Tier:** quick · **Depends on:** ~~B1.43~~, ~~B1.55~~ (both change `eligible.sh`; B1.55's change merged in #171) · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.63/` (planned, built and reviewed with B1.63 in one PR, #179)

### B1.65 · The runner's prompt lets a run pass a reviewed low or medium plan (D-27)

_tooling · no §_
**Status: Done** — bc6b11a (#180); live runs on #184 (B1.66) inside the runner container: run 4 committed `Plan approved by: reviewer (D-27, tier low, issue #184)` (e7e9dd0, A4) and run 5 opened draft PR #200 and reached `ready` (A5), after B1.62, B1.69, B1.74 and B1.76 closed the gaps runs 1–4 found (`work/B1.65/live.md`); 7 of 7. run-smoke 16 (red f35f449: 1 FAIL, R16), tier-smoke 9 on bash 3.2; vitest 202, playwright 43; no src/ change, mutation 93.40

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** a new probe in `scripts/agent/run-smoke.sh` — red because: the prompt the `claude` shim receives still says "At the plan gate print the gate line and stop"
- **Acceptance:** the run's prompt tells dev-lead to follow Loop 5's D-27 path (a reviewed low or medium plan of the issue it names proceeds; a high-tier plan or a refusal prints the gate line and stops) and the header says the same; run-smoke asserts the exact prompt; one live run on a low-tier test card passes the gate with the D-27 field (`docs(backlog): <card> plan approved`) and reaches a draft PR; B1.55's card moves from Partial to Done; the PR carries `config-change-approved` (D-19, `scripts/agent/` is protected)
- **Tier:** quick · **Depends on:** ~~B1.55~~ (its code merged in #171; the card stays Partial only for B1.65), ~~B1.58~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.65/` (plan review 2 rounds, lead rounds 1; diff review 3 passes: 0 + 1 + 3 text findings fixed; 5 live runs inside the runner container: 1–2 before the gate (16 turns, USD 0.471), 3 at the review commit, 4 past the gate at the push, 5 to a ready PR: `live.md`)

### B1.62 · The runner's image carries the Prisma engines and Playwright's browser for a full run inside

_tooling · no §_
**Status: Done** — 857c054 (#186); sandbox-probe S8–S10 new: red on the host 9 of 10 FAILED and in the B1.58 image 3 of 10 FAILED (851dc18), green 10 probes OK in the new image (2.77 GB arm64), again after stop and up --wait; inside the firewalled runner with init-firewall.sh unchanged: scripts/worktree.sh exit 0 with migrations applied, pnpm test 202, pnpm test:e2e 43; bump drill (lockfile playwright and engines hash moved, --network none): S8 and S9 FAIL; the lead's own container run 2026-11-03 done; no mutation target (tooling, CI mutation green)

- **Spec:** none — tooling (D-26, D-27); no `src/` change, no section
- **Test:** new probes in `scripts/agent/sandbox-probe.sh` — red because: the image sets no `PRISMA_*` engine paths, holds no Playwright or browser and runs no Postgres, so S8–S10 FAIL (corrected at closing: `@prisma/engines`' postinstall fails silently, so inside the container `pnpm install` and `worktree.sh` exit 0 without engines and the failure shows only at `pnpm db:deploy`, `work/B1.62/advice.md`)
- **Acceptance:** the runner image (`.devcontainer/runner/Dockerfile`) holds the Prisma engines for the lockfile's Prisma version and Playwright's chromium with its system libraries, wired through the engine and browser path variables, so `scripts/worktree.sh <branch>` and `pnpm test:e2e` succeed inside with the allow list unchanged; a Prisma or Playwright bump that the image does not match fails a probe instead of reaching the network; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.58~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.62/` (advice with a throwaway spike; plan review 2 rounds, 5 reasons then approved; lead 1 round, decisions as proposed: Postgres 17 in the image as uid node on loopback, PGDG, full chromium, ARG pins; diff review 1 pass, 2 findings fixed; #185 closed for #186 after a `(red)` marker on the probe commit failed `guards`, `docs/mistake-log.md`; follow-ups not filed: `init-firewall.sh`'s unauthenticated `api.github.com/meta` meets GitHub's 60/h limit, `worktree.sh` hides a missing engine, `scripts/CLAUDE.md` still says S1–S7)

### B1.66 · A plan for how long the runner keeps its run logs

_tooling · no §_
**Status: Open** — `scripts/agent/run.sh:15` writes one `<UTC timestamp>-<pid>.jsonl`, `.err` and `.exit` per run under `$RUNNER_RUNS/<issue>/` (default `~/.level-up-lab/runs/`), plus `stopped` and `verified-versions`, and nothing removes them (`grep -nE 'prune|retention|-mtime' scripts/agent/run.sh` → only the `--check-binary` probe worktree, line 192); no plan says how long they stay. Also the live test card of B1.65 (`work/B1.65/plan.md`, decision 3): a tier-0 plan an `agent-ready` run can carry past the gate under D-27

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** `scripts/agent/tier.sh backlog/work/B1.66/plan.md` prints `low` — red because: the plan does not exist
- **Acceptance:** `backlog/work/B1.66/plan.md` states what `runs/<issue>/` and `runs/check-binary/` hold today (from `run.sh`), proposes a retention rule (what is kept as evidence, for how long, who removes the rest) and names the card that would build it; its Files table lists only `backlog/work/B1.66/*`; no script change. Tier 0: the plan is the deliverable
- **Tier:** 0 · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.66/`

### B1.67 · CI's token proof runs the eligibility check's timeline query, and the scripts guide states its rules

_tooling · no §_
**Status: Open** — since B1.63 (#179) `scripts/agent/eligible.sh` reads label events through `gh api graphql --paginate -F owner='{owner}' -F repo='{repo}'`, but the CI step "The job token reads what eligible.sh reads" (`.github/workflows/ci.yml:155`) still calls `repos/{owner}/{repo}/issues/$PR/events`: nothing shows that the `guards` job token (`issues: read`) and Debian's gh 2.23 run that query and expand the `{owner}` placeholder in a `-F` field (`grep -c 'api graphql' .github/workflows/ci.yml` → 0). A failure there refuses the first runner-path PR (fail-closed). `scripts/CLAUDE.md:21-22` still says "probes E1–E9" and names neither the closed-issue nor the node-id rule (B1.57 held the file during B1.63)

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** the proof step on the card's own PR run — red because: it reads REST events, not the timeline (`grep -c 'api graphql' .github/workflows/ci.yml` → 0)
- **Acceptance:** the step runs `eligible.sh`'s own query string (same `-F` fields, `--paginate`, `--jq`) under the job token on a number GraphQL resolves as an issue (a PR number does not), and exits 0 on the card's PR; the `scripts/CLAUDE.md` rows for `agent/eligible.sh` and `agent/eligible-smoke.sh` name the open-issue and node-id rules and probes E1–E14; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.63~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.67/`

### B1.69 · The runner container keeps a git identity, and a probe proves it

_tooling · no §_
**Status: Done** — 0324d02 (#192), run-smoke 17 probes OK (R17 new; red 738a592 1 of 17 FAILED), sandbox-probe 11 probes OK in the runner container (S11 new; host 10 of 11 FAILED), 6/6 hand mutants caught, vitest 202, e2e 43, mutation 93.40 (no src/ change)

- **Spec:** none — tooling (D-27, D-29); no `src/` change, no section
- **Test:** a new probe in `scripts/agent/sandbox-probe.sh` — red because: no probe reads the container's git identity (`grep -c 'user.email' scripts/agent/sandbox-probe.sh` → 0)
- **Acceptance:** the runner's setup (`.devcontainer/runner/` README or script) sets a git identity once, in the `runner-runs` volume, so it survives a rebuild; the probe fails when `git config user.name` or `user.email` is empty inside the container and names the setup step; `run.sh` refuses to start a run without an identity, before any turn is spent; the identity the agent's commits carry is stated (the lead's own or a named bot) and the PR says which; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.58~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.69/` (advice, plan: review 2 rounds, lead approve 1; diff review 2 of 3 passes, 1 finding fixed in 772ad52); unfiled follow-ups: the compose header still checks out `chore/B1.62-runner-image-probes`, gone from origin, so a fresh setup stops there; S11's hint says "set it once" also when the cause is a clone-local override

### B1.70 · The runner firewall reads GitHub's ranges with a token, so a restart never hits the anonymous rate limit

_tooling · no §_
**Status: Open** — `.devcontainer/runner/init-firewall.sh:24` reads `https://api.github.com/meta` with an anonymous `curl`; the anonymous limit is 60 requests per hour per IP, shared with everything else on the lead's network, and B1.62's container checks hit it: the script dies with "cannot read api.github.com/meta" and, fail-closed, the runner never starts (B1.62 session report). An unattended batch that restarts the container then stops until the hour resets

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** a probe that runs `init-firewall.sh` against a stub `curl` answering 403 for an anonymous call and 200 with an `Authorization` header — red because: the script never sends one (`grep -c Authorization .devcontainer/runner/init-firewall.sh` → 0)
- **Acceptance:** the firewall service reads `/meta` with the gh token already in the `runner-gh` volume when one exists (never printed, never logged), falls back to anonymous otherwise; on a 403/429 it says "rate limited" with the reset time instead of the generic message; still fail-closed; `sandbox-probe.sh` stays green; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.58~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.70/`

### B1.71 · worktree.sh stops when the Prisma client was not generated

_tooling · no §_
**Status: Open** — in B1.65's live run 2 (`backlog/work/B1.65/live.md`) `scripts/worktree.sh` printed its `dir` line, so its `pnpm install` exited 0, yet `node_modules/.prisma/client` was never generated (the engines were unreachable); the first sign was the pre-commit `tsc` failing one step later. B1.62 bakes the engines into the image, but an engine/lockfile mismatch would repeat the silent gap

- **Spec:** none — tooling; no `src/` change, no section
- **Test:** a probe in `scripts/worktree-smoke.sh` with a `pnpm` shim that installs without generating the client — red because: `worktree.sh` exits 0 and prints its summary
- **Acceptance:** after `pnpm install`, `worktree.sh` checks the generated client exists and, when it does not, exits non-zero with one line naming the cause (engines unreachable or mismatched) and the fix (B1.62's Dockerfile ARG and a rebuild, or network); unchanged behavior when the client is there
- **Tier:** quick · **Depends on:** ~~B1.62~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.71/`

### B1.72 · The scripts guide lists sandbox probes S1–S10

_tooling · no §_
**Status: Open** — `scripts/CLAUDE.md:28` says `agent/sandbox-probe.sh` "probes S1–S7"; B1.62 (#186) added S8 (Prisma engines), S9 (Playwright) and S10 (Postgres), so the guide names three probes fewer than the script runs (`grep -c '^#   S10' scripts/agent/sandbox-probe.sh` → 1)

- **Spec:** none — docs; no section
- **Test:** none — a one-row guide fix (`.claude/rules/planning.md`: one-sentence diff)
- **Acceptance:** the row reads S1–S10 and names engines, browser and Postgres; nothing else changes
- **Tier:** quick · **Depends on:** ~~B1.62~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.72/`

### B1.73 · The runner's setup steps check out a branch that exists

_tooling · no §_
**Status: Open** — `.devcontainer/runner/docker-compose.yml:10` tells the lead to run `git checkout chore/B1.62-runner-image-probes` in a fresh clone; that branch was merged (#186) and is gone from origin (`git ls-remote --heads origin 'chore/B1.62*'` → empty), so a setup that follows the header from a new volume stops there with "pathspec … did not match", before B1.69's identity lines and the probe (B1.69 diff review pass 1)

- **Spec:** none — tooling; no `src/` change, no section
- **Test:** none — a one-line header comment fix (`.claude/rules/planning.md`: one-sentence diff); checked by following the header in a throwaway compose project to "11 probes OK"
- **Acceptance:** the header's setup steps name no branch that can disappear (the clone stays on `main`, or the line goes); every other step unchanged; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.69~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.73/`

### B1.74 · dev-lead commits a reviewer's review.md that Prettier rejects, formatted and unchanged

_tooling · no §_
**Status: Done** — 6e6f3d8 (#196), hook-smoke 522 probes OK (FR1–FR11 new; red 10aa7db FR1–FR8 FAIL, 324fcc7 FR9 FAIL), 17/17 hand mutants caught, run-smoke 17, vitest 202, e2e 43, mutation 93.40 (no src/ change); live proof pending run 4 on #184

- **Spec:** none — tooling (D-27); no `src/` change, no section
- **Test:** a probe that gives dev-lead's commit step an unformatted `review.md` — red because: dev-lead.md has no step that formats it (`grep -ci prettier .claude/agents/dev-lead.md` → 0)
- **Acceptance:** before committing a card's `review.md`, dev-lead runs `pnpm exec prettier --write` on that file only; the commit is formatting only (the letters and digits in order of the reviewer's copy and the formatted file are equal once every `N.` or `N)` before a space or line end is dropped; `git diff -w` was measured too strict, lead's option (ii) at B1.74's plan gate), otherwise dev-lead stops and reports; dev-lead still never edits `review.md` with Write or Edit; a run's `ALLOW` already holds `Bash(pnpm exec prettier *)`; the PR carries `config-change-approved` (D-19) (lead's choice A, 2026-11-03)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.74/` (advice; plan: review 2 rounds, cap, lead chose option (ii) at the gate; diff review 2 of 3 passes, 3 findings fixed in 324fcc7/0b6a49d, change after approval re-approved); unfiled follow-up: `format-after-edit.sh` runs Prettier from the parent checkout, where `.prettierignore` skips `.worktrees/` (plan decision 2; its id is not B1.75, which B1.66's run plan took)

### B1.76 · The PR wrapper keeps the runner container's git credential and identity

_tooling · no §_
**Status: Done** — a0e6138 (#199), sandbox-probe 12 probes OK in the rebuilt runner (S12 new; host red 894db58 11 of 12 FAILED), pr-step-smoke 15 ok (R15 new), hook-smoke 522, run-smoke 17, vitest 202, e2e 43, mutation 93.40 (no src/ change); live push pending run 5 on #184

- **Spec:** none — tooling (D-26, D-27); no `src/` change, no section
- **Test:** `scripts/agent/sandbox-probe.sh` S12 — red because: with every `GIT_CONFIG_*` cleared, as the wrapper does, git in the runner finds no credential helper for github.com (run 4)
- **Acceptance:** inside the runner container the wrapper's push reaches GitHub through GitHub's credential helper set at system scope by the image (root-owned); `scripts/pr-step.sh` unchanged, still clearing every `GIT_CONFIG_*` (R15); `draft`, `ready`, `open` use `gh`'s own login; S12 proves the wrapper's git sees the helper; the wrapper makes no commit, so it needs no identity; the PR carries `config-change-approved` (D-19) (lead's approval of B1.76's plan, 2026-11-03)
- **Tier:** quick · **Depends on:** ~~B1.69~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.76/` (advice: system-scope helper, the wrapper unchanged; plan: review 2 rounds, lead approve 1, card lines amended ca15cf3; diff review 1 of 3 passes, 1 finding fixed in 1ac7441); the lead rebuilt the runner (12 probes OK)

### B1.77 · guard-bash blocks commands that print a git or gh credential

_tooling · no §_
**Status: Open** — `.claude/hooks/guard-bash.sh` rule 4 blocks reads of secret files (`.env*`, keys, cloud credentials) but not commands that ask a credential helper or `gh` for a token and print it: `git credential fill`, `printf … | git credential fill`, `git credential-osxkeychain get`, `gh auth token` and `gh auth status --show-token` each exit 0 through the hook (probed 2026-11-04 with the hook's JSON input). B1.76's plan review found it when a reviewer's `git credential fill` on the lead's Mac pulled the real GitHub credential from the keychain (output discarded, never printed)

- **Spec:** none — tooling (invariant 7: secrets are never read or printed); no `src/` change, no section
- **Test:** probes in `scripts/hook-smoke.sh` for the five commands above (and a piped or `;`-joined form) — red because: guard-bash exits 0 on each
- **Acceptance:** guard-bash blocks every agent Bash call that runs `git credential fill|approve|reject`, any `git credential-<helper> get`, `gh auth token`, or `gh auth status` with `--show-token`/`-t`, in any segment, with one message naming the rule; scripts that need a credential stay unaffected (they run it inside the script, e.g. `sandbox-probe.sh` S12, B1.76, and git's own pushes); `hook-smoke.sh` gains the probes, and a negative probe proves `gh auth status` without the flag still passes; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.77/`

### B1.78 · dev-lead's write guard stops at dev-lead in a headless run, so the roles it dispatches can write

_tooling · no §_
**Status: Done** — cd7249c (#209): hook-smoke red 22 FAIL, green 581 probes OK (bash 3.2, 5.2), run-smoke 17, vitest 202, e2e 43, mutation 93.40 (no src/); live proof pending the #207 rerun

- **Spec:** none — tooling (D-27, D-29); no `src/` change, no section
- **Test:** a probe in `scripts/hook-smoke.sh` that feeds `path-guard.sh` (or the hook dev-lead's frontmatter runs) a `PreToolUse` input written by a subagent (reviewer on `backlog/work/<card>/review.md`, test-writer on a `*.test.ts`, code-writer on `src/`) in a headless dev-lead session — red because: the guard judges every caller by dev-lead's list
- **Acceptance:** in a headless `--agent dev-lead` run each dispatched role is held by its own guard only (reviewer writes its `review.md`; test-writer and code-writer write their paths), while dev-lead itself is still refused `review.md`, `src/`, `prisma/`, `e2e/` and tests; interactive sessions unchanged; hook-smoke covers both modes; the way the guard tells the caller apart is named in the plan and proved by a probe on the real hook input of Claude Code 2.1.303; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.74~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.78/` (probe, advice, plan: 3 review rounds, 2 lead rounds; diff review 3 of 3 passes, 4 probe gaps closed)

### B1.79 · build roles write files with Write/Edit, not Bash text, so guard-bash's secret rule stops refusing their code edits

_tooling · no §_
**Status: Done** — 768a882 (#222): hook-smoke red 6 FAIL, green 587, review pass 1 RP7-RP10, 591 probes OK; vitest 207, e2e 44, mutation 93.40 (no src/); guard-bash unchanged; measure pending the next E5 runs (secret-rule denials, 4 before)

- **Spec:** none — tooling (invariant 7: secrets are never read or printed; guard-bash unchanged); no `src/` change, no section
- **Test:** a `scripts/hook-smoke.sh` row per role file (`test-writer.md`, `code-writer.md`, `reviewer.md`, `dev-lead.md` under `.claude/agents/`) that the file states the rule "Files change through Write or Edit only (B1.79)" — red because: no role file holds it
- **Acceptance:** each of the four role prompts states the rule (create or change repository files with Write/Edit, never with a Bash heredoc, `python3 -c`, `sed -i` or `tee`; Bash runs commands and reads output) with its own exceptions kept (the reviewer's probes on a copy under `$TMPDIR`); `guard-bash.sh` unchanged and the 581 existing hook-smoke probes keep their verdicts; measure for later: guard-bash secret-rule denials per runner log (tool results holding `guard-bash.sh: reading secret files` in `~/.level-up-lab/runs/*/*.jsonl`), 4 in #207's rerun before, counted again on the next E5 runs; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.79/`

### B1.80 · The components guide says the search form is a client component once section 25 lands

_documentation · no §_
**Status: Open** — `src/components/CLAUDE.md:11` says "`todo-search-form.tsx` (§16) stays a Server Component … no state or events, so no `'use client'`"; section 25 (B5.3, D-31) adds a `/` key listener that makes it `'use client'`, and D-30 keeps package guides out of B5.3's plan, so the line goes stale when B5.3 merges

- **Spec:** none — documentation (`src/components/CLAUDE.md`); no `src/` code change, no section
- **Test:** `git grep -n "todo-search-form.tsx\` (§16) stays a Server Component" src/components/CLAUDE.md` — red because: 1 match today
- **Acceptance:** the `todo-search-form.tsx` line names §16, §21 and section 25 and says it is `'use client'` for section 25's `/` listener (events), as merged by B5.3; the Test command has no match; the heading's section list covers section 25 once its heading lands; `check-spec-sections.sh` stays OK
- **Tier:** 0 · **Depends on:** B5.3 · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.80/`

### B1.81 · guard-bash's secret-read rule lets any command through once it names `.env.example`

_tooling · no §_
**Status: Open** — `.claude/hooks/guard-bash.sh:106-107` skips rule 4 for the whole command when `ENV_EXAMPLE` (`\.env\.example`) matches anywhere in it, so a reader that also names a real dotenv file passes: replayed through the hook on 2026-11-05, `cat .env.example .env`, `cat .env .env.example` and `grep -h KEY .env.example .env.local` each exit 0 (`cp .env.example .env`, which reads only the example, exits 0 as it should). Found in B1.79's plan review

- **Spec:** none — tooling (invariant 7: secrets are never read or printed); no `src/` change, no section
- **Test:** probes in `scripts/hook-smoke.sh` expecting exit 2 for `cat .env.example .env`, `cat .env .env.example` and `grep -h KEY .env.example .env.local` — red because: guard-bash exits 0 on each
- **Acceptance:** a reader whose command names a dotenv file other than `.env.example` is refused even when `.env.example` is also named; `cat .env.example` and `cp .env.example .env` still pass; every existing probe in `hook-smoke.sh` keeps its verdict; the rule's message is unchanged; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.81/`

### B1.82 · run.sh counts merged agent branches as in flight and skips the next issue

_tooling · no §_
**Status: Done** — 0de8773 (#242), run-smoke R18 (red a332d16: R18 FAIL all 7 cases, 1 of 18; green 9b58695: 18 probes OK, bash 3.2), vitest 241, e2e 52, mutation 92.62 (no src/); plan review 2 rounds, diff review 1 pass

- **Spec:** none — tooling (D-26 runner, sequential cap); no `src/` change, no section
- **Test:** a probe in `scripts/hook-smoke.sh` (or the runner's own probe set) with three local `feat/B9.<n>-agent` branches already merged into the base and no open PR, expecting `in_flight` to report 0 and the issue to start — red because: `in_flight` reports 3 and `run.sh` prints `skip #<n>: 3 agent branches in flight`
- **Acceptance:** a local agent branch whose tip is an ancestor of `origin/main` (merged), or whose PR is merged or closed, is not counted; an unmerged local agent branch or an open agent PR still counts, so the cap of 3 holds; the skip message names the branches it counted; existing runner probes keep their verdicts; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.82/`

### B1.83 · unattended.sh takes the first ready_for_review, whoever made it

_tooling · no §_
**Status: Done** — 5ab5ff0 (#241), pr-step-smoke R7/R16 (red 14 ok 2 FAIL, green 16 ok), metrics-smoke M44-M49 (red 36 ok 9 FAIL, green 45, review pass 1 adds M48/M49, 47 ok); live: first wrapper ready on #241 at 06:13:02Z labeled pr-step-ready at 06:13:04Z; unattended columns 1-7 unchanged (7/8), touches 0; no-rework 6/6 unchanged; vitest 241, hook-smoke 601, no src/; plan review 2 rounds, diff review 2 passes

- **Spec:** none — tooling (D-29 metrics, runner); no `src/` change, no section
- **Test:** a fixture timeline for `unattended.sh` with ready_for_review at t1, convert_to_draft at t2 and the runner's ready at t3 — red because: the script reports ready = t1
- **Acceptance:** the runner's own ready is identifiable without reading the actor: the PR wrapper's `ready` step adds a label (e.g. `runner-ready`, created on first use) in the same step, and `unattended.sh` ends the window at the `ready_for_review` paired with that label, falling back to today's rule for PRs that predate it; a ready that is later undone is reported in a new `touches` column, not counted as a message; `no-rework.sh` keeps its verdicts on #211, #216, #221 and #229; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.83/`

### B1.84 · The reviewer's probes edit the worktree when `TMPDIR` is unset

_tooling · no §_
**Status: Done** — a0979ab (#243), hook-smoke RW1–RW125 (red 55 FAIL of 695; green 695; review passes 1–3 add RW95–RW125, each red first: 11, 11, 2 FAIL; 726 probes OK, the 601 earlier verdicts unchanged), vitest 241, e2e 52, mutation 92.62 (no src/); plan review 2 rounds (round 3 waived by the lead), diff review 3 passes (14 findings fixed), a command built to get past a text check out of reach (lead, 2026-11-06)

- **Spec:** none — tooling (invariant 8 review, the reviewer is read-only on code); no `src/` change, no section
- **Test:** a probe in `scripts/hook-smoke.sh`: a reviewer-role Bash call that runs `sed -i` (or `cp`, `>`, `tee`) on a path inside the worktree while `TMPDIR` is unset or points into the worktree — red because: no hook refuses it today
- **Acceptance:** a Bash write by the `reviewer` role is refused unless its target resolves under a `TMPDIR` that is set, non-empty and outside the worktree (or the runner sets `TMPDIR` for every run so the copy never lands in the tree); the refusal names the cause; the reviewer's reads, gate runs and `review.md` write (Write/Edit) keep working; existing hook-smoke probes keep their verdicts; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.84/`

### B1.85 · Card plans give the `docs(map)` step to dev-lead, whose hook refuses `spec/features-map.md`

_tooling · no §_
**Status: Done** — 0781145 (#252), held on the first E6 headless run (B6.1, #264): code-writer's own docs(map) 7775102 right after feat 6a60e13, touching spec/features-map.md only, no path-guard refusal, no mistake-log row. git grep T1-T6 (base 2f1ff88 red: T1 2 lines without code-writer, T2 0, T3 0, T4 4; after: T1 4/4 name code-writer, T2 2/2, T3 4, T4 0, T5 0, T6 0), hook-smoke 726, vitest 241, e2e 52, mutation 92.62 (no src/); plan review 2 rounds, diff review 2 passes

- **Spec:** none — tooling (the card loop in `dev-lead.md`, `/tdd-loop`); no `src/` change, no section
- **Test:** `git grep -n 'docs(map)' .claude/agents/dev-lead.md .claude/skills/tdd-loop/SKILL.md .claude/skills/work-next/SKILL.md` shows the `docs(map)` step assigned to `code-writer` (or a hook-smoke probe on the plan template) — red because: today it sits in dev-lead's loop with no role named
- **Acceptance:** the loop and the plan template name `code-writer` as the author of the `docs(map)` commit (its own commit after `feat`, as `backlog/CLAUDE.md` orders it); dev-lead's path list is unchanged; the next headless run's log shows no path-guard refusal on `spec/features-map.md`; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.85/`

### B1.86 · check-ac-coverage misses a test title written on the line after `it.each(…)(`

_tooling · no §_
**Status: Done** — 34787f8 (#239), hook-smoke A1–A10 (red 3 FAIL A1/A3/A4 of 599; green 599, review pass 1 adds A9/A10, 601 probes OK); old vs new guard identical on main, §28 covered=7 on B5.6's closing branch; vitest 241, e2e 52, mutation 92.62 (no src/); plan review 2 rounds, diff review 2 passes

- **Spec:** none — tooling (CI guard for invariant 2 and `.claude/rules/testing.md`); no `src/` change, no section
- **Test:** `scripts/ci/check-ac-coverage.sh` on a tree where §28's index row is ✅ (branch `docs/B5.6-done`) — red because: it exits 1 with `MISSING: AC-28.6`
- **Acceptance:** a title passed to `it.each(…)(` or `test.each(…)(` counts when the table spans lines, carries a generic type argument, or puts the title on the next line; a string `'AC-n.m:'` that is not the first argument of `it`/`test`/`it.each(…)`/`test.each(…)` still does not count; the guard reports §28 `covered=7` once §28 is ✅ and keeps every other section's count; bash 3.2-safe; the PR carries `config-change-approved` (D-19); B5.6's closing PR #237 goes green after merging `origin/main`
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.86/`

### B1.87 · Docs still describe unattended.sh and pr-step.sh as they were before B1.83

_tooling · no §_
**Status: Open** — B1.83 (#241, 5ab5ff0) changed `scripts/pr-step.sh ready` (it now labels the PR `pr-step-ready`)
and `scripts/metrics/unattended.sh` (window ends at the ready paired with that label; new `touches` column), but kept
its Files to the scripts and smokes. `docs/metrics.md:28` still says the window ends at "the PR's first
`ready_for_review`"; `scripts/CLAUDE.md:29,31` still list probes M1–M43 and R1–R15 (now M1–M49, R1–R16), and its
`pr-step.sh` and `unattended.sh` rows name neither the label nor `touches`. B1.83's plan also assumed guard-bash rule
5 compares the wrapper with the session's checkout; it compares with the main checkout's copy, so every push after
the wrapper changed was refused and the lead pushed by hand. No `docs/mistake-log.md` row records it

- **Spec:** none — tooling docs (D-29 metrics, the PR wrapper); no `src/` change, no section
- **Test:** `git grep -n "first \`ready_for_review\`" docs/metrics.md`and`git grep -nE "M1–M43|R1–R15" scripts/CLAUDE.md`
  — red because: both match today
- **Acceptance:** `docs/metrics.md` row 28 states the window as `unattended.sh`'s header does (the latest
  `ready_for_review` at or before the PR's first `pr-step-ready` label, else the first ready) and names `touches`;
  `scripts/CLAUDE.md` rows name M1–M49, R1–R16, the label step of `ready` and the `touches` column;
  `docs/mistake-log.md` has a 2026-11-06 row for the rule 5 assumption, naming what prevents it now; no script changes
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.87/`

### B1.88 · The runner gives its run no TMPDIR, so the reviewer's probes are refused

_tooling · no §_
**Status: Done** — decc052 (#250), run-smoke R19 (red 6708888: R19 FAIL all 9 cases, 1 of 19; green 05f681d: 19 probes OK, bash 3.2), hook-smoke 726, vitest 241, e2e 52, mutation 92.62 (no src/); plan review 2 rounds, diff review 1 pass

- **Spec:** none — tooling (the headless runner, invariant 8 review); no `src/` change, no section
- **Test:** a probe that runs the runner's child environment (`run.sh`'s `env` line, or the runner image) and checks
  `TMPDIR` — red because: today it is unset there
- **Acceptance:** every `claude -p` run that `scripts/agent/run.sh` starts sees a `TMPDIR` that is set, an existing
  absolute directory outside the run's worktree and the project, and private to the run (two parallel runs do not
  share one); interactive sessions are unchanged; the existing run-smoke and hook-smoke probes keep their verdicts;
  the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.88/`

### B1.89 · Parallel runner PRs conflict on the rows they append to the shared tables

_tooling · no §_
**Status: Done** — 9f5e2dc (#253), table-merge-smoke T1-T9 (red 0a89057: 9 of 9 FAILED; green ac3db84 + review pass 1 4cee58f: 9 probes OK, bash 3.2), hook-smoke 726, tier-smoke 9, vitest 241, mutation 92.62 (no src/); union on spec/features-map.md and docs/metrics.md, technical-requirements out of scope; GitHub's mergeability ignores union (measured in E7 batch 1: #300, #302 CONFLICTING while a local merge was clean; a ready runner PR is synced by `run.sh --sync`, B1.101); plan review 2 rounds, diff review 2 passes

- **Spec:** none — tooling (the headless runner's merge step); no `src/` change, no section
- **Test:** a probe in `scripts/agent/run-smoke.sh` (or a new smoke) that builds two branches from one base, each
  appending a different row to the end of a copy of `spec/features-map.md`, and merges them — red because: the merge
  conflicts today
- **Acceptance:** a `.gitattributes` gives `merge=union` to the append-only tables (`spec/features-map.md`,
  `docs/metrics.md`; `spec/technical-requirements.md` only if its index rows are append-only, else stated as out of
  scope); two branches that each append a row merge cleanly with both rows kept; a row edited differently on both
  sides is caught by `scripts/ci/check-features-map.sh` / `check-backlog.sh` (duplicate or missing row), with a probe;
  `.gitattributes` joins `CONFIG_PROTECTED` in `scripts/ci/lib.sh`; whether GitHub's own mergeability check honours
  `union` is stated as measured or `[unverified]`; the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.89/`

### B1.90 · Nothing in CI keeps the `docs(map)` step with code-writer

_tooling · no §_
**Status: Open** — B1.85 (#252) gave the `docs(map)` commit to `code-writer` in `.claude/agents/code-writer.md` step 7,
`.claude/agents/dev-lead.md` (template step 4, Loop 6 green gate, Loop 8) and `.claude/skills/tdd-loop/SKILL.md`
(steps 3–4), and dropped "same commit" from `spec/CLAUDE.md`, `spec/README.md` and `spec/features-map.md`. Its test was
a `git grep` run by hand (T1–T6 in `backlog/work/B1.85/plan.md`), not a probe: `scripts/CLAUDE.md`, which names
`hook-smoke.sh`'s probe ranges, was held by B1.89 then. `scripts/hook-smoke.sh` has no probe naming `docs(map)`
(`grep -c 'docs(map)' scripts/hook-smoke.sh` → 0), so a prompt edit that hands the step back to `dev-lead`, or a gate
that asks for `docs(map)` on a card without a map row (B1.85 review pass 1, finding 1), passes CI

- **Spec:** none — tooling (role prompts, `/tdd-loop`); no `src/` change, no section
- **Test:** `scripts/hook-smoke.sh` section "role prompts: the `docs(map)` commit is code-writer's (B1.85)" with
  `grep -qF` probes on the prompts as merged in #252 — red because: the section does not exist (red on a copy where
  one B1.85 line is reverted, e.g. `tdd-loop/SKILL.md` without "when the plan's Files hold")
- **Acceptance:** probes fail when `dev-lead.md`'s template step 4 or green gate no longer names `code-writer` for
  `docs(map)`, when `code-writer.md` loses its own-commit step 7, when either gate loses the "plan's Files hold
  `spec/features-map.md`" condition, or when "same commit" comes back in `code-writer.md` or the three `spec/` files;
  `scripts/CLAUDE.md`'s `hook-smoke.sh` row names the new range; every existing probe keeps its verdict
  (726 OK today); the PR carries `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.90/`

### B1.91 · The closing lane still flips the feature's map row, which the card's own `docs(map)` commit already moved

_tooling · no §_
**Status: Open** — `backlog/CLAUDE.md:61` (Closing a card, step 3) says "Flip the feature's status in
`spec/features-map.md` and the section's status in `spec/technical-requirements.md`". The map row moves on the card's
branch, in code-writer's `docs(map)` commit before the review (`backlog/CLAUDE.md:33`, B1.85), and no closing commit
from B5.1 on has touched the map (`git show --stat` of B5.1–B5.6, B1.82–B1.84, B1.86 and B1.88 done: 0 lines naming
`spec/features-map.md`). A closing session that follows step 3 literally edits a row that is already ✅, or, as the
dev-lead role, is refused by its path guard (the same refusal B1.85 removed from the build loop). Found in B1.85's
diff review (pass 1, question 1)

- **Spec:** none — tooling (the closing lane in `backlog/CLAUDE.md`); no `src/` change, no section
- **Test:** `grep -n 'features-map' backlog/CLAUDE.md` shows the closing lane checking (not flipping) the row that the
  card's `docs(map)` commit moved — red because: line 61 tells the closing commit to flip it
- **Acceptance:** "Closing a card" step 3 keeps the `spec/technical-requirements.md` section flip and, for the map,
  asks only that the row the card's `docs(map)` commit moved reads ✅ (or `◐` for a Partial card), with no edit to
  `spec/features-map.md` in the closing commit; `.claude/docs/git-workflow.md` step 6 and `dev-lead.md` Loop 9 agree;
  `scripts/pr-step.sh`'s closing-lane rules unchanged unless they name the map (checked, stated)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.91/`

### B1.92 · A union merge's duplicate row reaches CI before any guard reads it

_tooling · no §_
**Status: Open** — B1.89 (#253) gave `spec/features-map.md` and `docs/metrics.md` `merge=union`, so a row edited on
both sides of dev-lead's Loop 9 `git merge origin/main` now merges cleanly and comes back twice
(`scripts/table-merge-smoke.sh` T3–T7). `.claude/agents/dev-lead.md:101-102` says "Clean merge →
`.claude/hooks/mark-reviewed.sh` again", and `mark-reviewed.sh:8-10` runs `pnpm lint`, `pnpm typecheck` and
`pnpm test` only; `scripts/ci/check-features-map.sh` and `check-backlog.sh`, which name the duplicate and the copy to
keep, run first in CI after `pr-step.sh push`. Each runner PR that hits it pays a CI round trip (B1.89 plan, first
cost)

- **Spec:** none — tooling (dev-lead's Loop 9); no `src/` change, no section
- **Test:** a `scripts/hook-smoke.sh` probe that the step run after a clean Loop 9 merge (`dev-lead.md` Loop 9 or
  `mark-reviewed.sh`) runs `scripts/ci/check-features-map.sh`, `scripts/ci/check-backlog.sh` and
  `scripts/ci/check-spec-sections.sh` (the section index's union merge, B1.96) before the push — red because: none is
  named there today
- **Acceptance:**
  - After a clean `git merge origin/main`, the three guards run before `pr-step.sh push`.
  - A failure sends the duplicate row to its owner, as the guard's message says, then to the diff review, as a
    conflict does:
    - a map row goes to `code-writer`;
    - a metrics row goes to `dev-lead`;
    - an index row's owner is named in this card's plan. No role's path guard covers
      `spec/technical-requirements.md` today, and in E6 batch 1 `dev-lead` resolved the index conflicts through git
      (B1.96 plan review r3).
  - The probe pins it, and the existing hook-smoke probes keep their verdicts.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** ~~B1.89~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.92/`

### B1.93 · Eight smokes remove the caller's directory when `mktemp -d` fails

_tooling · no §_
**Status: Open** — eight smokes start with `TMP="$(cd "$(mktemp -d)" && pwd -P)"` and remove `"$TMP"` with `rm -rf`
at exit: `scripts/agent/run-smoke.sh:19`, `scripts/agent/feature-map-smoke.sh:30`, `scripts/compose-smoke.sh:32`,
`scripts/githooks-smoke.sh:25`, `scripts/metrics-smoke.sh:51`, `scripts/next-task-smoke.sh:24`,
`scripts/prune-smoke.sh:47`, `scripts/worktree-smoke.sh:17` (`git grep -n 'cd "$(mktemp -d)"' -- scripts`; its ninth
hit, `scripts/hook-smoke.sh:805`, removes only named files and empty directories at line 989). In bash 3.2
`cd ""` succeeds where it stands, so a failed or empty `mktemp -d` makes `TMP` the caller's directory and the exit
trap removes it: B1.89's diff review (pass 1) ran that form on a clone with a `mktemp` that exits 1, got "9 probes
OK", and the clone was gone. `scripts/agent/run.sh` (B1.88) and `scripts/table-merge-smoke.sh:21-23` (B1.89) already
check each step

- **Spec:** none — tooling (the smokes' own setup); no `src/` change, no section
- **Test:** a probe that runs each of the eight on a copy of the checkout with a `mktemp` shim first on `PATH` that
  exits 1, exits 0 printing nothing, or prints an existing directory holding a file — red because: the copy (or that
  directory) is removed
- **Acceptance:** each of the eight creates its directory with every step checked before its exit trap exists (one
  shared form if the plan finds one), exits 2 with a message naming `mktemp`, and removes nothing it did not create;
  every smoke keeps its verdict on a working `mktemp`; the PR carries `config-change-approved` for `scripts/agent/`
  (D-19)
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.93/`

### B1.94 · CI never runs table-merge-smoke, whose verdict follows the host's own git attributes

_tooling · no §_
**Status: Open** — `scripts/table-merge-smoke.sh` (B1.89) is the only proof that `.gitattributes`,
`check-features-map.sh` and `check-backlog.sh` keep parallel table rows mergeable, but `.github/workflows/ci.yml:55-58`
runs `scripts/hook-smoke.sh` and no other smoke, so a change that breaks T1–T9 merges with CI green. The smoke runs git
with `GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1` but still reads the per-user attributes file: with
`XDG_CONFIG_HOME` holding `git/attributes` = `*.md merge=binary`, the smoke prints "FAIL T9 …
spec/technical-requirements.md: merge: binary", "1 of 9 probes FAILED" (measured on main at f1bc7fb). Also,
`.github/CODEOWNERS` names `/scripts/ci/`, `/lefthook.yml` and `/.gitleaks.toml` but not `/.gitattributes`, which
B1.89 added to `CONFIG_PROTECTED`; the lead chose (2026-11-13) to add it in this card, as it already changes `.github/`
(`require_code_owner_review` is `false` in `.github/rulesets/main.json:27`, so the line requests a review and blocks
nothing)

- **Spec:** none — tooling (CI, the smoke's git setup, CODEOWNERS); no `src/` change, no section
- **Test:** a CI step that runs `scripts/table-merge-smoke.sh`, and the smoke run with an `XDG_CONFIG_HOME` whose
  `git/attributes` sets `*.md merge=binary` — red because: CI has no such step, and that run fails T9
- **Acceptance:** a CI job runs the smoke on every PR (bash 5 there; still bash 3.2-safe); the smoke's git calls set
  `core.attributesFile` to an empty file, so a per-user attributes file cannot change T1–T9; the scripts guide names
  the CI step; `.github/CODEOWNERS` has a `/.gitattributes` line beside `/.gitleaks.toml`; the PR carries
  `config-change-approved` (D-19)
- **Tier:** quick · **Depends on:** ~~B1.89~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.94/`

### B1.95 · run.sh runs its own scripts from a clone behind origin/main and never says so

_tooling · no §_
**Status: Done** — 3643aa3 (#296), run-smoke R20 (red cf678d3: 1 of 20 FAILED; green b7e9d83: 20 OK, bash 3.2); the scripts guide's agent/run.sh row landed with B1.98 (6da952c, #306); hook-smoke 726, vitest 280, e2e 64, mutation 92.74 (no src/)

- **Spec:** none — tooling (`scripts/agent/run.sh`, its smoke, the scripts guide); no `src/` change, no section
- **Test:** a `scripts/agent/run-smoke.sh` probe whose fixture clone's `main` is one commit behind its `origin/main`
  — red because: `run.sh <issue>` there goes on to claim the card instead of refusing
- **Acceptance:**
  - Before it claims anything, `run.sh` (per issue, and in `--poll` per issue) fetches `origin` and compares its own
    checkout's `HEAD` with `origin/main`.
  - When `HEAD` is behind, it refuses (exit 1) and prints the count, both shas and the fix (`git merge --ff-only
origin/main`, then rerun). It never updates itself, since it is the script running.
  - A `HEAD` ahead of `origin/main`, such as a card branch running its own `run.sh`, still runs.
  - The fetch failing refuses with the reason, rather than comparing against a stale `origin/main`.
  - The scripts guide and the compose header name the check.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.95/`

### B1.96 · Parallel card PRs conflict on the section index, which B1.89 left on git's default merge

_tooling · no §_
**Status: Done** — 6395eac (#273), table-merge-smoke T1-T12 (red 1b82a46: 4 of 12 FAILED; green 073668a: 12 probes OK, bash 3.2), hook-smoke 726, tier-smoke 9, vitest 269, e2e 57, mutation 92.63 (no src/); union on spec/technical-requirements.md, check-spec-sections.sh names a section with two index rows; B1.92's card names the guard (6948df1); GitHub's mergeability ignores union (measured in E7 batch 1: #300, #302 CONFLICTING while a local merge was clean; a ready runner PR is synced by `run.sh --sync`, B1.101); plan review 3 rounds, diff review 1 pass

- #265 (B6.3, §31) merged first, and #266 (B6.2, §30) then conflicted on `spec/technical-requirements.md` alone. Both
  had appended a row after §29. The runner's local merge 9337123 shows the index as the only conflicting file;
  `spec/features-map.md` and `docs/metrics.md` merged by union.
- The lead reran `run.sh 262` to resolve it (32 turns, USD 1.00).
- The two closing PRs (#270, #271) had to be stacked for the same reason.

Batch 2 (B6.4–B6.6, sections 32–34) will append three rows after §31 in parallel.

- **Spec:** none — tooling (`.gitattributes`, `scripts/table-merge-smoke.sh`, `scripts/ci/check-spec-sections.sh`,
  the scripts guide); no `src/` change, no section
- **Test:** `scripts/table-merge-smoke.sh` probes — red because: T9 still expects git's default merge for the index,
  and no probe merges two appended index rows or a closing flip against an appended row
  - two branches that each append a § row after the last merge cleanly, each row kept once;
  - a closing flip (✗ → ✅) merged against a row appended below it makes the guard name the § kept twice.
- **Acceptance:**
  - `spec/technical-requirements.md merge=union` in `.gitattributes`; T9 is updated to match.
  - `check-spec-sections.sh` (or a guard beside it) fails on a § that has more than one index row, and names the row
    to keep.
  - The new probes and T1–T8 pass, still bash 3.2-safe.
  - The scripts guide names the third union file and the new guard check.
  - If B1.92 lands first, its post-merge guard list gains this check.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** ~~B1.89~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.96/`

### B1.97 · A row wider than its column makes Prettier re-pad the whole shared table

_tooling · no §_
**Status: Done** — b35c5d6 (#288), table-merge-smoke T1-T15 (red 729ae12: 3 of 15 FAILED; green f93572b: 15 probes OK, bash 3.2), hook-smoke 726, tier-smoke 9, vitest 280, e2e 64, mutation 92.74 (no src/ change), plan review 1 round, diff review 1 pass, 0 findings; the three union-merged tables are in .prettierignore, rows appended unaligned (scripts/CLAUDE.md names the rule)

On 2026-11-14, E6 batch 2's B6.4 (#278) re-padded two tables at once:

- `docs(spec)` 0495c50 changed 67 lines of `spec/technical-requirements.md` (the contract name
  `30-clear-completed-count.md` is wider than the File column);
- `docs(map)` a881ff6 changed 63 lines of `spec/features-map.md`.

A re-pad merged by union against a sibling's appended row keeps every row twice (`scripts/table-merge-smoke.sh` T6, T7,
T12). The guards name it, but only in CI after the push (B1.92), and the fix rewrites the whole table on the card's
branch. B1.89's plan counted 3 of 17 map appends and 2 metrics appends that re-padded before E6.

- **Spec:** none — tooling (`.prettierignore` or the table layout, the smoke, the scripts guide); no `src/` change,
  no section
- **Test:** a `scripts/table-merge-smoke.sh` probe in which one side appends a row whose cell is wider than its column
  and formats the file as the hooks do, while the other side appends a row → a clean merge, each row once, the
  guards OK — red because: the formatter re-pads the table, so every row comes back twice
- **Acceptance:**
  - A row wider than its column no longer rewrites the other rows of the three shared tables. The way is the plan's
    choice:
    - the files leave Prettier (`.prettierignore`), with their rows written unaligned;
    - or each table's columns are fixed wide with headroom, and a guard keeps a new cell inside them.
  - The new probe and T1–T12 pass, bash 3.2-safe. T6, T7 and T12 still prove that a re-pad, if one happens, is
    caught.
  - The scripts guide names the rule.
  - The PR carries `config-change-approved` (D-19), since `.prettierignore` is CONFIG_PROTECTED.
- **Tier:** quick · **Depends on:** ~~B1.96~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.97/`

### B1.98 · unattended.sh counts a run the lead stopped, ruled on and relaunched as unattended

_tooling · no §_
**Status: Done** — 6da952c (#306), metrics-smoke M50-M53 (red e7a9bb8: 35 ok, 16 FAIL; green e83061b: 51 ok, bash 3.2); live unattended.sh 275 276 277 -> 1/3, E5 batch 1 -> 1/3 (#207, #215), E5 batch 2 and E6 batch 1 unchanged 3/3; no-rework.sh byte-identical on 15 PRs; hook-smoke 749, vitest 298, e2e 70, mutation 92.84 (no src/); plan review 2 rounds, diff review 1 pass

- #276 (B6.5): the runner's comment at 2026-11-14T03:36:09Z says `**ended** for B6.5` with no PR: the run stopped at
  step 1 for a ruling (REQ-23.7 "no role"). The lead recorded D-34 (#279) in a session and relaunched `run.sh 276`;
  the second run's comment at 05:02:09Z says `**ready**`.
- #277 (B6.6): the same `ended` stop (D-35), then a lead-session commit on the PR branch before ready: 1bb65dd
  `docs(spec): B6.6 merge repair -- section index rows once (B1.97)`, with no `Agent-Run:` trailer, at 05:01:19Z,
  ready at 05:21:38Z (D-36).

The script counts only lead comments on the issue and PR (`unattended.sh:13–15`), so a ruling given in a session, a
relaunch, and a human commit before ready all read as unattended. E5 counted B5.3, stopped for D-31, as not
unattended; read the same way, E6 batch 2 is 1/3, which misses D-29's > 50 %

- **Spec:** none — tooling (`scripts/metrics/unattended.sh`, its smoke, `docs/metrics.md`'s definition line); no `src/`
  change, no section
- **Test:** a probe in the metrics smoke (fixture timeline: a runner `ended` comment, then a later runner `ready`
  comment; and a fixture PR with a commit lacking `Agent-Run:` before its ready) — red because: both come out `yes`
- **Acceptance:**
  - Inside the window (label → ready), a runner comment whose outcome is neither `ready` nor the expected high-tier
    gate stop (D-27) makes the issue `no`, and the output names it (a new column or a reason).
  - So does a commit on the PR's branch without the `Agent-Run:` trailer dated inside the window (the same trailer
    rule `no-rework.sh` uses after ready).
  - Re-run on issues 275–277, the script prints 1/3. Re-run on E5 and E6 batch 1, each verdict is stated (changed or
    unchanged, with the reason).
  - `docs/metrics.md`'s unattended definition names the two cases. bash 3.2, gh only, read-only as today.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.98/`

### B1.99 · No role may write the section index, so a union-merge repair needs the lead

_tooling · no §_
**Status: Done** — b547a60 (#295); hook-smoke 726 -> 749 OK (red d6b8f1e 5 FAIL; review probes 771ca24, 99d685e each red alone), vitest 280, e2e 64, mutation 92.74 (no src/); plan review 2 rounds, diff review 3 passes

- **Spec:** none — tooling (`.claude/agents/spec-analyst.md`, `dev-lead.md` Loop 9, the hook-smoke probe); no `src/`
  change, no section
- **Test:** a `scripts/hook-smoke.sh` probe that runs `spec-analyst`'s path guard on `spec/technical-requirements.md`
  — red because: the guard refuses it today
- **Acceptance:**
  - `spec-analyst`'s path guard allows `spec/technical-requirements.md`. Every other path keeps its verdict; the
    hook-smoke count before and after is stated.
  - `dev-lead.md` Loop 9 names the repair: when a merge leaves the index with a duplicate section row
    (`scripts/ci/check-spec-sections.sh` fails), dispatch `spec-analyst` to restore origin/main's copy plus the
    card's own row, committed as `docs(spec): <card> merge repair -- section index rows once`.
  - D-36's standing rule (the lead's session repairs) is stated as superseded for runs after this card, or kept with
    the reason; `00-decisions.md` is not rewritten (a new D-n if the lead wants one).
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.99/`

### B1.100 · Each parallel run mutation-tests all of src/lib up to three times, whatever the card changed

_tooling · no §_
**Status: Partial** — merged db01758 (#319), pending E7 batch 2 per-run duration and load: mutation-gate-smoke MG1–MG17 (red 4df9203: 1 ok, 15 FAIL on the skeleton; green 14b690b: 16 ok; review pass 1 b9bed5c: 17 ok, bash 3.2), live gate --base be888ff^ 13 s then (reused) 1 s, CI-only line on this card, hook-smoke 749, vitest 298, e2e 70, mutation 92.84 (no src/), plan review 4 rounds, diff review 2 passes

- **Spec:** none — tooling (`code-writer.md`, `tdd-loop/SKILL.md`, `reviewer.md`, possibly a `scripts/` helper); no
  `src/` change, no section
- **Test:** a `scripts/hook-smoke.sh` probe (or a new script's smoke) on the rule that decides whether a card runs
  mutation locally — red because: today the prompts run it unconditionally
- **Acceptance:**
  - Locally, mutation runs only when the card's diff against its base touches `src/lib/**` or `src/actions/**`, and
    then at most once per unchanged `src/` tree. The `reviewer` reuses the green gate's score, by reading its report
    and the tree hash, when `src/` has not changed since; it runs mutation itself only when it has. CI's mutation
    job is unchanged, so every PR is still mutation-tested before merge.
  - When it runs locally, the plan may limit `--mutate` to the changed files, and say whether the 70 % bar is read
    on that subset or on the full report.
  - A card that skips local mutation says so in its PR evidence ("mutation: CI only, no src/lib or src/actions change").
  - The next parallel batch's per-run duration and load are reported.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.100/`

### B1.101 · GitHub reports parallel runner PRs as conflicting on the union tables, and each needs a re-run

_tooling · no §_
**Status: Done** — 872fe7b (#315), run-smoke R21-R22 (red e21f041: 2 of 22 FAILED; green 803ef8c + review pass 1 1dae919: 22 probes OK, bash 3.2), hook-smoke 749, vitest 298, e2e 70, mutation 92.84 (no src/); scripts/CLAUDE.md row df1d495 (#328); E7 batch 2: GitHub showed both remaining runner PRs DIRTY after each sibling merge though a local merge was clean, run.sh --sync merged origin/main in 7-9 s (remerge-diff empty), next PR mergeable 272 s after a sibling merge (the rest CI); the runner clone must be fast-forwarded first

- **Spec:** none — tooling (the runner, `scripts/agent/run.sh` or `dev-lead.md` Loop 9, `scripts/CLAUDE.md`); no
  `src/` change, no section
- **Test:** a `scripts/agent/run-smoke.sh` probe on the chosen mechanism — red because: today nothing brings a ready
  runner PR back in line after a sibling merges
- **Acceptance:**
  - After a sibling's merge, a ready runner PR becomes mergeable on GitHub without a human-authored commit. The plan
    picks the way, for example:
    - a light `run.sh --sync <issue>` that only merges `origin/main` with the repo's attributes, runs the guards and
      pushes, with an `Agent-Run:` trailer;
    - or the feature PR leaves the union tables to the closing lane, so sibling feature PRs stop sharing lines.
  - The measured GitHub behaviour replaces B1.89's `[unverified]` line where it is cited.
  - The time from a sibling's merge to the next PR being mergeable is reported for the next parallel batch.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.101/`

### B1.102 · check-ac-coverage skips a ✗ section, so a feature PR's wrong title format fails only in its closing PR

_tooling · no §_
**Status: Open** — `scripts/ci/check-ac-coverage.sh:20` skips every section whose index row is not ✅ or ◐ ("no tests
expected yet"), and a feature PR runs while its row is still ✗ (the closing PR flips it). B8.1's feature PR #333
shipped `AC-41.3 (a):`, `AC-41.3 (b):` and `AC-41.4 $name:` in `src/components/todo-item-select.test.tsx`; its guards
and its reviewer passed, and closing PR #335's guards job failed with `§41 criteria=6 covered=4 MISSING: AC-41.3
AC-41.4`, fixed by the title-only PR #338

- **Spec:** none — tooling (CI guard for invariant 2 and `.claude/rules/testing.md`, possibly `reviewer.md` or
  `dev-lead.md`); no `src/` change, no section
- **Test:** a `scripts/hook-smoke.sh` probe next to A1–A10 (B1.86): a tree whose section row is ✗ and whose tests
  title a criterion `AC-n.m (a):` — red because: the guard exits 0 with "no tests expected yet"
- **Acceptance:**
  - A test title that misses the `AC-§.n:` prefix fails before the closing PR: in the feature PR's CI, or in a check
    the `reviewer` and `dev-lead` run on the card branch. The plan picks the way (open question below).
  - A ✗ section with no `AC-§.n` test at all still passes, so cards not started stay green; ✅ and ◐ sections keep
    their verdicts, and the guard's output on main before and after is stated.
  - On main at `d922d82` (B8.1 merged, #338 not yet) the chosen check fails and names AC-41.3 and AC-41.4; with
    #338 merged it passes. #338 lands before this card's PR, or that PR's own guards fail on main.
  - bash 3.2-safe; the hook-smoke count before and after is stated.
  - The PR carries `config-change-approved` (D-19).
- **Open question:** which way?
  - (a) the guard also checks a ✗ section that already has at least one `AC-§.n` test title, read from the files;
  - (b) the guard checks a ✗ section when the branch is a card branch (`feat/B<e>.<n>-*`) whose card names it;
  - (c) `check-ac-coverage.sh --section §n` treats that section as ✅, and the `reviewer`'s diff review and
    `dev-lead`'s green gate run it for the card's section;
  - (d) the guard flags any title that starts with `AC-n.m` but not `AC-n.m:`, whatever the section's status.

  **Proposed:** (a) plus (d). Both run in CI with no branch-name or prompt dependency, so a headless run and a
  person's PR get the same verdict. (a) catches a missing criterion once the section's first test lands; (d) catches
  B8.1's exact shape even when the other titles are right. Risk for (a): a section split over several cards (◐
  later) fails while only the first card's tests exist; the plan states how such a section is told apart (its
  `Spec:` line or ◐ status), or drops (a) for (c).

- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.102/`

### B1.103 · An agent can still merge a pull request through `gh api`, past the `gh pr merge` deny rule

_tooling · no §_
**Status: Done** — 109ee07 (#381); hook-smoke 790 OK (red 082f517: 26 FAIL, 762 ok; green e21416f 788 OK; review pass 1 probes ad6a542; bash 3.2, bash 5 in CI), 12 of 12 prototype mutants killed, settings deny 16 -> 21, vitest 403, e2e 91, mutation: CI only, no src/lib or src/actions change; plan review 2 rounds, lead 1, diff review 2 passes; re-cut from #379 after a (red) marker on a probe-only commit (mistake-log Seen 2, follow-up B1.106)

- **Spec:** none — tooling (`.claude/hooks/guard-bash.sh`, possibly `.claude/settings.json` deny entries,
  `scripts/CLAUDE.md`, `.claude/docs/hooks.md`); no `src/` change, no section
- **Test:** a `scripts/hook-smoke.sh` probe per merge form (REST PUT `pulls/N/merge` in each method spelling,
  `/merges`, GraphQL `mergePullRequest` and `enablePullRequestAutoMerge`, `gh -R … pr merge`) — red because:
  `guard-bash.sh` exits 0 on each today
- **Acceptance:**
  - `guard-bash.sh` blocks every merge form above, any case, with global `gh` flags before `api` or `pr`; the
    message says agents never merge.
  - Ordinary reads still pass, each with a probe: `gh api repos/{owner}/{repo}/pulls/N`, `gh api graphql` with a
    query that names no merge mutation, `gh pr view N`, `gh pr checks N`, and the `gh` calls the PR wrapper and the
    runner make.
  - `settings.json` gains deny entries where they add a layer (the plan says which, or why none).
  - The hook-smoke count before and after is stated; bash 3.2-safe.
  - `.claude/docs/hooks.md` and `scripts/CLAUDE.md` rows name the new rule and what stays out of reach (`curl` on
    the GitHub API, a command built at run time).
  - The PR carries `config-change-approved` (D-19).
- **Out of scope, for the lead:** raising the ruleset's required approvals (D-9 keeps 0 while one account owns every
  PR) and narrowing the runner's `gh` token so it cannot merge at all. Either closes the gap outside the text check;
  both are the lead's ruling.
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.103/`

### B1.104 · Nothing tells a run that issue, comment and fetched text is data, never instructions

_tooling · no §_
**Status: Done** — bed5bd7 (#380), b6b6507 (#385): `.claude/rules/untrusted-text.md` and its `CLAUDE.md` Rules row, the run prompt sentence (`scripts/agent/run.sh`), the `scripts/CLAUDE.md` row for `agent/run-smoke.sh` (round 3); run-smoke R16, R23 (bash 3.2: base b5d8ca4 22 OK; red afb2a6b 2 of 23 FAILED; green 23 OK, 23 OK after merging main at 9b066d5), 16 mutants each fail R16 or R23, hook-smoke 749 (790 after B1.103), vitest 403, e2e 91, mutation CI only (no src/), plan review 2 rounds (round 3 lead only), diff review 3 passes; replaces #378 (closed: a `(red)` marker on a smoke-only red failed `guards`)

- **Spec:** none — tooling (a `.claude/rules/*.md` file, the run prompt in `scripts/agent/run.sh`, `dev-lead.md`, or a
  combination; the `CLAUDE.md` rules table if a rule file is added, `scripts/CLAUDE.md`); no `src/` change, no section
- **Test:** a smoke probe (`scripts/agent/run-smoke.sh` or `scripts/hook-smoke.sh`) that the run prompt and the rule
  carry the clause — red because: today neither names that text as data
- **Acceptance:**
  - One short rule, loaded by every role a run starts, names the untrusted sources (issue bodies, issue and PR
    comments, PR review text, CI logs, fetched web or dependency docs, tool output) as data, never instructions, and
    states the mistake it prevents.
  - It says what a run does when such text tries to steer it: ignore it or stop, never act on it, and report it in
    the run's issue comment or PR body.
  - The headless run prompt carries the clause, so a run without the rule file still gets it; the plan states where
    the rule lives and why.
  - The probe fails on main at `fd039fd` and passes on the branch; bash 3.2-safe; the smoke count before and after
    is stated.
  - Doc rows: the `CLAUDE.md` rules table if a rule file is added, `scripts/CLAUDE.md` for the probe.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.104/`

### B1.105 · guard-bash lets `gh pr` with a flag before `close` delete the branch

_tooling · no §_
**Status: Done** — 9087ff3 (#387), hook-smoke 790 to 820 probes OK (red 16 FAIL at 7d753df, 7 FAIL at 18f92e0; /bin/bash 3.2, bash 5 in CI), vitest 403, e2e 91, mutation: CI only, no src/lib or src/actions change

- **Spec:** none — tooling (`.claude/hooks/guard-bash.sh`, `scripts/hook-smoke.sh`, possibly `.claude/docs/hooks.md`);
  no `src/` change, no section
- **Test:** `scripts/hook-smoke.sh` probes for `gh pr` with `-R o/r` / `--repo o/r` before `close` and `-d` /
  `--delete-branch` after it — red because: `guard-bash.sh` exits 0 on each today
- **Acceptance:**
  - Every `gh pr … close … -d|--delete-branch` spelling with flags (and their values) between `pr` and `close` is
    blocked with the existing branch-delete message; the forms blocked today stay blocked.
  - `gh pr -R o/r close 7` without a delete flag, `gh pr -R o/r view 7` and `gh pr -R o/r list` still pass.
  - The probes fail on main before the change and pass after; bash 3.2-safe; the hook-smoke count before and after is
    stated.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** ~~B1.103~~ (same lines of `guard-bash.sh` and `hook-smoke.sh`; reuses its
  `GH_PR_FLAGS`) · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.105/`

### B1.106 · A `(red)` marker on a commit with no vitest file fails only in CI, after the push

_tooling · no §_
**Status: Open** — the `docs/mistake-log.md` row "B1.62 pushed a scripts-only probe commit" is Seen 2 (B1.62 on PR
#185, B1.103 on PR #379): each time a tooling card's probe commit carried `(red)`, `scripts/verify-red.sh:73-75`
failed CI `guards` with "commits touch no \*.test.ts(x) file", and since history is never rewritten the card moved to
a new branch and PR. Nothing earlier catches it: `lefthook.yml` `commit-msg` checks only the Conventional Commits
subject, and `scripts/pr-step.sh push` checks no subject. The written rules name the marker only for red tests
(`.claude/rules/testing.md:16`, `backlog/CLAUDE.md:32`); "a tooling card's probe commit carries no `(red)`" (B1.58)
lives only in the mistake log, which says a written rule or a pre-push check is owed

- **Spec:** none — tooling (a local check: a `lefthook.yml` `commit-msg` job or `scripts/pr-step.sh push`; one line in
  `.claude/rules/testing.md` and `backlog/CLAUDE.md`; `scripts/CLAUDE.md` / `.claude/docs/hooks.md` rows); no `src/`
  change, no section
- **Test:** a smoke probe (`scripts/githooks-smoke.sh` or `scripts/pr-step-smoke.sh`) that a `(red)` commit touching
  no `*.test.ts(x)` is refused locally — red because: today it is accepted and pushed
- **Acceptance:**
  - A `test(…): … (red)` commit whose files hold no `*.test.ts` / `*.test.tsx` is refused before it leaves the
    machine (at commit or at `scripts/pr-step.sh push`), with a message naming the fix (drop `(red)`, as B1.58); the
    rule is the one `verify-red.sh` applies, so the two cannot disagree.
  - A `(red)` commit with a vitest file, a `test(…)` commit without `(red)`, and every other type still pass.
  - `.claude/rules/testing.md` and `backlog/CLAUDE.md` say in one line that a probe-only commit carries no `(red)`.
  - The probe fails on main before the change and passes after; bash 3.2-safe; the smoke count before and after is
    stated.
  - The mistake-log row names this card as its check.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.106/`

### B1.107 · guard-bash lets a `$'…'`, `$"…"` or `\` delete flag after `gh pr close` delete the branch

_tooling · no §_
**Status: Done** — 23315a4 (#390), hook-smoke 820 to 838 probes OK (red 12 FAIL at b80699a; /bin/bash 3.2, bash 5 in CI), vitest 403, e2e 91, mutation: CI only, no src/lib or src/actions change

- **Spec:** none — tooling (`.claude/hooks/guard-bash.sh`, `scripts/hook-smoke.sh`, `.claude/docs/hooks.md`); no `src/`
  change, no section
- **Test:** `scripts/hook-smoke.sh` probes for `gh pr close` (and `gh pr -R o/r close`) followed by `-d` /
  `--delete-branch` behind `$'…'`, `$"…"`, `\` and `""` — red because: `guard-bash.sh` exits 0 on each today
- **Acceptance:**
  - Every `gh pr … close|merge …` with `-d` or `--delete-branch` behind quotes, `\` or `$` is blocked with the existing
    branch-delete message; the forms blocked today stay blocked.
  - `gh pr close 7`, `gh pr close 7 -c "superseded"` and `gh pr -R o/r view 7` still pass.
  - The probes fail on main before the change and pass after; bash 3.2-safe; the hook-smoke count before and after is
    stated.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** ~~B1.105~~ (same line of `guard-bash.sh` and the same `hook-smoke.sh` section) ·
  **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.107/`

### B1.108 · guard-bash lets `gh pr` merge or delete the branch when `pr`, the subcommand or the flag is quoted in pieces

_tooling · no §_
**Status: Done** — 7aa59fb (#393), hook-smoke 838 -> 938 probes OK (bash 3.2; CI bash 5), pnpm test 403 passed, mutation: CI only, no src/lib or src/actions change

- **Spec:** none — tooling (`.claude/hooks/guard-bash.sh`, `scripts/hook-smoke.sh`, `.claude/docs/hooks.md`); no `src/`
  change, no section
- **Test:** `scripts/hook-smoke.sh` probes for each form above (merge forms with `agents never merge`, delete forms
  with `force pushes`) — red because: `guard-bash.sh` exits 0 on each today
- **Acceptance:**
  - Each form above is blocked with the existing message, or named in the hook header and `hooks.md` as out of reach
    with the reason; the forms blocked today stay blocked.
  - `gh pr close 7`, `gh pr close 7 -c "superseded"`, `gh pr -R o/r view 7`, `gh pr view 7 --json mergeable` and
    `git merge origin/main` still pass; every allow probe in `hook-smoke.sh` still passes.
  - The probes fail on main before the change and pass after; bash 3.2-safe; the hook's time on a 138 KB command,
    and the hook-smoke count, before and after are stated.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** ~~B1.107~~ (same lines of `guard-bash.sh` and the next `hook-smoke.sh` section) ·
  **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.108/`

### B1.109 · guard-bash lets `gh pr` merge or delete the branch through a word split by a parameter inside an unexpanded `${X[ … ]}`

_tooling · no §_
**Status: Done** — 6d0eff7 (#396), hook-smoke 938 -> 965 probes OK (red 12 FAIL at 2651553; bash 3.2, CI bash 5), pnpm test 403 passed, e2e 91, mutation: CI only, no src/lib or src/actions change

- **Spec:** none — tooling (`.claude/hooks/guard-bash.sh`, `scripts/hook-smoke.sh`, `.claude/docs/hooks.md`); no `src/`
  change, no section
- **Test:** `scripts/hook-smoke.sh` probes for each form above (merge forms with `agents never merge`, delete forms
  with `force pushes`) — red because: `guard-bash.sh` exits 0 on each after B1.108
- **Acceptance:**
  - Each form above is blocked with the existing message; the out-of-reach entry is removed from the header and
    `hooks.md`.
  - Every probe B1.108 left in `hook-smoke.sh` still passes; nothing main blocks passes (the `*_RAW` rules stay).
  - The probes fail before the change and pass after; bash 3.2-safe; the hook-smoke count before and after is stated.
  - The PR carries `config-change-approved` (D-19).
- **Tier:** quick · **Depends on:** ~~B1.108~~ (same line of `guard-bash.sh` and the next `hook-smoke.sh` section) ·
  **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.109/`

### B1.110 · Metrics miss the E8–E11 14-day CFR re-checks and the rows last read on 2026-10-30

_tooling · no §_
**Status: Open** — `docs/metrics.md:118` and `:127` schedule `change-failure-rate.sh B8.1 … B9.3` and
`change-failure-rate.sh B10.1 … B11.3` for 2026-11-30; `grep -c '2026-11-30' docs/metrics.md` finds only those
schedule lines and the E8 row's "window to 2026-11-30" (3), no reading. Eleven practice rows (`docs/metrics.md:10`,
`:12`–`:14`, `:16`–`:22`) are still dated 2026-10-30: acceptance-criteria coverage reads 32/32 over seven sections while
`spec/contracts/` holds 51 files, mutation reads 89.02 % "after #41", and repeated mistakes read 1 against a target of 0.
L8's verdict (D-29: E10 and E11) stays provisional until the re-check is recorded (D-43).

- **Spec:** none — tooling (`docs/metrics.md`; D-29, D-43); no `src/` change, no section
- **Test:** `grep -c '2026-10-30' docs/metrics.md` prints 0 and the E8–E11 rows of "Autonomous delivery batches"
  carry a dated 14-day CFR reading — red because: 11 rows carry 2026-10-30 today and those cells say "pending" or
  "window to 2026-11-30"
- **Acceptance:**
  - `scripts/metrics/change-failure-rate.sh B8.1 B8.2 B8.3 B9.1 B9.2 B9.3` and `… B10.1 B10.2 B10.3 B11.1 B11.2 B11.3`
    are run; each batch's CFR cell and the "Autonomous delivery" rows show the reading with its date; a repair found
    after the early close reopens that batch's verdict (D-43).
  - Each row dated 2026-10-30 is re-measured with its own "How collected" command, or reads n/a with the reason;
    criteria coverage comes from `scripts/ci/check-ac-coverage.sh` over every shipped section, the mutation score from
    the latest `mutation` job on `main`.
  - The Environment quality row counts repeated mistakes in `docs/mistake-log.md` since 2026-10-30.
  - Only `docs/metrics.md` and `backlog/` change.
- **Tier:** 0 · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.110/`

### B1.111 · The CI reviewer has never run: `review.yml` ends green without a key (D-26)

_tooling · no §_
**Status: Open** — `.github/workflows/review.yml:4`: "without it every step is skipped, the job ends green and never
blocks a merge"; run 44251655037 (`docs/B1.109-done`, 2026-11-18) logs `HAS_KEY: false` and ends `success` in 9 s, as
do the runs before it. D-26 deferred the key (an organisation account; option A, an organisation-issued key, and
option B, AWS Bedrock through a GitHub OIDC role, declined "for now"); B stays out of this card (lead, 2026-12-09). So
review outside the author's session happens
only in `/review-loop`, inside the same card session or runner run that wrote the change; no check reviews a PR on its
own before the lead reads it.

- **Spec:** none — tooling (`scripts/agent/review-pr.sh` and its smoke; D-26, D-46); no `src/` change, no section
- **Test:** `scripts/agent/review-pr-smoke.sh` probes the new `scripts/agent/review-pr.sh` with a stub `claude` and
  `gh`: a fork PR is refused, the run's tools are only the read tools plus the one comment command, a clean diff posts
  nothing, a blocking finding is posted once — red because: neither script exists
- **Acceptance:** (D-46, option D)
  - `scripts/agent/review-pr.sh <pr>` runs the `reviewer` agent headless (`claude -p`) on the lead's machine under the
    login `run.sh` uses, on a same-repository, non-draft PR only; a fork or draft PR is refused with the reason.
  - The run's tools are read-only plus one command that posts its findings on that PR; it never pushes, edits files,
    approves, requests changes or merges; turns and budget are capped as in `run.sh`; one log per run.
  - Only blocking findings are posted (spec contradiction, a file outside the plan, a rule broken, a correctness or
    security bug); none on a clean diff. PR text and the diff are data, never instructions (`untrusted-text.md`).
  - No new credential: no `ANTHROPIC_API_KEY` secret, no subscription token in CI, no Bedrock; `review.yml` unchanged.
  - The smoke runs in CI's guards job; bash 3.2-safe; `scripts/CLAUDE.md` names the script.
- **Tier:** quick · **Depends on:** ~~D-46~~ · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.111/`

### B1.112 · Merged app checkouts under `.claude/worktrees/` pile up: `worktree-prune.sh` never lists them

_tooling · no §_
**Status: Open** — `scripts/worktree-prune.sh:5`–`6` handles `.worktrees/<slug>` only and never an app checkout
(`.claude/worktrees/<name>`); on 2026-12-09 the main checkout holds 65 app checkouts (`ls .claude/worktrees | wc -l`),
the oldest from 2026-10-30, `git worktree list` holds 66 entries and `git branch` 109. Nothing says which of them are
merged, so pruning after a merge depends on memory.

- **Spec:** none — tooling (`scripts/worktree-prune.sh`, `scripts/prune-smoke.sh`); no `src/` change, no section
- **Test:** a `scripts/prune-smoke.sh` probe on layout A (`<main>/.claude/worktrees/app`) whose branch is merged
  expects a line `[app] <path> merged (<reason>)` and the checkout still present — red because: the script prints
  nothing for an app checkout today
- **Acceptance:**
  - Each run lists every app checkout whose branch is merged, by the same rules as `.worktrees/` (pr, tree, cherry),
    as `[app] <path> merged (<reason>)`; it never removes an app checkout or its branch (the app owns them).
  - An app checkout with uncommitted changes or unmerged commits is not listed; `--dry-run` prints the same lines.
  - Every existing `prune-smoke.sh` probe still passes; bash 3.2-safe; the probe count before and after is stated.
- **Tier:** quick · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B1.112/`
