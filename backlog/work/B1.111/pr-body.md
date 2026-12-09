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

pending

## Evidence

- AC met: pending/5
- tier: high
- plan deviations: none
- trace: n/a

## Checklist

- [ ] **Diff matches the approved plan**: no file outside the Files table, no interface outside the list.
- [ ] Red commit precedes the change commit; no `feat(` commit touches `*.test.*` or `e2e/**`.
- [ ] Every `AC-§.n` of the section is a test title; mutation on `src/lib` + `src/actions` ≥ 70 % (n/a: no section).
- [ ] No new `eslint-disable` / `@ts-ignore` / `@ts-expect-error`; protected config change carries `config-change-approved`.
- [ ] Migrations reviewed as SQL (n/a).
- [ ] `docs/metrics.md` per-card row filled; mistake-log updated if a known mistake repeated.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
