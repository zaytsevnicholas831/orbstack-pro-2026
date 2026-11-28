<h1 align="center">Orbstack Pro 2026 - Docker and Linux VM Runtime on Windows 10/11</h1>

<p align="center"><i>Orbstack Pro 2026 runs Docker containers and Linux virtual machines side by side on Windows 10/11 hosts. This page documents requirements, configuration paths, CLI flags, shortcuts, and troubleshooting for developers and administrators operating local container workflows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Orbstack Pro 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zaytsevnicholas831.github.io/orbstack-pro-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Orbstack Pro 2026 provides a unified local runtime for Docker containers and Linux VMs on Windows, backed by a lightweight virtual machine managed by the product itself. Configuration is split between a Windows host service and a Linux guest daemon, both driven by the `orb` CLI and the tray application.

### What It Does

Orbstack Pro 2026 starts a background VM that hosts the Docker daemon and any number of named Linux machines. Containers and VMs share the same virtual network, so a container can reach a VM by name without port publishing. Shared folders mount host paths into either workload type.

### Who It Is For

Backend developers running Docker Compose stacks, platform engineers testing Linux services from a Windows workstation, and administrators who need reproducible VM definitions without a full WSL distribution per project.

### What Ships in the Build

The installer bundles the host service, the tray UI, the `orb` CLI, the guest Linux kernel image, and a default Docker context. No separate Docker Desktop installation is required for the bundled runtime.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 22H2 (build 19045) | Windows 11 23H2 or later |
| CPU | x86-64 with SLAT, 4 cores | 8 cores, VT-x/AMD-V enabled in firmware |
| RAM | 8 GB host | 16 GB or more |
| GPU / Display | DirectX 11 capable, 1280x720 | Any modern GPU, 1920x1080 |
| Storage | 30 GB free on system drive | 80 GB free, SSD |
| Virtualization | Hyper-V platform and Windows Hypervisor Platform enabled | Nested virtualization enabled for VM-in-VM work |

## Key Features

* **Unified Runtime** , starts Docker containers and named Linux VMs from one background daemon process.
* **`orb` CLI** , exposes machine, container, and volume operations as scriptable subcommands.
* **Shared Networking** , resolves VM and container hostnames through a single internal DNS service.
* **Bidirectional Shared Folders** , mounts host directories into Linux guests with configurable ownership mapping.
* **VM Templates** , boots named machines from a small catalog of base images with cloud-init provisioning.
* **Docker Context Injection** , registers a `orbstack` Docker context usable by `docker` and `docker compose`.
* **Resource Caps** , enforces per-machine CPU and memory limits independent of host-wide settings.
* **Tray Status Panel** , shows live daemon state, active machines, and forwarded sockets without opening a window.

## Configuration

Configuration files and folders:

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\OrbStack\config.yaml` | Primary user configuration: resource caps, mounts, defaults |
| `%LOCALAPPDATA%\OrbStack\machines\` | Per-VM definitions, disk images, and cloud-init snippets |
| `%APPDATA%\OrbStack\settings.json` | Tray UI preferences, window state, keybinds |
| `%PROGRAMDATA%\OrbStack\logs\` | Host service logs, rotated daily |
| `%USERPROFILE%\.orbstack\` | CLI cache, auth tokens, and Docker context metadata |
| `%PROGRAMDATA%\OrbStack\daemon.json` | Host-level daemon options applied before user config |

Key settings:

| Setting | Default | Notes |
|---------|---------|-------|
| `autoStart` | `true` | Boots the host VM at login; disable on battery-constrained laptops |
| `updateChannel` | `stable` | Accepts `stable`, `beta`, or `nightly` |
| `logLevel` | `info` | Raise to `debug` only while diagnosing; increases log volume |
| `telemetry.enabled` | `true` | Sends anonymous usage counters; no container or VM content |
| `resources.cpus` | `4` | Host VM vCPU count; requires daemon restart |
| `resources.memory` | `8GB` | Host VM memory ceiling in GB or MB |
| `sharedFolder.uidMap` | `auto` | Override when host user UIDs collide with guest bind mounts |

## Backend Comparison

| Backend | Cold start | Throughput (write) | Host RAM overhead | When to pick |
|---------|-----------|--------------------|-------------------|--------------|
| OrbStack VM runtime | ~1.2 s | ~1.8 GB/s | ~350 MB idle | Default; best balance on Windows |
| Docker Desktop (WSL2) | ~4.5 s | ~1.1 GB/s | ~700 MB idle | Teams standardized on Docker Desktop licensing |
| Hyper-V standalone VM | ~6 s | ~1.4 GB/s | ~900 MB idle | Isolated lab machines outside the OrbStack daemon |
| Remote Docker over SSH | n/a | network-bound | ~20 MB | Offloading builds to a shared Linux build host |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open tray panel | `Ctrl` + `Alt` + `O` |
| Focus machine list | `Ctrl` + `Alt` + `M` |
| Focus container list | `Ctrl` + `Alt` + `C` |
| Open terminal in selected machine | `Ctrl` + `Shift` + `T` |
| Open shell in selected container | `Ctrl` + `Shift` + `Enter` |
| Copy selected machine's IP | `Ctrl` + `Shift` + `C` |
| Pause or resume selected machine | `Ctrl` + `Shift` + `P` |
| Open settings | `Ctrl` + `,` |
| Refresh daemon status | `F5` |
| Quit tray application | `Ctrl` + `Q` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `orb start` | `[machine]` | Starts the default host VM or a named machine |
| `orb stop` | `[machine]` | Gracefully stops the named machine or host VM |
| `orb machine create` | `<name> --image=<ref>` | Provisions a new VM from a template image |
| `orb docker` | `<args...>` | Runs a command against the OrbStack Docker context |
| `orb mount` | `<host-path> <name>` | Registers a shared folder without editing config.yaml |
| `orb logs` | `[--follow] [service]` | Streams host service or guest daemon logs |
| `orb context use` | `orbstack` | Switches the active Docker context |
| `orb version` | `--json` | Prints CLI, daemon, and kernel versions as JSON |

```bash
orb machine create dev01 --image=ubuntu:24.04 --cpus=4 --memory=8GB
```

| Exit Code | Meaning |
|-----------|---------|
| `0` | Command completed successfully |
| `1` | Generic failure; see `orb logs` |
| `2` | Invalid argument or unknown subcommand |
| `3` | Host VM not running; start with `orb start` |
| `4` | Named machine or container not found |

## Troubleshooting

### Host VM fails to boot with "hypervisor not running"

This typically appears after Windows Update disables virtualization components or a firmware change resets VT-x.

1. Run `systeminfo` and confirm Hyper-V requirements report "Yes" for firmware virtualization.
2. Enable "Virtual Machine Platform" and "Windows Hypervisor Platform" in Windows Features.
3. Reboot, then run `orb stop` followed by `orb start`.
4. If the failure persists, collect `%PROGRAMDATA%\OrbStack\logs\host-*.log` and inspect for HCS errors.

### Shared folders show empty inside a Linux guest

Bind mounts populate on boot, so folders added after machine start appear empty until the guest re-reads the mount table.

1. Confirm the host path exists and the Windows user has read access.
2. Run `orb mount C:\code\project project` to register the folder.
3. Restart the machine with `orb stop <name>` then `orb start <name>`.
4. If still empty, check `uidMap` in `config.yaml` and align guest UID with your host user.

### Docker CLI still points at Docker Desktop

`docker context ls` shows a stale `desktop-linux` default, and commands hit the wrong daemon.

1. Run `orb context use orbstack`.
2. Verify with `docker context ls`; the asterisk should mark `orbstack`.
3. Confirm `DOCKER_HOST` is unset in the current shell (`echo $env:DOCKER_HOST`).
4. If a script overrides the context, pin `DOCKER_CONTEXT=orbstack` for that shell.

### Containers cannot reach a VM by hostname

Internal DNS resolution fails when the VM or container started before the network namespace was ready.

1. Run `orb logs --follow dns` and look for NXDOMAIN entries.
2. Restart both workloads with `orb stop <name>` and `orb start <name>`.
3. Verify the container uses `orbstack` as its Docker context.
4. As a workaround, resolve the target's IP via `orb machine inspect <name>`.

## FAQ

### Can OrbStack Pro 2026 run alongside Docker Desktop installed for a different team?

Yes. Both register separate Docker contexts and separate host services, but they compete for the same WSL2 backend and virtualization resources. Set `autoStart: false` for the daemon you do not use daily to avoid double memory overhead.

### Does the Linux kernel inside the guest need regular patching?

The guest kernel ships with the product and updates on the configured channel. Do not install host kernels or DKMS modules inside the managed host VM; use a named machine if you need a custom kernel.

### Can I move machine disk images to another Windows host?

Named machine images live under `%LOCALAPPDATA%\OrbStack\machines\` as QCOW2-backed files. Copy the machine directory to the destination host, then run `orb machine import` against the copied path. Host-specific cloud-init data must be re-provisioned.

## Notes

OrbStack is a trademark of OrbStack, Inc. Windows, Hyper-V, and WSL are trademarks of Microsoft Corporation. Product names and versions referenced here belong to their respective vendors and are used for identification only.