# B1.110 review

## Plan review (round 1)

Plan at `41b2ab2f` (`docs(backlog): B1.110 plan`). Scope: tooling, no § (card `backlog/plan/E1-todos.md` ### B1.110,
D-29, D-43, D-44).

| Check                                                                          | pass / fail: reason                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| every file in the plan belongs to the section's features (map)                 | pass: no §, no map row; Files are `docs/metrics.md` and `backlog/work/B1.110/*`, the card's "Only `docs/metrics.md` and `backlog/` change" (`plan-files.sh --file` prints exactly those two)                            |
| interfaces follow `ts-style.md`; mutations only in actions; Prisma only in lib | pass: no code, script, env or CI change                                                                                                                                                                                 |
| plan follows `advice.md`'s recommendation or states the deviation              | pass: tier 0 skips advice (dev-lead Loop 2), stated in the Approach line                                                                                                                                                |
| ≤ 7 criteria, every Then measurable, no banned adjective without a number      | pass: the card has 4 acceptance bullets and a numeric Test (`grep -c` → 0); see reason 1 for how the plan breaks that Test                                                                                              |
| verification lists exact commands with expected numbers                        | fail: the card's own Test (`grep -c '2026-10-30' docs/metrics.md` → 0) is missing (1); rows 12, 13, 18 carry a method that does not measure the row or no runnable command (2, 3, 4)                                    |
| work breakdown has skeleton → red → green → map → review, convention subjects  | pass: tier 0 closes with no code (`backlog/CLAUDE.md:25`), so no skeleton/red/green/map; `docs(metrics): …` matches #375, #351; plan review and approval commits are not listed (B1.66's plan lists them), not blocking |
| `Lead approves spec` box, ticked only by a human                               | pass (n/a): no spec section, no box; `Plan approved by:` is empty                                                                                                                                                       |
| no settled D-n contradicted                                                    | pass: D-43 (a repair after the early close reopens, named not repaired) and D-44 (E9 1/3) are kept                                                                                                                      |
| `scripts/next-task.sh --check B1.110`                                          | pass: `[next-task] B1.110: no overlap with any Doing or Review card`                                                                                                                                                    |

Readings I ran on 2026-12-09 (data for the lead, not the card's measurement):
`change-failure-rate.sh B8.1 … B9.3` → 1/6 (B9.1 #346 repaired by #354, the D-44 repair; E8 0/3, E9 1/3);
`… B10.1 … B11.3` → 0/6 (E10 0/3, E11 0/3), so no batch verdict reopens under D-43.
`check-ac-coverage.sh` → OK, 53 shipped sections, 307/307 criteria. `mutation` runs on push to `main`
(`.github/workflows/ci.yml:8-9`, `:99`), so row 21's source exists. `scripts/agent/tier.sh` → `low`.

Verdict: changes requested

1. **The plan's own windows fail the card's Test.** The card's Test is `grep -c '2026-10-30' docs/metrics.md` prints
   0; the plan writes "each reading's command and window … in the row", and its windows for row 12 ("rows dated after
   2026-10-30") and row 18 ("since 2026-10-30") put the string back, as does the card's own third bullet ("since
   2026-10-30"). Row 13's How collected also holds a rule date ("from 2026-10-30 card-filing PRs … count the same
   way") that a rewrite must keep or reword. Trigger: follow the plan literally → `grep -c` prints ≥ 2, the card stays
   red. Add the Test to Verification with its expected 0 and say how a window is written (e.g. "from 2026-10-31",
   "after the previous reading") and what happens to row 13's rule-date note. Confirmed (traced).
2. **Row 12's filter does not measure "repeated mistakes already covered by a rule".** "Rows dated after 2026-10-30
   with Seen > 1" filters on the row's first-seen date and ignores Prevented by: it counts `docs/mistake-log.md:41`
   (2026-11-16, Seen 2, Prevented by "none yet: rulings fixed both"), which no rule covered, and misses an older row
   whose repeat lands after 2026-10-30 (repeats are written in the row as "Again <date>", e.g. `:31` "Again
   2026-11-16"). Count rows whose repeat is dated after the last reading and whose prevention existed before that
   repeat; name the rows found. Confirmed (read the log: five Active rows dated after 2026-10-30 read Seen 2).
3. **Row 18's command truncates the window.** `gh run list --workflow ci.yml --limit 1000` returns the latest 1000
   runs, oldest `2026-10-31T03:12:58Z`; `--created '2026-10-30..2026-11-10'` alone returns 628, so the window holds
   more than 1000 runs and the 1000 cap drops the first day. `gh run list --json` also has no jobs field, so "failed
   job names" needs `gh run view <id> --json jobs` per red run. Query in `--created` slices of < 1000 each and say so
   in the row. Confirmed (ran both).
4. **Row 13 counts a lane that does not exist.** `.claude/rules/planning.md:15` and `backlog/CLAUDE.md` define two
   planned lanes, Filing and Closing; the plan adds a "decision lane", so a D-n PR with no plan line (e.g. #399
   `docs(backlog): D-46 local pre-merge review`) would read as planned against the 100 % target. Count such PRs as
   misses, or state the new counting rule as a deviation the lead approves with this plan. Row 13 also names no
   runnable command (`gh pr list … --json number,body,files` with the filter). Confirmed (traced).
5. **A cost the plan does not state: two stale CFR readings stay, one now wrong.** E7 b1 and b2 read "0/3 (pending,
   window to 2026-11-28/29)" and the Parallel delivery CFR row "14-day window closes 2026-11-16". I ran
   `change-failure-rate.sh B7.1 … B7.6` → 1/6: B7.5 (#323) repaired_by #354, sharing `src/components/todo-form.tsx`;
   #354 is D-44's repair of B9.1, so this is likely a mechanical false positive, but E7 b2's "0/3" is no longer what
   the table's rule reads (its verdict, "misses throughput", does not change). Batches 6 and 7 → 0/6. The card names
   only E8–E11: say whether this card records them (same file, name the rows) or a follow-up card does (D-25).
6. **"Autonomous CFR" names no row.** The Files cell lists "Autonomous CFR", but the Autonomous delivery practice rows
   (`docs/metrics.md:26`, `:27`) are Unattended and No-rework; the card asks that "the 'Autonomous delivery' rows show
   the reading with its date". Name the rows and notes that change (26, 27, the E8–E11 table rows 101–104, notes
   at 118 and 127) so the diff review can compare. Confirmed (read).
7. **Rows 10, 14, 17 cannot tell the local reviewer's comments from the lead's.** Since #400 (B1.111, D-46)
   `scripts/agent/review-pr.sh:199-209` posts blocking findings with `gh pr comment` under the lead's own login, marked
   `<!-- review-pr:<oid> -->`. Counting "lead reviews or change requests" / "human comments" by author counts those
   as human. Exclude comments carrying that marker and say so in the rows. Confirmed in code; whether any such comment
   exists yet I did not check.
