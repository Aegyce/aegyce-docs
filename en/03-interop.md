---
title: "Reusing .agt Across AI Tools"
summary: "Install, verify, and unpack .agt archives on Linux or macOS to reuse skills and Python 3.12 tools anywhere."
slug: "interop"
num: "03"
order: 30
---

Because an `.agt` archive contains standard ZIP entries with plain-text TOML, Markdown, and Python files, any Linux or macOS workstation can install, verify, and unpack certified bundles for reuse in other AI tools:

```bash
# Search, install, list, and remove certified agents by agent_uid (auto-verifies SHA-256 & trust chain)
agt search
agt install e217771542f685d3
agt list
agt remove e217771542f685d3

# Or manually verify, inspect, and unpack a downloaded .agt archive
agt verify --trust-dir ./trust aesy-1.0.agt
agt inspect aesy-1.0.agt
agt unpack aesy-1.0.agt --output ./aesy-bundle
```

## Three Agent Identifiers Explained

| Identifier | Meaning & Uniqueness | Commands & Scope |
| :--- | :--- | :--- |
| **`agent_uid`** | **Globally unique primary key**: first 16 lowercase hex chars of SHA-256 over the normalized GitHub repository URL (`source_repository` takes precedence when set; e.g., `e217771542f685d3` for Aesy) | Used by `agt search`, `agt install <agent_uid>`, `agt remove <agent_uid>`, and `/agents inspect <agent_uid>` in Aegyce OS for catalog-backed installed entries |
| **`package_slug`** | Package identifier declared inside `.agt` (`agent.toml` / `descriptor.pb`); **not globally unique**—different GitHub repositories may share the same display name or `package_slug` | When search or install encounters an ambiguous name/slug, `agt` never picks silently; specify `agent_uid` with `OWNER/REPO` instead |
| **Account-visible runtime `agent_id`** | Runtime agent identifier exposed in Aegyce OS according to the signed-in account's authorization view | `/agents model` remains strictly restricted to agents the current account is authorized to use; unauthorized or ambiguous targets are never disclosed |

Once unpacked, map the contents to your host AI tool:

- **`rules/AGENT.md` & `rules/conditional/*.md`**: Load as system or project instructions.
- **`skills/<skill>/SKILL.md`**: Register directly with any AI tool that supports Markdown skills, together with sibling `references/` and `assets/`.
- **`tools/<tool>/tool.toml` & scripts**: Run with the explicit Python minor declared in `agent.toml` (`python3.12` for official packages), passing CLI flags or JSON on stdin and reading structured JSON from stdout.
- **`knowledge/`, `memory/schema.toml` & `mcp/mcp.toml`**: Map into your host tool's reference context, memory summary fields, or MCP client configuration.

> Note: Running unpacked `.agt` assets outside Aegyce OS does not replicate Aegyce OS's native workspace sandbox, lifecycle hooks, or local data protection; configure your host tool's own safeguards before running scripts.
