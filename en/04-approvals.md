---
title: "Approval Boundaries & Local Security"
summary: "Understand impact-based confirmations, default read-only sandboxes, and per-account isolation."
slug: "approvals"
num: "04"
order: 40
---

Aegyce OS gates confirmations by real impact rather than interrupting routine work: read-only checks, personal settings, everyday Wi-Fi connections, and pairing or reconnecting Bluetooth mice, keyboards, and headsets run smoothly without unnecessary prompts. Writes outside the workspace, global proxy changes, system credentials, uncertified package imports, and reboot/shutdown actions pass through `#3 Authorization` and require explicit confirmation via `/approvals` or the quick approval overlay.

- **Per-Account Isolation**: Each user authenticates independently with isolated requirements, model preferences, schedules, and workspace data.
- **Read-Only by Default & Local Data Protection**: Analysis runs in least-privilege sandboxes, and sensitive local identifiers are masked before any outbound model call.

> Every confirmation prompt explains the exact action and affected resources in plain language.
