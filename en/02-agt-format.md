---
title: ".agt Package Format & Internal Structure"
summary: "Complete guide to .agt deterministic ZIP64 layout, agent.toml schema, META-INF integrity model, and streaming safety guards."
slug: "agt-format"
num: "02"
order: 20
---

An **`.agt`** file (`format_version = "agt/1"`) is a self-contained, byte-reproducible ZIP archive format defined by Aegyce. One single `.agt` file packages an agent's operating rules, skills, tools, knowledge corpus, memory schema, MCP definitions, compiled binary index, and optional cryptographic signature for both Aegyce OS and standalone Linux/macOS machines.

## 1. Complete ZIP64 Directory Layout

Archives permit relative paths only (max 255 bytes, no symlinks, hardlinks, dot-files, or `..` traversal) and strictly normalize POSIX modes to `0644` or `0755`. Payload entries are written first in strict lexicographical order, followed by `META-INF/*` entries in lexicographical order:

```text
<agent>-1.0.agt (ZIP 2.0 / automatic ZIP64 >= 4 GiB, deterministic order)
├── agent.toml                  # Primary manifest: identity, two-part version, source, rules, Python & permissions
├── README.md                   # Package overview and usage guide
├── LICENSE                     # Full license text (CC BY-NC 4.0 for official Aegyce agents)
├── COMMERCIAL-LICENSE.md       # Optional commercial licensing terms
├── rules/
│   ├── AGENT.md                # Base operating instructions ([rules].entry)
│   └── conditional/*.md        # Conditional rules bound to stage, intent, skill, or path_glob
├── skills/
│   └── <skill-id>/
│       ├── SKILL.md            # Modular skill instructions with YAML frontmatter
│       ├── references/*        # Optional reference docs (md/yaml/json/txt/csv/tsv)
│       ├── scripts/*           # Optional helper scripts (.py/.sh)
│       └── assets/*            # Optional read-only assets (svg/png/webp, etc.)
├── tools/
│   └── <tool-id>/
│       ├── tool.toml           # Tool name, description, input_schema, runtime, and permissions
│       └── <entrypoint>        # Managed Python script or supported source (.py/.sh/.c/.rs, etc.)
├── knowledge/
│   ├── index.toml              # Structured knowledge index
│   └── *                       # Read-only reference docs or offline SQLite knowledge DBs (.md/.json/.sqlite3)
├── memory/
│   ├── schema.toml             # Structured memory schema (schema_version = "aegyce-memory/1")
│   └── shared/<id>.toml        # Optional sanitized shared memory entries
├── mcp/
│   ├── mcp.toml                # Optional MCP server declarations (transport, command/url, env_refs)
│   └── servers/*               # Optional local MCP helper scripts
├── hooks/                      # Optional lifecycle hooks (pre_task / post_tool / pre_finish)
├── scripts/                    # Shared helper modules and requirements files (requirements*.txt)
├── assets/
│   └── icon.svg                # Agent icon and read-only visual assets
└── META-INF/                   # Integrity manifest, compiled index, and optional signature chain
    ├── descriptor.pb           # Deterministic Protobuf index compiled from .toml configs (ZIP Store)
    ├── manifest.json           # Canonical JSON manifest (tree_sha256, descriptor_sha256, per-file hashes)
    ├── signature.cms           # Optional detached RFC 5652 CMS Ed25519 signature over manifest.json
    ├── signer.der              # Optional signer leaf X.509 DER certificate
    └── chain/01.der..08.der    # Optional intermediate CA chain (up to 8 certificates)
```

> Both packing and verification block local runtime or dependency directories (`venv`, `site-packages`, `__pycache__`, `node_modules`, `session`, `sessions`, `private`, `user-memory`), prebuilt native binaries (ELF/PE/Mach-O, `.so`/`.dll`/`.dylib`/`.pyc`), and private key files or key blocks.

## 2. `agent.toml`, Two-Part Versioning & Python Rules

`agent.toml` rejects unknown fields and defines identity, routing, runtime, and requested capabilities:

```toml
schema_version = "aegyce-agent/1"
agent_id = "my-agent"
version = "1.0"
display_name = "My Agent"
summary = "Focused diagnostic and automation agent."
icon = "assets/icon.svg"
kind = "domain"                     # Developer submissions must be "domain"; general/collaboration are official built-ins only
knowledge = "knowledge/index.toml"
memory = "memory/schema.toml"
skills = ["starter"]
# Recommended when archive size exceeds 0.5 GiB (512 MiB):
# large_package_reason = "Bundles an offline reference SQLite corpus (680 MiB)."

[source]
namespace = "acme"                  # lowercase kebab-case; "system" is reserved
name = "my-agent"
architecture = "aegyce-agent-v1"

[routing]
domains = ["diagnostics"]
intents = ["my-agent-workflow"]
keywords = ["diagnostics"]
scope = ["my-agent"]
excludes = []

[rules]
entry = "rules/AGENT.md"

[runtime.python]
version = "3.12"                    # Managed minors: 3.11 | 3.12 (default) | 3.13 | 3.14

[permissions]
capabilities = ["knowledge.read", "memory.read"]
```

- **Developer agents must be domain experts (`kind = "domain"`)**: Every developer-submitted Marketplace archive must genuinely declare `kind = "domain"` in `agent.toml` (parsed verbatim from the archive and never rewritten at ingest). `general` (Aesy) and `collaboration` (Aeco) are reserved exclusively for official built-in system agents and are rejected during developer submission, automated precheck, and review.
- **Strict two-part version (`X.Y`)**: `version` must use two-part `X.Y` syntax (e.g. `1.0`, with optional `-prerelease`/`+build` suffixes). Three-part versions such as `1.0.0` are rejected outright with no compatibility fallback.
- **Managed Python minor & shebang policy**: Aegyce OS 1.0 ships managed Python `3.11`, `3.12` (recommended default), `3.13`, and `3.14`. Every `.py` script inside `.agt` must either **omit `#!`** (invoked via the managed interpreter with `-I`) or declare an explicit minor-version shebang matching `[runtime.python].version` (such as `#!/usr/bin/env python3.12`). Bare `#!/usr/bin/env python` or `#!/usr/bin/env python3` is rejected during `pack` and `verify`.

## 3. `META-INF/` Integrity & Verification Model

`META-INF/` separates instant inspection, full-archive tamper detection, and publisher verification into three layers:

1. **`META-INF/descriptor.pb` (Compiled Fast Index)**: Deterministically compiled from `agent.toml`, `tools/*/tool.toml`, `knowledge/index.toml`, `memory/schema.toml`, `mcp/mcp.toml`, and `hooks`, and stored **uncompressed (ZIP Store)**. `agt inspect` and Aegyce OS read metadata directly without unpacking or running any package code. During `agt verify`, the `.toml` configs are recompiled and compared byte-for-byte against `descriptor.pb`.
2. **`META-INF/manifest.json` (Canonical Inventory)**: Compact JSON listing `format_version`, `source`, `agent_source_id`, `version`, `descriptor_sha256`, composite `tree_sha256` (over sorted path, mode, size, and SHA-256), and every payload file's SHA-256 digest. Modifying even a single byte fails verification immediately.
3. **`META-INF/signature.cms`, `signer.der` & `chain/*.der` (Detached Signature & Chain)**: Pure-Rust RFC 5652 CMS Ed25519 detached signature (SHA-512 messageDigest over canonical `manifest.json`), bundled with the leaf X.509 DER certificate and up to 8 intermediate CA DER certificates. Offline verification validates the full chain against `trust/publishers.pem`, CRL revocations in `trust/revocations.pem`, and publisher policy in `trust/policy.json`.

## 4. Unbounded ZIP64 Streaming & Safety Guards

`.agt` scales cleanly from compact script agents to multi-hundred-MiB bundles carrying offline knowledge bases or local models:

- **No hard size cap (automatic ZIP64)**: Archives under `4 GiB` emit canonical ZIP 2.0 byte-for-byte; once any entry or archive offset reaches `4 GiB`, `agt` automatically writes canonical ZIP64 headers and EOCD records. Archive entry count is capped at `2048`.
- **`>0.5 GiB` (`512 MiB` / `536,870,912` bytes) large-package risk disclosure**: Archives strictly above `0.5 GiB` trigger an explicit size and risk disclosure in `agt inspect`/`verify`/`install` and on Marketplace / Developer Center, and require a clear non-empty `large_package_reason` explaining what large assets are included and why.
- **Abnormal expansion protection (100× limit)**: Blocks entries over `1 MiB` whose unpacked size expands more than `100×` (`uncompressed > compressed * 100`), preventing disk or memory exhaustion while avoiding false positives on tiny text files.
- **Constant-RAM streaming**: Packing, verification, signing, and unpacking stream data in `64 KiB` chunks rather than buffering entire archives in memory (the internal in-memory archive cache caps strictly at `64 MiB` and bypasses larger files).

## 5. Practical Inspect, Verify & Unpack Commands

```bash
# Instant zero-unpack metadata inspection (supports --json)
agt inspect my-agent-1.0.agt
agt inspect --json my-agent-1.0.agt

# Constant-RAM offline integrity, descriptor equivalence & guard verification
agt verify my-agent-1.0.agt

# Full signature chain, CRL revocation & publisher namespace verification
agt verify --trust-dir ./trust my-agent-1.0.agt

# Safe unpack into a clean directory (blocks symlinks/traversal; optional pre-unpack trust check)
agt unpack my-agent-1.0.agt --output ./unpacked-agent
agt unpack my-agent-1.0.agt --output ./unpacked-agent --verify-trust-dir ./trust
```
