---
title: "Authoring & Packaging .agt Agents"
summary: "Initialize, pack, and verify .agt agent bundles locally without managing certificates."
slug: "agt-pack"
num: "01"
order: 10
---

You do **not** need to generate or manage X.509 certificates to develop, verify, or publish an agent. Use the standalone `agt` CLI to scaffold a clean source tree targeting Aegyce 1.0 two-part versioning and Python 3.12, then build a deterministic `.agt` archive:

```bash
agt init ./my-agent --name my-agent --namespace acme --python 3.12
agt pack ./my-agent --output my-agent-1.0.agt
agt inspect my-agent-1.0.agt
agt verify my-agent-1.0.agt
sha256sum my-agent-1.0.agt > my-agent-1.0.agt.sha256
```

If you omit `--namespace`, `agt init` writes the build machine’s lowercase short hostname to `agent.toml`. For example, `Studio-07.example` becomes `studio-07`. Copying the project or packing it elsewhere preserves that value. Choose your publisher namespace explicitly before publishing. A hostname alone cannot certify a publisher.

- `agt init` creates `agent.toml` (defaulting to `kind = "domain"`), `rules/AGENT.md`, `skills/starter/SKILL.md`, `knowledge/index.toml`, `memory/schema.toml`, `assets/icon.svg`, `README.md`, and license files.
- `agt pack` validates two-part `X.Y` versioning, explicit Python minor-version shebangs, file permissions, and content guards, compiles `META-INF/descriptor.pb`, and streams a reproducible `.agt` archive in constant RAM.
- `agt verify` (without `--trust-dir`) validates every entry digest, `descriptor.pb` equivalence, and content guards offline. To test signing locally, optionally run:

```bash
agt sign my-agent-1.0.agt --cert publisher.pem --key publisher.key
agt verify --trust-dir ./trust my-agent-1.0.agt
```
