---
title: "Slash Commands Reference (28)"
summary: "All 28 verified Aegyce OS 1.0 slash commands grouped by workflow, management, and system."
slug: "commands"
num: "02"
order: 20
---

Type `/` in the input bar to open the command palette and filter interactively; the menu only surfaces actions available to your account in the current view and lifecycle phase.

## Workflow & Requirements (11)

| Command | Description | Scope |
| :--- | :--- | :--- |
| `/home` | Return to the requirement overview | All signed-in users |
| `/status` | Inspect system runtime health | All signed-in users |
| `/reqs` | Browse requirements and progress | All signed-in users |
| `/new` | Start a new requirement | All signed-in users |
| `/open <id>` | Open a requirement by ID | All signed-in users |
| `/resume [id]` | Resume a paused or active requirement | All signed-in users |
| `/pause` | Pause the active requirement | All signed-in users |
| `/cancel [id]` | Cancel a requirement (confirmation required) | All signed-in users |
| `/operation <id>` | Inspect an operation receipt | All signed-in users |
| `/approvals` | Review and decide pending approvals | Active queue |
| `/review` | Inspect accepted requirements & formal documents (PDF export) | Accepted requirements |

## Views & Management (8)

| Command | Description | Scope |
| :--- | :--- | :--- |
| `/docs` | Open documents and notices | All signed-in users |
| `/agents [inspect <id>]` | Manage `.agt` packages or inspect one agent | Certified auto-verified · Uncertified requires admin |
| `/models` | Configure model providers, model lists, and usage quotas | Local-first & remote |
| `/schedules` | Manage one-time and recurring schedules (silent background runs) | Scheduled jobs |
| `/memory` | View and manage memory entries | Personal & workspace |
| `/governance` | View permission rules and policy approvals | Permissions & policies |
| `/peers` | Manage cross-host peers and delegations | Trusted LAN hosts |
| `/settings` | Adjust network, Bluetooth, display, power, and theme | System & terminal |

## Terminal & System (9)

| Command | Description | Scope |
| :--- | :--- | :--- |
| `/shell` | Switch to multi-tab split shell mode | All signed-in users |
| `/theme [ink\|paper]` | Switch between Ink (dark) and Paper (light) | All signed-in users |
| `/mouse [on\|off]` | Toggle mouse capture vs terminal text selection | All signed-in users |
| `/help` | Show available commands and keyboard shortcuts | All signed-in users |
| `/lock` | Lock the current session | All signed-in users |
| `/logout` | Sign out of the current session | All signed-in users |
| `/exit` | Exit the terminal session | All signed-in users |
| `/reboot` | Reboot the system | Administrators only |
| `/shutdown` | Shut down the system | Administrators only |
