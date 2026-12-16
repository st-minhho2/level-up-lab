# E13 · Todos access three: a failed toggle is the checkbox's description

Epic E13 is a single-card run of the full autonomous-delivery path (D-27, D-29) on a small behavior that no section
excludes, so it needs no D-n. It follows the pattern of E11's failure-message descriptions (§49, §52, §53) for the one
row control that §49 leaves to "other sections": the completion checkbox. It runs spec first, as D-37 to D-45 did:

1. `spec-analyst`, in an attended session, writes the section and adds the card's `Spec:` and `Test:` lines in a
   `docs(spec)` PR; the `reviewer` probes each criterion before the label (D-45).
2. The lead labels the issue `agent-ready` only after that PR merges; `scripts/agent/run.sh <issue>` runs it in the
   runner container.

It runs beside B12.2 and touches none of B12.2's files (`src/app/page.tsx`, `src/components/today-date.tsx`,
`spec/contracts/52-today-date.md`).

### B13.1 · A failed toggle's message is the description of the todo's checkbox

_F53 · section 55_
**Status: Open** — a failed toggle sets the row's message (`src/components/todo-item.tsx:30`
`setError(result.ok ? undefined : (result.fieldErrors.id?.[0] ?? result.fieldErrors.form?.[0]))`), shown as
`<span id={errorId} role="alert">` (`src/components/todo-item.tsx:144`), but the checkbox (`todo-item.tsx:82-89`) has
no `aria-describedby`; only the title field in edit mode points to that message (`todo-item.tsx:104`). §49 leaves the
toggle to other sections (`spec/contracts/47-clear-completed-description.md:77-78`, "the row delete button or the
toggle (other sections)"); §53 keeps the checkbox out of its own scope only (`spec/contracts/51-delete-description.md`,
Out of scope). No Out of scope line excludes it.

- **Acceptance:**
  - While the row's failure message from a toggle (§10) is shown, it is the accessible description of the row's
    checkbox; the checkbox's accessible name stays the todo's title (§5).
  - Before any failure, and once the next toggle succeeds, the checkbox has no `aria-describedby`.
  - No new element, text, role or live region; the §10 text, the alert and the log entry (§11) are unchanged; the
    title field keeps its own description (§6, §10).
  - The section states which control the shared row message describes when it comes from a failed title save rather
    than a toggle.
  - Mounts in `src/components/todo-item.tsx` only; no `src/lib`, `src/actions`, `src/app` change, nothing under
    `prisma/`; contract `spec/contracts/53-toggle-description.md` (section 55; the next free numbers after B12.2's
    section 54 and F52, re-checked on main when the section is written).
- **Tier:** full · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B13.1/`
