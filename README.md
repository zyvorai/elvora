<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Elvora: schedule work across your Macs. Xcode CI, MLX, virtual machines and automation.">

[![Release](https://img.shields.io/github/v/release/zyvorai/elvora?label=release&color=0071e3)](https://github.com/zyvorai/elvora/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/elvora/) &nbsp;·&nbsp; [Install guide](docs/INSTALL.md) &nbsp;·&nbsp; [Licensing](LICENSING.md)

</div>

<p align="center"><b>Turn a shelf of Macs into one schedulable cloud.</b></p>

Elvora is a control plane, an agent, a CLI and a menu-bar app that turn fleets of Mac mini and Mac Studio systems into schedulable infrastructure for Xcode CI, native Apple Silicon AI, dedicated developer machines, automation and macOS VM orchestration (FluxVM).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/console-dark-overview.png">
  <img src="docs/ux/console-light-overview.png" alt="The web console overview (demo data)." width="100%">
</picture>

*The web console of a local control plane with one registered Mac and a few queued workloads (demo data).*

## Quickstart

Menu-bar app (macOS 14 or later, Apple silicon):

```bash
brew install --cask zyvorai/tap/elvora
```

Agent, CLI and FluxVM runner:

```bash
brew install zyvorai/tap/elvora
```

Or download the DMG and its `.sha256` from the [latest release](https://github.com/zyvorai/elvora/releases/latest). Homebrew may be a release behind. The app is signed with our Developer ID and notarized by Apple. Full steps: [docs/INSTALL.md](docs/INSTALL.md).

## What you get

<table>
<tr>
<td width="33%" valign="top">

**Fleet**

A native agent reports Apple chip, memory, OS, Xcode, IP and capabilities; the control plane keeps the inventory live. Labels such as `site=pune`, `pool=ios-ci`, `tier=m4-pro`.

</td>
<td width="33%" valign="top">

**Scheduler that explains itself**

Filters on available memory, chip, GPU family and labels; an explainable score from free memory and utilization; priority queueing with automatic rescheduling. One active workload per Mac.

</td>
<td width="33%" valign="top">

**Four kinds of work**

`bare-metal`, `xcode-ci`, `mlx-ai` and `macos-vm` (a pluggable FluxVM or Virtualization.framework adapter), with runtime deadlines, bounded output capture, native exit codes and real cancellation.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Maintenance**

Reservations, maintenance windows, drain and resume, and an auditable queue of node actions.

</td>
<td width="33%" valign="top">

**Security and control**

HMAC-SHA256 signed assignments with expiry, node binding and a nonce; separate agent and operator credentials with optional viewer and admin RBAC tokens; audit trail.

</td>
<td width="33%" valign="top">

**Operations**

`/healthz`, `/readyz`, Prometheus-compatible `/metrics`, a Docker image, a launchd agent example.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Menu-bar app**

Shows control-plane status from `ELVORA_SERVER` and `ELVORA_API_TOKEN`.

</td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

FluxVM on the Mac should be 0.4.18 or later for `macos-vm` workloads ([install guide](docs/INSTALL.md)).

> **Status: developer preview.** Production-shaped control plane and agent, **not** yet a hardened multi-tenant security boundary. Read [SECURITY.md](SECURITY.md) before deploying outside a trusted environment.

## How it works

```mermaid
flowchart LR
  O["elvoractl, web console,<br/>menu-bar app"] --> S["elvora-server<br/>inventory, queue, scheduler"]
  S -- signed assignment --> A["elvora-agent<br/>on each Mac"]
  A -- inventory and results --> S
  A --> W["bare-metal, xcode-ci, mlx-ai"]
  A --> V["macos-vm<br/>FluxVM or Virtualization.framework"]
```

Setup: [Install guide](docs/INSTALL.md).

## Uninstall

Quit Elvora, then delete `Elvora.app` from Applications (or `brew uninstall --cask elvora`). In single-Mac mode the server runs as a child process of the app, not as a launchd agent, so quitting stops it and nothing else is left running.

Deleting the app keeps your data. To erase it, also delete `~/Library/Application Support/Elvora/`: the local server's state and secrets, and a licence key if you stored one (`licence.key`). If you used the setup helper to enroll this Mac as an agent, its secret is in `/Library/Application Support/Elvora/agent.secret`. If you also installed the command-line tools by hand, remove `elvora-agent` and `elvoractl` from `/usr/local/bin` and `elvora-fluxvm-runner` from `/usr/local/libexec`, as in [Install](docs/INSTALL.md).

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install guide](docs/INSTALL.md) · [Website](https://zyvorai.github.io/elvora/) |
| Overview | [Client overview (PDF)](docs/Elvora-Client-Overview.pdf) |
| Terms and security | [Licensing in plain words](LICENSING.md) · [Security](SECURITY.md) |

The Elvora source code is private. This repository holds the website, documentation and downloadable builds.

The website and documentation are Copyright 2026 Zyvor AI Labs ([LICENSE](LICENSE)).

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends. Plain-language terms: [LICENSING.md](LICENSING.md).
