# D-46 request: how the CI reviewer authenticates (revisits D-26)

Provisional id D-46, the next free id on main on 2026-12-09.

## Why

`.github/workflows/review.yml` is wired (read-only permissions, blocking findings only, `--max-turns 25`) but has never
reviewed a PR: every run logs `HAS_KEY: false` and ends green in about 9 s (run 44251655037, 2026-11-18). D-26 deferred
it because the lead's Claude account belongs to an organisation, so no key could be issued for this repository.

Since then E5–E11 ran unattended (D-27, D-29). Each run reviews its own change in `/review-loop`, inside the same run
that wrote it; nothing reviews a runner PR outside that run before the lead reads it. The CI reviewer is the layer that
would.

## Options

| Option | What                                                                                                                         | Cost                                                                                     | Risk                                                                    |
| ------ | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| A      | An organisation-issued `ANTHROPIC_API_KEY` as a repository secret                                                            | an organisation admin issues it; no workflow change                                      | a long-lived secret in the repository; rotation is manual               |
| B      | AWS Bedrock through a GitHub OIDC role (`id-token: write` is already granted), `claude-code-action` with `use_bedrock: true` | an AWS account, an IAM role trusting this repository's `pull_request` runs, model access | IAM policy too wide; Bedrock model ids differ from the API's            |
| C      | Keep D-26: review stays in `/review-loop` only                                                                               | none                                                                                     | an unattended PR keeps reaching the lead with only its own run's review |

## Recommendation

**B.** No stored key: the job gets a short-lived credential per run, scoped by the role's trust policy to this
repository, which is the least-privilege route D-26 already named. If no AWS account is available, **A**; **C** only if
neither is, with the reason recorded so the gap stays visible in `docs/metrics.md`.

## What the card does under each

- A or B: B1.111 gets its `Test:` line (a probe PR's run logs `present=true` and posts one inline blocking finding) and
  changes only `review.yml` (and, under B, nothing else in the repository: the role lives in AWS). The PR carries
  `config-change-approved` (D-19).
- C: B1.111 closes with D-46's reason; no file outside `backlog/` changes.
