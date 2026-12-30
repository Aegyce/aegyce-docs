---
title: "Publishing & Release Management"
summary: "End-to-end publishing flow from local agt packaging and GitHub Releases to Developer Center review, updates, and delisting."
slug: "publish"
num: "05"
order: 50
---

Publishing an agent to Aegyce Marketplace requires **zero local certificate management** and takes four straightforward steps:

## 1. Build & Verify Locally

Pack and verify your archive with `agt`. If the archive exceeds `0.5 GiB` (`512 MiB`), prepare a clear explanation of the large assets (and optionally set `large_package_reason` in `agent.toml`):

```bash
agt pack ./my-agent --output my-agent-1.0.agt
agt verify my-agent-1.0.agt
sha256sum my-agent-1.0.agt > my-agent-1.0.agt.sha256
```

## 2. Publish a GitHub Release

Create an immutable GitHub Release on your agent repository matching your two-part version (for example, `v1.0`) and attach both `my-agent-1.0.agt` and `my-agent-1.0.agt.sha256`. Original non-commercial agents published on the public marketplace use **CC BY-NC 4.0**.

## 3. Submit via Developer Center

Sign in at [**Developer Center (`https://console.aegyce.com/submit`)**](https://console.aegyce.com/submit) and provide:

- **GitHub Release URL** (either the Release page `.../releases/tag/v1.0` or the direct `.agt` asset URL);
- **Concise summary** (plus optional display name and tags);
- **Large Package Reason** (required only when the archive exceeds `0.5 GiB`).

The platform streams your `.agt` archive in constant RAM, extracts `agent_id`, two-part version, namespace, Python runtime, exact byte size, and `SHA-256`, and runs automated security prechecks.

## 4. Review, Official Signing & Publication

Once a maintainer reviews your submission and approves it, the protected official signing environment signs the verified package and publishes it live to [**Aegyce Marketplace (`https://marketplace.aegyce.com`)**](https://marketplace.aegyce.com) and `catalog.json`. Users can then install it with automatic offline verification via `agt install` or `/agents` in Aegyce OS.

> Local or uncertified `.agt` archives can still be tested in Aegyce OS with explicit local administrator confirmation.

## Updates & Delisting

- **Same-repository updates**: When the same developer submits a new release from the **same repository**, approval automatically reuses the existing agent listing (and can restore a previously delisted listing).
- **Changed repository**: Moving to a different repository cannot reuse the existing listing—update `agent_id` inside your `.agt` package and submit it as a new agent.
- **Request delist anytime**: Open *My Published Agents* in Developer Center to request delisting at any time. Once approved by an administrator, the agent is hidden from the public marketplace and `catalog.json` while preserving its historical record.
