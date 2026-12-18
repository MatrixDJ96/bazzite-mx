# Conventions

The rules for writing a script, recipe, setup hook, test or workflow in this repo. The lint job
enforces some of them and names its tool; review checks the rest by hand.

Contents: Bash (Form) · Build scripts · ujust recipes · Setup hooks · Tests · Positive control
· CI · Prose · Commits.

## Bash

- Open with `#!/usr/bin/env bash` and `set -euo pipefail`. A build script takes the `set` from
  `lib/env.sh`, sourced as its first statement.
- Pass `shellcheck -x -P SCRIPTDIR --severity=warning` and Fedora 44's
  `shfmt --indent 4 --case-indent --binary-next-line --space-redirects`. The lint job runs both
  on every tracked `.sh` and every file with the repo's shebang.
- Give an extensionless helper the shebang: that is how the lint job finds it.
- A function a caller may run under `if` or `||` returns a status and never calls `exit`: under
  `if`, `exit` kills the whole script.
- Start a comment with `# shellcheck` only for a directive: ShellCheck parses any such line as
  one, and the file stops parsing.

### Form

These rules bind every shell script: the files ShellCheck and `check-form.sh` read. Workflows,
the Containerfile, justfiles, Plasma scripts and `.repo`/`.conf` files follow three of them:
blank lines between steps, 100 columns (yamllint enforces it on YAML files), comments that give
a reason. Review checks the rest.

`.github/scripts/check-form.sh` enforces the width and the banned shapes; each finding names
its fix. It runs in the edit hook (`.claude/hooks/lint-edit.sh`) on every edited shell file and
in the lint job on all of them. A line that holds a banned shape as data ends in
`# form: literal`.

What check-form.sh cannot judge:

- A function that must clean up before failing does its cleanup on both paths and returns a
  status, so the caller needs no subshell.
- Quote a probe's output in a `FAIL:` line through `on_one_line <fallback>` of `tests/lib.sh`,
  so the line is never blank.
- One command per line in a branch, each `case` arm on its own lines.
- Put a blank line after the `local` line, between a function's steps (gather, check, act,
  report) and around each `if` block that is not the function's only statement.
- Group a file with many functions under banners, `# --- <group> ---` padded to 80 columns:
  helpers first, commands after, `main` last.
- Break a long command after `\`, one argument per line. Put a long pattern or message in a
  variable named for what it holds.
- A `.just` recipe's description comment may pass 100 columns: `just --list` prints only that
  one line ([`gotchas.md`](gotchas.md) § `ujust` shows only the last line of a recipe
  description).
- Name a function for what it does and a variable for what it holds, no private vocabulary
  (`require_root`, not `need_root`; `mount_point`, not `t`).
- Name a function a caller runs under `if` as the question its status answers: `module_loaded`,
  `group_in_etc`.
- Use the existing failure helpers, named by effect: `fail_build` (`lib/log.sh`, prints
  `FAIL:`), `exit_with_error` (host helpers and `.github/scripts/lib.sh`), `print_error` (CI
  scripts, prints and returns 1 for use under `if`).
- Open every script with a header: what it does in one or two sentences, `Usage:` with one
  argument or option per line, the exit status, what it writes (files, and output lines a test
  or recipe reads). A library's header says who sources it and what it expects.
- A comment says what the code cannot: a function's contract its name does not carry, or the
  reason for a choice a reader would question. Delete a comment that restates the name or the
  next line.
- Keep the history behind a choice (dates, versions, measurements) in `docs/gotchas.md`. The
  comment gives the reason in its own words and names no doc.
- Keep a function to about 25 statements. A function that does two things is two functions.
- Write a library to share functions between scripts, never to shorten one file: a long script
  stays one file, under banners.
- Output to the user is a complete sentence: what happened and, for a failure, what to do next.
  Keep the prefixes a contract reads (`OK:`, `FAIL:`, `ERROR:`, `self-test ok`).
- A rewrite for form keeps behaviour: same arguments, exit status and cited messages, every
  self-test green and every known-bad still red.

## Build scripts

- One feature per `build_files/NN-<feature>.sh`, sourcing `lib/env.sh` first. `build.sh` runs
  them in version order and stops at the first failure.
- Install a third-party package from a `.repo` vendored under `system_files/etc/yum.repos.d/`,
  every section `enabled=0`, with `install_from_repo <section> <pkg>...`. It enables the
  section for one dnf5 transaction.
- Install from a COPR the base ships disabled (`ublue-os/packages`) the same way, with its
  `copr:copr.fedorainfracloud.org:<owner>:<project>` id, as Bazzite's DX build does. Never
  touch the base's file.
- Install from a repository the base ships disabled (`fedora-multimedia`) the same way, with
  its section id, as Bazzite's own build enables it for its installs.
- Keep enablement in the `.repo` file, never `dnf5 config-manager setopt`: setopt writes an
  override under `/etc/dnf/repos.override.d/` (`man dnf5-config-manager`) that
  `90-validate-repos.sh`'s file comparison never reads; only its `dnf5 repolist` comparison
  catches it.
- `90-validate-repos.sh` fails the build on a vendored file missing, changed or enabled, a base
  repo file modified, any other added file left enabled, or an enabled set (`dnf5 repolist`)
  that differs from the base's.
- Send every dnf5 call that reaches a mirror through `dnf_retry` of `lib/repos.sh`: one failed
  request would fail a flavour. An unreachable repo fails the build unless its own file sets
  `skip_if_unavailable=True` ([`gotchas.md`](gotchas.md) § An unreachable repository is skipped
  despite `skip_if_unavailable=False`).
- Leave vendor RPMs and GitHub releases unpinned. Pin only against an observed problem, and
  cite it.
- Pinned on purpose: the base digest (`resolve-base.sh`), so the three flavours share a base;
  the MSI modules to a full commit, so a new base kernel cannot also change their source.
  NTFSPLUS follows its fork's `stable` tag; pahole follows the kernel's
  `CONFIG_PAHOLE_VERSION`.
- Pin a vendor's signing key: ship it under `system_files/etc/pki/rpm-gpg/`, point the `.repo`
  at it with `gpgkey=file://`, call `assert_key_fingerprint` before the install, and record the
  fingerprint with its source URL in `KEY_FPR` of `lib/gpg.sh`. A rotation is then a reviewed
  diff, never a download. The base's `ublue-os/packages` COPR is the exception, used as
  shipped.
- Run `mkdir -p /var/opt` before installing a package that unpacks under `/opt`: `/opt` links
  to `var/opt`, which a build lacks. `80-fix-opt.sh` does the rest.
- Test an `/opt/...` path baked into an application with `readlink`, not `-x`: the link dangles
  in the build.
- Add an out-of-tree kernel module as `build_files/kmods/<name>/source.env`: `URL`, either
  `COMMIT` (a pin) or `TAG`, `KO_NAME`, `KO_BUILD_PATH`, `KO_VERSION`, and `KO_BUILD_ARGS` when
  kbuild needs a config symbol forced. The kmod-builder stage builds it against the base's
  `kernel-devel`.
- Read a package's `%post` with `rpm -qp --scripts` before adding it: it runs in the build, not
  on the host, so handle each host effect explicitly. Group membership for humans is a setup
  hook's job.
- End a write to a file the base ships on a fresh inode (`mv`, `install`, `sed -i`, `rsync`)
  where it costs nothing ([`gotchas.md`](gotchas.md) § Built files ship with a NUL tail).

## ujust recipes

- Replace a Bazzite recipe with a file of the same name under
  `system_files/usr/share/ublue-os/just/`, when the base file holds only the recipes we
  replace. `70-justfile.sh` fails the build when the base's recipe set differs from ours.
- When the base file holds other recipes too, add the recipe to `OVERRIDES` in
  `70-justfile.sh`, which cuts it from the base file and proves nothing else changed.
- Put our own recipes in `95-bazzite-mx.just`. With duplicate recipes the earlier import wins
  ([`gotchas.md`](gotchas.md) § A recipe appended to the justfile never overrides the base's),
  so `tests/70-justfile.sh` fails on a name defined twice.
- Keep a recipe a thin front: `help`, the not-as-root check, `sudo` where needed, then a call
  to a helper `system_files/usr/libexec/bazzite-mx-<x>` for anything beyond a few lines.
- A recipe prints a line after the call only when the call succeeded, so a failed helper is the
  recipe's status.
- Give the helper fixture knobs (`ROOT=`, `FIXTURE=`, `DMI_VENDOR_FILE=`, a `file://` feed) so
  the smoke test runs the real code, good and known-bad, in the build.
- Start a recipe with `source /usr/lib/ujust/ujust.sh` and put `help` before the not-as-root
  check, so the smoke test can run it in the build. The lint job runs `just --fmt --check`.
- Do not redo in a recipe what the image already does (a unit, a package, a module option):
  report it under `status`, and act only on what needs the host or a per-user choice.

## Setup hooks

System hooks live in `system_files/usr/share/ublue-os/system-setup.hooks.d/` and run as root at
every boot. The dispatcher runs them in a loop, keeps going when one fails, and reports only
the last hook's status. Hence:

- Converge on every boot: check first, change only what differs. Do not use libsetup's
  `version-script`: it records the run before the body executes, so a failed run never repeats.
- On failure print one `ERROR:` line to stderr and exit 1: the journal line is the only signal.
- Take a fixture prefix (`usermod --prefix`, a temporary tree) so the smoke test runs the real
  hook, good and known-bad.

User hooks (`user-setup.hooks.d/`) follow the same rules. Their check runs at every login, so
it reads a file and never spawns the application. Their fixture is `HOME`, plus a stub binary
first in `PATH` when the hook calls the application.

## Tests

- Pair `tests/NN-<feature>.sh` with its build script by stem. `tests/run.sh` refuses either one
  alone.
- Add `tests/helpers/<name>.sh` for `bazzite-mx-<name>` when its cases need fixtures beyond the
  helper's own `--self-test`. A test must name an installed helper; a helper needs no test.
- Print `OK: <what>` or `FAIL: <what>` per check and exit 0. The runner fails on any `FAIL:`, a
  non-zero exit, or a test with no `OK:` line.
- Tests run offline on the cleaned tree with tmpfs on `/run`, `/tmp`, `/var/log` and
  `/var/cache`: they see what the image ships, and leave no dnf5 log for
  `bootc container lint`.
- Put a check several tests make in `tests/lib.sh`; a check made once stays in its test.

## Positive control

- Every guard ships a `--self-test` that feeds it known-bad input and requires the failure.
- See a new probe fail on a known-bad input before its first pass counts.
- Require every check to pass the good input too, so a check that fails every input is caught.
- Add a guard, stub branch or case only for a state a host, build or CI actually reaches. A
  state only a hand call or a hypothesis produces gets one sentence in the header.
- Remove a case only after naming the check that still covers its fact, and running it. A fact
  outside the repo (base image, host, registry) has no other check, so its case stays.
- Take what an assertion counts from an independent record, never from the thing under test: a
  count read out of the tested thing shrinks with the defect and stays green. Name what a count
  stands for.
- Never let a tolerant `else` print `OK:` on the failure it meant to excuse.

| Self-test                         | Where it runs                                  |
| --------------------------------- | ---------------------------------------------- |
| `.github/scripts/*.sh`            | lint job                                       |
| `tests/run.sh`                    | lint job, after the CI scripts                 |
| `kmods/build-kmods.sh`            | kmod-builder stage, before the real build      |
| `70-justfile.sh`, `80-fix-opt.sh` | the test RUN, called by their paired test      |
| `85-chunk-components.sh`          | the test RUN, called by its paired test        |
| `90-validate-repos.sh`            | the test RUN, called by its paired test        |
| `bazzite-mx-migrate`              | the test RUN, called by `tests/70-justfile.sh` |

## CI

- Name as `ublue-os/bazzite`'s workflows do (`bazzite/.github/workflows/build.yml`). Workflow
  `name:` in Title Case.
- A job name is its phase in one Title Case word (`Lint`, `Build`, `Gate`, `Release`). The
  reusable build's matrix job is named by flavour, so a run reads `Build / bazzite-nvidia`.
- A step name is Title Case verb + object, no article, tools in their own casing:
  `Build Image`, `Push to GHCR`, `Run shfmt, yamllint and just`.
- Env vars in `SCREAMING_SNAKE_CASE`; outputs in `snake_case`, one key name across workflows.
- Make a concurrency group the literal `bazzite-mx-<phase>[-<key>]`, never built from
  `${{ github.workflow }}`: a called workflow reports its caller's name, and would wait on its
  own caller.
- Pin every third-party `uses:` to a commit SHA with the version in a trailing comment
  ([`workflow.md`](workflow.md) § Refresh the pins).
- Run on `ubuntu-26.04` when a job needs podman or skopeo. Use `ubuntu-slim` only for `gh`,
  `jq`, `curl` and `python3` work or a single action: it is an unprivileged container without
  podman or skopeo (GitHub docs, "GitHub-hosted runners reference").
- After changing `runs-on`, repeat the NUL-tail probe on the new runner
  ([`gotchas.md`](gotchas.md) § Built files ship with a NUL tail).
- Read `$RUNNER_TEMP` in steps: `runner.temp` is unavailable in a job-level `env:`.
- Test a workflow on a branch with `gh workflow run build.yml --ref <branch>`; add
  `-f rechunk=true` for the main profile. The file must also exist on the default branch
  ([`gotchas.md`](gotchas.md) § A workflow on a branch answers 404).
- Add a profile difference as an input of the one reusable workflow (`rechunk`, `publish`),
  never as a second copy of the steps.
- Put every check CI runs on an image in a script under `.github/scripts/` with a
  `--self-test`; the workflow calls it and does not restate the checks.
- Write one labels file per build (`image-labels.sh`) and pass it to `podman build` and to
  chunkah: a `podman build` without labels keeps the base's ([`gotchas.md`](gotchas.md) § The
  image carries the base's labels).
- Pass computed values to a step through `env:`, never inline in `run:`: a quote in an input
  breaks the script (GitHub docs, "Secure use reference").
- Prove a secret before it is needed: the main profile derives the public half of
  `SIGNING_SECRET` and requires it to equal `cosign.pub` byte for byte.
- In `reusable-build.yml`, gate every step that reaches GHCR on `if: inputs.publish`. Only
  `release.yml` passes `publish`, and it has one trigger.
- Declare in the callee the permissions its publishing steps need, and grant them in every
  caller: permissions can only shrink down a reusable chain (GitHub docs, reusing workflows).
- Move an image between jobs by digest, never by tag: an earlier `:staging` of the same day
  carries the same version.
- Show a verifier failing before its first pass: the gate requires `cosign verify --key` and
  `gh attestation verify --repo` to reject the flavour's own base.
- Match that rejection on cosign's signature message: a network error also exits non-zero.
- Write a release tag once: the gate refuses a `:<tag>` that points at another digest. Only
  `:staging` (every release push) and `:stable` (the gate or `promote.yml`) move.
- Take each installed binary's version from an input or env var (`cosign-release`,
  `syft-version`, `CHUNKAH_VERSION`), never "latest". `refresh-pins.sh` reads exactly those
  three names.
- Retry with the tool's own flag (`skopeo inspect --retry-times 3`), a loop in a script, or
  `nick-fields/retry` on the GHCR push, as Bazzite does.
- Set a cron's minute off `:00`: scheduled runs are delayed at the top of the hour (GitHub
  docs).
- A scheduled workflow never publishes: it dispatches `release.yml` with the reason in the run
  name, gated on the repository variable `PROMOTE_STABLE`. Show a skipped dispatch as a job
  `if:` when the job has nothing else to do, or as a log line when it does.
- Name each GHCR package in full in `clean.yml`, never by pattern: a pattern reaches the
  owner's other packages too ([`gotchas.md`](gotchas.md) § `ghcr-cleanup-action` ignores a
  package pattern).

## Prose

A claim in a doc or script output names its source (a file, a manual page, a URL) or the
`docs/gotchas.md` entry that records the measurement with its date. Delete a date or "measured"
anywhere else.

## Commits

`.github/scripts/check-commits.sh` enforces the subject and trailer rules of AGENTS.md §
Conventions on every commit of the pushed ref. Types: `build`, `chore`, `ci`, `docs`, `feat`,
`fix`, `refactor`, `test`; scope `[a-z0-9-]+`.
