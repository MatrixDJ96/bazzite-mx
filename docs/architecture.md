# Architecture

Read this before adding a script.

How a build reaches a host is [`workflow.md`](workflow.md). Why each feature exists is
[`divergences.md`](divergences.md).

Contents:

- Build flow
- `.github/scripts/`
- `build_files/`
- `system_files/`
- State of a build
- Gates, in order

## Build flow

The `Containerfile` has three stages.

| Stage          | From            | Does                                                  |
| -------------- | --------------- | ----------------------------------------------------- |
| `ctx`          | `scratch`       | holds `build_files/`, `system_files/`, `cosign.pub`   |
| `kmod-builder` | `${BASE_IMAGE}` | `build-kmods.sh --self-test`, then builds the modules |
| `image`        | `${BASE_IMAGE}` | three `RUN`s: build, test, last gate                  |

`ctx` is bound at `/ctx` in the other stages and never lands in the image.

The `image` stage runs, in order:

1. `build_files/build.sh`, with the staged modules bound at `/kmods`, cache mounts on
   `/var/cache` and `/var/log`, tmpfs on `/run` and `/tmp`.
2. `build_files/tests/run.sh`, offline, tmpfs on `/run`, `/tmp`, `/var/log` and `/var/cache`.
3. The last gate, offline, tmpfs on `/run` (§ Gates, in order).

Why `/kmods` sits at the root and why `/run` is a tmpfs: the comment on that `RUN` in the
`Containerfile`.

### Build arguments

- `BASE_IMAGE` and `IMAGE_NAME` are the only difference between the three flavours.
- `VERSION` is the version the image calls itself: the release tag, or `<base version>.dev` for
  a sandbox or pre-flight build.
- CI and `preflight-build.sh` take the base digest, its kernel (the `ostree.linux` label) and
  the image name from `resolve-base.sh`, and `VERSION` and every `--label` from
  `image-labels.sh`.
- A `podman build` by hand with no `VERSION` gets the `.dev` suffix from `10-image-info.sh`.

Before adding or renaming a flavour, grep the repository for the three image names and the
three base names: every hit is a place to touch, self-test fixtures and docs included. The
places that hold the list:

- `PACKAGES`, `FLAVOURS` and `image_of` in `.github/scripts/lib.sh`.
- The build matrix in `reusable-build.yml`.
- In `release.yml`, the `version` job's base-digest outputs and the gate step's `--base`
  arguments.
- The retention list in `clean.yml` and the recovery signer `sign-image.yml`.
- The name patterns that pick per-flavour behaviour, which fall through silently on a new name:
  `write_kde_about_page` in `10-image-info.sh`, the GPU check in `bazzite-mx-verify-host`, and
  `lts` in `changelog.sh`.
- The tests of those patterns, `tests/10-image-info.sh` and `tests/helpers/verify-host.sh`, and
  the `/preflight` command's `argument-hint` and `IMAGE` mapping
  (`.claude/commands/preflight.md`).
- The GPU tables of `README.md` § Installation, `migration.md` § Before you start and
  `divergences.md` § Three flavours, one recipe.

`watch-upstream.sh` and `resolve-base.sh --digests` loop over `FLAVOURS`. `release-tag.sh`
probes every package for taken tags.

## .github/scripts/

Each script owns one CI artefact and ships a `--self-test`. All but `check-form.sh` and
`check-commits.sh` source `lib.sh`.

| Script                                          | Role                                                                                        |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `lib.sh`                                        | repository coordinates and the helpers the scripts share                                    |
| `resolve-base.sh <flavour>` or `--digests`      | base digest, version, kernel and image name                                                 |
| `image-labels.sh <coords> <tag> <rev>`          | the labels file                                                                             |
| `check-image.sh <image> <labels>`               | probe of a built image; `--no-probe` runs only the labels, `/run` and `/tmp`, mtimes checks |
| `release-tag.sh <coords>` or `--tag <tag> ...`  | the release tag, `.N` one past the day's highest                                            |
| `gate-release.sh release` or `promote`          | verify by digest, write `:<tag>`, promote `:stable`                                         |
| `changelog.sh release` or `packages`            | release notes, title and `packages.json`                                                    |
| `refresh-pins.sh --check` or `--apply`          | the pin table, and the rewrite of stale pins                                                |
| `check-commits.sh [<rev>]`                      | commit-message rules on every commit reachable from `<rev>`                                 |
| `check-form.sh <file>...`                       | line width and banned shell shapes                                                          |
| `preflight-build.sh [<flavour>] [--no-cache]`   | the local pre-flight: build, judge the log, probe                                           |
| `watch-upstream.sh check`, `decide` or `weekly` | whether a release run is dispatched                                                         |

The rules `check-commits.sh` and `check-form.sh` enforce: [`conventions.md`](conventions.md) §
Commits and § Form.

## build_files/

`build.sh` runs every `NN-<feature>.sh` in version order, each in its own log group, and stops
at the first failure. The file name is the only statement of the order.

| Range   | Purpose                                  |
| ------- | ---------------------------------------- |
| `00-09` | preparation                              |
| `10-19` | identity and trust                       |
| `20-49` | services, packages and desktop defaults  |
| `50-59` | kernel modules                           |
| `70-79` | justfile                                 |
| `80-89` | fix-ups                                  |
| `90-99` | gates and cleanup                        |

### Libraries

`lib/env.sh` is sourced first. It sets `CTX`, `BUILD_FILES`, `BUILD_TMP`, `BUILD_STATE` and
`PYTHONDONTWRITEBYTECODE`, then sources every library but `kmod.sh`.

| Library         | Provides                                                         |
| --------------- | ---------------------------------------------------------------- |
| `lib/log.sh`    | `group`, `endgroup`, `log`, `fail_build`                         |
| `lib/repos.sh`  | `install_from_repo`, `enabled_repos`, `dnf_retry`                |
| `lib/bazaar.sh` | `block_in_bazaar <app-id>`: one entry in Bazaar's blocklist      |
| `lib/just.sh`   | `recipe_set`, `remove_portal_group <id>`                         |
| `lib/kmod.sh`   | `kernel_version`, `assert_module`; also used by kmod-builder     |
| `lib/gpg.sh`    | the `KEY_FPR` table, `key_fingerprint`, `assert_key_fingerprint` |

### Kernel modules

- `kmods/build-kmods.sh` is the kmod-builder stage. It extracts `vmlinux`, builds pahole from
  the tag `CONFIG_PAHOLE_VERSION` names, then fetches, builds, strips, stages and asserts each
  module into `/out/<kver>/updates/`.
- `kmods/<name>/source.env` describes one module: URL, pinned commit or followed tag, object
  path, build arguments.

### Build scripts

| Script                    | Does                                                           |
| ------------------------- | -------------------------------------------------------------- |
| `00-prep.sh`              | dnf settings; snapshots of the base's repos, recipes, modules  |
| `01-system-files.sh`      | `rsync` of `system_files/` over `/`; the fixed-gid groups      |
| `10-image-info.sh`        | `image-info.json`, os-release, the KDE About page              |
| `11-image-signing.sh`     | the public key and the `policy.json` scope                     |
| `20-setup-services.sh`    | the `ublue-setup-services` hook framework                      |
| `21-container-runtime.sh` | Docker CE, podman tools, bcvk and its QEMU                     |
| `22-virtualization.sh`    | libvirt, QEMU/KVM, virt-manager, swtpm, quickemu               |
| `30-ide.sh`               | Visual Studio Code and the user-setup unit                     |
| `31-git-tools.sh`         | GitKraken, git-credential-libsecret                            |
| `32-cli-rpms.sh`          | Fedora command-line packages, shfmt from GitHub                |
| `33-mise.sh`              | mise from its COPR                                             |
| `40-desktop-apps.sh`      | Firefox, gparted, 1Password                                    |
| `41-sunshine.sh`          | Sunshine from its COPR, user unit left disabled                |
| `45-kde-defaults.sh`      | logs the KDE defaults `system_files/` ships                    |
| `50-kmods.sh`             | installs the staged modules under `updates/`, runs depmod      |
| `55-ntfsplus.sh`          | NTFSPLUS as the filesystem type `ntfs`                         |
| `70-justfile.sh`          | the ujust recipes: drift guard, overrides, import              |
| `80-fix-opt.sh`           | moves `/var/opt/<name>` to `/usr/lib/opt/<name>`               |
| `85-chunk-components.sh`  | chunkah components for files added outside an RPM              |
| `90-validate-repos.sh`    | the repository gate                                            |
| `95-clean-stage.sh`       | leaves the tree as bootc lint and the rechunk expect           |

Each script's header says what it reads and writes.

### Tests

| Path                      | Role                                                     |
| ------------------------- | -------------------------------------------------------- |
| `tests/run.sh`            | the test runner and the pairing guard                    |
| `tests/lib.sh`            | shared checks, one `OK:` or `FAIL:` line each            |
| `tests/NN-<feature>.sh`   | one smoke test per build script, same name               |
| `tests/helpers/<name>.sh` | fixture cases of `usr/libexec/bazzite-mx-<name>`         |

## system_files/

One tree, copied over `/` by `01-system-files.sh`.

| Path                                           | Content                                               |
| ---------------------------------------------- | ----------------------------------------------------- |
| `etc/yum.repos.d/`                             | the vendored repositories, every section `enabled=0`  |
| `etc/pki/rpm-gpg/RPM-GPG-KEY-*`                | the keys those repositories read                      |
| `etc/containers/registries.d/matrixdj96.yaml`  | sigstore attachments for our own images               |
| `etc/profile.d/mise.sh`                        | mise activation, bash only                            |
| `etc/skel/`                                    | per-user defaults: VS Code, mise, PowerShell, Konsole |
| `etc/udisks2/mount_options.conf`               | udisks' `ntfs` options, with `errors=remount-ro`      |
| `usr/lib/bazzite-mx/host.sh`                   | library of `verify-host`, `migrate`, `msi-setup`      |
| `usr/lib/modprobe.d/bazzite-mx-kvm.conf`       | KVM options                                           |
| `usr/lib/modules-load.d/ip_tables.conf`        | `iptable_nat`, for docker-in-docker                   |
| `usr/lib/sysusers.d/bazzite-mx-groups.conf`    | fixed gids of `docker` and `libvirt`                  |
| `usr/lib/systemd/system/docker.service.d/`     | runs the libvirt forwarding helper after dockerd      |
| `usr/lib/tmpfiles.d/bazzite-mx-virt.conf`      | libvirt and swtpm directories, qemu's ACLs            |
| `usr/libexec/`                                 | helpers the recipes and `docker.service` call         |
| `usr/share/ublue-os/just/`                     | two replaced base files, and `95-bazzite-mx.just`     |
| `usr/share/plasma/.../updates/bazzite-mx-*.js` | Plasma update scripts, run once per user              |
| `usr/share/ublue-os/system-setup.hooks.d/`     | system hook: service groups and their gids            |
| `usr/share/ublue-os/user-setup.hooks.d/`       | per-user hooks: VS Code, skel files, qemu's home ACL  |

## State of a build

| Where                                              | Lifetime                    | Content                                       |
| -------------------------------------------------- | --------------------------- | --------------------------------------------- |
| `/tmp/bazzite-mx-build/` (`BUILD_TMP`)             | the build `RUN` (tmpfs)     | backups a later script restores, downloads    |
| `/usr/lib/bazzite-mx/build-state/` (`BUILD_STATE`) | shipped in the image        | the base's repo, recipe and module snapshots  |
| `/var/cache`, `/var/log`                           | cache mounts, not shipped   | dnf cache and logs                            |

`00-prep.sh` writes the `BUILD_STATE` snapshots. `70-justfile.sh` and its test,
`90-validate-repos.sh`, `tests/50-kmods.sh` and `bazzite-mx-verify-host` on a host read them.

## Gates, in order

1. `90-validate-repos.sh`, after the last install: no enabled third-party repository (as
   `dnf5 repolist` reports it) and no modified base repository.
2. `tests/run.sh`: every feature's smoke test on the cleaned tree, offline.
3. The last `RUN`, offline:
   - `rpm -V --nomtime python3-setuptools` catches a packaged `.pyc` that a `RUN` rewrote
     ([`gotchas.md`](gotchas.md) § `rpm -V` flags a packaged `.pyc`).
   - Every file under `/usr`, `/etc` and `/opt` goes back to the epoch. This undoes the `/etc`
     stamp of the build `RUN`'s commit and the rpmdb index `rpm -V` rewrote
     ([`gotchas.md`](gotchas.md) § `/etc` is off the epoch after the build RUN).
   - `bootc container lint --fatal-warnings` has the last word.

Every gate is proven on a known-bad input before it counts ([`conventions.md`](conventions.md)
§ Positive control).
