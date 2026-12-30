# Aegyce Docs

[![English (current)](https://img.shields.io/badge/English-8C2F39?style=flat-square)](README.md) [![简体中文 (available)](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-555555?style=flat-square)](README.zh-CN.md)

**Aegyce Docs** is the unified official documentation repository for [Aegyce OS](https://aegyce.com) (`1.0`), powering the online documentation portal at [**docs.aegyce.com**](https://docs.aegyce.com).

All official manuals are maintained in this single repository using a **branch-per-manual** architecture: the `main` branch provides the repository overview and contribution guide, while each manual lives on its own dedicated branch matching its published URL slug.

## Published Manual Branches

| Branch | Manual | Live Portal | Scope |
| --- | --- | --- | --- |
| [`user-manual`](https://github.com/Aegyce/aegyce-docs/tree/user-manual) | User Manual | [docs.aegyce.com/user-manual/](https://docs.aegyce.com/user-manual/) | Everyday Aegyce OS usage: requirement lifecycle, all 28 slash commands, shell mode, impact-based approvals, and cross-host peers. |
| [`dev-manual`](https://github.com/Aegyce/aegyce-docs/tree/dev-manual) | Developer Manual | [docs.aegyce.com/dev-manual/](https://docs.aegyce.com/dev-manual/) | Agent authoring and publishing: zero-cert `.agt` packaging, `.agt` ZIP64 format, cross-tool reuse, multi-repo workspaces, and Developer Center submission. |

## Manual Branch Structure

Every manual branch stores its content directly at the branch root so `docs.aegyce.com` can sync and publish it automatically:

```text
<manual-branch>/
├── book.toml                 # Manual metadata (slug, bilingual titles/summaries, visibility) and chapter list
├── zh/
│   ├── 01-<chapter-slug>.md  # Simplified Chinese chapters with YAML frontmatter
│   └── ...
├── en/
│   ├── 01-<chapter-slug>.md  # English chapters with YAML frontmatter
│   └── ...
├── assets/                   # Optional images referenced as ./assets/<file>
├── README.md                 # Manual branch overview (English)
├── README.zh-CN.md           # Manual branch overview (Simplified Chinese)
├── LICENSE                   # Unmodified CC BY-NC 4.0 license
└── COMMERCIAL-LICENSE.md     # Commercial licensing notice
```

### `book.toml` Format

```toml
slug = "example-manual"
title_zh = "示例手册"
title_en = "Example Manual"
summary_zh = "面向使用者的中文简介。"
summary_en = "Concise English summary for readers."
visibility = "public"

[[chapters]]
slug = "getting-started"
num = "01"
order = 10
title_zh = "快速开始"
title_en = "Getting Started"
summary_zh = "章节简要说明。"
summary_en = "Concise chapter summary."
zh = "zh/01-getting-started.md"
en = "en/01-getting-started.md"
```

Each chapter Markdown file starts with matching YAML frontmatter (`title`, `summary`, `slug`, `num`, `order`) followed directly by the chapter body (without repeating the chapter title as an H1 heading, since the documentation portal renders the chapter title automatically). Relative image paths under `assets/` (such as `![Diagram](./assets/flow.png)`) are imported and served automatically during sync.

## Editing or Adding a Manual

### Updating an Existing Manual

1. Check out the target manual branch (for example, `git checkout user-manual`).
2. Edit the Markdown chapters under `zh/` and `en/` (and update `book.toml` if adding, reordering, or renaming chapters).
3. Open a pull request targeting that manual branch. Once merged, [**Aegyce Console**](https://console.aegyce.com) syncs the updated branch to [**docs.aegyce.com**](https://docs.aegyce.com).

### Adding a New Manual Branch

1. Create a clean orphan branch named after the manual slug (lowercase letters, digits, and hyphens):

   ```bash
   git checkout --orphan <manual-slug>
   git rm -rf .
   ```

2. Add `book.toml`, `zh/01-*.md`, `en/01-*.md`, `README.md`, `README.zh-CN.md`, `LICENSE`, and `COMMERCIAL-LICENSE.md` at the branch root.
3. Push the branch to `Aegyce/aegyce-docs`.
4. Bind and sync the new branch in [**Aegyce Console (`https://console.aegyce.com/docs`)**](https://console.aegyce.com/docs), then add the branch entry to the table in `main`.

## Related Links

- Documentation Portal: [docs.aegyce.com](https://docs.aegyce.com)
- Developer & Admin Console: [console.aegyce.com](https://console.aegyce.com)
- Aegyce Marketplace: [marketplace.aegyce.com](https://marketplace.aegyce.com)
- Official Website: [aegyce.com](https://aegyce.com)

## License

Original materials are licensed under [CC BY-NC 4.0](LICENSE). Commercial use requires [separate written permission](COMMERCIAL-LICENSE.md).
