# E12 · Todos today: show the day the app counts as today

Epic E12 is a single-card trial of the full autonomous-delivery path (D-27, D-29) on a small, new behavior that no
section excludes, so it needs no D-n. It runs spec first, as D-37 to D-45 did:

1. `spec-analyst`, in an attended session, writes the section and adds the card's `Spec:` and `Test:` lines in a
   `docs(spec)` PR.
2. The lead labels the issue `agent-ready` only after that PR merges; `scripts/agent/run.sh <issue>` runs it in the
   runner container.

B12.1 is not used: that id went to issue #406 (closed) and an unpushed runner branch (deleted) before any card was
filed; ids are never reused (`backlog/CLAUDE.md`).

### B12.2 · The page shows today's date under the heading

_F52 · section 54_
**Status: Open** — `src/app/page.tsx:42` renders `<h1 className="text-2xl font-semibold">Todos</h1>` and nothing on
the page names the day the app counts as today. Yet §17 (overdue), §23 (overdue count) and §31 (due today) judge each
due date against the browser's local calendar day, `todayOf(new Date())` (`src/lib/todo-overdue.ts:11`), computed only
inside `src/components/overdue-count.tsx:18` and `src/components/todo-due-date.tsx:56`. No section shows that day, and
no Out of scope line excludes showing it.

- **Acceptance:**
  - Under the "Todos" heading the page shows `Today: <YYYY-MM-DD>`, the same browser-local day `todayOf` gives §17,
    §23 and §31.
  - The server's HTML holds no date (the server cannot know the browser's day); the date appears once the page is
    hydrated, as `OverdueCount` does.
  - Not a live region and not a control; no locale formatting, no weekday, no time of day, no update at midnight.
  - Mounts in a new client component `src/components/today-date.tsx`, rendered once by `src/app/page.tsx`; reuses
    `todayOf`; no `src/lib` or `src/actions` change, nothing under `prisma/`; contract `spec/contracts/52-today-date.md`
    (section 54).
- **Tier:** full · **Depends on:** — · **Owner:** Lead · **Size:** S [estimate]
- **Work:** `work/B12.2/`
