# B1.111 plan — a local pre-merge review of a PR under the lead's login (tooling, no §; D-46 option D)

Approach: A from `advice.md`. `scripts/agent/review-pr.sh <pr>` runs `claude -p --agent reviewer` with read tools only
(`--tools Read,Grep,Glob`, no Bash, no network, no write), on a throwaway detached checkout of the PR head whose
`.claude/` is restored from the base; the **script** posts at most one `gh pr comment`. Reading of the card's
"read-only plus one command that posts" and its Test line "the read tools plus the one comment command": the run is
read-only and the one posting command is the script's (stricter than B, where the model would hold `Bash(gh pr
comment …)`); the lead's `approve` records this reading. Costs: the reviewer's diff-review gates, probes and
`review.md` are not available read-only (findings by reading only; CI still runs the gates); `--agent` with `--tools`
on this claude build is [unverified] until one live run (the smoke uses shims). Risk tier **high** (`scripts/agent/`,
`.github/`) → the lead's `approve`; the PR carries `config-change-approved` (D-19). Session writes `scripts/` and
`ci.yml` (interactive, as B1.103–B1.109). Not touched: `review.yml`, `reviewer.md`, `run.sh` (a shared `lib.sh` is a
follow-up card).

## Files

| File                               | Change                                                           | Why               |
| ---------------------------------- | ---------------------------------------------------------------- | ----------------- |
| `scripts/agent/review-pr.sh`       | add: refusals, checkout, run, first-line gate, one post, cleanup | Acceptance 1–4    |
| `scripts/agent/review-pr-smoke.sh` | add: probes V1–V16 (advice "Test strategy"), `claude`/`gh` shims | Test line, Acc. 5 |
| `.github/workflows/ci.yml`         | `guards`: one step, `apt-get install -y -qq jq` then the smoke   | Acceptance 5      |
| `scripts/CLAUDE.md`                | two table rows                                                   | Acceptance 5      |
| `backlog/work/B1.111/*`            | plan, review, pr-body                                            | pipeline          |

## Interfaces touched

```bash
scripts/agent/review-pr.sh <pr>   # exit 0 reviewed (posted or not, reason on stderr) · 1 refused "[review-pr] <why>"
# refuses: RUNNER_CHILD set; no claude; not logged in; PR cross-repository, draft or not OPEN (no claude call)
# env: RUNNER_CLAUDE, RUNNER_MODEL (as run.sh), REVIEW_MAX_TURNS=25, REVIEW_BUDGET_USD=2, RUNNER_RUNS
# checkout: git worktree add --detach <tmp>/wt <headRefOid> under mktemp -d /tmp/level-up-lab-review.XXXXXX;
#           .claude/ restored from origin/<base>; pr.diff (git diff origin/<base>...<oid>) and pr-body.md written there
# run: claude -p --agent reviewer --tools Read,Grep,Glob --allowedTools Read,Grep,Glob --permission-mode dontAsk
#      --setting-sources project --strict-mcp-config --max-turns/--max-budget-usd --output-format stream-json --verbose
#      prompt on stdin, no PR text in argv; init tools outside Read,Grep,Glob → killed, nothing posted
# post: only when is_error=false and the first result line is `BLOCKING: <n>`, n ≥ 1; head sha re-read unchanged;
#       no earlier comment holds `<!-- review-pr:<sha> -->`; body = fixed header + findings + marker, ≤ 60 000 chars
# log: $RUNS/review-pr/<pr>/<UTC>-<pid>.jsonl|.err|.exit; trap removes the checkout and its tmp dir
```

## Verification

- `test(agent): B1.111 review-pr-smoke probes` (no `(red)` marker: not vitest, B1.106), committed alone. Red on
  `57730126`: `review-pr.sh` is absent, every probe that runs it FAILs on its assertion; count stated in the commit.
- `chore(agent): B1.111 review-pr.sh runs the reviewer read-only and posts once`, smoke untouched:
  `/bin/bash scripts/agent/review-pr-smoke.sh` → "16 probes OK" (bash 3.2) and the same under CI's bash 5.
  Mutants by hand: drop the fork check → V1 fails; post on `CLEAN` → V5; drop the marker look-up → V7; drop the
  head re-read → V8; add Bash to `--tools` → V4, V9; skip the `.claude` restore → V14.
- `pnpm lint && pnpm typecheck` exit 0; `pnpm test` 403 before and after; mutation: CI only, no src/lib or
  src/actions change; `next-task.sh --check B1.111`, `check-plan-scope.sh`, `check-backlog.sh` OK; CI green incl. the
  new `guards` step. One live run on a real PR after merge is the lead's [unverified here].

## Work breakdown

| Step | Role     | Produces          | Commit                                                                         |
| ---- | -------- | ----------------- | ------------------------------------------------------------------------------ |
| 1    | session  | smoke V1–V16      | `test(agent): B1.111 review-pr-smoke probes`                                   |
| 2    | session  | script, ci, guide | `chore(agent): B1.111 review-pr.sh runs the reviewer read-only and posts once` |
| 3    | reviewer | diff review (≤ 3) | `docs(backlog): B1.111 review pass N`                                          |

Plan review: pending · Plan approved by: · Rounds: 1
