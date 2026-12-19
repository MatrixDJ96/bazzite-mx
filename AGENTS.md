# bazzite-mx: a personal bootc image built on Bazzite

One `Containerfile`, three flavours on Bazzite's KDE `stable` bases: `bazzite-mx`,
`bazzite-mx-nvidia-open` and `bazzite-mx-nvidia`, differing only in the build args `BASE_IMAGE`
and `IMAGE_NAME`. The image is the system layer only: apps are Flatpak, CLI tools Fedora RPMs
or Homebrew, mutable userspace distrobox. CI builds the images (`ghcr.io/matrixdj96/`); a local
build is a podman pre-flight. Scripts and CI name a flavour by its base: `bazzite`,
`bazzite-nvidia-open`, `bazzite-nvidia`.

## Build & run

```bash
for s in ./.github/scripts/*.sh; do "$s" --self-test; done  # each CI script's guard, offline
./build_files/tests/run.sh --self-test                      # the test runner's pairing guard
shellcheck -x -P SCRIPTDIR --severity=warning <file>.sh     # the lint job's ShellCheck
./.github/scripts/check-form.sh <file>.sh                   # banned shapes, 100 columns
./.github/scripts/check-commits.sh HEAD                     # every commit message on the ref
./.github/scripts/refresh-pins.sh --check                   # the pin table; exits 0 even with STALE rows
./.github/scripts/preflight-build.sh bazzite --no-cache     # build and probe one flavour
# the main profile (chunked image, its probe, the signing-key proof) on a branch
gh workflow run build.yml --repo MatrixDJ96/bazzite-mx --ref <branch> -f rechunk=true
```

- Host tools: bash, git, jq, shellcheck, node; podman and skopeo for the pre-flight; podman for
  the lint container (shfmt, yamllint, just); a gh login (`gh auth login` or `GH_TOKEN`) for
  `refresh-pins.sh` and the dispatch.
- The `lint` job runs the first five plus shfmt, yamllint, `just --fmt --check` and
  `node --check`: run it locally with `docs/workflow.md` § Run the lint job locally.
- After a change under `build_files/` or `system_files/`, run the pre-flight with `--no-cache`
  before the push (`/preflight`): buildah keys a `RUN` on its command, not on the bind mount's
  content, so a cached build skips the change and `preflight-build.sh` refuses it.
- Before a change under `.github/`, run `refresh-pins.sh --check`.

## Layout

- `build_files/`: `build.sh` runs `NN-<feature>.sh` in version order; `lib/` sourced libraries;
  `tests/` one smoke test per script plus `run.sh`; `kmods/<name>/source.env` one module.
- `system_files/`: copied over `/`: vendored `.repo` files and keys, setup hooks, ujust
  recipes, their `usr/libexec/bazzite-mx-*` helpers.
- `.github/scripts/`: one script per CI artefact, each with a `--self-test`.
- `site/`: `logo.svg`, the logo the image's labels point at (`image-labels.sh`).

## Conventions

- Open a shell script with `#!/usr/bin/env bash` and `set -euo pipefail` (a build script takes
  the `set` from `lib/env.sh`); ShellCheck and shfmt (`docs/conventions.md` § Bash) and
  `check-form.sh` (§ Form) enforce part of these rules; review checks the rest.
- Land `build_files/NN-<feature>.sh` with `build_files/tests/NN-<feature>.sh`: `tests/run.sh`
  refuses the build on an unpaired script or test.
- Give a script that guards something a `--self-test` that feeds it known-bad input and
  requires the failure; take what an assertion counts from an independent record, never from
  the thing under test (`docs/conventions.md` § Positive control).
- Leave vendor RPMs and GitHub releases unpinned; add a pin only against an observed problem,
  cited. Pinned on purpose: the base digest, the `msi-ec` and `acpi_ec` commits, the vendor
  keys (`KEY_FPR` in `lib/gpg.sh`); NTFSPLUS follows our fork's `stable` tag.
- Install a third-party package with `install_from_repo` from a `.repo` vendored under
  `system_files/etc/yum.repos.d/`, every section `enabled=0`, or from a repository or COPR the
  base ships disabled (`fedora-multimedia`, `ublue-os/packages`) by its id
  (`docs/conventions.md` § Build scripts): `90-validate-repos.sh` fails the build on a
  repository left enabled or modified.
- Write a commit subject as `<type>[(<scope>)]: <what>`, at most 72 columns, no trailing
  period, no trailer: `check-commits.sh` fails the lint job otherwise. Write a body after a
  blank line, in natural lines, one per point, never hard-wrapped. Types and scope:
  `docs/conventions.md` § Commits.
- Cite the source (upstream file, manual page, URL) in every `docs/divergences.md` entry; put a
  fact measured on this project in `docs/gotchas.md` with its date.
- CI rules (names, concurrency groups, runners, action pins): `docs/conventions.md` § CI.

## Gotchas

- A file rewritten by a shell command gets no lint: `.claude/hooks/lint-edit.sh` fires on the
  Edit and Write tools only, so run shellcheck, `check-form.sh` and shfmt on it by hand; the
  hook also skips, silently, any linter it cannot find.
- A push touching only `**.md`, `docs/`, `.claude/` or `LICENSE` runs no `build.yml`.

## Boundaries

- Push to `develop` first: its sandbox builds the three flavours and publishes nothing.
- These take the owner's OK: a push to `main`; a dispatch of `release.yml`, `promote.yml`,
  `sign-image.yml` or `trigger-release.yml`; a dispatch of `watch-upstream.yml` without
  `dry_run=true`; a GHCR write or delete; a repository setting.
- Keep `cosign.key` out of git (`.gitignore`): CI signs with the `SIGNING_SECRET` secret, whose
  public half must equal `cosign.pub`.

## Docs

- `docs/architecture.md`: before adding a script; build flow, file roles, build state, gates.
- `docs/conventions.md`: before writing a script, recipe, setup hook, test or workflow.
- `docs/divergences.md`: what the image changes over Bazzite and why, one entry per feature.
- `docs/gotchas.md`: a failure that looks familiar, by heading.
- `docs/migration.md`: bringing a host onto the image; a `verify-host` `FAIL:` line.
- `docs/workflow.md`: branches, releases, GHCR retention, the pin refresh.
