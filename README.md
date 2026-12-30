# Aegyce OS 1.0 — Developer Manual

[![English (current)](https://img.shields.io/badge/English-8C2F39?style=flat-square)](README.md) [![简体中文 (available)](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-555555?style=flat-square)](README.zh-CN.md)

This branch (`dev-manual`) holds the official bilingual source for the **Aegyce OS 1.0 Developer Manual**, published live at [**docs.aegyce.com/dev-manual/**](https://docs.aegyce.com/dev-manual/). See the [`main`](https://github.com/Aegyce/aegyce-docs/tree/main) branch for repository conventions and how to add new manuals.

> For agent developers and maintainers: zero-cert .agt packaging, .agt package format & internal structure, cross-tool reuse, multi-repo workspaces, and publishing via Developer Center.

## Chapters

| No. | Chapter | Slug | Summary |
| --- | --- | --- | --- |
| `01` | [Authoring & Packaging .agt Agents](en/01-agt-pack.md) | `agt-pack` | Initialize, pack, and verify .agt agent bundles locally without managing certificates. |
| `02` | [.agt Package Format & Internal Structure](en/02-agt-format.md) | `agt-format` | Complete guide to .agt deterministic ZIP64 layout, agent.toml schema, META-INF integrity model, and streaming safety guards. |
| `03` | [Reusing .agt Across AI Tools](en/03-interop.md) | `interop` | Install, verify, and unpack .agt archives on Linux or macOS to reuse skills and Python 3.12 tools anywhere. |
| `04` | [Syncing Multi-Repo Workspace](en/04-manifest.md) | `manifest` | Sync Aegyce/manifest with repo to check out public tools, marketplace metadata, and reference agents together. |
| `05` | [Publishing & Release Management](en/05-publish.md) | `publish` | End-to-end publishing flow from local agt packaging and GitHub Releases to Developer Center review, updates, and delisting. |

## Structure

- [`book.toml`](book.toml): Manual metadata and ordered chapter manifest.
- `en/`: English chapter Markdown sources.
- `zh/`: Simplified Chinese chapter Markdown sources.

## License

Original materials are licensed under [CC BY-NC 4.0](LICENSE). Commercial use requires [separate written permission](COMMERCIAL-LICENSE.md).
