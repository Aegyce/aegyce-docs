---
title: "Slash Commands"
summary: "Find request, model, scheduling and system commands available in your current view."
slug: "commands"
num: "02"
order: 20
---

Type `/` in the Aegyce input and filter the menu by keyword. The menu shows actions available to your account in the current view. Square brackets mark optional arguments. Replace placeholders in angle brackets with your own values.

## Requests and results

| Command | Action |
| --- | --- |
| `/home` | Return to the overview |
| `/reqs` | Check requests and progress |
| `/new [text]` | Start a request, optionally with an initial message |
| `/open <id>` | Open a specific request |
| `/pause` | Pause the active request |
| `/resume [id]` | Continue a request that can resume |
| `/cancel [id]` | Cancel a request after confirmation |
| `/approvals` | Inspect and handle pending approvals |
| `/review` | Review a document awaiting signature |
| `/operation <id>` | Check an operation using the UUID from its receipt |
| `/status [-v]` | Show system status, with `-v` for details |

## Agents and settings

| Command | Action |
| --- | --- |
| `/agents` | Browse available agents, import packages and manage permissions |
| `/connect` | Connect a model provider |
| `/models` | Manage providers, models and usage |
| `/schedules` | View or edit one-time and recurring tasks |
| `/docs [current]` | Browse documents and notices, or use `current` for the signed document in this request |
| `/memory` | Search and manage memory |
| `/governance` | View rules and review changes |
| `/peers` | Manage trusted peer hosts |
| `/settings` | Change network, Bluetooth, display and personal preferences |

Use `/agents inspect aesy` to open Aesy. You can also look up an installed agent visible to your account by its Marketplace UID, for example `/agents inspect 8dc971602a8a81da`. Use `/agents model codecraft` to select the model that CodeCraft uses for your account.

## Terminal and system

| Command | Action |
| --- | --- |
| `/shell` | Open the terminal or reconnect to existing tabs and panes |
| `/theme` | Switch themes or specify `ink` or `paper` |
| `/mouse` | Toggle mouse capture or specify `on` or `off` |
| `/help` | See available commands and shortcuts |
| `/lock` | Lock this session |
| `/logout` | Sign out |
| `/exit` | Exit the console session |
| `/reboot` | Restart the system (administrators only) |
| `/shutdown` | Shut down the system (administrators only) |
