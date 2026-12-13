# Bringing a host onto this image

How to move a Bazzite host onto bazzite-mx, and what each `ujust verify-host` line means. The
README's Installation section is the short version of the same steps.

Contents:

- Before you start
- Move the host
- What `ujust migrate` does
- Read the `verify-host` report

## Before you start

- Start from Bazzite KDE, not GNOME.
- Turn Secure Boot off; `bootctl status` shows it. The NTFSPLUS and MSI modules are unsigned
  ([`divergences.md`](divergences.md) § NTFSPLUS on every flavour).
- Pick the `<image>` for the GPU:

| `<image>`                | GPU                                               |
| ------------------------ | ------------------------------------------------- |
| `bazzite-mx`             | AMD, Intel, or an NVIDIA older than Maxwell       |
| `bazzite-mx-nvidia-open` | NVIDIA from Turing on (GTX 16, RTX)               |
| `bazzite-mx-nvidia`      | NVIDIA Maxwell, Pascal, Volta (GTX 750 to GTX 10) |

### Fix the NTFS rows of fstab

On Bazzite an `ntfs` row of `/etc/fstab` mounts with ntfs-3g. On the image it mounts with
NTFSPLUS, which refuses every option it does not know. The ntfs-3g options `big_writes`,
`locale=`, `remove_hiberfile` and `permissions` are the usual ones; the accepted list is in
[`divergences.md`](divergences.md) § Mount options.

A refused option fails the mount at the first boot. Without `nofail` the boot stops in
emergency mode.

Before the rebase, give each `ntfs` row one of these:

- the ntfs-3g options taken out;
- the type `ntfs-3g`, to stay on FUSE;
- `nofail`, so a failed mount does not stop the boot.

## Move the host

1. Rebase once on the unsigned transport, then reboot:

   ```bash
   sudo rpm-ostree rebase ostree-unverified-registry:ghcr.io/matrixdj96/<image>:stable
   systemctl reboot
   ```

   Stock Bazzite has no signing policy for `ghcr.io/matrixdj96`, so the signed pull would be
   refused. The image brings the policy.

2. Switch to the signed image, then reboot:

   ```bash
   ujust migrate stable
   systemctl reboot
   ```

3. Check the host:

   ```bash
   ujust verify-host
   ```

   Every `FAIL:` line is in § Read the `verify-host` report.

4. On an MSI laptop, load the MSI modules:

   ```bash
   ujust setup-msi enable
   ```

5. Each user who ran the Firefox Flatpak copies its profile before first starting the image's
   Firefox, an RPM:

   ```bash
   [ -e ~/.mozilla ] || [ ! -d ~/.var/app/org.mozilla.firefox/.mozilla ] \
       || cp -a ~/.var/app/org.mozilla.firefox/.mozilla ~/
   [ -e ~/.config/mozilla ] || [ ! -d ~/.var/app/org.mozilla.firefox/config/mozilla ] \
       || cp -a ~/.var/app/org.mozilla.firefox/config/mozilla ~/.config/
   flatpak uninstall org.mozilla.firefox          # when you are done with it
   ```

### When step 1 fails

A package installed from a local RPM file that the image also ships makes rpm-ostree refuse the
rebase. A package layered from a repository does not ([`gotchas.md`](gotchas.md) § The rebase
fails on a local RPM). Find the local request and drop it in the same transaction:

```bash
rpm-ostree status --json | jq '.deployments[0]["requested-local-packages"]'
sudo rpm-ostree rebase --uninstall=<name>-<version>-<release>.<arch> \
    ostree-unverified-registry:ghcr.io/matrixdj96/<image>:stable
```

### When the first boot fails on fstab

Pick the previous deployment in the boot menu: it still boots. Fix the rows there, as in § Fix
the NTFS rows of fstab, and run the rebase again. The failed deployment kept its own copy of
`/etc` (`rpm-ostree(1)`, `rollback`), so a fix made in the previous deployment never reaches
it; the new rebase carries the fixed rows.

### Groups after the move

A host that ran Bazzite's `ujust setup-virtualization virt-on` has `libvirt` in `/etc/group` on
a dynamic gid. A setup hook moves `libvirt` to 954 and `docker` to 995, the gids the image
fixes, with the files under `/run`, `/etc` and `/var/lib/libvirt`.

- A member gets the new gid at the next login.
- A gid already held by another group is left alone; the journal names that group:
  `journalctl -b -u ublue-system-setup | grep bazzite-mx-groups`.

## What `ujust migrate` does

```bash
ujust migrate                 # tag stable
ujust migrate <tag>           # a dated release tag: pins the host until ujust migrate stable
ujust migrate help
```

It reads the host, lists the changes it needs, asks once, then makes them. Without a terminal
nothing is confirmed and nothing changes. A host with nothing to change prints:

```text
Nothing to do: this host already runs the signed ghcr.io/matrixdj96/<image>:<tag>.
```

A dated tag stays in GHCR for the time in [`workflow.md`](workflow.md) § Prune old images on
GHCR.

### Why it stops before the list

Each stop prints `ABORT:` and changes nothing.

| Cause                                    | What to do                                                  |
| ---------------------------------------- | ----------------------------------------------------------- |
| an update is running (`uupd.service`)    | wait until it ends, run it again                            |
| a deployment waits for the next boot     | reboot, or discard it with `sudo rpm-ostree cleanup -p`     |
| the booted image has no signing policy   | it prints the unsigned rebase of step 1: run it, reboot     |

### The changes

Each is listed only when the host needs it, and made in this order.

| Change                                   | Command or action                                               | Why                                                        |
| ---------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------- |
| put back `/etc/containers`               | copies `policy.json` and `registries.d` from `/usr/etc`         | a local copy hides the image's signing policy              |
| remove the layered packages              | `rpm-ostree uninstall --all`                                    | any package request makes bootc call the host incompatible |
| reset the base-package overrides         | `rpm-ostree override reset --all`                               | removals and replacements count too                        |
| use the image's initramfs                | `rpm-ostree initramfs --disable`                                | a local initramfs counts too                               |
| delete the ntfsplus kernel arguments     | `rpm-ostree kargs --delete` for each                            | leftovers of an earlier ntfsplus setup                     |
| switch to the signed image               | `rpm-ostree rebase ostree-image-signed:docker://...`            | updates are verified against the image's key               |
| add `errors=remount-ro` to the NTFS rows | rewrites `/etc/fstab` if `findmnt --verify` finds no new error  | without it NTFSPLUS mounts a dirty volume writable         |
| move the leftover files                  | ntfsplus files, modules-load files naming `msi_ec` or `acpi_ec` | the image and `setup-msi` load those modules               |

The fstab change only adds `errors=remount-ro`. An option NTFSPLUS refuses stays: take it out
yourself (§ Fix the NTFS rows of fstab).

### When it fails

The first error stops the run with `ERROR:` and `Fix it and run ujust migrate again.`

- What was done stays done.
- If an rpm-ostree change was already queued, reboot before the second run, or it stops on the
  waiting deployment.
- The second run lists only what is left.

### Backups and undo

- Replaced and moved files go to `/var/tmp/bazzite-mx-migrate/<timestamp>/`, deleted after 30
  days with the rest of `/var/tmp`.
- Nothing restores them on its own. To put `fstab` back:
  `sudo cp -a <backup>/fstab /etc/fstab && sudo systemctl daemon-reload`. A moved file is under
  `<backup>/etc/`.
- The rpm-ostree changes land in one pending deployment. To boot the previous one, until the
  next update removes it: `rpm-ostree rollback && systemctl reboot`.

## Read the `verify-host` report

Run `ujust verify-host` from your session, not with `sudo`: it runs the checks as root itself,
and refuses to run as root.

It prints one `OK:`, `FAIL:`, `SKIP:` or `INFO:` line per check and exits 1 on any `FAIL:`. A
host it cannot read (not a bazzite-mx image, no booted deployment) gets one `ERROR:` line and
exit 2.

### FAIL lines

Fixed by `ujust migrate`:

- `bootc status reports the booted deployment incompatible`: the origin keeps a package
  request, override or local initramfs
- `origin is not ostree-image-signed:docker://ghcr.io/matrixdj96/<image>:<tag>`: unsigned
  transport or another registry
- `origin tag is <tag>, not stable`: a dated tag never updates (run `ujust migrate stable`)
- `rpm-ostree mutations in the origin: <list>`: layered, local or inactive requests, base
  removals or replacements
- `initramfs is regenerated locally`: a local initramfs keeps bootc incompatible
- `MSI residue: <files>`: a modules-load file of the host's names `msi_ec` or `acpi_ec`
- `fstab: <target> is ntfs without errors=remount-ro`: a dirty volume would mount writable
- `ntfsplus residue: <files>`, `kernel arguments mention ntfsplus: ...`: leftovers of an
  earlier ntfsplus setup

Each other line needs a different action:

| FAIL line (start)                                                 | Meaning                                                              | What to do                                                                                                                                     |
| ----------------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `policy.json has no sigstoreSigned scope for ...`                 | the image predates the policy, or `/etc` holds a local copy          | `sudo ostree admin config-diff`, then `ujust migrate`                                                                                          |
| `policy.json: ... scope names key '<path>', which is missing`     | the key file is gone                                                 | restore it from `/usr/etc`; `sudo ostree admin config-diff`                                                                                    |
| `policy.json: default is ...`                                     | a local edit replaced `reject`                                       | restore the file from `/usr/etc`                                                                                                               |
| `<registries.d file> missing or without use-sigstore-attachments` | signatures are not fetched                                           | restore the file from `/usr/etc`                                                                                                               |
| `MSI host: msi_ec not loaded`, `MSI host: acpi_ec not loaded`     | the MSI modules are not loaded                                       | `ujust setup-msi enable`, with Secure Boot off                                                                                                 |
| `NVIDIA GPU present but the image is ...`                         | wrong flavour, a GPU older than Maxwell, or a GPU passed to a guest  | change flavour (below); a pre-Maxwell GPU or one passed to a guest: stay on `bazzite-mx`, the line stays                                       |
| `no NVIDIA GPU on the bus but the image is ...`                   | wrong flavour                                                        | change flavour to `bazzite-mx`                                                                                                                 |
| `nvidia module not loaded`                                        | the driver did not load, or does not cover the GPU's generation      | `nvidia-smi`, `journalctl -k -b`; else change flavour                                                                                          |
| `fstab: <target> uses type <type>, not ntfs`                      | an NTFS row on neither kernel driver                                 | set the type to `ntfs`, or `ntfs-3g` for FUSE                                                                                                  |
| `fstab: <target> is <type> but not mounted`                       | `ntfs`: a refused option, or Secure Boot on; `ntfs3`: a dirty volume | `journalctl -b \| grep ntfs`, then take the option out (§ Fix the NTFS rows of fstab), turn Secure Boot off, or clear the dirty volume (below) |
| `fstab: <target> is <type> but its device <source> is absent`     | unplugged, and the row lacks `nofail`: the boot waits for it         | plug it in, or add `nofail`                                                                                                                    |
| `fstab: <target> is <type> in fstab but mounted as <other>`       | something else mounted it first                                      | unmount and mount it again, or reboot                                                                                                          |
| `/etc/yum.repos.d/<file> differs from the image's copy`           | a local edit, which `/etc`'s merge keeps over every image update     | `sudo cp -a /usr/etc/yum.repos.d/<file> /etc/yum.repos.d/`                                                                                     |
| `cannot read the PCI bus: <reason>`                               | `lspci` failed: the flavour was not checked                          | read the reason; the check says nothing either way                                                                                             |
| `cannot read the kernel arguments: <reason>`                      | `rpm-ostree kargs` failed: the kernel arguments were not checked     | same                                                                                                                                           |
| `cannot list the Flatpaks: <reason>`                              | `flatpak list` failed: the Firefox Flatpak was not looked for        | same                                                                                                                                           |

To change flavour, rebase to the `<image>` of § Before you start:

```bash
sudo rpm-ostree rebase ostree-image-signed:docker://ghcr.io/matrixdj96/<image>:stable
```

A dirty NTFS volume clears with a full Windows shutdown, or with `sudo ntfsfix -d <dev>`. For a
`UUID=` row, `findfs UUID=<uuid>` prints `<dev>`.

### INFO and SKIP lines

None of these fails the check.

| Line (start)                                                   | Meaning and what to do                                              |
| -------------------------------------------------------------- | ------------------------------------------------------------------- |
| `INFO: the Firefox Flatpak is still installed next to the RPM` | copy the profile (§ Move the host, step 5), then remove the Flatpak |
| `INFO: fstab rows on ntfs3`                                    | volumes the host keeps off NTFSPLUS                                 |
| `INFO: fstab rows on ntfs-3g`                                  | volumes left on FUSE; not checked further                           |
| `INFO: fstab: <target> (<type>, nofail): device absent`        | an external volume not plugged in                                   |
| `INFO: fstab: <target> (<type>, noauto): not mounted`          | a volume mounted by hand                                            |
| `INFO: fstab: <target> (<type>) is mounted read-only`          | dirty, hibernated, or errors found: see below                       |
| `SKIP: not an MSI host`                                        | no MSI modules expected                                             |
| `SKIP: MSI host without the setup-msi opt-in`                  | `ujust setup-msi enable` if you want them                           |
| `SKIP: no NTFS entry in fstab`                                 | nothing to check                                                    |

A volume mounted read-only: the kernel log (`journalctl -k -b`) says why.

- Dirty: as in § FAIL lines. Hibernated: boot Windows and shut it down fully (not a restart),
  then mount it again.
- Errors found: chkdsk in Windows.
