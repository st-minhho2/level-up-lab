Files epic **E13**, card **B13.1**, through the "Filing a card" lane (`backlog/CLAUDE.md`). The checklist is the plan,
so there is no `Plan approved by` line.

B13.1 makes a failed toggle's message (§10) the accessible description of the row's checkbox, the pattern of §49, §52
and §53. Today only the title field in edit mode points to the row's message (`src/components/todo-item.tsx:104`); the
checkbox has no `aria-describedby`. §49 leaves the toggle to other sections
(`spec/contracts/47-clear-completed-description.md:77-78`) and no Out of scope line excludes it, so no D-n is needed.
It runs spec first: `spec-analyst` writes section 55 (`spec/contracts/53-toggle-description.md`, F53) and the card's
`Spec:` and `Test:` lines in a `docs(spec)` PR before the issue is labeled `agent-ready`. It touches none of B12.2's
files.

Files:

- `backlog/plan/E13-todos-access-three.md`: epic E13, card B13.1.
- `backlog/README.md`: row E13 (0/0/1/1), total 115/1/39/155, node S155, Remaining row 155.
- `backlog/work/B13.1/filing-pr-body.md`: this body.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
