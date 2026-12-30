# Aegyce Docs Maintenance Rules

This repository is the unified official documentation repository for Aegyce OS (`https://docs.aegyce.com`), organized with one branch per manual.

- **Branch-per-manual layout**: `main` holds repository-level guides and licensing. Each published manual lives on its own dedicated orphan branch named after its URL slug (for example, `user-manual`, `dev-manual`), containing `book.toml`, `zh/NN-<slug>.md`, `en/NN-<slug>.md`, optional `assets/`, and standard repository files.
- **Public user documentation only**: Keep all branches strictly focused on external user and developer documentation. Never commit internal design notes, development schedules, test logs, credentials, tokens, or third-party Linux distribution names.
- **Versioning**: Aegyce OS and its official packages use strict two-part version numbers (`X.Y`, currently `1.0`).
- **README & language rules**: `README.md` is the default English entry point and `README.zh-CN.md` is the Simplified Chinese translation. Place the Shields.io `flat-square` language badge navigation bar directly under the H1 heading (`#8C2F39` for the current language, `#555555` for other available languages). Keep each document in a single language; do not insert spaces between Chinese characters and English words or numbers in Chinese text.
- **License**: Original materials are licensed under CC BY-NC 4.0; commercial use requires separate written permission. Preserve the unmodified `LICENSE` and `COMMERCIAL-LICENSE.md` files on every branch.
