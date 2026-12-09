# B1.111 plan — a local pre-merge review of a PR under the lead's login (tooling, no §; D-46 option D)

Approach: A from `advice.md`. `scripts/agent/review-pr.sh <pr>` runs `claude -p --agent reviewer` with read tools only
(`--tools Read,Grep,Glob`, no Bash, no network, no write), on a throwaway detached checkout of the PR head whose
`.claude/` and every `CLAUDE.md` are restored from the base (review r1 #4: head-side instructions could force a silent
`CLEAN`); the **script** posts at most one `gh pr comment`. Reading of the card's
"read-only plus one command that posts" and its Test line "the read tools plus the one comment command": the run is
read-only and the one posting command is the script's (stricter than B, where the model would hold `Bash(gh pr
comment …)`); the lead's `approve` records this reading. Costs: the reviewer's diff-review gates, probes and
`review.md` are not available read-only (findings by reading only; CI still runs the gates); `--agent` with `--tools`
on this claude build is [unverified] until one live run (the smoke uses shims); if the agent's frontmatter tools leak
into the init line, the init check kills every run (fails closed, exit 2, no review). The base's Stop hook
(`require-review.sh`) blocks the run's first stop on a PR touching `src/`, `e2e/`, `prisma/` (review r1 #1, probed):
the verdict is read from the last assistant text that opens with `BLOCKING: <n>` or `CLEAN`, not only the result
line, and the prompt asks for the verdict block again unchanged after any hook message; the gate is never seeded
(invariant 8). Risk tier **high** (`scripts/agent/`,
`.github/`) → the lead's `approve`; the PR carries `config-change-approved` (D-19). Session writes `scripts/` and
`ci.yml` (interactive, as B1.103–B1.109). Not touched: `review.yml`, `reviewer.md`, `run.sh` (a shared `lib.sh` is a
follow-up card).

## Files

| File                               | Change                                                           | Why               |
| ---------------------------------- | ---------------------------------------------------------------- | ----------------- |
| `scripts/agent/review-pr.sh`       | add: refusals, checkout, run, first-line gate, one post, cleanup | Acceptance 1–4    |
| `scripts/agent/review-pr-smoke.sh` | add: probes V1–V17 (below), `claude`/`gh` shims                  | Test line, Acc. 5 |
| `.github/workflows/ci.yml`         | `guards`: one unconditional step, `apt-get update` + `jq`, smoke | Acceptance 5      |
| `scripts/CLAUDE.md`                | two table rows                                                   | Acceptance 5      |
| `backlog/work/B1.111/*`            | plan, review, pr-body                                            | pipeline          |

## Interfaces touched

```bash
scripts/agent/review-pr.sh <pr>   # exit 0 review done: CLEAN, posted, or already posted for this head sha
#   1 refused "[review-pr] <why>" · 2 review failed (is_error, turn/budget limit, init kill, no verdict) · 3 head moved
#   before the post (rerun); every non-0 names its reason on stderr (review r1 #2)
# refuses: RUNNER_CHILD set; no claude; not logged in; PR cross-repository, draft or not OPEN (no claude call)
# env: RUNNER_CLAUDE, RUNNER_MODEL (as run.sh), REVIEW_MAX_TURNS=25, REVIEW_BUDGET_USD=2, RUNNER_RUNS
# checkout: git worktree add --detach <tmp>/wt <headRefOid> under mktemp -d /tmp/level-up-lab-review.XXXXXX;
#           .claude/ and every CLAUDE.md restored from origin/<base> (a CLAUDE.md the base lacks is removed);
#           pr.diff (git diff origin/<base>...<oid>) and pr-body.md written there
# run: claude -p --agent reviewer --tools Read,Grep,Glob --allowedTools Read,Grep,Glob --permission-mode dontAsk
#      --setting-sources project --strict-mcp-config --max-turns/--max-budget-usd --output-format stream-json --verbose
#      prompt on stdin, no PR text in argv; init tools outside Read,Grep,Glob → killed, nothing posted
# post: only when is_error=false and the last assistant text opening with a verdict says `BLOCKING: <n>`, n ≥ 1;
#       head sha re-read unchanged;
#       no earlier comment holds `<!-- review-pr:<sha> -->`; body = fixed header + findings + marker, ≤ 60 000 chars
# log: $RUNS/review-pr/<pr>/<UTC>-<pid>.jsonl|.err|.exit; trap removes the checkout and its tmp dir
```

## Verification

- `test(agent): B1.111 review-pr-smoke probes` (no `(red)` marker: not vitest, B1.106), committed alone. Red on
  `57730126`: `review-pr.sh` is absent, every probe that runs it FAILs on its assertion; count stated in the commit.
- `chore(agent): B1.111 review-pr.sh runs the reviewer read-only and posts once`, smoke untouched:
  `/bin/bash scripts/agent/review-pr-smoke.sh` → "17 probes OK" (bash 3.2) and the same under CI's bash 5.
  Probes: V1 fork, V2 draft, V3 not OPEN refused (exit 1, no claude) · V4 exact argv (no Bash, no PR text) · V5
  `CLEAN` → exit 0, no post · V6 `BLOCKING: 2` → one post with marker · V7 rerun same sha → exit 0, no post · V8 head
  moved → exit 3, no post · V9 init Bash → killed, exit 2 · V10 is_error, max turns, no result, `REVIEW:` first line
  → exit 2 each · V11 `RUNNER_CHILD` → 1 · V12 not logged in → 1 · V13 one `.jsonl/.err/.exit` · V14 checkout and
  tmp gone after end and TERM; `.claude/`, root and nested `CLAUDE.md` are the base's, a head-added `CLAUDE.md` gone
  · V15 injection body: no gh call but view, comment list, one comment · V16 `ci.yml` `guards` runs the smoke after
  `apt-get update` (grep; `review.yml` unchanged is plan-scope's, not in Files) · V17 `BLOCKING: 1` text, then a Stop
  hook block, then a non-verdict result → posts the BLOCKING verdict once, exit 0.
  Mutants by hand: drop the fork check → V1 fails; post on `CLEAN` → V5; drop the marker look-up → V7; drop the
  head re-read → V8; add Bash to `--tools` → V4, V9; skip the restore → V14; read only the result line → V17.
- `pnpm lint && pnpm typecheck` exit 0; `pnpm test` 403 before and after; mutation: CI only, no src/lib or
  src/actions change; `next-task.sh --check B1.111`, `check-plan-scope.sh`, `check-backlog.sh` OK; CI green incl. the
  new `guards` step. One live run on a real PR after merge is the lead's [unverified here].

## Work breakdown

| Step | Role     | Produces          | Commit                                                                         |
| ---- | -------- | ----------------- | ------------------------------------------------------------------------------ |
| 1    | session  | smoke V1–V17      | `test(agent): B1.111 review-pr-smoke probes`                                   |
| 2    | session  | script, ci, guide | `chore(agent): B1.111 review-pr.sh runs the reviewer read-only and posts once` |
| 3    | reviewer | diff review (≤ 3) | `docs(backlog): B1.111 review pass N`                                          |

Plan review: approved, round 2 · Plan approved by: lead, 2026-12-09 · Rounds: 1 (plan round 2: review round 1, findings 1–4)
