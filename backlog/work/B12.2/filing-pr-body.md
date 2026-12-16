Files epic **E12**, card **B12.2**, through the "Filing a card" lane (`backlog/CLAUDE.md`). The checklist is the plan,
so there is no `Plan approved by` line.

B12.2 shows `Today: <YYYY-MM-DD>` under the "Todos" heading: the browser-local day `todayOf`
(`src/lib/todo-overdue.ts:11`) already gives §17, §23 and §31. No Out of scope line excludes it, so no D-n is needed.
It runs spec first: `spec-analyst` writes section 54 (`spec/contracts/52-today-date.md`, F52) and the card's `Spec:`
and `Test:` lines in a `docs(spec)` PR before the issue is labeled `agent-ready`.

Files:

- `backlog/plan/E12-todos-today.md`: epic E12, card B12.2.
- `backlog/README.md`: row E12 (0/0/1/1), total 115/1/38/154, node S154, Remaining row 154.
- `backlog/work/B12.2/filing-pr-body.md`: this body.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
