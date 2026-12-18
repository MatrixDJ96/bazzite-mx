# Divergences from Bazzite

What the image changes over Bazzite and why, one entry per feature.

A change enters only when all four hold:

- upstream does not cover it;
- it needs the image layer;
- a host running the image uses it;
- it ships a smoke test.

Surprises measured on this project, with their dates, are in [`gotchas.md`](gotchas.md); a
`gotchas.md` § below names a heading there.

Bazzite's DX build (formerly the standalone `ublue-os/bazzite-dx`, now archived) lives in the
Bazzite repository, under `build_files/bazzite-dx/` and `system_files/dx/`. A path below
without a repository name is in this repository; «Bazzite `<path>`» is a path in Bazzite's
`main`.

## Contents

- [Three flavours, one recipe](#three-flavours-one-recipe)
- [Image identity and the update ref](#image-identity-and-the-update-ref)
- [Signing trust for our own images](#signing-trust-for-our-own-images)
- [Hook framework: ublue-setup-services](#hook-framework-ublue-setup-services)
- [Docker CE](#docker-ce)
- [Virtualization and quickemu](#virtualization-and-quickemu)
- [Visual Studio Code](#visual-studio-code)
- [Git tools](#git-tools)
- [Command-line tools](#command-line-tools)
- [mise](#mise)
- [Desktop applications](#desktop-applications)
- [Sunshine](#sunshine)
- [KDE defaults](#kde-defaults)
- [MSI laptop: kernel modules and MControlCenter](#msi-laptop-kernel-modules-and-mcontrolcenter)
- [NTFSPLUS on every flavour](#ntfsplus-on-every-flavour)
- [ujust recipes](#ujust-recipes)
- [The cleaned stage](#the-cleaned-stage)
- [Chunk components for our own files](#chunk-components-for-our-own-files)
- [CI: what differs from the family](#ci-what-differs-from-the-family)

## Three flavours, one recipe

| Flavour                  | Bazzite base          | Graphics                    |
| ------------------------ | --------------------- | --------------------------- |
| `bazzite-mx`             | `bazzite`             | AMD and Intel               |
| `bazzite-mx-nvidia-open` | `bazzite-nvidia-open` | NVIDIA open kernel modules  |
| `bazzite-mx-nvidia`      | `bazzite-nvidia`      | NVIDIA closed driver        |

- One `Containerfile`; `BASE_IMAGE` and `IMAGE_NAME` are the only differences.
- Why: a host gets these changes only from an image built on its own graphics stack.
- `resolve-base.sh` maps a flavour to its base and pins it to a digest.
- Bazzite ships the Open Gaming Collective kernel (OGC, `ogc` in its release string). The
  closed-driver base runs its LTS series (`ogc-lts`), so the kmod-builder stage compiles the
  out-of-tree modules against each base's own kernel.

Source: Bazzite `build.py`, the `IMAGES` table that `build.yml`'s `compute-matrix` job feeds to
`push-ghcr`.

Files: `Containerfile`, `.github/scripts/resolve-base.sh`, `.github/scripts/lib.sh`,
`.github/scripts/release-tag.sh`, `.github/scripts/watch-upstream.sh`.

## Image identity and the update ref

The build rewrites Bazzite's identity in three files:

- `/usr/share/ublue-os/image-info.json`: `image-name`, `image-vendor`, `image-ref`, `version`,
  `version-pretty`, and `base-version` (the base's own `version`).
- `/usr/lib/os-release`: `VARIANT_ID` and `IMAGE_ID`, the image identity of os-release(5).
- `/etc/xdg/kcm-about-distrorc`: `Variant` (the flavour) and `Website`, shown by KDE's About
  page.

Why it matters:

- Bazzite's shell greeting (`/usr/share/ublue-os/motd/env.sh`) prints `image-ref` as the host's
  image. Left alone, it calls the host `ghcr.io/ublue-os/bazzite`.
- Bazzite's rollback helper builds `ghcr.io/ublue-os/<image-name>:<tag>`, which does not exist
  for this image. Reach a dated release with `ujust migrate <tag>`, not `brh rebase <tag>`.
- The image `bootc upgrade` pulls is the deployment's origin, shown by `bootc status`.

The OCI labels carry the same identity outside the image. `image-labels.sh` writes them per
build and `check-image.sh` asserts them on the pulled image. The inherited
`io.artifacthub.package.readme-url` is restated too, or it would point at Bazzite's README.

Sources: os-release(5); the [bootc docs](https://bootc-dev.github.io/bootc/); Bazzite
`build_files/image-info.sh` and `system_files/desktop/shared/usr/bin/bazzite-rollback-helper`.

Files: `build_files/10-image-info.sh` and its test, `.github/scripts/image-labels.sh`,
`.github/scripts/check-image.sh`.

## Signing trust for our own images

- The image installs `cosign.pub` at `/etc/pki/containers/matrixdj96.pub`.
- It adds one `sigstoreSigned` scope for `ghcr.io/matrixdj96`, which covers every repository
  under it, with `signedIdentity: matchRepository`, and the sigstore attachment stanza in
  `registries.d`.
- Why: Bazzite trusts only `ghcr.io/ublue-os/*`. A host on `ostree-image-signed:docker://`
  needs the key and policy inside the image it boots, or the first signed pull has nothing to
  verify against.
- `matchRepository` leaves the tag free: the host follows `:stable`, the signature sits on the
  digest.

Sources: containers-policy.json(5), containers-registries.d(5).

Files: `build_files/11-image-signing.sh` and its test, `cosign.pub`,
`system_files/etc/containers/registries.d/matrixdj96.yaml`.

## Hook framework: ublue-setup-services

The base ships no `system-setup.hooks.d` dispatcher. Four features need a step at every boot or
login:

- the `docker` and `libvirt` memberships (system hook);
- the VS Code extensions of each account (user hook);
- the copy-and-paste skel files for accounts older than the image (user hook);
- qemu's ACL on each home (user hook).

`ublue-setup-services` comes from the COPR `ublue-os/packages`, as in Bazzite's DX build.

- The build enables `ublue-system-setup.service`. `30-ide.sh` enables
  `ublue-user-setup.service` with `--global`, and every user hook runs through it.
- Our hooks converge at every run and keep no version stamp. Bazzite's DX hook uses libsetup's
  `version-script`, which records the run before the body: a failed run never repeats and a
  later account is never reached.

Two side effects of the package:

- Its polkit rule lets any local user run `/usr/libexec/ublue-privileged-setup` as root without
  a password (`allow_any=yes`). Accepted: the image ships no `privileged-setup.hooks.d`, and
  `pkexec` drops `SETUP_CONFIG_FILE` (pkexec(1) § SECURITY NOTES), so it reads root's
  `/etc/ublue-os/setup.json` and runs nothing.
- Its Secure Boot key notice never works on Plasma: `/usr/bin/sb-key-notify` ships mode 0644
  and `systemd-xdg-autostart-generator` refuses the entry with a warning at every user-manager
  start. The build deletes `/etc/profile.d/sbkey-notify-autostart.sh` and
  `/etc/skel/.config/autostart/sb-key-notify.desktop`. A copy an older image left in a home
  stays until `rm ~/.config/autostart/sb-key-notify.desktop`.

Sources: Bazzite `build_files/bazzite-dx/01-install-packages.sh` (install) and
`build_files/bazzite-dx/03-finalize.sh` (enable); Bazzite
`system_files/dx/usr/share/ublue-os/privileged-setup.hooks.d/20-dx.sh`; the package's own
files; systemd `src/xdg-autostart-generator/xdg-autostart-service.c`.

Files: `build_files/20-setup-services.sh` and its test,
`system_files/usr/share/ublue-os/system-setup.hooks.d/10-bazzite-mx-groups.sh`.

## Docker CE

Bazzite ships podman only; Docker is here for devcontainers and compose.

- The five packages of the
  [Docker Fedora guide](https://docs.docker.com/engine/install/fedora/) come from a vendored
  `docker-ce.repo` with `enabled=0` and a `file://` key whose fingerprint the build asserts.
  Bazzite's DX build fetches the repository file at build time instead.
- `docker.socket` and `podman.socket` are enabled; `docker.service` waits for socket
  activation.
- The same script installs `podman-machine`, `podman-tui`, `podman-compose` and `bcvk` from
  Fedora. `bcvk` pulls `qemu-kvm` and `qemu-img`, so QEMU enters here.
- `iptable_nat` is in `modules-load.d`: the inner dockerd of docker-in-docker cannot load
  modules (devcontainers/features#1235, ublue-os/bluefin#2365).
- The `docker` group lives in `/usr/lib/group` (§ The cleaned stage). The setup hook copies it
  to `/etc/group` and adds every wheel member, as Bazzite's DX hook does. Docker membership is
  root-equivalent
  ([post-install guide](https://docs.docker.com/engine/install/linux-postinstall/)); accepted
  because wheel users administer their own machines.
- The hook only adds. An account taken out of wheel keeps both groups until
  `sudo gpasswd -d <user> docker` and `sudo gpasswd -d <user> libvirt`.
- The `docker-ce` `%post` loads an SELinux module only where `selinuxenabled` is true, which a
  build container is not: hosts run without that module.

### Fixed group ids

The image fixes `docker` at 995 and `libvirt` at 954, in
`/usr/lib/sysusers.d/bazzite-mx-groups.conf`, created before the packages.

- Why: both are allocated dynamically. `docker-ce` runs `groupadd --system`, libvirt's sysusers
  line is `g libvirt -`, and `setup`'s `uidgid` has neither (Fedora Packaging Guidelines,
  «Users and Groups»).
- So a host's `libvirt`, added by Bazzite's `virt-on` (its `84-bazzite-virt.just`), could hold
  the image's `docker` gid, and its members would open the Docker socket.
- The setup hook moves a host's group onto the image's gid ([`migration.md`](migration.md) §
  Groups after the move).
- Gentoo's and NixOS's numbers (48/79, 131/67) were not taken: they fall in Fedora's static
  range, where 48 is `apache` and 67 `webalizer`.

Sources: Bazzite `build_files/bazzite-dx/01-install-packages.sh` and
`build_files/bazzite-dx/03-finalize.sh`; Bazzite
`system_files/dx/usr/share/ublue-os/privileged-setup.hooks.d/20-dx.sh`;
`api.gentoo.org/uid-gid.txt`; NixOS `nixos/modules/misc/ids.nix`.

Files: `build_files/21-container-runtime.sh` and its test, `build_files/01-system-files.sh`,
`system_files/usr/lib/sysusers.d/bazzite-mx-groups.conf`,
`system_files/etc/yum.repos.d/docker-ce.repo`,
`system_files/etc/pki/rpm-gpg/RPM-GPG-KEY-docker-ce`,
`system_files/usr/lib/modules-load.d/ip_tables.conf`,
`system_files/usr/share/ublue-os/system-setup.hooks.d/10-bazzite-mx-groups.sh`.

## Virtualization and quickemu

Bazzite ships `edk2-ovmf` and `kvmfr` but no libvirt or QEMU. Its `setup-virtualization`
installs the virt-manager Flatpak and enables the monolithic `libvirtd` per host. Local VMs
need the stack in the image.

- An explicit package list (the base turns weak dependencies off) on the
  [modular daemons](https://libvirt.org/daemons.html) that the base's `90-default.preset`
  enables.
- The test asserts `virtqemud.socket` enabled and `libvirtd.service` disabled, so a preset
  change fails the build.
- The virt-manager Flatpak is blocked in Bazaar; the RPM is in the image.
- `ublue-os-libvirt-workarounds` (COPR `ublue-os/packages`) runs the `restorecon` of
  `/var/{lib,log}/libvirt`. A tmpfiles file recreates the packages' `/var` directories.
- The KVM options Bazzite passes as kernel arguments go in `modprobe.d`: `kvm` is a module in
  the OGC kernel.
- quickemu needs `mesa-demos`, which the base excludes (`exclude=mesa-*`, Mesa comes from
  Terra). The build lifts the exclude for that package and proves no other `mesa-*` moved.
- The build removes `bazzite-libvirtd-setup.service`, which would enable `libvirtd` on a host
  that ran `virt-on` before.

Accepted as packaged:

- The preset also enables `virtxend`, `virtlxcd` and `virtvboxd`, and the iSCSI sockets and
  services of the storage drivers. Nothing drives them; the sockets listen on the host only.
- `quickemu` requires the `qemu` metapackage, so every `qemu-system-*`, `qemu-user` and their
  firmware ship.
- quickemu forwards guest port 22 on `0.0.0.0:22220` and up (`/usr/bin/quickemu`,
  `hostfwd=tcp::${ssh_port}-:22`). The `FedoraWorkstation` zone admits it, so a guest's `sshd`
  is reachable from the LAN while the guest runs.

### Docker and libvirt NAT

dockerd sets the iptables `FORWARD` policy to `DROP`. libvirt's nftables rules accept a NAT
guest's packets, then Docker's policy drops them: the guest reaches the host and nothing else
(`gotchas.md` § libvirt NAT guests reach nothing beyond the host).

A drop-in on `docker.service` runs `bazzite-mx-libvirt-forward` once dockerd is ready. It fills
its own chain `BAZZITE-MX-LIBVIRT`, refilled at every run, and makes `DOCKER-USER` jump to it
once:

| Packet                                    | Verdict                                     |
| ----------------------------------------- | ------------------------------------------- |
| from `virbr+` to a Docker bridge          | back to Docker's rules, as from any remote  |
| any other from `virbr+`                   | accept; libvirt's own chains still apply    |
| to `virbr+`                               | accept only replies to guest connections    |

- A plain `-i virbr+ -j ACCEPT` would skip Docker's ingress rules for every container.
- No `DOCKER-USER` chain (iptables off, nftables backend): the helper says so and exits 0.
- A failed read, check or write: an `ERROR:` line and exit 1, writing nothing on a failed read.
  The `-` prefix of `ExecStartPost=` keeps `docker.service` up.
- `ip-forward-no-drop` in `daemon.json` was not taken: it lifts the policy for every interface.
- IPv6 is out of scope: the `default` network has none and Docker leaves `ip6tables` at ACCEPT.

Sources: Docker
[packet filtering](https://docs.docker.com/engine/network/packet-filtering-firewalls/) § Docker
on a router, and [iptables firewall](https://docs.docker.com/engine/network/firewall-iptables/)
§ Allow forwarding between host interfaces.

### The `setup-virtualization` recipe

`setup-virtualization` replaces Bazzite's file of the same name; the Bazzite Portal's
(`yafti.yml`) virtualization group (`virt-on`, `virt-off`) is removed.

- It reports status and runs the kvmfr setup with Bazzite's helper, kept step for step except
  for its `qemu.conf` edit, which matches nothing on this base (`gotchas.md` § The kvmfr helper
  leaves `qemu.conf` unchanged).
- The ACL `u:qemu:rx` of Bazzite's DX `virt-on` is kept, so qemu reads an ISO there. The home's
  comes from the user hook at every login; `/run/media` and `/var/mnt` from the tmpfiles file.
- On `/run/media` it is also a default ACL, so the per-user directory udisks creates keeps it
  (udisks 2.11.2, `src/udiskslinuxfilesystem.c`). A deeper directory with a tighter mode still
  bars qemu.
- `ujust setup-virtualization help` gives the kvmfr undo, which frees the 128 MiB the module
  holds at every boot.

Sources: Bazzite `system_files/desktop/shared/usr/share/ublue-os/just/84-bazzite-virt.just`;
Bazzite `system_files/dx/usr/libexec/bazzite-dx-kvmfr-setup` and
`system_files/dx/usr/share/ublue-os/just/84-bazzite-virt.just`.

Files: `build_files/22-virtualization.sh` and its test, `build_files/lib/bazaar.sh`,
`build_files/lib/just.sh`, `system_files/usr/lib/modprobe.d/bazzite-mx-kvm.conf`,
`system_files/usr/lib/tmpfiles.d/bazzite-mx-virt.conf`,
`system_files/usr/share/ublue-os/just/84-bazzite-virt.just`,
`system_files/usr/share/ublue-os/user-setup.hooks.d/13-bazzite-mx-qemu-home.sh`,
`system_files/usr/libexec/bazzite-dx-kvmfr-setup`,
`system_files/usr/libexec/bazzite-mx-libvirt-forward`,
`system_files/usr/lib/systemd/system/docker.service.d/bazzite-mx-libvirt.conf`.

## Visual Studio Code

- The RPM from Microsoft's repository, so the editor updates with the image.
- `vscode.repo` is vendored with the stanza of the
  [VS Code Linux guide](https://code.visualstudio.com/docs/setup/linux); the key ships in the
  image and its fingerprint is asserted. Bazzite's DX build fetches Microsoft's `config.repo`,
  which sets `gpgcheck=0`.
- The skel `settings.json` sets `update.mode` to `none`
  ([VS Code FAQ](https://code.visualstudio.com/docs/supporting/faq)): the repository owns
  updates.

The user hook runs at every login with no stamp, so later accounts are covered:

- It seeds `settings.json` and installs the containers, remote-containers and remote-ssh
  extensions when `~/.vscode/extensions/extensions.json` lacks them.
- With an extension missing it waits up to a minute for the network: the user manager has no
  `network-online.target` (systemd.special(7) § Special User Units). A failed install retries
  at the next login.
- What the user removes comes back. Disable an unwanted extension instead of uninstalling it,
  and empty `settings.json` instead of deleting it.

Sources: Bazzite `build_files/bazzite-dx/01-install-packages.sh`.

Files: `build_files/30-ide.sh` and its test, `system_files/etc/yum.repos.d/vscode.repo`,
`system_files/etc/pki/rpm-gpg/RPM-GPG-KEY-microsoft`,
`system_files/etc/skel/.config/Code/User/settings.json`,
`system_files/usr/share/ublue-os/user-setup.hooks.d/11-bazzite-mx-vscode-extensions.sh`.

## Git tools

- GitKraken as an RPM rather than a Flatpak, the owner's choice.
- It comes from the fixed URL <https://release.gitkraken.com/linux/gitkraken-amd64.rpm>, which
  redirects to the latest release, unpinned.
- The RPM is unsigned and has no scriptlets: the build checks its digests with
  `rpm -K --nosignature` and installs that one file with `--no-gpgchecks`.
- `git-credential-libsecret` from Fedora pulls the full `git` over the base's `git-core`, so
  `git send-email`, `git svn` and `git difftool` are on hosts.

Files: `build_files/31-git-tools.sh` and its test.

## Command-line tools

| Group                 | Packages                                                          |
| --------------------- | ----------------------------------------------------------------- |
| Forges and lint       | `gh`, `glab`, `ShellCheck`, `shfmt`                               |
| Other                 | `android-tools`, `ccache`, `flatpak-builder`, `ripgrep`, `telnet` |

Tracing and profiling: `bcc`, `bcc-tools`, `bpftop`, `bpftrace`, `iotop-c`, `nicstat`,
`numactl`, `sysprof`, `trace-cmd`.

- None is in the base. Bazzite's DX build and aurora's DX carry most of the same names.
- All but `shfmt` are Fedora packages. Fedora 45 retired `shfmt`
  ([releng#13259](https://forge.fedoraproject.org/releng/tickets/issues/13259)), so the build
  takes the latest mvdan/sh GitHub release binary, unpinned. No checksum file exists: the build
  trusts TLS and requires `shfmt --version` to equal the tag.
- CI and the edit hook format with Fedora 44's `shfmt` (`conventions.md`). The image's is
  newer, so a diff it reports may not be one CI reports.
- `ccache` ships `/etc/profile.d/ccache.sh`: `gcc`, `cc`, `g++` and `c++` run through ccache in
  every login shell. `/var/cache/ccache` does not exist on hosts, so each account keeps its own
  cache.

Sources: Bazzite `build_files/bazzite-dx/01-install-packages.sh`; aurora
`build_scripts/dx/00-dx.sh`.

Files: `build_files/32-cli-rpms.sh` and its test.

## mise

- `mise` manages per-user language runtimes. The binary comes from the COPR its
  [install docs](https://mise.jdx.dev/installing-mise.html) name, vendored with `enabled=0`;
  the key ships and its fingerprint is asserted.
- `/etc/profile.d/mise.sh` runs `mise activate bash` in login shells (via `/etc/profile`) and
  interactive ones (via Fedora's `/etc/bashrc`).
- The skel `~/.config/mise/config.toml` names node lts, python 3.14, java temurin-21 and dotnet
  10. Runtimes install per user with `mise install`, never in the image.
- Only bash is activated. A fish account adds
  `if type -q mise; mise activate fish | source; end` to `~/.config/fish/config.fish`.

Files: `build_files/33-mise.sh` and its test, `system_files/etc/profile.d/mise.sh`,
`system_files/etc/skel/.config/mise/config.toml`, `system_files/etc/yum.repos.d/mise.repo`,
`system_files/etc/pki/rpm-gpg/RPM-GPG-KEY-copr-jdxcode-mise`.

## Desktop applications

### Firefox

- Bazzite removes `firefox` in favour of the Flatpak. The RPM is back for 1Password's browser
  integration: native messaging runs `/opt/1Password/1Password-BrowserSupport`, which a
  sandboxed Firefox does not reach.
- The Flatpak is blocked in `/usr/share/ublue-os/bazaar/blocklist.yaml`, as Bazzite blocks
  Steam and Lutris. Bazaar hides it; the `flatpak` command is unaffected
  ([Bazaar blocklists](https://github.com/kolunmi/bazaar/blob/main/docs/overview.md#blocklists)).
- Bazzite's `01-bazzite-global.js` reaches only the Flatpak. The build copies it into
  `/usr/lib64/firefox/browser/defaults/preferences/`, so the AI features stay off and hardware
  video decoding stays forced. The home page stays Fedora's.

### gparted and teams-for-linux

- `gparted` comes from Fedora; Bazzite has it only on the live ISO.
- `teams-for-linux` is left out on purpose: `flatpak preinstall` synchronises, so dropping an
  entry later would uninstall the app (flatpak-preinstall(1)).

### 1Password

From the vendor's repository: the stanza of the
[1Password Linux guide](https://support.1password.com/install-linux/), `enabled=0`, and the key
from `downloads.1password.com/linux/keys/1password.asc`. Installing in the image, not layering
on the host, keeps `bootc status` compatible.

- `repo_gpgcheck=1` stays: the repository publishes `repodata/repomd.xml.asc`. The package's
  own file comments it out for an old dnf4 bug (bugzilla 1768206).
- Its `%post` rewrites the `.repo` with `enabled=1`. The build reinstalls the vendored copy and
  asserts it byte for byte.
- Its `%post` fills the polkit owner annotation from users with UID 1000 and up; a build has
  none. It ships empty, and polkit does not need it (polkit(8)).
- Its `%post` creates two groups without `--system`. The build creates them first with fixed
  gids above 1000 (31001 is NixOS's `onepassword`): the app rejects a BrowserSupport group
  below 1000 (`gotchas.md` § The 1Password browser extension never connects).
- `chrome-sandbox` stays setuid root, as Electron's sandbox requires
  ([electron#17972](https://github.com/electron/electron/issues/17972)).
  `rpm -V --nomtime 1password` reports it and the two setgid binaries as changed.

### The `/opt` payload

The image's `/opt` links to `var/opt`, which does not exist in a build, so an RPM unpacking
under `/opt` fails in cpio.

- `80-fix-opt.sh` moves each `/var/opt/<name>` to `/usr/lib/opt/<name>` and writes a tmpfiles
  `L+` line, so the `/opt/...` paths baked into the app resolve on the host.
- The pattern is Bazzite's DX build, rewritten so the checks run before the first move.
- Each moved directory carries `user.component=<name>`, so chunkah gives it a component instead
  of the unpackaged bucket; `85-chunk-components.sh` then renames 1Password's to
  `bazzite-mx-1password` (§ Chunk components for our own files).

Sources: bootc docs, «Filesystem» and «Building images»; Bazzite
`build_files/bazzite-dx/03-finalize.sh` (the `/usr/lib/opt` loop).

Files: `build_files/40-desktop-apps.sh` and `build_files/80-fix-opt.sh` with their tests,
`build_files/lib/bazaar.sh`, `system_files/etc/yum.repos.d/1password.repo`,
`system_files/etc/pki/rpm-gpg/RPM-GPG-KEY-1password`.

## Sunshine

Bazzite installs Sunshine per host as a Flatpak or a Homebrew formula. The Flatpak has no KMS
capture. The image ships the RPM instead, so Sunshine updates with the image.

- From the COPR the Sunshine docs name, vendored with `enabled=0` and the file's `priority=1`
  dropped, which would let it override Fedora's packages.
- `/usr/bin/sunshine` carries `cap_sys_admin,cap_sys_nice=p` for KMS capture. A compromised
  process then holds `CAP_SYS_ADMIN` for its user; accepted because the unit is opt-in and the
  hosts are single-user.
- The user unit is disabled for every user with `systemctl --global disable`, asserted after
  the install. The recipe enables it per user.
- One account per host at a time: <https://localhost:47990> belongs to whichever Sunshine
  started first; another account's unit fails after five restarts.

### Web portal exposure

By default Sunshine listens on every address and its portal admits the LAN, and the
`FedoraWorkstation` zone admits TCP and UDP 1025-65535. `ujust setup-sunshine enable`
therefore:

1. Writes `origin_web_ui_allowed = pc` to `~/.config/sunshine/sunshine.conf` when the key is
   absent. The portal answers this PC alone; the stream stays reachable from the LAN.
2. Asks for portal credentials when `sunshine_state.json` has no username, and writes them with
   `sunshine --creds`. Why: `/api/password` skips the origin check until a username exists.
3. Restarts a running Sunshine only when it wrote either file, so a live stream survives.

The package's menu entry started the unit directly, past both steps. The build rewrites it to
run `ujust setup-sunshine enable` in a terminal and drops its action.

### The `setup-sunshine` recipe

`setup-sunshine` replaces Bazzite's with `status`, `enable`, `disable`, `portal` and
`virtual-monitor`. The Bazzite Portal's Sunshine group and Bazzite's reinstall announcement are
removed.

- `virtual-monitor` is Bazzite's Virtual Monitor app rewritten for the RPM. Each stream runs
  `krfb-virtualmonitor`: VNC on port 5905 of every address, fixed password `sunshinepass`,
  desktop control on (krfb `rfbserver.cpp`, `krfb.kcfg`). The zone admits it from the LAN while
  the stream lasts.
- A drop-in runs the base's `sunshine-stop-vmon` after every stop of the unit, which re-enables
  all outputs and clears `output_name`. Remove it with
  `systemctl --user revert app-dev.lizardbyte.app.Sunshine.service`.
- `enable` refuses when the loaded unit is a copy under the home, such as the Flatpak's in
  `~/.config/systemd/user/`, and names the remedy:
  `flatpak run --command=remove-additional-install.sh dev.lizardbyte.app.Sunshine`.
- Not carried: install, update and uninstall (the RPM follows the image), the Deck and Homebrew
  branches, and the "Fix Error 503" KWin permission bypass.

Sources: Bazzite
`system_files/desktop/shared/usr/share/ublue-os/just/82-bazzite-sunshine.just`;
LizardByte/Sunshine `docs/troubleshooting.md`, `docs/configuration.md`, `src/confighttp.cpp`,
`src/httpcommon.cpp`, `src/config.cpp`; `/usr/lib/firewalld/zones/FedoraWorkstation.xml`.

Files: `build_files/41-sunshine.sh` and its test, `build_files/lib/just.sh`,
`system_files/etc/yum.repos.d/sunshine.repo`,
`system_files/etc/pki/rpm-gpg/RPM-GPG-KEY-copr-lizardbyte-stable`,
`system_files/usr/share/ublue-os/just/82-bazzite-sunshine.just`.

## KDE defaults

Four per-user defaults that must reach existing accounts, so they live in the image, not in a
recipe.

| Default                                 | Mechanism                     |
| --------------------------------------- | ----------------------------- |
| Clock shows seconds (`showSeconds=2`)   | Plasma update script          |
| A bottom panel on every other screen    | Plasma update script          |
| Konsole `Ctrl+C` copies a selection     | skel file plus user hook      |
| PowerShell copy and paste               | skel file plus user hook      |

### Plasma update scripts

plasmashell runs each `.js` under the shell package's `contents/updates/` once per user and
records its path in `~/.config/plasmashellrc` (KDE docs, Plasma scripting).

- A script error is only a journal warning and still marks it done, so CI runs `node --check`
  on the files.
- The clock script changes only clocks still at the upstream default.
- The panel script copies the primary panel's geometry and widgets, minus the system tray, to
  each screen with no panel.
- The record is the path (plasma-workspace `shell/scripting/scriptengine.cpp`), so an account
  never reruns a changed script. `ujust setup-panels` reruns the panel script; the clock script
  has no recipe.

### Copy-and-paste skel files

- Konsole: `edit_copy` on `Ctrl+C; Ctrl+Shift+C` via a `sessionui.rc` with `version="1"`, so
  KXmlGui merges only its `ActionProperties`. With nothing selected, Ctrl+C still interrupts.
- PowerShell is not in the image. The skel profile binds the keys through `wl-copy` and
  `wl-paste`, since PSReadLine's clipboard needs xclip on Linux.
- A skel file reaches only homes `useradd` creates (useradd(8), `-k`; `gotchas.md` § A skel
  file is missing from an existing home). The user hook copies each file at every login when
  missing. Empty a file instead of deleting it to opt out.

Sources: KDE developer docs, Plasma scripting; plasma-workspace
`shell/scripting/scriptengine.cpp` (`pendingUpdateScripts`); useradd(8).

Files: `build_files/45-kde-defaults.sh` and its test, the two scripts under
`system_files/usr/share/plasma/shells/org.kde.plasma.desktop/contents/updates/`,
`system_files/etc/skel/.local/share/kxmlgui5/konsole/sessionui.rc`,
`system_files/etc/skel/.config/powershell/profile.ps1`,
`system_files/usr/share/ublue-os/user-setup.hooks.d/12-bazzite-mx-copy-paste.sh`, and the
recipe `setup-panels` in `system_files/usr/share/ublue-os/just/95-bazzite-mx.just`.

## MSI laptop: kernel modules and MControlCenter

An MSI laptop's fan curves, shift modes, keyboard backlight and battery thresholds sit behind
its embedded controller. Nothing here loads on other machines.

| Module    | Project              | Why                                                               |
| --------- | -------------------- | ----------------------------------------------------------------- |
| `msi-ec`  | BeardOverflow/msi-ec | newer than the OGC in-tree copy, which prints no version          |
| `acpi_ec` | saidsay-so/acpi_ec   | `/dev/ec` for MControlCenter (OGC lacks `CONFIG_ACPI_EC_DEBUGFS`) |

- `msi-ec` and `acpi_ec` are pinned to a full commit. Both land under `updates/`, which depmod
  searches before `kernel/` (kmod `tools/depmod.c`).
- The base's in-tree `msi-ec` is signed with DMI aliases and autoloads on any MSI laptop. Ours
  has neither: it loads only through `ujust setup-msi enable`.
- The builder is the base image, which installs and versionlocks `kernel-devel`. The kernel's
  build system is called directly: the modules' own `make` targets the runner's kernel.
- Both are unsigned. They load with a taint when Secure Boot is off and are refused when it is
  on (`security/integrity/ima/ima_efi.c`); the recipe prints that reason. MOK enrolment is out
  of scope.
- `setup-msi enable`, gated on the DMI vendor `Micro-Star`, writes the modules-load file and
  loads them. `verify-host` fails any other modules-load file naming them. They stay out of the
  initramfs.

`setup-msi enable` also installs MControlCenter (dmitry-s93/MControlCenter) per host, from its
latest GitHub release tarball, unpinned: it ships neither on Flathub nor as an AppImage.

- Upstream's installer writes under `/usr`, the image on bootc. Ours uses `/usr/local` and
  `/etc/dbus-1/system.d`, both searched by dbus-broker.
- The helper goes to `/usr/local/bin` (SELinux `bin_t`); `/usr/local/libexec` is `usr_t`.
- Upstream's privilege model is kept: the root helper accepts any local user, fine on a
  single-user machine.

Sources: kmod `tools/depmod.c`; Linux `security/integrity/ima/ima_efi.c`; the three projects'
repositories.

Files: `build_files/50-kmods.sh` and its test, `build_files/kmods/build-kmods.sh`,
`build_files/kmods/msi-ec/source.env`, `build_files/kmods/acpi_ec/source.env`,
`build_files/lib/kmod.sh`, `system_files/usr/libexec/bazzite-mx-msi-setup`, and the recipe
`setup-msi` in `system_files/usr/share/ublue-os/just/95-bazzite-mx.just`.

## NTFSPLUS on every flavour

NTFSPLUS is the read/write NTFS driver on iomap and folios that Linux 7.1 carries as `fs/ntfs`.
It coexists with `ntfs3` by design (`fs/ntfs3/Kconfig`: `depends on !NTFS_FS || m`).

- The module is `ntfs.ko` and registers the type `ntfs`. "ntfsplus" is the project's name only.
- The image builds it on all three flavours, under `updates/`, from our fork
  `MatrixDJ96/linux-ntfs`.
- The build follows the fork's tag `stable`, unpinned, and logs the commit it built.
- It turns on `CONFIG_NTFS_FS_WOF_COMPRESSION`, for files Windows keeps under system
  compression; no base kernel enables it.
- `source.env` forces `CONFIG_NTFS_FS` on the make line (`gotchas.md` § A module build exits 0
  and produces no `.ko`).
- Unsigned, so the image requires Secure Boot off. With it on, 7.3 has no `ntfs` driver: ours
  shadows the kernel's signed one and is refused.

### The fork

Branch `bazzite-mx`, from bottom to top:

1. The author's `ntfs-next` (ahead of his `main`), with the fork's CI commit.
2. The `ntfs:` commits of Linux `master` that `ntfs-next` lacks, minus the VFS API changes from
   Linux 7.4 on: the image's kernels stop at 7.3. Where `ntfs-next` carries an earlier revision
   of a commit (WOF, named streams, the DIO fallback, the MFT tail reservation, named streams
   in a full record), the changes Linux merged on top of it.
3. Unmerged upstream fixes: Hyunchul Lee's `ntfs: accept native AF_UNIX reparse points`
   (namjaejeon/linux-ntfs#97).
4. Ours, each green in KVM on 6.18 and 7.3:
   - copy resident values under `mrec_lock` instead of pointing into the MFT record (an
     `O_DIRECT` read into its own mapping deadlocked);
   - no second cluster when extending the MFT bitmap (Linux 3f5836568741's shape; the volume
     went read-only after about 65000 new files);
   - three on resident files: no wait for `mrec_lock` under the folio lock, shared-mapping
     stores reach the record, punched holes are zeroed in the record;
   - the runlist backup before a cluster allocation is copied with `kvmemdup()` (past 4 MiB the
     copy failed and a write fault on a heavily fragmented file retried forever);
   - two on named streams: their `->update_time()` returns 0 before Linux 7.0 (on 6.18 a write
     could report 6 bytes and write none), and a stream of the root directory no longer takes
     the directory lock the VFS already holds (its create and unlink deadlocked).

- A commit above the CI commit leaves the branch once `ntfs-next` carries it.
- The fork's CI boots the image's kernels and the newest ogc kernel, runs the upstream tests on
  the branch and on plain `ntfs-next`, and moves `stable` only when the branch fails nothing
  `ntfs-next` passes and logs no kernel warning.

### Which driver gets the type `ntfs`

- 7.3 kernel (`bazzite`, `bazzite-nvidia-open`): builds `fs/ntfs` as `ntfs.ko`, so ours takes
  its place from `updates/`.
- 6.18 kernel (`bazzite-nvidia`): no `fs/ntfs`. Once it sets `CONFIG_NTFS_FS`, its `ntfs3`
  registers a read-only `ntfs` type and carries the `fs-ntfs` alias.

- On a 6.18 kernel whose `ntfs3` carries `fs-ntfs`, `55-ntfsplus.sh` writes
  `alias fs-ntfs ntfs` and `softdep ntfs3 pre: ntfs` (`gotchas.md` § `fs-ntfs` resolves to
  `ntfs3` too).
- A configured alias beats a module's own (modprobe.d(5)). The first driver loaded owns the
  type, and the softdep loads NTFSPLUS before `ntfs3`.
- kmod ignores a failed softdep (kmod 34.2 `libkmod/libkmod-module.c`), so with Secure Boot on
  `ntfs3` loads and takes the type read-only.
- The build fails unless `fs-ntfs` resolves to `updates/ntfs.ko` alone and, where the file
  ships, `ntfs3` inserts it first.

### Mount routes

The build removes ntfs-3g's `mount.ntfs` and `mount.ntfs-fuse`, in `/usr/bin` and through the
`/usr/sbin` link (`gotchas.md` § `mount -t ntfs` lands on ntfs-3g).

- An `ntfs` fstab row, `mount -t ntfs` and udisks mounts all land on NTFSPLUS. Fedora builds
  udisks2 with `ntfs_drivers=ntfs,ntfs3` (`udisks2.spec`, rhbz#2182206).
- `mount -t ntfs-3g` stays the explicit FUSE route; `ntfs3` keeps its own type.
- Bazzite's SteamOS automount of SD cards and `steamgames` volumes still uses `lowntfs-3g`
  (`/usr/libexec/hwsupport/steamos-automount.sh`).
- Bazzite's `ntfs-nag.service` stays enabled.

### Dirty volumes and `errors=remount-ro`

NTFSPLUS defaults to `errors=continue`, which mounts a dirty volume read-write and clears the
flag at unmount. `ntfs3` refuses one.

- `errors=remount-ro` mounts it read-only instead (`Mounting read-only` in the kernel log).
- `ujust migrate` adds it to every `ntfs` fstab row without `errors=`; `verify-host` fails such
  a row. Add it by hand to a manual `mount -t ntfs`.
- `/etc/udisks2/mount_options.conf` sets `ntfs:ntfs_defaults` and `ntfs:ntfs_allow` to udisks'
  builtin sets plus the option. A key replaces the builtin set whole, and the defaults must be
  a subset of the allowed (udisks, «Configurable mount options»). `tests/55-ntfsplus.sh`
  compares them with the builtins read from `udisksd`.
- A hibernated volume (`hiberfil.sys`) mounts read-only under every `errors=`.
- Not covered: NTFSPLUS never checks `$LogFile` (no `ntfs_is_logfile_clean`), so a volume fast
  startup left with pending records and no dirty flag mounts read-write and loses them. Turn
  fast startup off in Windows.
- A volume the option mounted read-only shows in the kernel log and as an `INFO:` line of
  `verify-host`. It is writable after a full Windows shutdown and a remount.

### Mount options

NTFSPLUS accepts the generic options of mount(8) and its own (`ntfs_parameters` in `super.c`):
`uid`, `gid`, `umask`, `dmask`, `fmask`, `nls`, `iocharset`, `errors`, `show_sys_files`,
`showmeta`, `case_sensitive`, `disable_sparse`, `mft_zone_multiplier`, `preallocated_size`,
`sys_immutable`, `nohidden`, `hide_dot_files`, `windows_names`, `acl`, `discard`, `sparse`,
`nocase`, `native_symlink`, `symlink`, `streams_interface`.

- A row written for ntfs-3g with `big_writes`, `locale=`, `remove_hiberfile` or `permissions`
  fails to mount, on `ntfs3` too (`migration.md` § Fix the NTFS rows of fstab).
- Without a mask, a file with no WSL mode (`$LXMOD`) is 0755 under `ntfs3` and 0777 under
  NTFSPLUS, writable by every account. Add `umask=022` (`gotchas.md` § Files on an NTFS volume
  are 0777).
- To keep `ntfs3`, write it in the row; `verify-host` reports and accepts it.

### Recovery

A module built for the wrong kernel API can pass vermagic and modinfo and panic at its first
mount, at boot (`gotchas.md` § A module passes every build check and panics at boot). The build
cannot mount; the fork's CI mounts on each image kernel before moving the tag. After a boot
panic:

1. Pick the previous deployment in the boot menu.
2. Run `rpm-ostree rollback && systemctl reboot` to make it the default.

Sources: Linux `fs/ntfs3/Kconfig` and `fs/ntfs3/super.c`; NTFSPLUS `super.c` at the tag
(`ntfs_parameters`, `load_system_files`); modprobe.d(5); kmod 34.2 `libkmod/libkmod-module.c`;
Fedora `udisks2.spec` (rhbz#2182206); udisks, «Configurable mount options»; Bazzite's
`99-steamos-automount.rules` and `99-framework-steam-automount.rules`.

Files: `build_files/55-ntfsplus.sh` and its test, `build_files/kmods/ntfsplus/source.env`,
`system_files/etc/udisks2/mount_options.conf`.

## ujust recipes

Bazzite's `ujust` runs `just` on `/usr/share/ublue-os/justfile`, which imports each file under
`/usr/share/ublue-os/just/` by name and sets `allow-duplicate-recipes`.

| Recipe                      | What it does                                                  |
| --------------------------- | ------------------------------------------------------------- |
| `setup-panels`              | reruns the panel script (§ KDE defaults)                      |
| `setup-msi`                 | the MSI modules and MControlCenter                            |
| `setup-dev`                 | `mise ls`, or `mise install` after seeding the skel config    |
| `install-jetbrains-toolbox` | JetBrains' documented Linux install                           |
| `verify-host`               | whether a host is where the image expects it                  |
| `migrate`                   | brings a host there in one pending deployment                 |

### Overriding a base recipe

- `95-bazzite-mx.just` is appended as one more `import`, as Bazzite's DX build adds its own.
- How a recipe replaces or overrides a base one: [`conventions.md`](conventions.md) § ujust
  recipes.

### Notes per recipe

- `verify-host` is named after Bazzite's `verify-image`, which only rewrites the transport for
  `ghcr.io/ublue-os`. What it and `migrate` check and do: `migration.md`.
- `migrate` asks one confirmation for all listed changes and leaves the reboot to the user. It
  uses rpm-ostree rather than `bootc switch`: same origin, more visible.
- `install-jetbrains-toolbox` replaces Bazzite's Homebrew cask: read the release feed, download
  the tarball, check its sha256 against the feed's checksum, unpack, start once.
- It reads an installed Toolbox's build from `bin/build.txt`, so the same build is left alone
  whoever installed it (`gotchas.md` § The Toolbox helper reads a Toolbox it did not install).
- The Bazzite Portal still offers the Homebrew cask (`jetbrains-toolbox-linux`); using both
  leaves two installs.

Sources: Bazzite `build_files/bazzite-dx/03-finalize.sh` (the `import` line).

Files: `build_files/70-justfile.sh` and its test,
`system_files/usr/share/ublue-os/just/95-bazzite-mx.just`, and under
`system_files/usr/libexec/` the helpers `bazzite-mx-verify-host` and `bazzite-mx-migrate` (both
source `system_files/usr/lib/bazzite-mx/host.sh`) and `bazzite-mx-jetbrains-toolbox`.

## The cleaned stage

The last build script undoes what the build's own transactions left under `/etc` and `/usr`.
Bazzite's build ends with a similar cleanup; this one covers our transactions.

- Accounts created in the build move from `/etc/passwd` and `/etc/group` to `/usr/lib/passwd`
  and `/usr/lib/group`; the `-` backups go. Why: `bootc container lint --fatal-warnings`
  refuses an account line in `/etc`.
- After the move `/etc` holds only `root` and `wheel`. NSS resolves the rest (`docker`,
  `libvirt`, `qemu`) through `altfiles`. § Docker CE covers what the setup hook copies back.
- Their `/etc/shadow` and `/etc/gshadow` lines stay: the base already ships dozens like them.
- A sysusers `m` line on a base group (`qemu` in `kvm`, `clevis` in `tss`) reaches only
  `/etc/gshadow`, so the stage carries the member to `/usr/lib/group`. Without it,
  `qemu:///system` runs QEMU outside `kvm`, away from `/dev/udmabuf` (`gotchas.md` § `id qemu`
  lacks `kvm`).
- The dnf5 state under `/usr/lib/sysimage/libdnf5/` is emptied: it is the build machine's
  transaction history. rpm-ostree reads the rpmdb under `/usr/share/rpm`, which stays. Hosts
  have no `dnf history` and no install reasons, the base's included (coreos/rpm-ostree#4554).
- Vendored repositories stay `enabled=0` and `dnf.conf` is restored byte for byte.

Sources: Bazzite `build_files/finalize.sh` (`relocate_accounts`) and `build_files/cleanup.sh`.

Files: `build_files/95-clean-stage.sh` and its test.

## Chunk components for our own files

chunkah, the main profile's chunker, groups files by component: a packaged file by its RPM, a
path with the `user.component` xattr by that value, and `user.update-interval` sets how often
it changes. Bazzite tags its own unpackaged files this way (`assign_chunk`).

- Why: the base's xattrs reach our build. Our files under `/usr/share/ublue-os` would ride in
  Bazzite's `ublue-os` and `bazzite-just` components, the rest in none.
- `85-chunk-components.sh` tags every file the image adds outside an RPM with one of eight
  `bazzite-mx-*` components, at intervals from Bazzite's labels.
- The prefix keeps our names off Bazzite's: two intervals for one name are a chunkah error.
- `bazzite-mx-1password` (`/usr/lib/opt/1Password`) is quarterly, like Bazzite's unpinned
  `extest` and `jupiter-dock-updater`.
- A row skips a symlink, as `assign_chunk` does. Unlike it, a row matching nothing fails the
  build, so a rename cannot drop a file. A path a package owns gets no row; the test enforces
  it.
- Base files our build rewrites keep the base's tag: `00-prep.sh` backs up `/etc/dnf/dnf.conf`
  with its xattrs, `10-image-info.sh` restores those of `kcm-about-distrorc` after `sed -i`.
- Left unclaimed, as in Bazzite: files a scriptlet writes (1Password's polkit policy, MIME
  caches) and `.wants/` links, where the kernel refuses a user xattr.
- chunkah "does not guarantee unique layers per xattr component": a component can share a
  layer.

Sources: [chunkah](https://github.com/coreos/chunkah) README, «Customizing the layers», and
`src/components/xattr.rs` at v0.7.0; Bazzite `build_files/finalize.sh`.

Files: `build_files/85-chunk-components.sh` and its test.

## CI: what differs from the family

How a change ships is `workflow.md`; the rule behind each choice is `conventions.md`. The
family here is Bazzite and aurora.

| Topic            | Family                                                                                | Here                                                                                |
| ---------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Publishing       | push builds publish (Bazzite); publish input (aurora)                                 | only `release.yml`                                                                  |
| Signing secret   | not proven per push                                                                   | proven on every push to `main`                                                      |
| Lint             | Bazzite: ShellCheck and a just check, `push-ghcr` waits on them; aurora: own workflow | the build waits on the lint job, which adds shfmt, yamllint, form and commit checks |
| Testing          | goss on the chunked image                                                             | `check-image.sh`, every label                                                       |
| Release tag      | tagged by the build job                                                               | gate job tags after `:staging`                                                      |
| `:stable`        | moves on every run                                                                    | `promote_stable` and `PROMOTE_STABLE` both on, or `promote.yml`                     |
| Pin updates      | Renovate                                                                              | `refresh-pins.sh`                                                                   |
| Failed tag probe | Bazzite: read as no tags                                                              | stops the run                                                                       |
| Upstream watch   | bazzite-dx (archived): version label                                                  | base digests, moved by a retag                                                      |
| chunkah          | pinned by digest, signature verified                                                  | same version by tag, signature verified                                             |

- The push retry, ORAS and the release use Bazzite's actions (`nick-fields/retry`,
  `oras-project/setup-oras`, `softprops/action-gh-release`).
- Disk: the build job runs `jlumbroso/free-disk-space` with Bazzite's options; aurora uses
  `hastd/free-disk-space` v0.1.2 and image-template pins `ublue-os/remove-unwanted-software` at
  `695eb75b` instead (`gotchas.md` § The build runs out of disk).

Sources: Bazzite `.github/workflows/build.yml` (its `-dx` images included), `shellcheck.yml`,
`just-syntax-check.yml` and `build.py` (`list_tags()`, the chunkah default); aurora
`.github/workflows/reusable-build.yml` and `.github/workflows/validate-just-shell.yml`;
image-template `.github/workflows/build.yml`; the archived ublue-os/bazzite-dx
`.github/workflows/build.yml` (the version-label watch).

Files: `.github/workflows/` and `.github/scripts/` (roles in
[`architecture.md`](architecture.md) § .github/scripts/).
