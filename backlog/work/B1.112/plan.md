# B1.112 plan — Merged app checkouts under `.claude/worktrees/` pile up: `worktree-prune.sh` never lists them (tooling, no §)

Approach: no advice (tier quick). `handle()` in `scripts/worktree-prune.sh` keeps every worktree that is not a card
worktree silently. An app checkout (`$MAIN/.claude/worktrees/<name>`, exactly one level) that is on a branch, is not
the checkout running the script, is clean (`git --no-optional-locks -C <path> status --porcelain` empty) and holds no
registered worktree under it now gets one line, cheapest test first:

- no commits beyond the base (`rev-list --count` 0, no `gh` call) → `[app]   <path> idle (no commits beyond <base>; branch <b>)`
- else `merged_reason` (pr, tree, cherry, as for `.worktrees/`) → `[app]   <path> merged (<reason>; branch <b>)`

Unmerged, net to no change, dirty, detached, or holding a card worktree under it → no line. Nothing is removed, no
branch deleted, its schema stays claimed (the app owns the checkout; the lead archives the session). `--dry-run`
prints the same lines. The summary adds `, <k> app checkout(s) listed`.

Beyond the card's Acceptance, approved by the lead before this plan (review r1 #1, "Liệt kê cả 2 nhóm"): the idle
group is listed too. On the real main checkout that is about 63 of 65 app checkouts (4 merged, 59 idle; 2 detached
are not listed) [count re-read in the PR]. Cost (review r1 #2): one `git status` and one `rev-list` per app checkout,
`gh` only for the few with commits (4 today, about 0.8 s each), instead of `gh` for all 63 (about 51 s). Not seen by
`status`: a nested `.worktrees/` checkout, so a checkout holding one is never listed. Session (dev-lead) writes
`scripts/` (interactive, as B1.103–B1.109).

## Files

| File                        | Change                                                                                  | Why               |
| --------------------------- | --------------------------------------------------------------------------------------- | ----------------- |
| `scripts/worktree-prune.sh` | `is_app_checkout`; `handle()` lists idle or merged clean app checkouts; header; summary | Acceptance 1–2    |
| `scripts/prune-smoke.sh`    | P16–P21 and their fixture; header                                                       | Test line, Acc. 3 |
| `scripts/CLAUDE.md`         | `worktree-prune.sh` and `prune-smoke.sh` rows name the `[app]` lines and P1–P21         | Acceptance 1      |
| `backlog/work/B1.112/*`     | plan, review, pr-body                                                                   | pipeline          |

## Interfaces touched

```bash
scripts/worktree-prune.sh [--dry-run] [--base main] [--all] [--no-fetch]   # flags and exit codes unchanged
# new lines:  [app]   <path> idle (no commits beyond <base>; branch <b>)
#             [app]   <path> merged (<pr #n|tree|cherry>; branch <b>)
# summary:    [prune] done: <n> worktree(s) removed, <g> gone worktree(s) cleaned, <k> app checkout(s) listed (base …)
is_app_checkout <path>   # 0 for $MAIN/.claude/worktrees/<name>, one level, no deeper
```

## Verification

Precondition (review r1 #3): `scripts/prune-smoke.sh` needs the compose Postgres up (`docker compose up -d` in the main
checkout); the red step, the green step and the hand mutants stop if it is down. Lint, typecheck, `pnpm test` and the
`--dry-run` on the real checkout do not need it.

- `test(scripts): B1.112 prune-smoke lists idle and merged app checkouts` (no `(red)` marker: not vitest, B1.106),
  alone. Fixture beside `A` (`claude/app`, untouched, so P1–P15 do not move): `A2` commit squash-merged on origin;
  `A3` the same plus an uncommitted edit; `A4` an unmerged commit; `A5` no commits; `D` a merged worktree at
  `.claude/worktrees/x/deep`. P16 `A2` listed `merged (`, its directory, branch and schema still there after a run and
  after `--dry-run`; P17 `A3` not listed (dirty); P18 `A4` not listed (unmerged); P19 `A5` listed `idle (`; P20 `A`
  not listed (holds card worktrees); P21 `D` not listed (deeper than one level), and the summary counts 2. Red on the
  base: P16, P19 and P21's count fail (no `[app]` line, no count); P17, P18, P20 pass (nothing listed today).
- `chore(scripts): B1.112 worktree-prune lists idle and merged app checkouts`, smoke untouched: `scripts/prune-smoke.sh`
  → 21 ok, 0 FAIL under `/bin/bash` 3.2 (in no CI job, as today). Hand mutants: drop the clean check → P17; drop the
  nested-worktree check → P20; treat any non-card worktree as an app checkout → P21; remove instead of list → P16;
  call `gh` before the count → no probe (timing), stated.
- `scripts/worktree-prune.sh --dry-run` on the real main checkout: the `[app]` counts by kind, and `git worktree list
| wc -l` unchanged.
- `pnpm lint && pnpm typecheck` exit 0; `pnpm test` 403; mutation: CI only, no src/lib or src/actions change;
  `next-task.sh --check B1.112`, `check-plan-scope.sh`, `check-backlog.sh` OK; CI green.

## Work breakdown

| Step | Role     | Produces                        | Commit                                                                      |
| ---- | -------- | ------------------------------- | --------------------------------------------------------------------------- |
| 1    | session  | P16–P21 and fixture             | `test(scripts): B1.112 prune-smoke lists idle and merged app checkouts`     |
| 2    | session  | listing, header, summary, guide | `chore(scripts): B1.112 worktree-prune lists idle and merged app checkouts` |
| 3    | reviewer | diff review (≤ 3)               | `docs(backlog): B1.112 review pass N`                                       |

Plan review: approved, round 2 · Plan approved by: lead, 2026-12-10 · Rounds: 1 (plan round 2: review r1 findings 1–4; the idle group
chosen by the lead)
