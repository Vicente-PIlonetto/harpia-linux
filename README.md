<div align="center">

**English** · [Português (Brasil)](README.pt-BR.md)

<img src="assets/branding/harpia-logo.png" alt="Harpia Linux logo" width="280">

# Harpia Linux

### Linux under your control.

An experimental Linux distribution built from scratch with Linux From Scratch, focused on transparency, modularity, recovery and freedom of choice.

**Current base:** LFS 13.1-systemd · x86_64  
**Planned boot:** UKI + systemd-boot  
**Filesystem:** Btrfs  
**Planned profiles:** stable Server · semi-rolling Desktop

</div>

---

## Overview

Harpia is being built and validated step by step in a virtual machine. There is no release for daily use, and the system has not booted on its own yet: the first boot is planned as module 165.

| Area | Status |
| --- | :---: |
| Philosophy and architecture | ✅ |
| Original VM scripts preserved | ✅ |
| Modules 01–100 | ✅ validated in the VM |
| Modules 101–124 | 🟡 implemented, awaiting validation |
| System configuration and kernel 125–140 | 📌 roadmap frozen |
| Boot and preflight 141–164 | 📌 roadmap frozen |
| First boot | 🎯 module 165 |

## Motivation

The project exists to have a system where every layer is known: what was built, from which source, with which options, and how to get back when something breaks. The guiding idea is:

> Control when it matters. Automation when it helps. Recovery when something goes wrong.

The system should automate repetitive work without hiding from the user what is happening.

## How the build works

The LFS book is turned into numbered Bash modules under `build/scripts/`, one package or step per module, grouped into phases (host and environment, cross-toolchain, temporary tools, chroot, base system).

The project's working rules:

- reproducibility, with sources pinned by SHA-256 in `scripts/sources.lock.tsv`;
- incremental validation: each module runs on its own in the VM before any batch run;
- diagnosis before automation;
- logs preserved per step, including for tests with known failures;
- explicit protection for destructive steps;
- rollback through Btrfs snapshots when needed.

The original scripts collected from the VM are kept, sanitized and unedited, in `scripts/imported/lfs-13.1-systemd/` as historical evidence.

### Fixes found during real validation

Running the modules in the VM exposed problems that are now fixed in the build tree:

- `config.site` detection of `posix_spawn_*`;
- `HARP_TIMEZONE` propagated into the chroot;
- the Expect PTY test isolated from `stdin`;
- chroot scripts no longer depend on the `$HOME` preserved by `sudo`;
- explicit protection against accidentally running destructive steps;
- test suite return codes checked correctly;
- three-digit module numbers handled by the deploy script;
- syntax and ShellCheck fixes enforced in CI;
- pseudo-filesystems remounted after a reboot before continuing in the chroot;
- `/etc/resolv.conf` created inside LFS so network-dependent tests can resolve DNS.

## Usage

```bash
cd harpia-linux/build
./validate.sh        # structural checks of the build tree
./deploy.sh          # copy the modules to the build runtime
./build.sh --list    # list modules and phases
```

On the first validation of each module, run it individually. Example:

```bash
HARP_RUN_TESTS=1 HARP_JOBS=8 ~/lfs-build/scripts/83-expat.sh
```

Modules `123 — Stripping` and `124 — Cleaning Up` are treated as sensitive and refuse to run without an explicit flag (`HARP_ALLOW_STRIP=1` and `HARP_ALLOW_CLEANUP=1`). A valid Btrfs snapshot must exist before either one.

## Testing

```bash
cd harpia-linux/build
./test.sh --bulk --static --modules 101-124          # syntax, permissions and ShellCheck
sudo ./test.sh --bulk --smoke --modules 101-124      # checks inside the LFS chroot
```

`test.sh` never runs installation scripts, and smoke tests for modules 123 and 124 are blocked. On every push that touches `build/` or `scripts/`, GitHub Actions runs `bash -n`, ShellCheck and `build/validate.sh` on all scripts except the imported evidence.

The planned test matrix is in [docs/pt-BR/matriz-testes.md](docs/pt-BR/matriz-testes.md). A test that has not run stays marked as pending.

## Roadmap to the first boot

The numbering up to the first boot is frozen and defined in [`build/roadmap/first-boot.tsv`](build/roadmap/first-boot.tsv). A reserved number does not mean the script exists; only modules present in `build/scripts/` are part of the runtime.

```text
01–124   LFS base system
125–134  system configuration (network, hostname, hosts, devices, clock,
         console, locale, inputrc, shells, systemd)
135–140  /etc/fstab and kernel (Linux 7.1.8: prepare, configure, build,
         modules, install)
141–164  boot stack and Harpia setup (ESP, systemd-boot, initramfs, UKI,
         Btrfs root and subvolumes, snapshots, users, network, machine-id,
         DNS, hardening, linker/service/kernel validation, preflight)
165      FIRST BOOT
```

Next module: **101 — Coreutils**. Modules 101–124 (Coreutils through Systemd, D-Bus, Util-linux, E2fsprogs, Stripping and Cleaning Up) are written and will be validated one by one.

### Boot

```text
UEFI → systemd-boot → UKI → Linux → Btrfs root
```

GRUB stays in the base system for compatibility, tools and recovery, but it is not Harpia's planned main bootloader.

### Filesystem and recovery

Btrfs is the planned main filesystem: root on a subvolume, snapshots before critical changes and before the first boot, system rollback, separation between system and user data, and recovery without a full reinstall.

## Planned architecture

| Area | Direction |
| --- | --- |
| Base | LFS 13.1-systemd |
| Initial architecture | x86_64 (ARM64 later) |
| Boot | UKI + systemd-boot |
| Filesystem | Btrfs |
| Server networking | systemd-networkd |
| Desktop networking | NetworkManager |
| Packages | libalpm/pacman engine with Harpia's own repositories and recipes ([ADR-0002](docs/decisions/0002-package-management.md)) |
| System shell | Bash |
| Desktop user shell | Fish |
| Containers | Podman + Docker |
| Desktop | KDE Plasma or Hyprland, with XWayland for X11 apps |
| Remote access | Tailscale + WireGuard |

## After the first boot: Fly

After the first boot, Harpia will get its own profile and dotfile orchestrator, **Fly**. It will apply and maintain profiles, dependencies, services, themes, dotfiles, desktop settings, snapshots and rollback. Planned commands:

```bash
fly install harpialand
fly apply harpialand
fly status
fly update
fly rollback
```

Fly is meant to be idempotent, modular, reversible, integrated with Btrfs snapshots, aware of user changes (it tells *managed*, *user-modified* and *system-default* files apart) and auditable. Before any destructive change it backs up, snapshots when applicable, applies, validates and keeps a way back.

Three desktop experiences are planned on top of a shared desktop base:

- **Harpialand**: Harpia's own Hyprland setup (dotfiles, themes, keybinds, scripts). Not a fork of Hyprland; the compositor comes from upstream.
- **Caelestia**: an alternative Hyprland profile based on Caelestia Shell.
- **KDE Plasma**: a complete desktop independent of the Hyprland stack.

The full plan is in [`build/roadmap/post-boot-fly.md`](build/roadmap/post-boot-fly.md).

## Repository layout

```text
harpia-linux/
├── assets/branding/   logo
├── build/             official build tree: config, phases, roadmap, scripts,
│                      build.sh, deploy.sh, validate.sh, test.sh
├── desktop/           planned desktop profiles
├── docs/              documentation and architecture decisions (ADRs)
├── fly/               planned orchestrator
├── packages/          recipe template
├── profiles/          Base, Server and Desktop profiles
├── reports/           validation reports
├── scripts/           source verification and the imported VM scripts
└── tests/             test notes
```

## Known limitations

- Not bootable yet; there is no installer, image or package manager.
- Only x86_64 is targeted for now.
- Validation so far happens in a VM.
- The Fly orchestrator and the desktop profiles are planned, not implemented.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) (in Portuguese) before sending changes. Never send credentials, private keys, tokens, personal IP addresses, disk UUIDs or logs with sensitive information.

## License

No license has been chosen for Harpia's original code yet; see [LICENSE-STATUS.md](LICENSE-STATUS.md). Being public does not grant an open-source license. Third-party components keep their own licenses.

---

<div align="center">

**Control when it matters. Automation when it helps. Recovery when something goes wrong.**

</div>
