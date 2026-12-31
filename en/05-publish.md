---
title: "Publishing & Release Management"
summary: "End-to-end publishing flow from local agt packaging and GitHub Releases to Developer Center review, updates, and delisting."
slug: "publish"
num: "05"
order: 50
---

Publishing an agent to Aegyce Marketplace requires **zero local certificate management** and takes four straightforward steps:

## 1. Build & Verify Locally

Pack and verify your archive with `agt` (developer submissions are domain experts and keep the default `kind = "domain"` in `agent.toml`; `Aesy` and `Aeco` are built-in). If the archive exceeds `0.5 GiB` (`512 MiB`), prepare a clear explanation of the large assets (and optionally set `large_package_reason` in `agent.toml`):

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

The platform verifies public repository ownership against your bound GitHub account, derives a deterministic repository-hash primary key (`agent_uid`: first 16 lowercase hex chars of SHA-256 over the normalized GitHub repository URL), streams your `.agt` archive in constant RAM, extracts the non-unique archive `package_slug`, two-part version, namespace, Python runtime, exact byte size, and `SHA-256`, and runs automated security prechecks (including validating `kind = "domain"` in `agent.toml` and `descriptor.pb`).

## 4. Review, Official Signing & Publication

A maintainer reviews the automated checks, requested permissions and package contents. After approval, Aegyce signs the package in a protected environment and publishes it to [Aegyce Marketplace](https://marketplace.aegyce.com) and `catalog.json`.

Share the install command using your publisher namespace and package slug, as in `agt install aegyce@app-compat`. To select version 1.0, append `-v 1.0` or `--pkg-version 1.0`.

Users can also install through `/agents` on Aegyce OS. Both methods verify signatures locally. Use `/agents inspect <agent_uid>` for installed agents linked to a trusted catalog. The `/agents model` command only shows runtime `agent_id` entries that the current account can access and that identify a single agent.

> A signed download from a certified repository can be [installed from the file](https://docs.aegyce.com/dev-manual/interop?lang=en). Testing uncertified packages in Aegyce OS requires local administrator confirmation.

## Identifiers, Updates & Delisting

- **Publisher identity** comes from the package namespace, signature and trust policy. Aegyce signs its native agents. Certified non-Aegyce agents carry the certified third-party label. Other packages are uncertified. The agent’s role is displayed separately.
- **Names and slugs** must be unique across each publisher’s repositories. Different publishers can use the same name. The system adds the publisher suffix automatically.
- **Updates** retain the source repository’s `agent_uid`. Use a distinct release tag for a reissue of the same version and preserve published files. When a user chooses to install the reissue, the system checks the source and signature before switching new tasks to it. Running tasks retain their original content.
- **Request delist anytime**: Open *My Published Agents* in Developer Center to request delisting at any time. Once approved by an administrator, the agent is hidden from the public marketplace and `catalog.json` while preserving its historical record.
