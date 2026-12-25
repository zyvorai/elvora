<div align="center">

<img src="site/social/og.png" width="840" alt="Elvora: the Apple infrastructure cloud. The console window shows demo data." />

# Elvora

### The Apple infrastructure cloud.

Schedule Xcode CI, MLX, VMs and automation across your enrolled Macs.

<br />

**[Download the 30-day trial](https://github.com/zyvorai/elvora/releases/tag/v0.6.2)** &nbsp;·&nbsp; [Website](https://zyvorai.github.io/elvora/) &nbsp;·&nbsp; [Install guide](docs/INSTALL.md) &nbsp;·&nbsp; [Buy a licence](https://zyvor.dev/buy)

`Elvora-0.6.2.dmg` · macOS 14 or later · Apple silicon · signed and notarized

</div>

---

## Download (trial)

| | |
| --- | --- |
| **Get it** | [Elvora 0.6.2](https://github.com/zyvorai/elvora/releases/tag/v0.6.2): [`Elvora-0.6.2.dmg`](https://github.com/zyvorai/elvora/releases/download/v0.6.2/Elvora-0.6.2.dmg) and its `.sha256` checksum |
| **SHA-256** | `508e95707fb98bf213d636bf1296c902d70769a40a77e989a3eb2a0107495354` |
| **Trial key** | The app runs without a key. For a free 30-day trial key, email **sales@zyvor.dev** |
| **Requirements** | The Mac app needs macOS 14 or later, Apple silicon |
| **Notarized** | Signed with our Developer ID. Notarized by Apple; macOS shows its standard first-open confirmation for apps downloaded from the internet |

Install the menu-bar app with Homebrew instead: `brew install --cask zyvorai/tap/elvora`. The agent, CLI and FluxVM runner: `brew install zyvorai/tap/elvora`. Full steps: [docs/INSTALL.md](docs/INSTALL.md). Earlier builds (agent and CLI tarball, Linux control plane) are on the [Releases page](https://github.com/zyvorai/elvora/releases).

## See it

*Screenshots are the web console of a local control plane with one registered Mac and a few queued workloads (demo data).*

| Overview | Nodes |
| --- | --- |
| <img src="docs/ux/console-dark-overview.png" alt="Overview, dark, demo data" width="420" /> | <img src="docs/ux/console-dark-nodes.png" alt="Nodes, dark, demo data" width="420" /> |
| <img src="docs/ux/console-light-overview.png" alt="Overview, light, demo data" width="420" /> | <img src="docs/ux/console-light-nodes.png" alt="Nodes, light, demo data" width="420" /> |

| Workloads | Maintenance |
| --- | --- |
| <img src="docs/ux/console-dark-workloads.png" alt="Workloads, dark, demo data" width="420" /> | <img src="docs/ux/console-dark-maintenance.png" alt="Maintenance, dark, demo data" width="420" /> |

## What it does

Elvora is a control plane, an agent, a CLI and a menu-bar app that turn fleets of Mac mini and Mac Studio systems into schedulable infrastructure for Xcode CI, native Apple Silicon AI, dedicated developer machines, automation and macOS VM orchestration (FluxVM).

- **Fleet:** a native agent reports Apple chip, memory, OS, Xcode, IP and capabilities; the control plane keeps the inventory live. Labels such as `site=pune`, `pool=ios-ci`, `tier=m4-pro`.
- **Scheduler that explains itself:** filters on available memory, chip, GPU family and labels; an explainable score from free memory and utilization; priority queueing with automatic rescheduling. One active workload per Mac.
- **Four kinds of work:** `bare-metal`, `xcode-ci`, `mlx-ai` and `macos-vm` (a pluggable FluxVM or Virtualization.framework adapter), with runtime deadlines, bounded output capture, native exit codes and real cancellation.
- **Maintenance:** reservations, maintenance windows, drain and resume, and an auditable queue of node actions (cleanup, simulator pruning, capability refresh, agent update, guarded reboot).
- **Security and control:** HMAC-SHA256 signed assignments with expiry, node binding and a nonce; separate agent and operator credentials with optional viewer and admin RBAC tokens; audit trail.
- **Operations:** `/healthz`, `/readyz`, Prometheus-compatible `/metrics`, a Docker image, a launchd agent example.
- **Menu-bar app:** shows control-plane status from `ELVORA_SERVER` and `ELVORA_API_TOKEN`.

## Requirements

- The Mac app requires **macOS 14 or later**, on Apple silicon.
- FluxVM on the Mac should be 0.4.18 or later for `macos-vm` workloads (see the [install guide](docs/INSTALL.md)).
- **Status:** developer preview. Production-shaped control plane and agent, **not** yet a hardened multi-tenant security boundary. Read [SECURITY.md](SECURITY.md) before deploying outside a trusted environment.

## Trial and licence

- The app runs without a key. For a free 30-day trial key, email sales@zyvor.dev. No data is lost when it ends; a commercial license is required to keep using it.
- **Licence:** INR 19,942 per enrolled Mac per year incl. 18% GST in India (about US$201 excl. tax outside India). [Buy](https://zyvor.dev/buy#elvora) or start the free 30-day trial above. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev.
- Plain-language terms: [LICENSING.md](LICENSING.md). Multi-Mac invoices: [sales@zyvor.dev](mailto:sales@zyvor.dev).

## Uninstall

Quit Elvora, then delete `Elvora.app` from Applications (or `brew uninstall --cask elvora`). In single-Mac mode the server runs as a child process of the app, not as a launchd agent, so quitting stops it and nothing else is left running.

Deleting the app keeps your data. To erase it, also delete `~/Library/Application Support/Elvora/`: the local server's state and secrets, and a licence key if you stored one (`licence.key`). If you used the setup helper to enroll this Mac as an agent, its secret is in `/Library/Application Support/Elvora/agent.secret`. If you also installed the command-line tools by hand, remove `elvora-agent` and `elvoractl` from `/usr/local/bin` and `elvora-fluxvm-runner` from `/usr/local/libexec`, as in [Install](docs/INSTALL.md).

## Documentation

- [Website](https://zyvorai.github.io/elvora/)
- [Install guide](docs/INSTALL.md)
- [Client overview (PDF)](docs/Elvora-Client-Overview.pdf)
- [Licensing in plain words](LICENSING.md) · [Security](SECURITY.md)

The Elvora source code is private. This repository holds the website, documentation and downloadable builds.

The website and documentation are Copyright 2026 Zyvor AI Labs ([LICENSE](LICENSE)).

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Elvora Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
