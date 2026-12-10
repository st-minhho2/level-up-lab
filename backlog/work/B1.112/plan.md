# B1.112 plan — Merged app checkouts under `.claude/worktrees/` pile up: `worktree-prune.sh` never lists them (tooling, no §)

Approach: no advice (tier quick). `handle()` in `scripts/worktree-prune.sh` keeps every worktree that is not a card
worktree silently (`! is_card_worktree … → claimed`). An app checkout (`$MAIN/.claude/worktrees/<name>`, one level)
on a branch, not the checkout running the script, now gets `merged_reason` (pr, tree, cherry, the same rules as
`.worktrees/`); merged and clean (`git -C <path> status --porcelain` empty) → one line `[app]   <path> merged
(<reason>; branch <branch>)`. Nothing else changes: it is never removed, its branch never deleted, its schema stays
claimed (the app owns the checkout; the lead archives the session). Unmerged, no commits beyond the base, net to no
change, or dirty → no line. `--dry-run` prints the same lines (the listing runs nothing). The summary line adds
`, <k> merged app checkout(s) listed`. Session (dev-lead) writes `scripts/` (interactive, as B1.103–B1.109).

## Files

| File                        | Change                                                                                  | Why               |
| --------------------------- | --------------------------------------------------------------------------------------- | ----------------- |
| `scripts/worktree-prune.sh` | `is_app_checkout`; `handle()` lists a merged, clean app checkout; header; summary count | Acceptance 1–2    |
| `scripts/prune-smoke.sh`    | P16–P18: app checkouts merged, dirty, unmerged; header                                  | Test line, Acc. 3 |
| `scripts/CLAUDE.md`         | `worktree-prune.sh` and `prune-smoke.sh` rows name the `[app]` listing, P1–P18          | Acceptance 1      |
| `backlog/work/B1.112/*`     | plan, review, pr-body                                                                   | pipeline          |

## Interfaces touched

```bash
scripts/worktree-prune.sh [--dry-run] [--base main] [--all] [--no-fetch]   # unchanged flags and exit codes
# new output line, once per merged and clean app checkout:  [app]   <path> merged (<pr #n|tree|cherry>; branch <b>)
# summary: [prune] done: <n> worktree(s) removed, <g> gone worktree(s) cleaned, <k> merged app checkout(s) listed (base …)
is_app_checkout <path>   # 0 for $MAIN/.claude/worktrees/<name>, one level, no deeper
```

## Verification

- `test(scripts): B1.112 prune-smoke lists merged app checkouts` (no `(red)` marker: not vitest, B1.106), alone.
  Fixture: two more app checkouts beside `A` (`claude/app` stays as it is, no commits, so P1–P15 do not move):
  `A2` with a commit squash-merged on origin; `A3` the same, then an uncommitted edit; `A4` with an unmerged commit.
  P16 `A2` listed as `[app]` with `merged (`, its directory, branch and schema still there after the run and after
  `--dry-run`; P17 `A3` not listed (dirty); P18 `A4` and `A` not listed, the summary counts 1. Red on the base:
  P16 and P18's count fail (no `[app]` line, no count), P17 passes (nothing listed today); counts stated.
- `chore(scripts): B1.112 worktree-prune lists merged app checkouts`, smoke untouched: `scripts/prune-smoke.sh` →
  P1–P18 all pass under `/bin/bash` 3.2 with the compose Postgres up (it is in no CI job, as today). Hand
  mutants: drop the clean check → P17 fails; drop `is_app_checkout` → P16; remove instead of list → P16.
- `scripts/worktree-prune.sh --dry-run` on the real main checkout lists the merged ones of its 65 app checkouts and
  changes nothing (`git worktree list | wc -l` before and after) [count stated in the PR].
- `pnpm lint && pnpm typecheck` exit 0; `pnpm test` 403; mutation: CI only, no src/lib or src/actions change;
  `next-task.sh --check B1.112`, `check-plan-scope.sh`, `check-backlog.sh` OK; CI green.

## Work breakdown

| Step | Role     | Produces                        | Commit                                                             |
| ---- | -------- | ------------------------------- | ------------------------------------------------------------------ |
| 1    | session  | P16–P18 and fixture             | `test(scripts): B1.112 prune-smoke lists merged app checkouts`     |
| 2    | session  | listing, header, summary, guide | `chore(scripts): B1.112 worktree-prune lists merged app checkouts` |
| 3    | reviewer | diff review (≤ 3)               | `docs(backlog): B1.112 review pass N`                              |

Plan review: pending · Plan approved by: · Rounds: 1
