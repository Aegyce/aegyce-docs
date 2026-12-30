---
title: "Terminal Tabs, Panes and Shortcuts"
summary: "Switch tabs, open panes in the same directory and return to the conversation locally or over SSH."
slug: "shell"
num: "03"
order: 30
---

Enter `/shell` in Aegyce. The top bar shows your tabs. The focused pane receives keyboard input. Click a tab or pane to change focus. Each tab keeps its own pane layout.

## Try a split

Press `Ctrl+Alt+T` for a new tab, then `Alt+-` to open a pane below it in the same directory. Press `Alt+↑` to return to the upper pane. Switch to the first tab with `Alt+1`, then back to the new tab. Its layout and focused pane are preserved.

If your SSH client or host intercepts a shortcut, press and release `Ctrl+B`, then press the key in the last column. For example, press `Ctrl+B` and then `2` to switch to the second tab.

| Action | Direct shortcut | After `Ctrl+B` |
| --- | --- | --- |
| Switch to a numbered tab | `Alt+1` through `Alt+9` | `1` through `9` |
| Open the list, select with arrows and press `Enter` | `Alt+W` | `w` |
| Open a tab | `Ctrl+Alt+T` | `c` |
| Split right | `Alt+\` | `%` |
| Split down | `Alt+-` | `"` |
| Move to a neighboring pane | `Alt+Arrow` | Arrow |
| Focus the next pane | `Alt+O` | `o` |
| Zoom or restore a pane | `Alt+Z` | `z` |
| Open help | `Alt+?` | `?` |
| Return to Aegyce and keep the terminal open | `Alt+Tab` | `d` |

## Return or close

Enter `/shell` in the conversation to resume your tabs. In a shell, type `exit` to close it. Closing the last pane in a tab closes that tab.

When you connect to the same terminal locally and over SSH with one account, both connections share tabs, panes and focus. Check the active tab and pane before typing. Different accounts have separate terminals.

Back in Aegyce, use `/theme ink` or `/theme paper` to choose a dark or light theme. To select text with your terminal client, use `/mouse off`. Restore mouse interaction with `/mouse on`.
