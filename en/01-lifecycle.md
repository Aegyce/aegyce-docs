---
title: "Quick Start and Request Workflow"
summary: "Write a request, edit multiline text and review the result."
slug: "lifecycle"
num: "01"
order: 10
---

On the overview, describe your goal, the material to use and the result you need. Try “We received 240 support tickets this week and closed 204. Calculate how many remain open and write a short weekly update.” Press `Enter` to send it.

## Edit a request

Long lines wrap automatically. Use `Alt+Enter` to insert a line break. When the input offers an expand action, press `F6` to expand or collapse the editor. Drag across lines to select text, then press `Backspace` to delete it or type to replace it. Both the editor and the conversation support Markdown.

Press `Tab` to accept a faint suggestion, or keep typing your own text. Only accepted text goes into the request. When the input is empty, `Tab` moves focus.

## Follow the work

1. **Intake**. Each request has its own conversation. Simple questions can receive a direct answer there.
2. **Planning**. When the work needs tools or several steps, the system can split it up and select available agents.
3. **Execution**. Check progress with `/reqs`. If a step needs your approval, inspect the proposed action with `/approvals`.
4. **Review**. Read the result in the conversation. When a document needs signing, use `/review` to review the draft. Open the signed document with `/docs current` in the same request.

You can also schedule work in plain language. Try “Summarize my pending requests every Monday at 9 am.” Confirm the time and the task, then check the schedule in `/schedules`.
