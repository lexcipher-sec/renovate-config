<p align="center">
  <img src=".github/assets/icon.svg" alt="renovate-config" width="128">
</p>

<h1 align="center">renovate-config</h1>

<p align="center"><b>One update policy for every lexcipher-sec repository: pinned, scheduled, security first.</b></p>

This repository is the org-wide [Renovate](https://docs.renovatebot.com/) configuration
**and** the self-hosted Renovate runner. `.github/workflows/renovate.yml` runs every hour
as the `lexcipher-renovate` GitHub App, which is installed on all repositories. Every
repository inherits `org-inherited-config.json` (which extends `default.json`), so a new
repository gets updates with no setup and no onboarding PR. A repository can also extend
the preset explicitly:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>lexcipher-sec/renovate-config"]
}
```

## Policy (`default.json`)

| Rule | Why |
|---|---|
| `config:best-practices` | GitHub Actions and container images are pinned to **commit / image digests**; config migration is on |
| `minimumReleaseAge: 3 days` | A release that gets yanked or turns out to be compromised in its first days never reaches us |
| `internalChecksFilter: strict` | No PR is opened until that age check passes |
| Weekly window (Mon 00:00–05:59 UTC) | Updates arrive in one predictable batch |
| **Security fixes at any time** | Vulnerability alerts (GitHub + OSV) skip the schedule and the release age, and are labelled `type: security` / `priority: high` |
| Automerge only on green CI | Non-major Actions, image digests, lock-file maintenance and stable (≥ 1.0) crate patches merge themselves once every required check passes (`platformAutomerge`, the branch ruleset still applies) |
| Majors are never automerged | They're labelled `breaking` and need a human review |
| Security-sensitive crates are always reviewed | `sha2`, `zerocopy`, `libc` and any `openssl` / `rustls` / `ring` crate |
| Dependency dashboard | One issue per repository lists everything pending, rate-limited or awaiting approval |
| `security:openssf-scorecard` | Each PR shows the OpenSSF Scorecard of the updated dependency |

## Changing the policy

Open a PR here. CI validates every file with `renovate-config-validator --strict`. The
change applies to all repositories at their next Renovate run.
