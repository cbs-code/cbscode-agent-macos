<div align="center">

# CBSCode agent for macOS

**In development.** Not available yet.

[Website](https://cbscode.com) · [Documentation](https://cbscode.com/docs/) · [Linux agent](https://github.com/cbs-code/cbscode-agent) · [Release notes](https://cbscode.com/changelog/)

</div>

> [!IMPORTANT]
> **There is no macOS agent to install yet, and no release date.** This repository is where the agent for macOS will be
> published. It holds this README and the folder layout; the code arrives with its first open-source release. Today
> CBSCode's agent runs on **Linux** only (with systemd, or in Docker): see
> [cbscode-agent](https://github.com/cbs-code/cbscode-agent).

## Contents

1. [What CBSCode is](#what-cbscode-is)
2. [Status](#status)
3. [What the macOS agent will do](#what-the-macos-agent-will-do)
4. [What it shares with the Linux agent](#what-it-shares-with-the-linux-agent)
5. [What is still open](#what-is-still-open)
6. [Installing](#installing)
7. [Until then](#until-then)
8. [Following progress](#following-progress)
9. [Contributing and security](#contributing-and-security)
10. [License](#license)

## What CBSCode is

CBSCode is a team of AI coding agents, called **lanes**, that work on your real repositories. Each lane has a role,
repositories, a chat, a model and a budget. A **Chief lane** plans your projects with you, hands tasks to the other
lanes and brings decisions to you. The lanes run on **your own machine**, next to your code and your secrets, inside
an engine the CBSCode agent starts; you give tasks, follow progress and approve the risky steps from one web panel at
[cbscode.com](https://cbscode.com). The full description, with screenshots, is in the
[Linux agent's README](https://github.com/cbs-code/cbscode-agent#readme).

## Status

| | |
|---|---|
| Agent for macOS | **in development**, not released |
| Source code in this repository | not yet; arrives with the first open-source release |
| Release date | none announced |
| Supported platforms today | Linux with systemd on x86_64 (agent and lanes), Linux on aarch64 (agent only, no lanes yet), Docker on x86_64 |

CBSCode's documentation lists macOS as **not supported** today. This page will change when that changes.

## What the macOS agent will do

The same job as the Linux agent, on a Mac you work on, or a Mac you keep for builds (for example Xcode builds of iOS and macOS apps), so that a macOS computer can be a CBSCode machine of its own:

- **enroll** the computer in your organization with a one-time enrollment token, and keep an **outbound**,
  mutually authenticated connection to CBSCode (no inbound port);
- keep the machine's **vault**, so secrets typed into the panel are sealed in your browser to this computer's key and
  CBSCode cannot read them;
- **decide every tool call of a lane on the computer itself**, with the same tiers, presets and passkey-signed
  approvals, and honour the computer owner's own policy file;
- run the lanes' engines, with keys and tokens added by the agent's proxies on the way out instead of being handed to
  the lanes;
- **mask** content before it leaves the computer;
- install only **signed releases**, verified before anything is put in place, with an automatic rollback when an update
  fails its health check.

How each of these will work on macOS (where the engine runs, how lanes are fenced in, how the network is limited) is
part of the work and will be documented here before the first release. Nothing in this list is available today.

## What it shares with the Linux agent

Whatever the macOS agent does, it does under the same rules as the Linux agent, because the parts that decide those
rules are shared with it and with CBSCode's control plane:

| Shared | What it means for you |
|---|---|
| The link protocol and enrollment | the same outbound connection, the same one-time tokens |
| The policy engine | the same tiers (T0 to T4), presets and approval rules |
| Approver keys and signed approvals | a passkey you pinned works the same way; CBSCode cannot fake a signed approval |
| Masking | the same rules for what is removed before content leaves the computer, with the same limits |
| Release signing | the same root key, release keys and signed manifests |
| The panel | the same web panel and the same organization; a macOS machine will appear beside your Linux machines |

The Linux agent's README describes each of these in detail:
[security model](https://github.com/cbs-code/cbscode-agent#6-security-model),
[data that leaves the machine](https://github.com/cbs-code/cbscode-agent#5-what-data-leaves-your-machine-and-what-never-does).

## What is still open

Said plainly, so you can judge the state of the work:

- **Where lanes run.** On Linux, lanes run in a Linux container of CBSCode's signed engine image. How the engine runs on
  macOS is not decided yet.
- **Isolation.** On Linux, a lane's writes are limited to its own area by the kernel (Landlock) and its network by an
  nftables firewall applied by root. The macOS equivalents are not decided yet. The macOS agent will not claim a
  protection before it is built and tested.
- **Processors and versions.** Which macOS versions and processors will be supported is not decided yet.

## Installing

Not possible yet. The install method is not final. Whatever it is, it will follow the rules every CBSCode release
follows today: the release is signed by CBSCode's release keys and checked against its signed manifest before
anything is installed, its checksums are published in the [release notes](https://cbscode.com/changelog/), and the
enrollment token is never part of a command line. The exact steps will be documented here and at
[cbscode.com/docs](https://cbscode.com/docs/) before the first release.

## Until then

- Run the agent on a **Linux machine** (a server, a virtual machine or a cloud instance with systemd and Docker): see
  [cbscode-agent](https://github.com/cbs-code/cbscode-agent#8-install).
- Today, lanes on a Linux machine can reach a Mac like any other server: over SSH, with an SSH entry in the Linux machine's vault, under the same approval rules. A Mac cannot be a CBSCode machine itself yet.

## Following progress

- **Watch** this repository (*Watch › Custom › Releases*) to be told when the first release is published. This
  repository is updated rarely: once per release, not on every change.
- The [release notes](https://cbscode.com/changelog/) list every agent release, on every platform.
- Questions and ideas: open an issue here, or a discussion in the
  [Linux agent's repository](https://github.com/cbs-code/cbscode-agent/discussions).
- The Windows agent is in development too: [cbscode-agent-windows](https://github.com/cbs-code/cbscode-agent-windows).

## Repository layout

```text
.
├── src/          the macOS agent's source (empty until the first release)
├── packaging/    building and installing a signed release
├── scripts/      helper scripts
├── tests/        tests
├── docs/         documentation
└── .github/      issue and pull request templates
```

## Contributing and security

- Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md). Never post secrets or tokens in an issue.
- Security issues: write to **security@cbscode.com**, never in a public issue. See [SECURITY.md](SECURITY.md).

## License

SPDX-License-Identifier: Apache-2.0

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

Copyright 2026 CBSCode. The license does not grant permission to use the CBSCode name or logo (Apache License 2.0,
section 6).
