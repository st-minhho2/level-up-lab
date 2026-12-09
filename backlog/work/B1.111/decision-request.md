# D-46 request: how the CI reviewer authenticates (revisits D-26)

Provisional id D-46, the next free id on main on 2026-12-09.

## Why

`.github/workflows/review.yml` is wired (read-only permissions, blocking findings only, `--max-turns 25`) but has never
reviewed a PR: every run logs `HAS_KEY: false` and ends green in about 9 s (run 44251655037, 2026-11-18). D-26 deferred
it because the lead's Claude account belongs to an organisation, so no key could be issued for this repository.

Since then E5–E11 ran unattended (D-27, D-29). Each run reviews its own change in `/review-loop`, inside the same run
that wrote it; nothing reviews a runner PR outside that run before the lead reads it. The CI reviewer is the layer that
would.

## Out of this request

D-26's option B, AWS Bedrock through a GitHub OIDC role, is not an option here. Lead, in the filing session: "trong
scope này không dùng key bedrock".

## Options

| Option | What                                                                                                                                                                                                                                                                  | Cost                                                       | Risk                                                                                                       |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| A      | An organisation-issued `ANTHROPIC_API_KEY` as a repository secret                                                                                                                                                                                                     | an organisation admin issues it; no workflow change        | a long-lived secret in the repository; rotation is manual                                                  |
| D      | A local pre-merge review: a script (for example `scripts/agent/review-pr.sh <pr>`) runs the `reviewer` agent headless on the lead's machine, under the same Claude login `scripts/agent/run.sh` already uses (D-26), read-only, and posts blocking findings on the PR | one tooling card; no new credential, no organisation admin | runs only when the lead's machine runs it; not a GitHub required check unless it also sets a commit status |
| C      | Keep D-26: review stays in `/review-loop` only                                                                                                                                                                                                                        | none                                                       | an unattended PR keeps reaching the lead with only its own run's review                                    |

## Recommendation

**A**, with the key created by an organisation admin (or by the lead with a Developer role in that workspace only and
the admin informed) in a workspace of its own with a monthly spend limit, stored only as this repository's
`ANTHROPIC_API_KEY` secret, rotated every 90 days with the date recorded beside D-46. The key shows in the
organisation's key list with its creator, so it is created in the open.

If the organisation will not issue one, **D**: no new secret, no subscription token in CI, and the reviewer still runs
in a context of its own, apart from the session or run that wrote the change. **C** only if neither is taken, with the
reason recorded so the off CI reviewer stays visible in `docs/metrics.md`.

Not options: a `claude setup-token` subscription token in CI (tied to one person's subscription; CI use not confirmed;
outside the organisation's key controls), and Bedrock (out of scope, above).

## What the card does under each

- A: B1.111 gets its `Test:` line (a probe PR's run logs `present=true` and posts one inline blocking finding) and
  changes only `review.yml` if anything; the secret is set by the lead. The PR carries `config-change-approved` (D-19).
- D: B1.111 gets its `Test:` line (a smoke probe: the script refuses a PR from a fork, runs the reviewer with only
  read tools plus the one comment command, and posts nothing on a clean diff) and adds the script and its smoke
  under `scripts/agent/`; `review.yml` stays as it is. The PR carries `config-change-approved` (D-19) if the plan
  touches a protected path.
- C: B1.111 closes with D-46's reason; no file outside `backlog/` changes.
