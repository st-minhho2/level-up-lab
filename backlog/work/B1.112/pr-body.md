## Item

B1.112 — Merged app checkouts under `.claude/worktrees/` pile up: `worktree-prune.sh` never lists them (tooling, no
spec section)

- spec: none — tooling (`scripts/worktree-prune.sh`, `scripts/prune-smoke.sh`); no `src/` change, no section
- test: `scripts/prune-smoke.sh` P16–P21: red before the listing exists, green after
- acceptance: all three clauses of the card, plus the idle group the lead chose before plan approval

## Plan

Copied from `backlog/work/B1.112/plan.md` (plan review approved round 2; `Plan approved by: lead, 2026-12-10`;
Rounds: 1). See that file for the full text; summary:

An app checkout (`.claude/worktrees/<name>`, one level) on a branch, clean and holding no worktree under it, gets one
line: `idle` when it has no commits beyond the base, `merged` when its branch is merged by the `.worktrees/` rules.
Nothing is removed. The summary counts the listed app checkouts.

| File                        | Change                                                                                  | Why               |
| --------------------------- | --------------------------------------------------------------------------------------- | ----------------- |
| `scripts/worktree-prune.sh` | `is_app_checkout`; `handle()` lists idle or merged clean app checkouts; header; summary | Acceptance 1–2    |
| `scripts/prune-smoke.sh`    | P16–P21 and their fixture; header                                                       | Test line, Acc. 3 |
| `scripts/CLAUDE.md`         | `worktree-prune.sh` and `prune-smoke.sh` rows name the `[app]` lines and P1–P21         | Acceptance 1      |
| `backlog/work/B1.112/*`     | plan, review, pr-body                                                                   | pipeline          |

## Map delta

None (no `src/`, no section).

## Review

`/review-loop`: passes 2/3, clean at round 2 (`backlog/work/B1.112/review.md`, "Diff review (round 1–2)").

| Pass | #   | Finding (file:line)                                                                                          | Source   | Kind     | Disposition      | Justification                                                                                                |
| ---- | --- | ------------------------------------------------------------------------------------------------------------ | -------- | -------- | ---------------- | ------------------------------------------------------------------------------------------------------------ |
| 1    | 1   | `scripts/worktree-prune.sh:221` no probe held "not the checkout running the script" (mutant m3 passed 21/21) | reviewer | coverage | fix now          | P22 (789ade9e) runs the prune from inside idle A5: A5 not listed, A2 listed, count 1; m3 now fails P22       |
| 2    | —   | no probe for a detached app checkout (`-n "$branch"`)                                                        | reviewer | note     | no change needed | dropping the check prints no line in the usual case; the worst case is an extra listed line, never a removal |

Riskiest unfalsified: the `merged (pr #n)` reason for an app checkout, since the smoke's `gh` shim is offline (P16
reaches tree or cherry); the real dry-run listed the 3 `pr #n` ones (#376, #377, #342). Untrusted text: none tried to
steer.

## Evidence

- AC met: 3/3 (merged app checkouts listed by the `.worktrees/` rules and never removed; dirty or unmerged not
  listed, `--dry-run` the same; probes red then green with counts) plus the idle group the lead chose
- tier: medium
- plan deviations: none
- trace: n/a
- prune-smoke: 22 of 22 ok (`/bin/bash` 3.2, compose Postgres; in no CI job). Red at 5a856d99: 18 of 21, FAIL P16 P19 P21
- hand mutants: no clean check, no nested check, any depth, no trailing `/`, no self-exclusion, remove instead of list: each fails a probe
- real main checkout `--dry-run`: 63 of 65 app checkouts listed (59 idle, 4 merged; 2 detached not listed), worktrees 68 before and after
- pnpm test 403; e2e 91 (reviewer); mutation: CI only, no src/lib or src/actions change

## Checklist

- [x] **Diff matches the approved plan**: no file outside the Files table, no interface outside the list.
- [x] Red commit precedes the change commit; no `feat(` commit touches `*.test.*` or `e2e/**`.
- [x] Every `AC-§.n` of the section is a test title (n/a: no section).
- [x] No new `eslint-disable` / `@ts-ignore` / `@ts-expect-error`; no protected config change.
- [x] Migrations reviewed as SQL (n/a).
- [x] `docs/metrics.md` per-card row (n/a: tooling cards keep none).

🤖 Generated with [Claude Code](https://claude.com/claude-code)
