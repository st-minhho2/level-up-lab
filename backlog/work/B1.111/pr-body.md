## Item

B1.111 — The CI reviewer has never run: `review.yml` ends green without a key (D-26) (tooling, no spec section;
D-46 option D)

- spec: none — tooling (`scripts/agent/review-pr.sh` and its smoke; D-26, D-46); no `src/` change, no section
- test: `scripts/agent/review-pr-smoke.sh` V1–V17: red before the script exists, green after
- acceptance: all five clauses of the card (same-repository non-draft PR only; read tools plus the one posting
  command, which is the script's; blocking findings only, none on a clean diff; no new credential, `review.yml`
  unchanged; smoke in CI's `guards` job, bash 3.2-safe, `scripts/CLAUDE.md` names the script)

## Plan

Copied from `backlog/work/B1.111/plan.md` (plan review approved round 2; `Plan approved by: lead, 2026-12-09`;
Rounds: 1). See that file for the full text; summary:

`review-pr.sh <pr>` runs `claude -p --agent reviewer` with `--tools Read,Grep,Glob` on a throwaway detached checkout
of the PR head whose `.claude/` and every `CLAUDE.md` are the base's; the script posts at most one `gh pr comment`
when the verdict is `BLOCKING: <n>`, n ≥ 1, marked with the head sha so a rerun posts nothing. Exit 0 done, 1
refused, 2 review failed, 3 head moved. The lead's approval records the reading that the one posting command is the
script's, not the model's.

| File                               | Change                                                           | Why               |
| ---------------------------------- | ---------------------------------------------------------------- | ----------------- |
| `scripts/agent/review-pr.sh`       | add: refusals, checkout, run, first-line gate, one post, cleanup | Acceptance 1–4    |
| `scripts/agent/review-pr-smoke.sh` | add: probes V1–V17, `claude`/`gh` shims                          | Test line, Acc. 5 |
| `.github/workflows/ci.yml`         | `guards`: one unconditional step, `apt-get update` + `jq`, smoke | Acceptance 5      |
| `scripts/CLAUDE.md`                | two table rows                                                   | Acceptance 5      |
| `backlog/work/B1.111/*`            | plan, review, pr-body                                            | pipeline          |

## Map delta

None (no `src/`, no section).

## Review

`/review-loop`: passes 3/3, clean at round 3 (`backlog/work/B1.111/review.md`, "Diff review (round 1–3)").

| Pass | #   | Finding (file:line)                                                                                                              | Source   | Kind        | Disposition      | Justification                                                                                                          |
| ---- | --- | -------------------------------------------------------------------------------------------------------------------------------- | -------- | ----------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 1    | 1   | `review-pr.sh:95` head instruction files with a non-ASCII path, a lowercase `claude.md` or `CLAUDE.local.md` survive the restore | reviewer | security    | fix now          | V18 red (injected=3), fixed in d0a8abc0: judged on disk, case-folded, leftover fails                                   |
| 1    | 2   | `review-pr.sh:167` anyone's comment could carry the "already posted" marker                                                      | reviewer | security    | fix now          | V19 red, fixed in d0a8abc0: only `viewerDidAuthor` comments count (field read from a live `gh` comment JSON)           |
| 1    | 3   | `review-pr.sh:140` an init line after `REVIEW_INIT_WAIT`, or none, skipped the tools check                                       | reviewer | correctness | fix now          | V20 red (late Bash init posted), fixed in d0a8abc0: deadline stop and a second check after the run                     |
| 1    | 4   | lines 78 (ref delete) and 149 (plugins/MCP) had no probe                                                                         | session  | test gap    | fix now          | V22, V21 added in 4f11b9f2; both pass                                                                                  |
| 2    | 1   | `review-pr.sh:101` `find -type f` skips a head-added `CLAUDE.md` symlink                                                         | reviewer | security    | fix now          | V18 red (symlink=present), fixed in 21477ee8: `! -type d`                                                              |
| 2    | 2   | leftover check had no probe                                                                                                      | reviewer | test gap    | fix now          | V23 (newline-named folder, PR 8): exit 2, no run, no post; deleting the line fails V23                                 |
| 3    | —   | a nested symlink named `.claude` survives; a non-JSON log line reports "no verdict"                                              | reviewer | note        | no change needed | the run holds Read, Grep, Glob only, so a nested `.claude` adds nothing it can use; the bad line fails closed (exit 2) |

Probe fix before the script existed: 20f0adc4 corrected V4's own pattern (`' -p '` could never match the shim's
`ARGS=-p`), still red 17/17. Riskiest unfalsified: on a live run, whether init under `--agent reviewer` lists only
Read, Grep and Glob; if not, every run exits 2 and posts nothing (fails closed). Untrusted text: none tried to steer.

## Evidence

- AC met: 5/5
- tier: high
- plan deviations: none
- trace: n/a
- review-pr-smoke: 23 probes OK (bash 3.2 local; bash 5 in node:24-bookworm, reviewer)
- red: 17 of 17 FAILED at 20f0adc4; pass 1 probes 3 of 22 FAILED at 4f11b9f2; pass 2 probes 1 of 23 FAILED at ce71eab7
- hand mutants: fork check, CLEAN posts, marker, head re-read, Bash tool, `.claude` restore, result line only: each fails its probe
- pnpm test: 403 passed (403); lint, typecheck exit 0
- mutation: CI only, no src/lib or src/actions change

## Checklist

- [x] **Diff matches the approved plan**: no file outside the Files table, no interface outside the list.
- [x] Red commit precedes the change commit; no `feat(` commit touches `*.test.*` or `e2e/**`.
- [x] Every `AC-§.n` of the section is a test title; mutation on `src/lib` + `src/actions` ≥ 70 % (n/a: no section).
- [x] No new `eslint-disable` / `@ts-ignore` / `@ts-expect-error`; protected config change carries `config-change-approved`.
- [x] Migrations reviewed as SQL (n/a).
- [x] `docs/metrics.md` per-card row filled (n/a: tooling cards keep no per-card row); no known mistake repeated.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
