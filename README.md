<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/elvora-banner-dark.png">
  <img src="docs/social/elvora-banner-light.png" width="840" alt="Elvora: schedule work across your Macs. Xcode CI, MLX, virtual machines and automation.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/elvora?label=release&color=0071e3)](https://github.com/zyvorai/elvora/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/elvora/) &nbsp;·&nbsp; [Install guide](docs/INSTALL.md) &nbsp;·&nbsp; [Licensing](LICENSING.md)

</div>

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

| Feature | What it does |
|---|---|
| **Fleet** | A native agent reports Apple chip, memory, OS, Xcode, IP and capabilities; the control plane keeps the inventory live. Labels such as `site=pune`, `pool=ios-ci`, `tier=m4-pro`. |
| **Scheduler that explains itself** | Filters on available memory, chip, GPU family and labels; an explainable score from free memory and utilization; priority queueing with automatic rescheduling. One active workload per Mac. |
| **Four kinds of work** | `bare-metal`, `xcode-ci`, `mlx-ai` and `macos-vm` (a pluggable FluxVM or Virtualization.framework adapter), with runtime deadlines, bounded output capture, native exit codes and real cancellation. |
| **Maintenance** | Reservations, maintenance windows, drain and resume, and an auditable queue of node actions. |
| **Security and control** | HMAC-SHA256 signed assignments with expiry, node binding and a nonce; separate agent and operator credentials with optional viewer and admin RBAC tokens; audit trail. |
| **Operations** | `/healthz`, `/readyz`, Prometheus-compatible `/metrics`, a Docker image, a launchd agent example. |
| **Menu-bar app** | Shows control-plane status from `ELVORA_SERVER` and `ELVORA_API_TOKEN`. |

FluxVM on the Mac should be 0.4.18 or later for `macos-vm` workloads ([install guide](docs/INSTALL.md)).

> **Status: developer preview.** Production-shaped control plane and agent, **not** yet a hardened multi-tenant security boundary. Read [SECURITY.md](SECURITY.md) before deploying outside a trusted environment.

## Trial and licence

- The app runs without a key. For a free 30-day trial key, email sales@zyvor.dev. No data is lost when it ends; after the trial, up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); any other continued use needs a commercial license beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md).
- **Licence:** INR 19,942 per enrolled Mac per year incl. 18% GST in India (about US$201 excl. tax outside India). [Buy](https://zyvor.dev/buy#elvora) or start the free 30-day trial above. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev.
- Plain-language terms: [LICENSING.md](LICENSING.md). Multi-Mac invoices: [sales@zyvor.dev](mailto:sales@zyvor.dev).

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

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Elvora Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
