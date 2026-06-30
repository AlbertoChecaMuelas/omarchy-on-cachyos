---
slug: defensive-install-fixes
status: completed
current_phase: 3
current_step: 3
target_branch: fix/defensive-install-fixes
created_at: 2026-06-29
completed_at: 2026-06-30
repo: omarchy-on-cachyos
---

## General objective

Apply defensive correctness fixes to the omarchy-on-cachyos installer and its supporting scripts so re-runs are safe and the documentation matches actual behaviour. Concretely: make `install-omarchy-on-cachyos.sh` robust to path context, silent `sed`/`cp` failures, destructive `sddm.conf` removal and stale copies on re-run; broaden NVIDIA driver detection in `nvidia.sh` to recognise the full CachyOS driver family so the script never wrongly concludes "no driver" and forces an install; and correct README claims that contradict the code (NVIDIA downgrade/pin myth) plus the broken numbering in sections 2 and 4. No installation behaviour beyond these fixes changes; the interface consumed by the external cachyos-setup monitor (repo path, tag scheme, upstream URL) is untouched.

## Closed decisions (do not reopen)

- Decision #1 (NVIDIA philosophy): the installer must RESPECT an already-installed NVIDIA driver and only install via `chwd -a` when NO driver is present. It never downgrades, pins, or enforces a specific driver version (e.g. 580xx). Both the code (`nvidia.sh`) and the README must reflect this.
- Decision #2 (defensive guards): a `sed`/`cp`/`cd` operating on a missing file or directory must abort with a clear message instead of continuing silently. The exact mechanism (global `set -e` vs targeted checks) is left to tech judgement because of interactive `read -r`, `cd -`, and `grep -q` conditionals already in the script.
- Decision #3 (paths): scripts invoked by the installer are referenced relative to the script's own directory using the already-defined `SCRIPT_DIR`, not relative to the current working directory.
- Decision #4 (idempotent re-runs): destructive operations create a backup before removing (`/etc/sddm.conf`), and copy targets are cleaned before recreation so re-runs do not leave stale or nested files (`~/.local/share/omarchy`).
- Language policy: all README edits are written in English.
- Out of scope (user policy, NOT this plan): whether the cachyos-setup monitor's `UPSTREAM_URL` should point at `AlbertoChecaMuelas` instead of `mroboff`. No file under `cachyos-setup` is modified by this plan.

## Current state (parseable)

### Phase 1 — Installer defensive fixes (install-omarchy-on-cachyos.sh)
- [x] Step 1.1 [T] — Use SCRIPT_DIR for fetch-omarchy.sh references
- [x] Step 1.2 [T] — Add defensive guards around cd/sed/cp block
- [x] Step 1.3 [T] — Back up /etc/sddm.conf before removal
- [x] Step 1.4 [T] — Clean ~/.local/share/omarchy before copy

### Phase 2 — NVIDIA detection (nvidia.sh)
- [x] Step 2.1 [T] — Broaden NVIDIA driver-family detection

### Phase 3 — Documentation corrections (README.md)
- [x] Step 3.1 [T] — Rewrite NVIDIA claims to match code
- [x] Step 3.2 [T] — Fix section 2 count and "does not" numbering
- [x] Step 3.3 [T] — Fix section 4 Pre-Requisites numbering

### CHECKPOINT PHASE 3 — Reviewer
- [ ] Approved by reviewer

# PHASE 1 — Installer defensive fixes (install-omarchy-on-cachyos.sh)

## Step 1.1 [T] — Use SCRIPT_DIR for fetch-omarchy.sh references

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh`
- Responsibilities: around lines 14-16 the script references `./fetch-omarchy.sh` in three places — the `[ -f ... ]` existence test, the `chmod +x` call, and the invocation. Replace each of the three occurrences of the relative `./fetch-omarchy.sh` with `"$SCRIPT_DIR/fetch-omarchy.sh"`. `SCRIPT_DIR` is already defined at line 11; do not redefine it. Do not touch any other relative reference outside these three.
- Success criteria: all three references to the fetch script resolve via `$SCRIPT_DIR`; running the installer from any working directory locates the script. No remaining bare `./fetch-omarchy.sh` token in the file.
- Verifier: `cd /tmp && bash -n /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh && ! grep -nF './fetch-omarchy.sh' /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh` (exit 0 = syntax OK and no bare relative reference remains).

## Step 1.2 [T] — Add defensive guards around cd/sed/cp block

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh`
- Responsibilities: the script has no `set -e`. After `cd "$OMARCHY_DIR"` (around line 91) there is a large block of `sed -i`/`cp` operations against omarchy files that fail silently if upstream omarchy structure changes. Make these operations fail loud: a `sed`/`cp` targeting a non-existent file must abort the script with a clear error message naming the missing file, rather than continuing. Also verify that `cd "$OMARCHY_DIR"` itself succeeded before running the block. Choose the mechanism (a guarded `set -e` scoped to the block, or targeted `[ -f "$f" ] || { echo ...; exit 1; }` pre-checks) taking care NOT to break the existing interactive `read -r` prompts, the `cd -` at around line 39, or the `grep -q` conditionals — a blanket top-of-file `set -e` is risky against those and must only be used if you confirm it does not abort on the legitimate non-zero exits already present.
- Success criteria: a missing target file in the `sed`/`cp` block produces an explicit error and a non-zero exit; the happy path (all files present) is unchanged; existing interactive prompts and conditional logic still behave as before.
- Verifier: `bash -n /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh` (exit 0) plus manual verification by tech that the chosen guard aborts on a simulated missing file (e.g. temporarily pointing one target at a non-existent path in a scratch copy) and does NOT abort on the existing `read -r`/`grep -q`/`cd -` paths.

## Step 1.3 [T] — Back up /etc/sddm.conf before removal

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh`
- Responsibilities: around lines 68-72 the script issues a direct `rm` of `/etc/sddm.conf`. Before removing, create a backup at `/etc/sddm.conf.bak`, but only if that backup file does not already exist (so repeated runs do not overwrite the original pristine backup with an already-modified file). Only back up if `/etc/sddm.conf` actually exists. Preserve the existing privilege mechanism already used for the `rm` (e.g. if the surrounding code uses `sudo`, the backup copy uses the same).
- Success criteria: on first run where `/etc/sddm.conf` exists, `/etc/sddm.conf.bak` is created with the original contents and then the original is removed; on subsequent runs the existing `.bak` is left intact; if `/etc/sddm.conf` does not exist, no backup is attempted and no error is raised.
- Verifier: `bash -n /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh` (exit 0) plus manual verification by tech that `grep -n 'sddm.conf.bak' /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh` shows the conditional backup precedes the `rm`.

## Step 1.4 [T] — Clean ~/.local/share/omarchy before copy

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh`
- Responsibilities: around lines 157-159 the script does `mkdir -p ~/.local/share/omarchy` then `cp -r . ~/.local/share/omarchy`, which on re-runs leaves stale files and nests a copy inside the existing directory. Before recreating and copying, remove the destination so the copy starts clean: `rm -rf ~/.local/share/omarchy` (or the equivalent expanded `"$HOME/.local/share/omarchy"`) then `mkdir -p` then the existing `cp -r`. The `rm -rf` is on a fixed, bounded path; tech must confirm the path is exactly the omarchy share directory and never an unintended broader path, and that no variable expansion could make it empty (guard against `rm -rf "$VAR/..."` where `VAR` is unset).
- Success criteria: after two consecutive installer runs, `~/.local/share/omarchy` contains a single clean copy with no nested `omarchy/` subdirectory and no stale leftover files; the path removed is exactly `~/.local/share/omarchy`.
- Verifier: `bash -n /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh` (exit 0) plus manual verification by tech that the `rm -rf` targets only the literal omarchy share path and precedes the `mkdir -p`/`cp -r`.

# PHASE 2 — NVIDIA detection (nvidia.sh)

## Step 2.1 [T] — Broaden NVIDIA driver-family detection

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/nvidia.sh`
- Responsibilities: line 18 currently filters installed packages with `grep -E '^nvidia-(dkms|open-dkms|utils)$'`, which is too narrow. It misses the CachyOS stock packages (`nvidia`, `nvidia-open`) and the kernel module packages (`linux-cachyos-nvidia*`), and it incorrectly treats `nvidia-utils` alone as evidence of a kernel module. Rework the detection to recognise the full CachyOS NVIDIA driver family — stock (`nvidia`, `nvidia-open`), DKMS (`nvidia-dkms`, `nvidia-open-dkms`), and the `linux-cachyos-nvidia*` kernel modules — and to distinguish "kernel module present" from "utils present". The decision to run `chwd -a` must be gated on the absence of an actual kernel-module driver, not merely the absence of utils, so an existing installation is respected (per Decision #1). The exact regex / package-name set is tech's judgement.
- Success criteria: on a system with any recognised NVIDIA driver-family package installed (stock, open, dkms, or a `linux-cachyos-nvidia*` module), the script detects a driver present and does NOT invoke `chwd -a`; only when no kernel-module driver of the family is present does it proceed to install; `nvidia-utils` alone no longer counts as a module being present.
- Verifier: `bash -n /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/nvidia.sh` (exit 0) plus manual verification by tech that the detection branch logs/treats a stock `nvidia` or `linux-cachyos-nvidia` package as "driver present" and skips `chwd -a`.

# PHASE 3 — Documentation corrections (README.md)

## Step 3.1 [T] — Rewrite NVIDIA claims to match code

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/README.md`
- Responsibilities: section 3 point 7, section 4 point 5, and the NVIDIA item in section 2 currently claim the script "downgrades/pins/enforces" the 580xx NVIDIA driver via `chwd`. The real behaviour (post Phase 2) respects the existing driver and installs via `chwd -a` only when no driver is present. Rewrite each of these three locations in English so they state: the script detects and respects an already-installed NVIDIA driver, installs a driver only when none is present, and never downgrades or pins a specific version. Keep wording concise and consistent across the three locations.
- Success criteria: no remaining text in README.md asserts a downgrade/pin/enforcement of a specific NVIDIA driver version; all three locations describe detect-and-respect-else-install behaviour matching the code.
- Verifier: manual verification by tech, supported by `! grep -niE 'downgrad|pin .*580|enforc' /home/espinilleitor/repos/forks/omarchy-on-cachyos/README.md` returning exit 0 (no contradicting claims remain).

## Step 3.2 [T] — Fix section 2 count and "does not" numbering

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/README.md`
- Responsibilities: in section 2 the prose says the script does "three things" but the list actually enumerates four items (1-4); correct the count word to "four" and ensure the list is coherently numbered 1-4. The companion "does not" list skips from 3 to 5 (item 4 missing); renumber it to a consecutive 1-4.
- Success criteria: section 2 states the correct count (four) and both lists are consecutively numbered with no gaps or off-by-one.
- Verifier: manual verification by tech that the count word matches the number of enumerated items and both lists run consecutively (no skipped index).

## Step 3.3 [T] — Fix section 4 Pre-Requisites numbering

- File to modify: `/home/espinilleitor/repos/forks/omarchy-on-cachyos/README.md`
- Responsibilities: in section 4 "Pre-Requisites", item 4 ("Graphics Drivers for NVIDIA users:") is an empty heading while item 5 holds the text that belongs to it. Merge the orphaned heading with its content and renumber the list so it is consecutive with no empty item.
- Success criteria: the "Graphics Drivers for NVIDIA users" entry contains its descriptive text under a single list item, and the Pre-Requisites list is consecutively numbered with no empty entries.
- Verifier: manual verification by tech that the NVIDIA pre-requisite item is non-empty and the list numbering is consecutive.

### CHECKPOINT PHASE 3 — Reviewer
- [ ] Approved by reviewer

What to review:
- Phase 1: the four installer fixes are present and the script still parses (`bash -n`); guards abort on missing files without breaking interactive prompts; `sddm.conf` backup is conditional and precedes removal; the `rm -rf` is bounded to the literal omarchy share path.
- Phase 2: NVIDIA detection recognises stock/open/dkms/`linux-cachyos-nvidia*` and gates `chwd -a` on module absence, not utils.
- Phase 3: README no longer claims downgrade/pin; section 2 count and both lists are consistent; section 4 Pre-Requisites numbering is fixed and the NVIDIA item is non-empty.
- Cross-cutting: no file under the external cachyos-setup project was touched; the repo path/tag/upstream interface is unchanged.

Suggested invocation: reviewer over `last_review_sha..HEAD`, model Sonnet. Blocking: yes (final checkpoint).

# GLOBAL VERIFIER

```
bash -n /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh
bash -n /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/nvidia.sh
! grep -nF './fetch-omarchy.sh' /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh
grep -n 'sddm.conf.bak' /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh
grep -n 'rm -rf' /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/install-omarchy-on-cachyos.sh
grep -nE 'linux-cachyos-nvidia|nvidia-open' /home/espinilleitor/repos/forks/omarchy-on-cachyos/bin/nvidia.sh
! grep -niE 'downgrad|pin .*580|enforc' /home/espinilleitor/repos/forks/omarchy-on-cachyos/README.md
```
All `bash -n` calls exit 0; the negated greps exit 0 (pattern absent); the positive greps show the new lines.

# ROLLBACK

```
git -C /home/espinilleitor/repos/forks/omarchy-on-cachyos checkout -- bin/install-omarchy-on-cachyos.sh bin/nvidia.sh README.md
```
If a dedicated branch `fix/defensive-install-fixes` was created and is to be discarded entirely: `git -C /home/espinilleitor/repos/forks/omarchy-on-cachyos checkout chore/cachyos-adaptations && git -C /home/espinilleitor/repos/forks/omarchy-on-cachyos branch -D fix/defensive-install-fixes`. No external state (cachyos-setup, systemd units) was modified, so nothing else needs reverting.
