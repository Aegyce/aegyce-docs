---
title: "Reusing .agt Across AI Tools"
summary: "Install, verify, and unpack .agt archives on Linux or macOS to reuse skills and Python 3.12 tools anywhere."
slug: "interop"
num: "03"
order: 30
---

## Install an agent

Get the command-line tool for Linux x86_64, Linux aarch64 or macOS aarch64 from [agt releases](https://github.com/Aegyce/agt/releases/latest). Search by `publisher@package-slug` and check the source repository before installing. For example, to install AppCompat from Aegyce, run

```bash
agt search aegyce@app-compat
agt install aegyce@app-compat
agt list
```

By default, agt installs the latest version in the first matching repository by priority. To select version 1.0, run `agt install aegyce@app-compat -v 1.0`. You can also write `--pkg-version 1.0`.

Alternatively, download the signed archive from the certified repository’s release page and copy it to the target machine. For AppCompat, run

```bash
agt verify ./app-compat-1.0.agt --json
agt install ./app-compat-1.0.agt
```

Installation verifies the manifest, signature and publisher. Renaming or copying a file preserves its identity. Offline checks can only reflect the certifications and revocations available locally. Use `--trust-dir` to supply newer [verification files](https://github.com/Aegyce/aegyce-marketplace/tree/main/trust) from a trusted channel. Certified packages do not need `--allow-unsigned`.

`AppCompat @aegyce` is a native domain expert signed by Aegyce and included with Aegyce OS. Other verified and certified publishers get the certified third-party label. All other packages are uncertified. Standalone installs use separate source directories, such as `agents/github/aegyce/agent-app-compat/1-0/<archive-digest>/`. Packages without a registered repository use the source ID.

## Reuse files in other tools

To examine the verified archive and extract its files, run

```bash
agt inspect ./app-compat-1.0.agt
agt unpack ./app-compat-1.0.agt --output ./app-compat-bundle
```

## Three Agent Identifiers Explained

| Identifier | Meaning & Uniqueness | Commands & Scope |
| :--- | :--- | :--- |
| **`agent_uid`** | **Globally unique primary key**: first 16 lowercase hex chars of SHA-256 over the normalized GitHub repository URL (`source_repository` takes precedence when set; e.g., `e217771542f685d3` for Aesy) | Used by `agt search`, `agt install <agent_uid>`, `agt remove <agent_uid>`, and `/agents inspect <agent_uid>` in Aegyce OS for catalog-backed installed entries |
| **`package_slug`** | Identifier from `agent.toml` and `descriptor.pb`. Each publisher must keep names and slugs unique across repositories. | If several publishers share a slug, specify the publisher even when selecting a version. |
| **Account-visible runtime `agent_id`** | Runtime agent identifier exposed in Aegyce OS according to the signed-in account's authorization view | `/agents model` remains strictly restricted to agents the current account is authorized to use; unauthorized or ambiguous targets are never disclosed |

Once unpacked, map the contents to your host AI tool:

- **`rules/AGENT.md` & `rules/conditional/*.md`**: Load as system or project instructions.
- **`skills/<skill>/SKILL.md`**: Register directly with any AI tool that supports Markdown skills, together with sibling `references/` and `assets/`.
- **`tools/<tool>/tool.toml` & scripts**: Run with the explicit Python minor declared in `agent.toml` (`python3.12` for official packages), passing CLI flags or JSON on stdin and reading structured JSON from stdout.
- **`knowledge/`, `memory/schema.toml` & `mcp/mcp.toml`**: Map into your host tool's reference context, memory summary fields, or MCP client configuration.

> Note: Running unpacked `.agt` assets outside Aegyce OS does not replicate Aegyce OS's native workspace sandbox, lifecycle hooks, or local data protection; configure your host tool's own safeguards before running scripts.
