---
title: "Publishing & Release Management"
summary: "End-to-end publishing flow from local agt packaging and GitHub Releases to Developer Center review, updates, and delisting."
slug: "publish"
num: "05"
order: 50
---

Publishing an agent to Aegyce Marketplace requires **zero local certificate management** and takes four straightforward steps:

## 1. Build & Verify Locally

Pack and verify your archive with `agt`. Ensure `agent.toml` inside the archive genuinely declares `kind = "domain"` (domain expert)—`general` (Aesy) and `collaboration` (Aeco) are reserved exclusively for official built-in system agents, the platform never rewrites `kind` at ingest, and non-`domain` developer packages are rejected during submission, precheck, and review. If the archive exceeds `0.5 GiB` (`512 MiB`), prepare a clear explanation of the large assets (and optionally set `large_package_reason` in `agent.toml`):

```bash
agt pack ./my-agent --output my-agent-1.0.agt
agt verify my-agent-1.0.agt
sha256sum my-agent-1.0.agt > my-agent-1.0.agt.sha256
```

## 2. Publish a GitHub Release

Create an immutable GitHub Release on your public open-source agent repository matching your two-part version (for example, `v1.0`) and attach your `.agt` archive and checksum. Original non-commercial agents published on the public marketplace use **CC BY-NC 4.0**.

## 3. Submit via Developer Center

Bind your personal GitHub account in [Profile (`/profile`)](https://console.aegyce.com/profile), then sign in at [**Developer Center (`https://console.aegyce.com/submit`)**](https://console.aegyce.com/submit) and provide:

- **GitHub Release URL** (either the Release page `.../releases/tag/v1.0` or the direct `.agt` asset URL);
- **Concise summary** (plus optional display name and tags);
- **Large Package Reason** (required only when the archive exceeds `0.5 GiB`).

The Developer Center submission form has **no agent kind/type selector**—developer-submitted agents are uniformly **domain experts (`domain`)**, while `general` (Aesy) and `collaboration` (Aeco) are reserved exclusively for official built-in system agents. After submission, the platform verifies public repository ownership against your bound GitHub account, derives a deterministic repository-hash primary key (`agent_uid`: first 16 lowercase hex chars of SHA-256 over the normalized GitHub repository URL), streams your `.agt` archive in constant RAM, extracts the non-unique archive `package_slug`, two-part version, namespace, Python runtime, exact byte size, and `SHA-256`, and runs automated security prechecks—verifying that `agent.toml` and `descriptor.pb` genuinely declare `kind = "domain"` (never rewritten at ingest; non-`domain` developer submissions are rejected at submission, precheck, and review).

## 4. Review, Official Signing & Publication

Once a maintainer reviews your submission and approves it, the protected official signing environment signs the verified package and publishes it live to [**Aegyce Marketplace (`https://marketplace.aegyce.com`)**](https://marketplace.aegyce.com) and `catalog.json`. Users can then install it with automatic offline verification via `agt install <agent_uid>` or `/agents` in Aegyce OS; catalog-backed installed entries can be inspected via `/agents inspect <agent_uid>`, while `/agents model` remains restricted to account-authorized runtime `agent_id` entries (unauthorized or ambiguous targets are never disclosed). Because all developer-published agents are domain experts (`domain`), neither the Marketplace nor Developer Center provides an agent kind filter—filtering uses keywords, tags, and source/status only, while official built-ins (`Aesy` `general` and `Aeco` `collaboration`) continue displaying their system roles.

> Local or uncertified `.agt` archives can still be tested in Aegyce OS with explicit local administrator confirmation.

## Identifiers, Updates & Delisting

- **`agent_uid`, `package_slug`, and runtime `agent_id`**: `agent_uid` (first 16 lowercase hex chars of SHA-256 over the normalized GitHub repo URL) is the globally unique primary key for Marketplace, `agt search`/`install`/`remove`, and `/agents inspect <agent_uid>`; `package_slug` from `agent.toml`/`descriptor.pb` is not globally unique and different repos may share names or slugs (ambiguous matches never pick silently); account-visible runtime `agent_id` governs per-account visibility and `/agents model` authorization in Aegyce OS.
- **Same-repository updates**: Submitting a new release from the **same GitHub repository** maps to the same deterministic `agent_uid` and automatically reuses/updates the existing listing (restoring previously delisted records).
- **Independent repositories**: Different GitHub repositories receive distinct `agent_uid` hashes and publish independently without changing `package_slug` — duplicate display names, duplicate `package_slug` values, and custom `.agt` filenames are fully supported.
- **Request delist anytime**: Open *My Published Agents* in Developer Center to request delisting at any time. Once approved by an administrator, the agent is hidden from the public marketplace and `catalog.json` while preserving its historical record.
