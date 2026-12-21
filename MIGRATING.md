# Moving a project onto the shared workflows

Instructions for an agent (or person) converting one Freehold Digital
repository to the standard setup. Work in that one repository only.

**Scope:** repositories in the `freehold-digital` organization. Projects in
other organizations keep their own CI.

**Reference implementation:**
[freehold-digital/go-template](https://github.com/freehold-digital/go-template).
When this guide says "as in the template", copy from there and adapt.

## The target

1. The repo pins its tools in a mise config and defines four mise tasks:
   `lint`, `build`, `test`, `security`.
2. `.github/workflows/ci.yml` calls the shared `ci.yml` from a job named `ci`.
3. Pull requests report `ci / lint`, `ci / build`, `ci / test` and
   `ci / security`, and the repo's ruleset requires those four.
4. If the repo releases binaries with goreleaser,
   `.github/workflows/release.yml` calls the shared `release.yml`.

Everything specific to the project stays in the project, as mise tasks or as
its own workflow jobs.

## Steps

### 1. Read what the repo does today

List every job in `.github/workflows/`, and every mise task
(`mise tasks ls`). Sort each existing job into one of:

- **Standard:** it lints, builds, tests or scans. It will be replaced by a
  mise task run by the shared workflow.
- **Project-specific:** anything else (a frontend build, an OS matrix with
  special setup, installer checks, schema validation, nightly builds). It
  stays.

Do not delete a project-specific job to make the migration smaller.

### 2. Make the four tasks do what CI did

The shared workflow only runs `mise run <task>`. Whatever the old CI job did
inline must now happen inside the task, so local runs and CI are the same.

| Task       | Must include, if the old CI had it                                 |
| ---------- | ------------------------------------------------------------------ |
| `lint`     | formatter check, vet, linter, spec or schema validation            |
| `build`    | compiling every package and binary                                 |
| `test`     | the full test suite, with the race detector for Go                 |
| `security` | vulnerability scan and static security analysis                    |

Rules:

- Keep the task names exactly. If the repo already uses another name, either
  add a task with the standard name that `depends` on it, or pass the name as
  an input (`lint-task`, `build-task`, `test-task`, `security-task`).
- Use `depends` to compose: `lint` may depend on `vet` and `spec:validate`.
- Add a `check` task that depends on all four, for local use.
- If the old CI enforced something the task does not (a coverage gate, a
  pinned tool version, an extra flag), move it into the task. Never drop it.
- A repo with truly nothing for one check may leave that task out. The job
  then passes with a "nothing to run" notice. Prefer a real task.

For a Go project the template's `.config/mise.toml` has working versions of
all four.

### 3. Make `mise install` safe in CI

If the mise config has a `postinstall` hook, it must exit early in CI. Put
this first in the hook:

```sh
[ -n "${CI:-}" ] && exit 0
```

Pin every tool to a version. `latest` makes CI change without a commit.

### 4. Replace the workflow

Write `.github/workflows/ci.yml` as in the template. The job must be named
`ci`:

```yaml
jobs:
  ci:
    uses: freehold-digital/shared-workflows/.github/workflows/ci.yml@master
```

Inputs worth knowing (full list in the [README](README.md)):

- `apt-packages`: system libraries the build needs on the runner.
- `extra-test-os`: `'["macos-latest","windows-latest"]'` to also run the
  tests there. These report as `ci / test-os (<os>)` and are not required
  by the standard ruleset.
- `snapshot-task`: the name of the snapshot release task if it is not
  `release:snapshot`.

Project-specific jobs go in a second workflow file, for example
`.github/workflows/project.yml`, with the same triggers. Do not add them to
`ci.yml`, and do not name a job in that file `ci`.

Delete the workflow files and jobs that the shared workflow replaced.

### 5. Release, if the repo has one

If the repo releases with goreleaser on a `v*` tag, replace its release
workflow with the caller in the template. Before doing so, check:

- goreleaser, syft and cosign are pinned in the mise config, when the
  goreleaser config uses them.
- Any cosign verification text (README, install scripts) is updated: the
  signing identity becomes
  `https://github.com/freehold-digital/shared-workflows/.github/workflows/release.yml@...`,
  not the project's own workflow. An install script that verifies signatures
  against the old identity will reject new releases.
- Release steps the shared workflow does not do (extra artifacts, a second
  platform build, publishing elsewhere) stay as the project's own jobs.

If the release flow does more than "run goreleaser on a tag", leave it as it
is and say so in the pull request. A nightly or prerelease workflow stays.

### 6. Verify

Open a pull request. It is done when:

- `mise run check` passes locally.
- The pull request shows `ci / lint`, `ci / build`, `ci / test` and
  `ci / security`, all passing.
- The run has no "nothing to run" notice that you did not intend. A notice
  on a check that should have run means a task name is wrong.
- Every project-specific job from step 1 still runs and passes.
- Nothing the old CI enforced has been dropped. List in the pull request
  description what each old job became.

### 7. Ruleset

The ruleset is the repository owner's to change. In the pull request, state
which required check names the repo has today and that they need to become
the four `ci / ...` names (see
[rulesets/required-checks.json](rulesets/required-checks.json)). Old required
checks that no longer report will block merging until the ruleset is
switched, so call this out clearly. Do not change the ruleset yourself
unless asked.

## Not required

- Moving tool config into `.config/`. The template does this for new
  projects; an existing project may keep `mise.toml` at the root.
- Restructuring packages into `internal/` and `pkg/`.
- Adopting cobra or viper.

These are separate changes. Do not mix them into the CI migration.

## Changing the shared workflows

If a project needs something the shared workflow cannot do, first try an
input or a project-specific job. Change this repository only when every
project would benefit, and never rename a job in `ci.yml`: the job names are
the check names the rulesets require.
