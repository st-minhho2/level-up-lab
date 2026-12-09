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

| Option | What                                                              | Cost                                                | Risk                                                                    |
| ------ | ----------------------------------------------------------------- | --------------------------------------------------- | ----------------------------------------------------------------------- |
| A      | An organisation-issued `ANTHROPIC_API_KEY` as a repository secret | an organisation admin issues it; no workflow change | a long-lived secret in the repository; rotation is manual               |
| C      | Keep D-26: review stays in `/review-loop` only                    | none                                                | an unattended PR keeps reaching the lead with only its own run's review |

## Recommendation

**A** if the organisation will issue a key scoped to this repository, with a rotation date recorded beside D-46.
Otherwise **C**, with the reason recorded so the off CI reviewer stays visible in `docs/metrics.md`.

## What the card does under each

- A: B1.111 gets its `Test:` line (a probe PR's run logs `present=true` and posts one inline blocking finding) and
  changes only `review.yml` if anything; the secret is set by the lead. The PR carries `config-change-approved` (D-19).
- C: B1.111 closes with D-46's reason; no file outside `backlog/` changes.
