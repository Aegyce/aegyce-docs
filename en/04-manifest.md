---
title: "Syncing Multi-Repo Workspace"
summary: "Sync Aegyce/manifest with repo to check out public tools, marketplace metadata, and reference agents together."
slug: "manifest"
num: "04"
order: 40
---

Use `repo` with `Aegyce/manifest` to check out public Aegyce tools, marketplace catalog metadata, and official reference agent repositories in one workspace:

```bash
mkdir aegyce-ws && cd aegyce-ws
repo init -u https://github.com/Aegyce/manifest.git
repo sync
```

Once synced, you can inspect the official reference agents' `agent.toml`, skills, tools, and layout directly as templates for your own `.agt` packages.
