# shared-workflows

Reusable GitHub Actions workflows for Freehold Digital projects, in any
language.

The workflows hold no tool versions and no build commands. Each job sets up
[mise](https://mise.jdx.dev/) from the calling repo's config and runs one
mise task, so CI uses the same toolchain and commands as a local checkout.
Moving a project onto them means giving it the standard task names, not
rewriting its CI.

## The contract

A calling repo provides:

| mise task  | Does                                   | Check name      |
| ---------- | -------------------------------------- | --------------- |
| `lint`     | formatting and static checks           | `ci / lint`     |
| `build`    | compiles the project                   | `ci / build`    |
| `test`     | runs the tests                         | `ci / test`     |
| `security` | vulnerability and security scanners    | `ci / security` |

and names its calling job `ci`. The check names are then the same in every
repo, so one ruleset covers them all:
[rulesets/required-checks.json](rulesets/required-checks.json) requires those
four on the default branch. Import it under Settings > Rules > Rulesets, for
one repo or for the whole organization.

A task under another name is passed as an input. A task the repo does not
define is not an error: the job prints "nothing to run" as a notice and
passes. So a new or half-migrated project can call the workflow, and have the
ruleset applied, before all four tasks exist. The cost is that a misspelled
task name also passes; check the run's notices after changing task names.

Moving an existing project onto this: see [MIGRATING.md](MIGRATING.md).

The mise `postinstall` hook, if there is one, must do nothing when `CI` is
set.

## ci.yml

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [master]
  pull_request:

jobs:
  ci: # this name is part of the check names
    uses: freehold-digital/shared-workflows/.github/workflows/ci.yml@master
```

| Input           | Default    | Meaning                                                       |
| --------------- | ---------- | ------------------------------------------------------------- |
| `language`      | detected   | `go`, `zig` or `other`; picks the build cache                 |
| `lint-task`     | `lint`     | mise task for `ci / lint`                                     |
| `build-task`    | `build`    | mise task for `ci / build`                                    |
| `test-task`     | `test`     | mise task for `ci / test`                                     |
| `security-task` | `security` | mise task for `ci / security`                                 |
| `snapshot-task` | `release:snapshot` | mise task for `ci / release-snapshot` (not in the ruleset) |
| `extra-test-os` | `[]`       | more runners for the test task; adds `ci / test-os (<os>)`    |
| `apt-packages`  | none       | apt packages every job needs                                  |

Language support: every language gets its toolchain from mise. Go and Zig
also get a build cache, and Go gets a `go mod tidy -diff` check in `lint`.
Add a language by adding its cache to
[.github/actions/setup](.github/actions/setup/action.yml).

## release.yml

Runs goreleaser. On a tag push it releases that tag. On a manual run it
creates the next `v*` tag from `bump` and releases it.

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      bump:
        type: choice
        default: patch
        options: [patch, minor, major]

permissions:
  contents: write
  id-token: write # sigstore keyless signing

jobs:
  release:
    uses: freehold-digital/shared-workflows/.github/workflows/release.yml@master
    with:
      bump: ${{ inputs.bump || 'patch' }}
    secrets: inherit
```

| Input             | Default           | Meaning                          |
| ----------------- | ----------------- | -------------------------------- |
| `bump`            | `patch`           | version bump for a manual run    |
| `goreleaser-args` | `release --clean` | arguments passed to goreleaser   |
| `language`        | detected          | as above                         |
| `apt-packages`    | none              | apt packages the build needs     |

Cosign signatures made by this workflow carry this workflow's identity, not
the calling repo's. Verify with:

```sh
cosign verify-blob checksums.txt \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity-regexp '^https://github\.com/freehold-digital/shared-workflows/\.github/workflows/release\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## License

MIT - see [LICENSE](LICENSE).
