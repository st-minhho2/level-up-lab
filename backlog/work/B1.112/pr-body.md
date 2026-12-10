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

pending

## Evidence

- AC met: pending/3
- tier: medium
- plan deviations: none
- trace: n/a

## Checklist

- [ ] **Diff matches the approved plan**: no file outside the Files table, no interface outside the list.
- [ ] Red commit precedes the change commit; no `feat(` commit touches `*.test.*` or `e2e/**`.
- [ ] Every `AC-§.n` of the section is a test title (n/a: no section).
- [ ] No new `eslint-disable` / `@ts-ignore` / `@ts-expect-error`; no protected config change.
- [ ] Migrations reviewed as SQL (n/a).
- [ ] `docs/metrics.md` per-card row (n/a: tooling cards keep none).

🤖 Generated with [Claude Code](https://claude.com/claude-code)
