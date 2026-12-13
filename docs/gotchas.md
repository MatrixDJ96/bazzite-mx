# Gotchas

Look up a failure that looks familiar. Each heading is the symptom; under it come the cause and
what to do. "Measured" dates mark facts worth re-checking on a newer base or tool.

## Contents

- Build
  - A cached build exits 0 without running the changed scripts
  - The image carries the base's labels
  - `stub-resolv.conf` is left under `/run`
  - `/etc` is off the epoch after the build RUN
  - `rpm -V` flags a packaged `.pyc`
  - An unreachable repository is skipped despite `skip_if_unavailable=False`
  - `id qemu` lacks `kvm`
  - Warnings in the build log that need no fix
  - The `.dev` version and `base-version` name different days
  - `sunshine --version` aborts in the build
  - A recipe appended to the justfile never overrides the base's
  - `ujust` shows only the last line of a recipe description
  - `b: readonly variable` after sourcing `ujust.sh`
- Shell scripts
  - A script dies silently after `grep -v`
  - `command | grep -q` fails on a match
  - A test stops before its `FAIL:` line
  - An arithmetic error does not stop the script
  - `2> /dev/null` does not silence a failed redirection
- Kernel modules and NTFS
  - A module build exits 0 and produces no `.ko`
  - Modules are built without BTF
  - The pahole fetch from `git.kernel.org` times out
  - `modinfo` prints `/lib/modules/...`
  - `modprobe -n -v` prints nothing for a loaded module
  - `fs-ntfs` resolves to `ntfs3` too
  - `mount -t ntfs` lands on ntfs-3g
  - A module passes every build check and panics at boot
  - Files on an NTFS volume are 0777
  - udisks refuses every NTFS mount
  - NTFSPLUS answers `Invalid argument` on a file create
  - The OGC kernel has no RPM changelog
- CI and registry
  - Built files ship with a NUL tail
  - The build runs out of disk
  - `skopeo` cannot read `containers-storage:`
  - A workflow on a branch answers 404
  - `cosign verify --key` fails on Bazzite's image
  - cosign warns that `--new-bundle-format` is deprecated
  - `ghcr-cleanup-action` ignores a package pattern
  - An anonymous GHCR probe answers 403
  - The SBOM does not open as SPDX
- Host
  - `bootc` stays incompatible after removing a layered package
  - The rebase fails on a local RPM
  - A rollback on a dated tag never updates
  - `ublue-system-setup.service` fails on `groupmod`
  - `findmnt --verify` fails on an unplugged `nofail` disk
  - A fstab row starts with whitespace
  - A `#` inside an fstab field
  - `findmnt` lists `autofs` and the volume's type
  - `verify-host` misses the user's Flatpaks
  - The 1Password browser extension never connects
  - The Toolbox helper reads a Toolbox it did not install
  - mise puts the dotnet SDK outside its installs directory
  - A skel file is missing from an existing home
  - The Konsole shortcut file in the home differs from skel
  - The kvmfr helper leaves `qemu.conf` unchanged
  - The kvmfr helper writes under `/root`
  - libvirt NAT guests reach nothing beyond the host
  - The foreground booster aborts once at login
  - No default route after a DHCP lease

## Build

### A cached build exits 0 without running the changed scripts

A `podman build` after a change under `build_files/` or `system_files/` prints `Using cache`
and finishes in about three minutes with an image built from the old scripts (measured
2026-09-04).

- Cause: buildah keys a `RUN` layer on its command string and parent layer. The content behind
  a `--mount=type=bind,from=ctx` is not hashed.
- Do: run the pre-flight with `--no-cache`. `preflight-build.sh` refuses a log without
  `build.sh: N scripts ran` and `tests: N passed`. The image id proves nothing: the `LABEL`
  layer gets a fresh `created` stamp, so the id changes on a fully cached run too (measured
  2026-09-05).
- CI is not affected: a fresh runner has no layer cache.

### The image carries the base's labels

Without `--label`, a `podman build` image keeps every label of its `FROM`: a pre-flight image
called itself `Bazzite`, vendor `Universal Blue` (measured 2026-09-02).

- Do: `image-labels.sh` restates every label on every build and is passed to chunkah too.
- The base's `quay.expires-after`, `rpmostree.inputhash` and buildah's `io.buildah.version`
  pass through, as on `ghcr.io/ublue-os/bazzite:stable` (measured 2026-11-05).

### `stub-resolv.conf` is left under `/run`

One networked RUN on the base leaves 3 entries under `/run` (measured 2026-09-02).

- Cause: buildah binds the host's resolver at `/run/systemd/resolve/stub-resolv.conf`, the
  target of the base's `/etc/resolv.conf` link, and the directories stay in the layer.
- Do: every `RUN` of the image stage mounts a tmpfs on `/run`; the build and test `RUN`s mount
  one on `/tmp` too. `bootc container lint` cannot see leftovers from inside a container, where
  podman fills `/run`, so `check-image.sh` reads both directories on the mounted image.

### `/etc` is off the epoch after the build RUN

A RUN that installs a package and then sets `/usr`, `/etc` and `/opt` to the epoch sees `/etc`
at the epoch inside the RUN, yet the committed layer has `/etc` (and `/`) at commit time. A RUN
that only resets keeps the epoch (measured 2026-11-05, podman 6.1.3, buildah 1.45.1).

- Also: every rpm query in a later RUN rewrites `rpmdb.sqlite-shm`.
- Do: the last RUN of the `Containerfile` resets the mtimes again after `rpm -V`, as
  `ublue-os/bazzite` does in `build_files/reset-mtimes.sh`. `check-image.sh` refuses a file off
  the epoch.

### `rpm -V` flags a packaged `.pyc`

`rpm -V --nomtime python3-setuptools` prints
`S.5...... /usr/lib/python3.14/site-packages/_distutils_hack/__pycache__/__init__.cpython-314.pyc`
on the built image and nothing on the base (measured 2026-09-23).

- Cause: a scriptlet runs Python (the `%post` of `libvirt-daemon-driver-network` calls
  `firewall-cmd`). The base's `.pyc` records a source mtime the source lacks, so Python
  recompiles it over the packaged file.
- Do: `lib/env.sh` and `tests/run.sh` export `PYTHONDONTWRITEBYTECODE=1`. The last gate of the
  `Containerfile` requires `rpm -V --nomtime python3-setuptools` clean.

### An unreachable repository is skipped despite `skip_if_unavailable=False`

`skip_if_unavailable=False` in `[main]` (or `--setopt=skip_if_unavailable=False`) fails
`dnf5 makecache` only on a repository whose own file does not set the option. A file saying
`True` wins (measured 2026-11-05, dnf5 on the Fedora 45 base).

- `--setopt='*.skip_if_unavailable=False'` fails both, but on this base it also fails on
  `updates-archive`, whose `repomd.xml` names a `primary.xml.zck` the server answers 404 for.
- Do: `00-prep.sh` sets the main value, as `ublue-os/bazzite`'s `build_files/build.sh` does.
  The repositories that say `True` (`updates-archive`, `fedora-cisco-openh264`, the base's
  COPRs and negativo17, our `mise` and `sunshine`) are still skipped; an install from one still
  fails.

### `id qemu` lacks `kvm`

A sysusers `m qemu kvm` (from `qemu-common`, `libvirt-qemu`) or `m clevis tss` reaches only
`/etc/gshadow` when the group lives in the base's `/usr/lib/group`: `id qemu` printed
`groups=107(qemu)` (measured 2026-10-03).

- Do: `carry_gshadow_members` in `95-clean-stage.sh` carries the members into `/usr/lib/group`.
  `tests/95-clean-stage.sh` requires every `m` line to resolve.

### Warnings in the build log that need no fix

Measured 2026-09-23 on a pre-flight; the same in the three flavours.

- `skipped OpenPGP checks for 1 package from repository: @commandline` (GitKraken RPM):
  unsigned by its vendor; `31-git-tools.sh` checks the payload digests.
- `semanage_rename: ... Invalid cross-device link` (`%post` of `swtpm-selinux`): falls back to
  a copy; the three modules are in `semodule -l`.
- `modprobe: FATAL: Module uhid not found` (`%post` of Sunshine): loads for the runner's
  kernel; the image's `60-sunshine.conf` loads it at boot.
- `rpm-ostree environment detected, skipping post install steps` (`%post` of Sunshine): skips
  only the udev reload.
- `Failed to preset unit: Unit ublue-user-setup.service does not exist` (`%post` of
  `ublue-setup-services`): a user unit; `30-ide.sh` enables it with `systemctl --global`.
- `Failed to connect to audit log, ignoring` (sysusers scriptlets): the base alone prints it
  under `systemd-sysusers --dry-run`.
- `plugdev.conf:1: Conflict with earlier configuration` (sysusers, `openrazer.conf:3`): the
  same, in the base alone.
- `Conflict ... 'libvirt'` naming `bazzite-mx-groups.conf:5` (libvirt's `g libvirt -`): meets
  the gid the image fixes first ([`divergences.md`](divergences.md) § Fixed group ids).

### The `.dev` version and `base-version` name different days

A base can carry `org.opencontainers.image.version=44.20260908` and an `image-info.json` with
`version` `44.20260907` (measured 2026-09-12).

- `resolve-base.sh` reads the label, so the `.dev` version follows it. `10-image-info.sh` reads
  the file, so `base-version` and `version-pretty` follow the file:
  `44.20260908.dev (Bazzite 44.20260907)`.
- Do nothing: both numbers are the base's own, and neither is rewritten.

### `sunshine --version` aborts in the build

Sunshine 2026.906.222525 creates `$HOME/.config/sunshine` before printing anything and aborts
with SIGABRT when it cannot. In the build, `HOME=/root` links to `/var/roothome`, which the
image does not carry (measured 2026-09-07).

- Do: `tests/41-sunshine.sh` lends the binary a temporary home. A booted host has one.

### A recipe appended to the justfile never overrides the base's

With `set allow-duplicate-recipes`, just keeps the recipe of the file imported first (just
manual, "Imports"; measured 2026-09-02, just 1.57.0).

- Do: ship a same-named file under `system_files/usr/share/ublue-os/just/`, or list the recipe
  in `OVERRIDES` of `70-justfile.sh`, which cuts it from the base file. `tests/70-justfile.sh`
  fails on any name defined twice.

### `ujust` shows only the last line of a recipe description

`just --list` takes the description from the last comment line above a recipe; a two-line
comment loses its first line (measured 2026-09-12, just 1.57.0).

- Do: keep each description on one line, even past 100 columns, as in
  `82-bazzite-sunshine.just` and `95-bazzite-mx.just`. `check-form.sh` does not measure `.just`
  files.

### `b: readonly variable` after sourcing `ujust.sh`

`/usr/lib/ujust/ujust.sh` brings `libcolors.sh` and `libformatting.sh`, which `declare -r`
`red`, `green`, `bold`, `normal`, `b`, `n` and more (measured 2026-09-06, ublue-os-just
0.57-3.fc44). Assigning one prints the error and keeps the library's value; under `set -e` the
script stops.

- Do: never assign those names after the source. `tests/22-virtualization.sh` refuses it,
  reading the list from the image.

## Shell scripts

### A script dies silently after `grep -v`

`... | grep -v '^$' | ...` exits 1 when no line survives, and `set -euo pipefail` ends the
script with no message (measured 2026-09-02).

- Do: use `sed '/^$/d'`, which exits 0 on an empty set, as `recipe_set` in `lib/just.sh` does.

### `command | grep -q` fails on a match

`grep -q` exits at the first match; a writer still producing output dies of SIGPIPE, status
141, and `pipefail` reports a failure. `rpm -q gpg-pubkey | grep -qi` failed 16 times in 1000
runs in the base's container (measured 2026-09-07).

- Do: capture the output in a variable, then grep the variable. `check-form.sh`'s rule "a pipe
  into grep -q" refuses the pipe.

### A test stops before its `FAIL:` line

`lines=$(grep ... "$file" | tr '\n' ' ')` on an empty file: grep exits 1, `pipefail` fails the
assignment, `set -e` ends the test before its `echo` (measured 2026-09-08). A bare
`var=$(jq ...)`, `var=$(rpm -q ...)` or `var=$(a_function)` does the same when the command
fails on exactly the state the test should catch.

- Do: give every probe assigned in a test `|| true`, and have its `FAIL:` line print the
  fallback. `check-form.sh` refuses the pipeline (rule "an assignment from a pipeline or grep
  without || true") and `$(cmd || echo x)` (rule "a || echo fallback inside
  $( )"). A bare `var=$(cmd)` has no rule.
- Read the rest by hand at review:
  - `head -n1` on a tool that prints several lines.
  - `$(cmd)` inside an `echo`.
  - An empty variable printed as a value.
  - A missing fixture read as empty.
  - A state change inside `if ...; then` with no `else`.

### An arithmetic error does not stop the script

Under `set -euo pipefail`, `x=$((5 - $(printf '')))` prints `syntax error: operand expected`
and drops the rest of the top-level command: the function, or the loop, stops. The script
carries on and can exit 0; only a dropped last command, such as `main "$@"`, exits 1 (measured
2026-09-23, bash 5.3.9). `(( n += $(printf '') ))` is an ordinary failure that `set -e` stops
on.

- Do: capture the `$( )` first. `check-form.sh`'s rule "a $( ) inside $(( ))" refuses it.

### `2> /dev/null` does not silence a failed redirection

`text > "$file" 2> /dev/null` still prints `Permission denied` when `$file` is not writable:
redirections apply left to right, and the failing `>` ends the command before the `2>` applies
(measured 2026-09-12).

- Do: write `2> /dev/null > "$file"`, as `write_modules_load_file` in `bazzite-mx-msi-setup`
  does.

## Kernel modules and NTFS

### A module build exits 0 and produces no `.ko`

`make -C /usr/src/kernels/<kver> M=<clone> modules` on `namjaejeon/linux-ntfs` prints
`MODPOST Module.symvers`, exits 0 and builds nothing (measured 2026-09-04).

- Cause: the fragment is `obj-$(CONFIG_NTFS_FS) += ntfs.o`. With the symbol unset it becomes
  `obj- += ntfs.o`, which kbuild never reads. The module's own `Makefile` exports the symbol; a
  direct `-C <kernel> M=` call bypasses that.
- Do: `source.env` sets `KO_BUILD_ARGS` (`CONFIG_NTFS_FS=m`). `build-kmods.sh` refuses a build
  with no file, and `55-ntfsplus.sh` asserts the `fs-ntfs` alias. `msi-ec` and `acpi_ec` use an
  unconditional `obj-m +=`.

### Modules are built without BTF

Every module printed `Skipping BTF generation ... due to unavailability of vmlinux`, and on the
OGC kernel `pahole version differs from the one used to build the kernel` (measured
2026-09-23).

- Cause: the base's `kernel-devel` ships no `vmlinux` and no pahole, and Fedora's dwarves
  differs from `CONFIG_PAHOLE_VERSION`.
- Do: `build-kmods.sh` recovers `vmlinux` with `scripts/extract-vmlinux` and builds pahole from
  the tag `CONFIG_PAHOLE_VERSION` names. `strip --strip-debug` keeps `.BTF` and `.BTF.base`.

### The pahole fetch from `git.kernel.org` times out

Runners got an HTTP 502 and repeated `Failed to connect to git.kernel.org:443` after all five
tries of `fetch_retry`, on some flavours of a run and not others (measured 2026-11-17).

- Do: `build-kmods.sh` fetches from `github.com/acmel/dwarves`, the maintainer's mirror. Its
  tags are the same tag objects as on `git.kernel.org`; only `v1.23` and `v1.25` are missing.

### `modinfo` prints `/lib/modules/...`

`modinfo -F filename` and `modprobe --show-depends` print the legacy path when the file lives
under `/usr/lib/modules`, so a string comparison with the staged path fails (measured
2026-09-02).

- Do: compare `realpath` of both, as `50-kmods.sh` does.

### `modprobe -n -v` prints nothing for a loaded module

Measured 2026-09-06, kmod 34.2, with a `blacklist ntfs` line and then without it:

| `ntfs` module | blacklisted: `-n -v` / `--show-depends` | free: `-n -v` / `--show-depends` |
| ------------- | --------------------------------------- | -------------------------------- |
| not loaded    | nothing / nothing                       | `insmod` / `insmod`              |
| loaded        | nothing / nothing                       | nothing / `insmod`               |

- Cause: `-n -v` says whether modprobe would act now; `--show-depends` says whether the alias
  resolves, and honours a blacklist.
- Do: read `--show-depends`, as `55-ntfsplus.sh`, its test and `check-image.sh` do.

### `fs-ntfs` resolves to `ntfs3` too

On 6.18 with `CONFIG_NTFS_FS` set, `ntfs3` registers a read-only `ntfs` type and carries the
`fs-ntfs` alias (`register_as_ntfs_legacy` in `fs/ntfs3/super.c`). Measured 2026-10-22:
`6.18.52-ogc1.1` leaves the symbol unset, `6.18.56-ogc1.1` sets it, and `55-ntfsplus.sh`
failed.

- Do: on a kernel whose `ntfs3` carries `fs-ntfs`, `55-ntfsplus.sh` writes the routing file
  ([`divergences.md`](divergences.md) § Which driver gets the type `ntfs`). With it,
  `modprobe -n --show-depends fs-ntfs` prints `updates/ntfs.ko` alone.

### `mount -t ntfs` lands on ntfs-3g

With NTFSPLUS loaded, `mount -t ntfs` still mounts `fuseblk` (measured 2026-09-04). fstab rows,
`.mount` units and `mount -t auto` do the same.

- Cause: `mount(8)` hands a type with a `/sbin/mount.<type>` helper to that helper first. The
  ntfs-3g package links `mount.ntfs` and `mount.ntfs-fuse` to `mount.ntfs-3g`. `mount -i` skips
  the helper but has no fstab form.
- Do: `55-ntfsplus.sh` removes the two generic links; `mount.ntfs-3g` stays as the FUSE route.
  `check-image.sh` checks they are gone.

### A module passes every build check and panics at boot

An NTFSPLUS commit that predated an iomap fix built green and passed vermagic, then every host
with an NTFS fstab row panicked seconds after `Switching root`. The journal and pstore were
empty; only the console showed it (measured 2026-08-28).

- Cause: a runtime API mismatch, which no build-time guard sees.
- Do: prove every module change on a booted target kernel. For NTFSPLUS the fork's CI boots the
  images' kernels before it moves the tag the build follows; a pinned module bump takes a
  booted host.

### Files on an NTFS volume are 0777

An `ntfs` row without `umask`, `fmask` or `dmask` makes an object without `$LXMOD` 0777 under
NTFSPLUS, writable by every account; `ntfs3` masks with the mounting process's umask and gives
0755 (measured 2026-10-01, defaults read in each driver's `super.c`).

- Do: give every `ntfs` row a mask ([`divergences.md`](divergences.md) § Mount options).
- Under a mask the two drivers agree (measured 2026-07-30): modes come from the WSL EAs
  `$LXMOD`, `$LXUID`, `$LXGID`.
- Two differences, both on ntfs3: `$LXUID`/`$LXGID` beat `uid=`/`gid=`, and the DOS read-only
  attribute drops write bits.

### udisks refuses every NTFS mount

``Mount option `errors=remount-ro' is not allowed`` after adding the option to
`ntfs:ntfs_defaults` in `/etc/udisks2/mount_options.conf` (measured 2026-10-02, udisks2
2.11.2).

- Cause: the file replaces each builtin set whole, key by key, and a `_defaults` option must be
  in `_allow` too.
- Do: set both keys, as the image's file does.

### NTFSPLUS answers `Invalid argument` on a file create

`mkstemp` and `touch` in one directory fail with `EINVAL`; the kernel log shows
`ntfs_attr_add(): Failed to add resident attribute`, then `ntfs_ibm_add()` and
`ntfs_ir_make_space()` failures (measured 2026-08-04, kernel `7.1.5-ogc5.1`). It is transient:
the same names went through the next day on the same mount.

- Do: before chasing permissions or names, read `journalctl -k -g 'ntfs: (device'` for the
  window. `rsync --inplace` skips the temporary file and goes through.

### The OGC kernel has no RPM changelog

`rpm -q --changelog kernel` prints one inherited Nobara entry (measured 2026-09-04).

- Do: read the git tags of <https://github.com/OpenGamingCollective/linux>, branch
  `ogc-<series>.y`. The RPM release `7.2.1-ogc4.1` is tag `v7.2.1-ogc4` plus the build number;
  compare two builds at `.../compare/<tagA>...<tagB>`.
- A `git log A..B` walks the merged `features/*` histories: filter on the OGC subject prefixes
  `[FROM-ML]` and `[EXTERNALLY-MAINTAINED]`.
- Kernel config changes live in the separate `kernel-packages` repository.

## CI and registry

### Built files ship with a NUL tail

A base file modified in place (`>>`, `cat tmp > file`, an sqlite write) ships with a NUL tail,
while every read during the build looks right. Measured 2026-09-02 on `ubuntu-24.04` (kernel
6.17.0-1022-azure); `ubuntu-26.04` (kernel 7.0.0-1012-azure) was clean in 4 of 4 probes.

The probe: modify base files both in place and by temp-and-rename, then read the built image
cold after `drop_caches` and from the chunked artefact. On 6.17-azure the in-place copies were
torn and the renamed copies intact.

- Do: build on `ubuntu-26.04`. A runner on a 6.17-azure kernel brings the defect back, and the
  image carries no NUL sweep.

### The build runs out of disk

`bazzite-nvidia-open` died with `no space left on device` while committing the `build.sh` layer
(measured 2026-11-04).

- Do: the build job opens with `jlumbroso/free-disk-space` v2.0.0 on the options of
  `ublue-os/bazzite`'s `build.yml`. It saved 9.2 GiB; the lowest point of the job had 47 to 52
  GiB free (measured 2026-11-05).
- `ublue-os/remove-unwanted-software` v9 is not an alternative: on `ubuntu-26.04` its
  `apt-get remove -y powershell` exits 100 (measured 2026-09-02).

### `skopeo` cannot read `containers-storage:`

`skopeo inspect containers-storage:<image>` in a rootless runner job dies with
`Error during unshare(...): Operation not permitted`; podman works (measured 2026-09-02).

- Do: read a local image with `podman image inspect`; use skopeo on `docker://` only.

### A workflow on a branch answers 404

`gh run list --workflow release.yml`, its API path and `gh workflow run --ref <branch>` answer
`workflow release.yml not found on the default branch` while the file exists only on a branch
(measured 2026-09-02).

- Do: dispatch a workflow on a branch only once its file is on the default branch too. Read the
  runs from the repository-wide endpoint filtered on `.path`, as `watch-upstream.sh` does.

### `cosign verify --key` fails on Bazzite's image

On `ghcr.io/ublue-os/bazzite:stable`, cosign v3.1.3 fails with "no matching attestations:
expected key signature, not certificate" and never reaches the `.sig`: the SLSA provenance
referrer is certificate-signed. An image of ours with the wrong key fails with "comparing
public key PEMs" (measured 2026-09-03).

- Do: `cosign_rejected` in `gate-release.sh` treats both as a rejection of the signing material
  and leaves transport errors inconclusive.

### cosign warns that `--new-bundle-format` is deprecated

`cosign sign --new-bundle-format=false` prints the deprecation (measured 2026-09-12, v3.1.3).
The flag still works and is needed: the new format is not the layout `policy.json`'s
`sigstoreSigned` reads on a host (containers/container-libs#388, coreos/rpm-ostree#5509).

- Do: before a cosign bump, check the release still has the flag. `refresh-pins.sh` reads the
  tag alone: `--check` would list a release that dropped it as current, and `--apply` would
  write it.

### `ghcr-cleanup-action` ignores a package pattern

`packages` is a list of literal names unless `expand-packages: true`, which a wildcard turns on
by itself and which needs a classic PAT, not `GITHUB_TOKEN`. `use-regex: true` reaches
`delete-tags` and `exclude-tags`; only with `expand-packages` as well does the whole `packages`
string become one regex (`src/main.ts`, `src/config.ts` at v1.2.2, read 2026-09-06).

- Do: name each package in full, as `clean.yml` does. Keep its `use-regex: true`: its
  `exclude-tags` is a regex, and without the flag nothing protects `:stable` and `:staging`.

### An anonymous GHCR probe answers 403

`skopeo list-tags --no-creds` on a package never published fails with `403 Forbidden`; logged
in, it fails with `name unknown` (measured 2026-10-01).

- Do: log in before probing. The version job of `release.yml` does, and `release-tag.sh` reads
  `name unknown` as a package with no tags.

### The SBOM does not open as SPDX

The SBOM referrer has the type `application/vnd.spdx+json` but holds syft JSON
(`{"artifacts": [...]}`, no `spdxVersion`), as `ublue-os/bazzite`'s `build.yml` attaches it
(measured 2026-09-12 with `oras pull`).

- Do: read it with a syft-JSON reader. `changelog.sh` reads `.artifacts[]`; the shape stays
  upstream's on purpose.

## Host

### `bootc` stays incompatible after removing a layered package

A layered package the new image ships becomes an inactive request: `rpm-ostree status` lists it
nowhere, but `requested-packages` in the JSON and the origin's `[packages] requested=` keep it,
and bootc reports `incompatible: true` (measured 2026-09-03).

- Do: read every `requested-*` list. `layered_requests` in `host.sh` does, for `verify-host`
  and `migrate` alike.

### The rebase fails on a local RPM

A host with 1Password installed from a local file (`rpm-ostree install ./1password.rpm`) fails
on an image that ships a newer one: "cannot install both ... from @commandline and ... from
@System" (measured 2026-09-04). The same package from the vendor repository rebases fine, being
re-resolved against the new base.

- Do: drop the request in the rebase transaction itself,
  `rpm-ostree rebase --uninstall=<nevra> <target>` ([`migration.md`](migration.md) § When step
  1 fails).

### A rollback on a dated tag never updates

After `ujust migrate <tag>` or `bootc switch` onto a dated tag, the host moved on and that tag
was pruned from GHCR: the rollback deployment still boots, but `bootc upgrade` on it finds
nothing (measured 2026-09-04).

- Do: nothing; the next upgrade of the booted deployment replaces the rollback. `verify-host`
  reads only the booted deployment, so the stale rollback shows in `rpm-ostree status` alone. A
  host booted on a dated tag gets a `FAIL:` line instead: run `ujust migrate stable`.

### `ublue-system-setup.service` fails on `groupmod`

`groupmod -o -g 995 docker` stopped on "user 'wsdd' does not exist in /etc/passwd", exit 10, at
every boot (reproduced 2026-11-03).

- Cause: `groupmod -g` moves every user whose primary gid is the old one, found through NSS; a
  `/usr/lib/passwd` user such as `wsdd` is not in `/etc/passwd`. Under `--prefix` groupmod
  reads only the prefix, so the smoke test missed it.
- Do: `10-bazzite-mx-groups.sh` rewrites the gid field of the `/etc/group` line instead.
  `tests/21-container-runtime.sh` requires a user on the old gid to keep it.

### `findmnt --verify` fails on an unplugged `nofail` disk

A `nofail` row whose UUID is absent gets `[E] unreachable on boot required source` and exit 1
(measured 2026-09-07).

- Do: `bazzite-mx-migrate` stops only on an error the current table does not already carry
  (`host.sh`), read under `LC_ALL=C`.
- Judge by the summary line, never by output: a row of fewer than three fields makes findmnt
  print `parse error` and die of SIGSEGV with no summary (util-linux 2.41.5). A table without
  the summary is refused.
- Run it under `stdbuf -oL`: past 4096 bytes the block-buffered stdout splits a line around the
  stderr summary. The self-test carries a 40-row table.

### A fstab row starts with whitespace

libmount skips blanks before the first field, so an indented row is a real row (measured
2026-09-08).

- Do: the rewriters' pattern allows leading blanks and keeps them. The self-test carries an
  indented row.

### A `#` inside an fstab field

`LABEL=Disco#2 /mnt/Disco2 ntfs defaults 0 0` is a valid row: only a `#` that is a line's first
non-blank character opens a comment (measured 2026-09-12, util-linux 2.41.5). An NTFS label may
hold a `#`.

- Do: exclude `#` only as a field's first character, as `add_ntfs_errors_option` in `host.sh`
  does with `[^#[:space:]][^[:space:]]*`.

### `findmnt` lists `autofs` and the volume's type

A triggered `x-systemd.automount` row stacks the volume over `autofs`, and
`findmnt -n -o FSTYPE <target>` prints both, one per line (measured 2026-09-10).

- Do: take the last line, as `mount_fstype` in `host.sh` does.

### `verify-host` misses the user's Flatpaks

`ujust verify-host` runs as root, and root's `flatpak list` cannot see the invoking user's
installation (measured 2026-09-12: 43 apps for the user, 41 for root).

- Do: list `--system` as root and `--user` through `runuser -u "$SUDO_USER"`, as `src_flatpaks`
  in `host.sh` does.

### The 1Password browser extension never connects

`1Password-BrowserSupport` gets `ConnectionReset`, and the app logs
`invalid group attempted to connect, rejecting remote` and `PipeAuth` (measured 2026-09-03,
1Password 8.12.34).

- Cause: the app rejects a `onepassword` gid below 1000. NixOS documents it
  (`nixos/modules/misc/ids.nix`, "1Password requires that its GID be larger than 1000"), as do
  the Gentoo overlays carrying `acct-group/onepassword`.
- Do: `40-desktop-apps.sh` creates `onepassword` and `onepassword-mcp` with gids 31001 and
  31002, NixOS's values.

### The Toolbox helper reads a Toolbox it did not install

A private marker cannot identify a JetBrains Toolbox unpacked by hand.

- Do: `bazzite-mx-jetbrains-toolbox` reads the build from the tarball's own `bin/build.txt`
  (equal to the feed's `build` field, measured 2026-09-05) and refuses a tree without it.

### mise puts the dotnet SDK outside its installs directory

`mise install dotnet@10` installs every SDK into one root and links
`~/.local/share/mise/installs/dotnet/<version>` to it: `dotnet.dotnet_root`, else
`$DOTNET_ROOT`, else `~/.local/share/mise/dotnet-root` (`dotnet_root()` in mise's
`src/plugins/core/dotnet.rs`; measured 2026-10-03).

- A hand-installed SDK in `~/.dotnet` with `DOTNET_ROOT` exported gets the new SDK beside it
  and its `dotnet` muxer rewritten (measured 2026-09-05).
- `ujust setup-dev help` says so.

### A skel file is missing from an existing home

`/etc/skel` is copied only by `useradd` when it creates a home (useradd(8), `-k`). The Konsole
`sessionui.rc` and the PowerShell profile were absent from every existing home (measured
2026-09-07).

- Do: a user hook copies a missing file at login, as `12-bazzite-mx-copy-paste.sh` does. A skel
  file added later needs the same.

### The Konsole shortcut file in the home differs from skel

The file ships with `version="1"` so KXmlGui merges its `ActionProperties`. At Konsole's next
start KXmlGui rewrites it as the full layout at Konsole's version (measured 2026-09-07: 668
bytes became 3812, `version="36"`).

- Do nothing: the shortcut holds.

### The kvmfr helper leaves `qemu.conf` unchanged

Bazzite's DX kvmfr helper uncomments `cgroup_device_acl` by matching the whole commented block,
`/dev/kvm` line included. This base's `/etc/libvirt/qemu.conf` has no `/dev/kvm` in that block,
so the edit matches nothing (measured 2026-09-06).

- Do: our helper leaves the edit out. Re-read the block if a libvirt update brings upstream's
  block back.

### The kvmfr helper writes under `/root`

`ujust setup-virtualization` runs the helper through sudo, as upstream does, and the image's
sudoers sets `always_set_home` (measured 2026-09-08). So `HOME=/root` and `USER=root`: the
SELinux policy lands in `/root/.config/selinux_te/`, and `chown "$USER:qemu" /dev/kvmfr0` gives
the device to root.

- Kept as upstream wrote it: the helper is a step-for-step port of Bazzite's
  ([`divergences.md`](divergences.md) § The `setup-virtualization` recipe).

### libvirt NAT guests reach nothing beyond the host

A guest on libvirt's `default` network pings `192.168.122.1` and nothing else while Docker runs
(measured 2026-09-07, Docker CE 29.8.0 on iptables, libvirt 12.0.0 on nftables).

- Cause: dockerd sets the `ip filter` `FORWARD` policy to `DROP`, and no rule there matches
  `virbr0`. An accept in libvirt's nftables chain is not final for other base chains.
- Do: the image's `bazzite-mx-libvirt-forward`, run from a `docker.service` drop-in, builds the
  `BAZZITE-MX-LIBVIRT` chain under `DOCKER-USER` ([`divergences.md`](divergences.md) § Docker
  and libvirt NAT). A blanket `iptables -I DOCKER-USER -i virbr+ -j ACCEPT` also works but
  skips Docker's ingress rules for every container.
- A guest reaches a container only through a port published on the host: Docker's `raw` table
  drops packets to a container's address that do not enter through `docker0`.

### The foreground booster aborts once at login

`plasma-foreground-booster.service` (Terra's `plasma-foreground-booster-dmemcg`) has no
`After=` on `plasma-kwin_wayland.service`. When it starts first it finds no Wayland display,
dumps core, and `Restart=on-failure` brings it up (measured 2026-11-04 on Fedora 45).

- Do nothing: the image keeps the base's unit. One core dump of `foreground_booster` at login
  is this race, not a fault.

### No default route after a DHCP lease

NetworkManager 1.58 ignores option 3 (Router) when the lease carries option 121, as RFC 3442
asks (NetworkManager's NEWS). The journal says
`rfc3442_classless_static_routes (option 121) is present but has no default route` (measured
2026-11-04; 1.56 on Fedora 44 still used option 3).

- Do: add `0.0.0.0/0` to option 121 on the DHCP server, or set `ipv4.routes` in the host's
  connection profile. The image changes nothing.
