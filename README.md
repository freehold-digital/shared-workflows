# shared-workflows

Reusable GitHub Actions workflows for Freehold Digital projects.

The workflows hold no tool versions and no build commands. Each one sets up
[mise](https://mise.jdx.dev/) from the calling repo's config and runs mise
tasks, so CI uses the same toolchain and commands as a local checkout.

## Go

For projects built from
[go-template](https://github.com/freehold-digital/go-template).

### go-ci.yml

Runs the `check` task, then the release pipeline as a snapshot.

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [master]
  pull_request:

jobs:
  ci:
    uses: freehold-digital/shared-workflows/.github/workflows/go-ci.yml@master
```

| Input           | Default              | Meaning                                              |
| --------------- | -------------------- | ---------------------------------------------------- |
| `check-task`    | `check`              | mise task that gates a merge                         |
| `snapshot-task` | `release:snapshot`   | mise task for the snapshot release; empty skips it   |
| `runs-on`       | `["ubuntu-latest"]`  | JSON list of runners for the check job               |

### go-release.yml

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
    uses: freehold-digital/shared-workflows/.github/workflows/go-release.yml@master
    with:
      bump: ${{ inputs.bump || 'patch' }}
    secrets: inherit
```

| Input             | Default           | Meaning                                    |
| ----------------- | ----------------- | ------------------------------------------ |
| `bump`            | `patch`           | version bump for a manual run              |
| `goreleaser-args` | `release --clean` | arguments passed to goreleaser             |

Cosign signatures made by this workflow carry this workflow's identity, not
the calling repo's. Verify with:

```sh
cosign verify-blob checksums.txt \
  --bundle checksums.txt.sigstore.json \
  --certificate-identity-regexp '^https://github\.com/freehold-digital/shared-workflows/\.github/workflows/go-release\.yml@' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## What a calling repo needs

- A mise config that pins its tools (Go, goreleaser, syft, cosign, linters).
- mise tasks named `check` and `release:snapshot`, or the inputs above set to
  other names.
- A `postinstall` hook that does nothing when `CI` is set.

## License

MIT - see [LICENSE](LICENSE).
