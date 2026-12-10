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

## Diff review (round 1)

Diff `origin/main...HEAD` (`origin/main` at 42f3b958; the reviewer may not fetch): `docs/metrics.md` (7d0b95c9 CFR
cells, ff752710 stale rows) and `backlog/work/B1.110/{plan,review,pr-body}.md`. Every reading was re-run on 2026-12-10.

### Command results (last line of each)

| Command                                | Last line                                                                                                                                          |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pnpm lint`                            | `All matched files use Prettier code style!` (exit 0)                                                                                              |
| `pnpm typecheck`                       | `tsc --noEmit` (exit 0)                                                                                                                            |
| `pnpm test`                            | `Tests  403 passed (403)`                                                                                                                          |
| `pnpm test:e2e`                        | `91 passed (2.0m)`. The first run failed 90 of 91 because the worktree schema had no tables. `pnpm db:deploy` fixed it; the diff was not the cause |
| `scripts/mutation-gate.sh`             | `mutation: CI only, no src/lib or src/actions change`                                                                                              |
| `scripts/ci/check-suppressions.sh`     | `OK: no new suppressions`                                                                                                                          |
| `scripts/ci/check-config-change.sh`    | `OK: no protected config changed`                                                                                                                  |
| `scripts/ci/check-feat-commits.sh`     | `OK: no feat commit touches tests`                                                                                                                 |
| `scripts/ci/check-ac-coverage.sh`      | `OK: every criterion of a shipped section has a test`                                                                                              |
| `scripts/ci/check-spec-sections.sh`    | `OK: sections cited: 1 … 53`                                                                                                                       |
| `scripts/ci/check-features-map.sh`     | `OK`                                                                                                                                               |
| `scripts/ci/check-backlog.sh`          | `OK: README matches the cards`                                                                                                                     |
| `scripts/verify-red.sh B1.110`         | `no 'test(<pkg>): B1.110 … (red)' commit`. Expected: tier 0 has no red commit                                                                      |
| `grep -c '2026-10-30' docs/metrics.md` | `0` (the card's Test)                                                                                                                              |
| `git diff --stat origin/main...HEAD`   | 4 files: `docs/metrics.md` and 3 files under `backlog/work/B1.110/`                                                                                |

Probe on a clone at `$TMPDIR/b1110/c`: I restored `docs/metrics.md` as of 7d0b95c9 (without ff752710). `grep -c '2026-10-30'` then returns
11, so the card's Test catches a revert of the stale-row commit. Nothing checks the CFR commit mechanically; its cells were
re-read below.

### Checklist

| Check                                                                                            | Result                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| every changed file is in `plan.md`                                                               | pass                                                                                                                                                     |
| no test weakened (`git log <base>..HEAD -- '*.test.*' e2e/`)                                     | pass: no test or e2e file touched                                                                                                                        |
| rows touched only within the Files list (rows 10, 12–14, 16–22, 24, 40–41, 85, 99–104, 118, 127) | pass                                                                                                                                                     |
| no secret, no suppression, no code, Prisma or SQL                                                | pass                                                                                                                                                     |
| row 10, 14, 17, 19: 0 reviews, 0 comments on PRs > 41                                            | pass: 322 PRs after #41, 363 in all; 0 reviews, 0 comments, 0 `<!-- review-pr:` comments                                                                 |
| row 12                                                                                           | **fail**: finding 3                                                                                                                                      |
| row 13: 284/302, 18 misses                                                                       | pass: 302 multi-file PRs after #41; the 18 misses listed are exactly the unplanned ones; the plan.md of all 8 card-plan PRs is approved at `origin/main` |
| row 16: 31 active rows, no `shared-state` tag, "Retired" empty                                   | pass                                                                                                                                                     |
| row 18 headline: `lint` 1, `semgrep` 1, `typecheck` 0                                            | pass; run ids and causes confirmed in the logs. Supporting counts: **fail**, finding 1                                                                   |
| row 20: 307/307 over 53 sections                                                                 | pass (`criteria=` / `covered=` summed)                                                                                                                   |
| row 21: 92.91 %, actions 100, lib 92.08, run 48229659155                                         | pass: the latest push run on `main` (42f3b958, success); the Stryker rows match                                                                          |
| row 22                                                                                           | **fail**: finding 2                                                                                                                                      |
| CFR: B8–B9 1/6 (#354 vs B9.1), B10–B11 0/6, E7 b1 0/3, b2 1/3 (#354 vs B7.5), batches 6–7 0/6    | pass: `change-failure-rate.sh` output matches cell for cell                                                                                              |
| "final" on batches 6–7, E7 b1, E8, E10, E11                                                      | pass: the last merge of the batch PRs was #366 on 2026-11-16, so every 14-day window closed by 2026-11-30                                                |

### Findings

```
[1] KIND: correctness
    WHERE: docs/metrics.md:18 (How collected)
    DEFECT: The weekly `--created` slices share their boundary days, so the runs of 2026-11-06 and 2026-11-13 were counted twice.
    TRIGGER: date-only inclusive ranges after the first slice. `created=2026-10-30..2026-11-06` → 628 runs, 17 red;
             `2026-11-06..2026-11-13` → 130, 3; `2026-11-13..2026-11-20` → 414, 7. These are the cell's 622 (minus 6
             runs before #41's merge), 130, 414 and 27. Red runs 42150318993 and 42152804780 (2026-11-06) and
             43393872568 (2026-11-13) each appear in two slices
    WRONG BEHAVIOUR: the cell reads "622, 130, 414 … 1181 in all … 27 red; `guards` 23". Exact 7-day slices from
             2026-10-30T01:42:08Z give 569, 56, 414, 0, 0, 15 = 1054 runs, and the API `total_count` for
             `created>=2026-10-30T01:42:08Z` is also 1054. They give 24 red runs and `guards` 20; `test` 3, `e2e` 2,
             `lint` 1, `mutation` 1, `semgrep` 1 are unchanged. The Current value (2) is unaffected. The last red run is
             2026-11-16 (43917365467), so "none after 2026-11-20" is true but loose
    CONFIDENCE: confirmed (ran both slicings and `gh run view --json jobs` on all 24 runs)

[2] KIND: correctness
    WHERE: docs/metrics.md:22 (Current, How collected)
    DEFECT: B2.5's second lead round is not counted.
    TRIGGER: `git show origin/main:backlog/work/B2.5/plan.md` has two Rounds lines: line 85 `Rounds: 1` and line 87
             "Round 2 (phase B amendment) … Plan approved by: lead (session reply "Approve"), 2026-10-31 · Rounds: 2".
             It is the only plan with more than one Rounds value, and the count read only the first. B2.3 (`Rounds: 2`
             for its phase B re-approval) and B1.58 ("Changed after approval", `Rounds: 2`) record the same kind of
             re-approval and are counted
    WRONG BEHAVIOUR: the row reads 103/113 (91.2 %) and lists 10 cards. Reading the last Rounds value per plan gives
             102/113 (90.3 %), with B2.5 (2) added. The row still meets ≥ 90 %, by 0.3 points
    CONFIDENCE: confirmed (tallied the Rounds values of all 113 plan.md files on origin/main)

[3] KIND: plan-mismatch
    WHERE: docs/metrics.md:12 (Current "0 after #41"; How collected)
    DEFECT: The approved rule counts a repeat when the row "names a rule, hook or script that existed before the
            repeat". Mistake-log row 31 meets that rule, but the diff leaves it out.
    TRIGGER: docs/mistake-log.md:31 names CI `guards` (`scripts/verify-red.sh --auto`) as its prevention. That script
             already failed PR #185 for the same shape on 2026-11-03, and the mistake happened again on 2026-11-16
             (B1.103, PR #379), after #41. The rule it enforces, "a vitest file in every `(red)` commit", is the one
             the second commit broke
    WRONG BEHAVIOUR: under plan.md:36 the row reads 1 (row 31), not 0. The cell excludes the row as "prevention still
             owed". That reads "prevention" as before the push, a narrowing plan.md does not state. Either count it
             (Current 1, which misses the target 0) or have the lead approve the narrower reading and write it into
             the cell
    CONFIDENCE: confirmed against plan.md's text (whether detection after the push counts as prevention is for the lead)
```

### Notes, not blocking

- (b) Row 13: PR #43 is not a filing-lane PR. It creates the lane and touches `.claude/rules/planning.md` and
  `docs/metrics.md`, and its body reads "Plan approved by: pending". It counts as planned only on the precedent the row
  already cites for #17, #26 and #41 (`config-change-approved` label plus the lead's merge, label checked). Lane PRs that
  touch a file outside their checklist are #105, #195, #198, #202 and #268 (a lead approval stated in each body), and the
  closing PRs that touch `docs/metrics.md` (dev-lead.md:100's per-card row). All of them are counted as planned. The
  result stands either way.
- (e) E7 b2: the CFR cell says "possible false positive, not judged", but the verdict cell says "not a second miss",
  which is a judgement. The plan asked the verdict cell to say which one it is. "Possible false positive, unjudged" in
  both cells would be consistent.

Riskiest unfalsified: row 13's lane PRs that touch a file outside their checklist (#105, #195, #198, #202, #268) are
counted as planned on a lead approval that only their own PR bodies state. I could not check those session approvals.

Verdict: back to code-writer (the writer of `docs/metrics.md`, here dev-lead): findings 1 and 2 are number fixes;
finding 3 needs either a number fix or the lead's ruling on the narrower reading.

## Diff review (round 2)

Fix commit `3e1ab798` (`docs(metrics): B1.110 review pass 1 -- red runs once, B2.5's round, row 12 by the rule`)
touches only `docs/metrics.md`, 4 lines: rows 12, 18, 22 and the E7 b2 row. `git diff --name-only origin/main...HEAD`
still lists only `docs/metrics.md` and `backlog/work/B1.110/{plan,pr-body,review}.md`.

### Command results (last line of each)

| Command                                                   | Last line                                             |
| --------------------------------------------------------- | ----------------------------------------------------- |
| `pnpm lint`                                               | `All matched files use Prettier code style!`          |
| `pnpm typecheck`                                          | exit 0                                                |
| `pnpm test`                                               | `Tests  403 passed (403)`                             |
| `pnpm test:e2e`                                           | `91 passed (2.0m)`                                    |
| `scripts/mutation-gate.sh`                                | `mutation: CI only, no src/lib or src/actions change` |
| `check-suppressions` / `-config-change` / `-feat-commits` | `OK` ×3                                               |
| `check-ac-coverage` / `-spec-sections` / `-features-map`  | `OK` ×3                                               |
| `scripts/ci/check-backlog.sh`                             | `OK: README matches the cards`                        |
| `scripts/verify-red.sh B1.110`                            | no `(red)` commit, expected for tier 0                |
| `grep -c '2026-10-30' docs/metrics.md`                    | `0`                                                   |

### Round 1 findings

| Finding  | Status                                                                                                                                                                                                                                                                |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1        | fixed: row 18 reads 24 red of 1054 runs, `guards` 20, `test` 3, `e2e` 2, `lint` 1, `mutation` 1, `semgrep` 1, last red run 2026-11-16. This matches my round 1 counts (24 runs by id; API `total_count` 1054). Current stays 2                                        |
| 2        | fixed: row 22 reads 102/113 (90.3 %), B2.5 added, and the rule names "the highest `Rounds:` value". This matches the tally (11 cards ≥ 2; 102/113 = 90.27 %)                                                                                                          |
| 3        | fixed: row 12 reads 1 after #41, the probe-only `(red)` commit (#185, again #379), and follows plan.md:36's wording. The other four Seen 2 rows stay excluded for their stated reasons. B1.106 (`backlog/plan/E1-todos.md:1550`) is the owed pre-push check, as cited |
| note (e) | fixed: the E7 b2 verdict cell now reads "CFR 1/3 is a possible false positive, not judged", the same as its CFR cell                                                                                                                                                  |

None of the superseded figures (103/113, 91.2, 1181, 27 red, `guards` 23, 622, "none counts", "0 after #41", "not a second miss")
remain in `docs/metrics.md` or `pr-body.md`. `pr-body.md` "Review" and "AC met" still read "pending". dev-lead fills
them at PR time; that is not a finding.

No new finding.

Riskiest unfalsified: row 13's lane PRs that touch a file outside their checklist (#105, #195, #198, #202, #268) are
counted as planned on a lead approval that only their own PR bodies state. That is unchanged from round 1 and I could
not check it.

Verdict: ready for PR
