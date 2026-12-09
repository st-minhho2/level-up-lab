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

## Plan review (round 2)

Plan at `56ea39a6` (`docs(backlog): B1.110 plan round 2 -- review r1 findings 1-7`).

| Check                                                                          | pass / fail: reason                                                                                                                                                                 |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| every file in the plan belongs to the section's features (map)                 | pass: no §; Files still `docs/metrics.md` and `backlog/work/B1.110/*`; the rows are named (10, 12–14, 16–22, 24, 85, 99–104, 118, 127; I read each line)                            |
| interfaces follow `ts-style.md`; mutations only in actions; Prisma only in lib | pass: no code                                                                                                                                                                       |
| plan follows `advice.md`'s recommendation or states the deviation              | pass: tier 0, no advice; reading E7 and parallel batches 6–7 is beyond the card's Acceptance and stated for the lead                                                                |
| ≤ 7 criteria, every Then measurable, no banned adjective without a number      | pass: the card's Test is in Verification with its expected 0                                                                                                                        |
| verification lists exact commands with expected numbers                        | fail: rows 10, 13, 14, 17 and 18 start at 2026-10-31, but the previous reading ended at #41 (merged 2026-10-30T01:42Z), so PRs #42–#62 and their CI runs are in neither reading (1) |
| work breakdown has skeleton → red → green → map → review, convention subjects  | pass: tier 0 deviation as in round 1                                                                                                                                                |
| `Lead approves spec` box, ticked only by a human                               | pass (n/a): no section; `Plan approved by:` empty                                                                                                                                   |
| no settled D-n contradicted                                                    | pass: D-43 and D-44 kept; my reading on 2026-12-09 changes no E8–E11 verdict (E8 0/3, E9 1/3 by #354, E10 0/3, E11 0/3)                                                             |
| `scripts/next-task.sh --check B1.110`                                          | pass: `[next-task] B1.110: no overlap with any Doing or Review card` (round 1; the revision changes only plan.md and review.md)                                                     |

Round 1 findings: #1 fixed (windows not named by the old date, `grep -c` → 0 in Verification); #2 fixed (a repeat
counts only when its prevention existed first; "none yet" excluded); #3 fixed (`--status failure`, one-week
`--created` slices, `gh run view --json jobs` per red run); #4 fixed (no decision lane; #399 is a miss; command
given); #5 fixed (E7, batches 6–7, row 24, note 85 read; E7's 1/6 named a possible false positive, stated for the
lead); #6 fixed (rows named); #7 fixed (`<!-- review-pr:` comments left out).

Verdict: changes requested

1. **A 21-PR gap between the old reading and the new window.** The rows being replaced read "#1–#41" (rows 10, 13,
   14, 17) and "123 runs … no red run after #26" (row 18). #41 merged at `2026-10-30T01:42:08Z`; the new commands
   start at `merged:>=2026-10-31` and `--created` from 2026-10-31. Trigger: PRs #42–#62 (21 PRs, among them the card
   PRs #46, #50, #52, #57, #60) merged before `2026-10-31T00:00Z`, and 52 CI runs (2 failed) were created between
   #41's merge and the end of that day (`gh run list --created '2026-10-30T01:42:08Z..2026-10-30T23:59:59Z'`). After
   this card those PRs and runs are in neither reading, so a multi-file PR without a plan or a lint failure there is
   never counted against a 100 % or 0 target. Fix: name the window by PR number, "after #41" (e.g. `gh pr list
--state merged --limit 500 --json number,… --jq '.[] | select(.number > 41)'`), and for row 18 start the first
   slice at #41's merge time, written in the cell as "after #41's merge", so `grep -c '2026-10-30'` still reads 0.
   Confirmed (ran both queries).

Not blocking: the card's Acceptance says "the 'Autonomous delivery' rows show the reading with its date". The plan
reads that as the batch table rows 101–104, which the card's Test also names. The practice rows 26 and 27 say "E10
and E11 are the two consecutive batches" with the date 2026-11-16. D-43 kept that verdict provisional until this
re-check, so rows 26–27 stay dated 2026-11-16 unless the plan adds them. The plan's Approach also says E7 b2's
"verdict unchanged". That holds for its outcome, a miss, but the verdict cell names only throughput. If the CFR cell
reads 1/3, the diff review will expect the cell to say whether CFR is a second miss or a false positive.

## Plan review (round 3)

Plan at `a3e3a663` (`docs(backlog): B1.110 plan round 3 -- review r2 finding 1, windows after #41`). The reviewer
role turns a third round into "Waiting on human". The lead's allowance for this round ("Cho review vòng 3") reached me
only through the coordinator's relay, so I keep that rule.

| Check                                                                          | pass / fail: reason                                                                                                                                              |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| every file in the plan belongs to the section's features (map)                 | pass: Files unchanged since round 2 (`docs/metrics.md`, `backlog/work/B1.110/*`)                                                                                 |
| interfaces follow `ts-style.md`; mutations only in actions; Prisma only in lib | pass: no code                                                                                                                                                    |
| plan follows `advice.md`'s recommendation or states the deviation              | pass: tier 0; E7 and batches 6–7 beyond Acceptance, stated for the lead                                                                                          |
| ≤ 7 criteria, every Then measurable, no banned adjective without a number      | pass                                                                                                                                                             |
| verification lists exact commands with expected numbers                        | pass: every PR window is `.number > 41`, row 18's first slice starts at #41's merge time, row 19 is "after #41"; `grep -c '2026-10-30' docs/metrics.md` → 0 kept |
| work breakdown has skeleton → red → green → map → review, convention subjects  | pass: tier 0 deviation as in rounds 1–2                                                                                                                          |
| `Lead approves spec` box, ticked only by a human                               | pass (n/a): no section; `Plan approved by:` empty                                                                                                                |
| no settled D-n contradicted                                                    | pass: D-43, D-44 kept                                                                                                                                            |
| `scripts/next-task.sh --check B1.110`                                          | pass: `[next-task] B1.110: no overlap with any Doing or Review card` (rerun on `a3e3a663`)                                                                       |

Round 2 finding 1: fixed. PRs #42–#62 and the 52 runs after #41's merge now fall inside the new windows. Round 2's
E7 b2 note: taken; its verdict cell says whether a CFR above 0 is a second miss or the possible false positive. Rows
26–27 stay out of the Files. The lead decides on that, as in the round 2 note.

On the merits there is no blocking finding.

Not blocking, a formatting fault: prettier turned the Approach line that starts with "> 41;" into a blockquote
(`plan.md:6-14`). The paragraph now breaks after "(PR number", and the rendered text drops the ">" of "> 41". The PR
body copies this plan, so reword it to "PR numbers above 41". The rule itself stays exact in Verification
(`.number > 41`).

Riskiest unfalsified: row 12 reads repeats "after #41's merge", but `docs/mistake-log.md` dates have no time of
day. A repeat logged on #41's merge day therefore cannot be placed before or after the merge. I found no such repeat:
the only Seen 2 row dated that day is the card-filing row, whose repeats are #35 and #38, both before #41.

Verdict: Waiting on human
