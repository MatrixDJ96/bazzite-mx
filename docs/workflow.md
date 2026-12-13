# Workflow

How to run the repository's operations: pushes, releases, promotion, GHCR retention, the pins.
How the image is built is in [`architecture.md`](architecture.md).

Which of these steps need the owner's OK is in `AGENTS.md` § Boundaries.

Contents:

- Push a change through develop and main
- Run the lint job locally
- Probe a pre-flight image by hand
- Cut a release
- Promote a release or sign an image
- Control the automatic releases
- Prune old images on GHCR
- Refresh the pins

## Push a change through develop and main

`build.yml`, the sandbox, runs on every push to `develop` or `main`, on a pull request to
`main` and on a dispatch. It publishes nothing. Only `release.yml` publishes, and it has no
push trigger.

| Where                     | What runs                                                          |
| ------------------------- | ------------------------------------------------------------------ |
| `develop`, a pull request | `lint`, then the three flavours, each probed by `check-image.sh`   |
| `main`                    | the same, plus the chunked image, its probe, the signing-key proof |

1. Push to `develop` and wait for a green `build.yml`.
2. Prove the main profile on the branch before it reaches `main`:

   ```bash
   gh workflow run build.yml --repo MatrixDJ96/bazzite-mx --ref develop -f rechunk=true
   ```

3. Bring the change to `main`.

A push that touches only `**.md`, `docs/`, `.claude/` or `LICENSE` runs no `build.yml`.

## Run the lint job locally

The `lint` job of `build.yml` runs, in order:

1. ShellCheck on every `.sh` and every file with a `#!/usr/bin/env bash` shebang.
2. The `--self-test` of every script in `.github/scripts/` and of `build_files/tests/run.sh`.
3. `check-form.sh` on the same scripts.
4. `check-commits.sh HEAD` on every commit of the pushed ref.
5. shfmt, yamllint and `just --fmt --check` inside `quay.io/fedora/fedora:44`, the last Fedora
   that packages shfmt (§ When the base moves to a new Fedora).
6. `node --check` on the Plasma update scripts (`*.js`).

Steps 2 and 4 are the commands of `AGENTS.md` § Build & run. The rest, locally (untracked
scripts included, so a new file is checked before it is added):

```bash
scripts=$({ git ls-files -co --exclude-standard '*.sh'
  git grep --untracked -l '^#!/usr/bin/env bash'; } | sort -u | tr '\n' ' ')
recipes=$(git ls-files '*.just' | tr '\n' ' ')
shellcheck -x -P SCRIPTDIR --severity=warning $scripts
./.github/scripts/check-form.sh $scripts
for f in $(git ls-files '*.js'); do node --check "$f"; done
podman run --rm -v "$PWD:/repo:ro,z" -w /repo quay.io/fedora/fedora:44 \
  bash -euo pipefail -c "dnf -q install -y shfmt yamllint just >/dev/null
    shfmt -d -i 4 -ci -bn -sr $scripts; yamllint --strict .
    for f in $recipes; do just --unstable --fmt --check --justfile \$f; done"
```

## Probe a pre-flight image by hand

`preflight-build.sh` leaves, per flavour, in `/var/tmp`:

- `<image>-base.env`, `<image>-labels.txt` and `<image>-preflight.log`;
- the image `localhost/<image>:preflight`.

`<image>` is `bazzite-mx`, `bazzite-mx-nvidia-open` or `bazzite-mx-nvidia`, so the flavours
coexist.

Run the probe on the labels the build stamped:

```bash
./.github/scripts/check-image.sh localhost/bazzite-mx:preflight /var/tmp/bazzite-mx-labels.txt
```

Run one smoke test the way the build runs it, the tree mounted at `/ctx`:

```bash
podman run --rm --network=none -v "$PWD:/ctx:ro,z" --tmpfs /run --tmpfs /tmp --tmpfs /var/log \
  --tmpfs /var/cache -e BUILD_STATE=/usr/lib/bazzite-mx/build-state \
  localhost/bazzite-mx:preflight bash /ctx/build_files/tests/helpers/verify-host.sh
```

To test a changed helper, add `-v <changed copy>:/usr/libexec/bazzite-mx-<name>:ro,z`, the copy
in mode 755.

## Cut a release

1. Dispatch `release.yml` from `main`:

   ```bash
   gh workflow run release.yml --repo MatrixDJ96/bazzite-mx --ref main -f reason=manual
   ```

2. Follow the run:

   ```bash
   gh run list --repo MatrixDJ96/bazzite-mx --workflow release.yml --limit 3
   ```

The inputs:

| Input            | Default | Effect                                                 |
| ---------------- | ------- | ------------------------------------------------------ |
| `reason`         | none    | required; becomes the run name                         |
| `promote_stable` | `false` | moves `:stable` if `PROMOTE_STABLE` is also `true`     |
| `release_tag`    | empty   | forces the tag: `<fedora>.<yyyymmdd>[.N]`              |
| `handwritten`    | empty   | your text, in place of the notes' generated first line |

Examples:

```bash
gh workflow run release.yml --repo MatrixDJ96/bazzite-mx --ref main -f reason=manual \
  -f release_tag='45.YYYYMMDD.N'
gh workflow run release.yml --repo MatrixDJ96/bazzite-mx --ref main -f reason=manual \
  -f handwritten='What changed, in a sentence or two.'
```

The tag:

- It is `<fedora>.<yyyymmdd>` of the day in UTC: it rolls over at 00:00Z, not local midnight.
- `.N` is added when a GHCR package or a GitHub Release already carries the day's name.
- A forced tag must carry the base's Fedora and be free on both; otherwise the run stops.

The jobs:

| Job       | What it does                                                                       |
| --------- | ---------------------------------------------------------------------------------- |
| `version` | `release-tag.sh` and `resolve-base.sh`: the tag, the base digests                  |
| `build`   | `reusable-build.yml` per flavour: build, probe, chunk, SBOM, push `:staging`, sign |
| `gate`    | `gate-release.sh release`: verifies by digest, writes `:<tag>`                     |
| `release` | `changelog.sh` notes, GitHub Release with `packages.json`                          |

The gate checks the labels, that the version job, the build and the image's label agree on the
base digest, the signature and the attestation. It copies onto `:<tag>` and refuses a `:<tag>`
that already points elsewhere. It moves `:stable` only after all three flavours pass.

With `promote_stable` off, or `PROMOTE_STABLE` not `true`, the gate logs that promotion was not
requested and the run ends green with the dated tag alone.

## Promote a release or sign an image

Two dispatch-only workflows act on images already on GHCR:

| Workflow         | Input         | What it does                                            |
| ---------------- | ------------- | ------------------------------------------------------- |
| `promote.yml`    | `release_tag` | `gate-release.sh promote`: re-verifies, moves `:stable` |
| `sign-image.yml` | `image`       | signs one of our images by digest, verifies it          |

```bash
gh workflow run promote.yml --repo MatrixDJ96/bazzite-mx --ref main -f release_tag='45.YYYYMMDD'
gh workflow run sign-image.yml --repo MatrixDJ96/bazzite-mx --ref main \
  -f image='ghcr.io/matrixdj96/<image>:<tag>'
```

- `promote.yml` shares the `bazzite-mx-release` concurrency group, so it never runs beside a
  release.
- It ignores `PROMOTE_STABLE`: the dispatch itself is the decision.

## Control the automatic releases

Two scheduled workflows on `main` dispatch `release.yml` with `promote_stable=true`. A schedule
runs on the default branch only.

| Workflow              | Schedule (UTC)                   | Reason                           |
| --------------------- | -------------------------------- | -------------------------------- |
| `trigger-release.yml` | `20 3 * * 0`, Sunday 03:20       | `weekly`                         |
| `watch-upstream.yml`  | `37 */6 * * *`, every 6 h at :37 | `upstream <versions>` on `stale` |

Turn both off by setting the repository variable `PROMOTE_STABLE` to anything but `true`.

The weekly trigger skips its dispatch (`watch-upstream.sh weekly`) while:

- a release run is queued or running;
- a release tag already carries the day's UTC date.

The watcher (`watch-upstream.sh decide`) dispatches only when all of these hold:

- the verdict is `stale`: a base digest differs from the one our `:stable` was built on;
- `PROMOTE_STABLE` is `true`;
- no release run is queued or running;
- no release with the same reason started in the last 24 hours.

Both fail closed: a value they cannot read makes the run red and dispatches nothing. A missing
`:stable` reads `absent`, with nothing to compare.

Read the watcher's verdict without dispatching:

```bash
gh workflow run watch-upstream.yml --repo MatrixDJ96/bazzite-mx --ref main -f dry_run=true
```

## Prune old images on GHCR

`clean.yml` runs Sunday at 00:15 UTC on the three packages. It deletes the versions older than
90 days, keeping the 7 newest tagged and the 7 newest untagged, and never `:stable` or
`:staging`.

A pruned image takes its signature and SBOM with it. Its attestation (GitHub's store) and its
GitHub Release stay.

A dispatch defaults to a dry run:

```bash
gh workflow run clean.yml --repo MatrixDJ96/bazzite-mx --ref main -f dry_run=true   # read the log
gh workflow run clean.yml --repo MatrixDJ96/bazzite-mx --ref main -f dry_run=false
```

## Refresh the pins

No bot updates the pins of [`conventions.md`](conventions.md) § CI. Run `refresh-pins.sh` when
you touch `.github/` and after a Fedora or Bazzite release. It needs a gh login
(`gh auth login` or `GH_TOKEN`); without one every row reads `UNKNOWN`.

1. List the state:

   ```bash
   ./.github/scripts/refresh-pins.sh --check
   ```

2. Rewrite the `STALE` actions and binaries:

   ```bash
   ./.github/scripts/refresh-pins.sh --apply
   ```

3. Set the four pins held at Bazzite's values to the values in Bazzite's current `build.yml`
   and `build.py`, replacing what `--apply` wrote for them (below).
4. Run the lint, push to `develop`, and dispatch the main profile if `reusable-build.yml`
   changed.

| Class      | Item                                                | States                      |
| ---------- | --------------------------------------------------- | --------------------------- |
| `action`   | each `uses: owner/repo[/path]@<sha> # <version>`    | `OK`, `STALE`, `UNKNOWN`    |
| `binary`   | `cosign-release`, `syft-version`, `CHUNKAH_VERSION` | `OK`, `STALE`, `UNKNOWN`    |
| `runner`   | each `runs-on:` label                               | `OK`, `STALE`, `UNKNOWN`    |
| `workflow` | every workflow of the repository                    | `OK`, `DISABLED`, `UNKNOWN` |
| `issue`    | every `owner/repo#N` cited in a workflow comment    | `OK`, `CLOSED`, `UNKNOWN`   |

- A `runner` row is read against the `actions/runner-images` README.
- `UNKNOWN` means the answer was not readable; it never counts as `OK`.
- `--apply` touches `action` and `binary` rows only. A runner, a workflow or an issue row needs
  a human decision.

### Pins held at Bazzite's values

Four rows stay `STALE` on purpose, at the values of Bazzite's `.github/workflows/build.yml` and
`build.py`: `syft-version`, `cosign-release`, `CHUNKAH_VERSION` and the
`sigstore/cosign-installer` action. `build.py` pins chunkah by digest: take the version whose
tag resolves to that digest
(`skopeo inspect --format '{{.Digest}}' docker://quay.io/coreos/chunkah:<tag>`).

Read a `cosign-release` bump before it lands:

- v3.1.3, the current pin, already deprecates `--new-bundle-format`. Every sign step passes
  `--new-bundle-format=false`, because hosts verify only the old layout
  ([`gotchas.md`](gotchas.md) § cosign warns that `--new-bundle-format` is deprecated).
- v3.1.4 deprecates `--use-signing-config`, which every sign step passes (sigstore/cosign#5056,
  in its release notes).

### When the base moves to a new Fedora

The lint stays on `fedora:44` (`build.yml`, `.claude/hooks/lint-edit.sh`, `.yamllint.yml`)
until a Fedora release ships `shfmt` again: Fedora 45 retired it
([`divergences.md`](divergences.md) § Command-line tools). When the lint moves, move
`CI_SHFMT_MINOR` in `.claude/hooks/lint-edit.sh` with it.

`--check` sees none of these. Update them by hand:

1. The Fedora release (`45.`) in the `release_tag` examples of § Cut a release and § Promote a
   release or sign an image.
2. The `$releasever` repositories under `system_files/etc/yum.repos.d/`, Docker first: the new
   release's `repomd.xml` must answer before the base moves.
