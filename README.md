# Aegyce OS 1.0 — User Manual

[![English (current)](https://img.shields.io/badge/English-8C2F39?style=flat-square)](README.md) [![简体中文 (available)](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-555555?style=flat-square)](README.zh-CN.md)

This branch (`user-manual`) holds the official bilingual source for the **Aegyce OS 1.0 User Manual**, published live at [**docs.aegyce.com/user-manual/**](https://docs.aegyce.com/user-manual/). See the [`main`](https://github.com/Aegyce/aegyce-docs/tree/main) branch for repository conventions and how to add new manuals.

> For everyday Aegyce OS users: requirement lifecycle, all 28 verified slash commands, shell mode, impact-based approvals, and cross-host peers.

## Chapters

| No. | Chapter | Slug | Summary |
| --- | --- | --- | --- |
| `01` | [Quick Start & Requirement Lifecycle](en/01-lifecycle.md) | `lifecycle` | Describe your goal in plain language and follow the four lifecycle phases and three adaptive lanes. |
| `02` | [Slash Commands Reference (28)](en/02-commands.md) | `commands` | All 28 verified Aegyce OS 1.0 slash commands grouped by workflow, management, and system. |
| `03` | [Shell Mode & Keyboard Shortcuts](en/03-shell.md) | `shell` | Use /shell for multi-tab split terminals, keyboard shortcuts, mouse mode, and Ink/Paper themes. |
| `04` | [Approval Boundaries & Local Security](en/04-approvals.md) | `approvals` | Understand impact-based confirmations, default read-only sandboxes, and per-account isolation. |
| `05` | [Cross-Host Peers & General Agent Roles](en/05-peers.md) | `peers` | Pair trusted peer hosts with /peers and understand how Aesy and Aeco divide responsibilities. |

## Structure

- [`book.toml`](book.toml): Manual metadata and ordered chapter manifest.
- `en/`: English chapter Markdown sources.
- `zh/`: Simplified Chinese chapter Markdown sources.

## License

Original materials are licensed under [CC BY-NC 4.0](LICENSE). Commercial use requires [separate written permission](COMMERCIAL-LICENSE.md).
