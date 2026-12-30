# Aegyce OS使用手册（1.0）

[![简体中文（当前）](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-8C2F39?style=flat-square)](README.zh-CN.md) [![English (available)](https://img.shields.io/badge/English-555555?style=flat-square)](README.md)

本分支（`user-manual`）存放**Aegyce OS 1.0使用手册**的官方双语文档源文件，在线发布于[**docs.aegyce.com/user-manual/**](https://docs.aegyce.com/user-manual/)。仓库目录规范与新增手册流程请参阅[`main`](https://github.com/Aegyce/aegyce-docs/tree/main)分支。

> 面向Aegyce OS日常使用者，涵盖需求处理流程、全部28条斜杠命令、命令行模式、按影响确认的安全边界与跨机协作。

## 章节目录

| 编号 | 章节 | 标识 | 简介 |
| --- | --- | --- | --- |
| `01` | [快速开始与需求流程](zh/01-lifecycle.md) | `lifecycle` | 用自然语言提出需求，了解从受理、规划、并行执行到验收交付的四个阶段与三条通道。 |
| `02` | [斜杠命令全览（28条）](zh/02-commands.md) | `commands` | 按工作流、视图管理与终端系统分组列出Aegyce OS 1.0全部28条斜杠命令。 |
| `03` | [命令行模式与快捷键](zh/03-shell.md) | `shell` | 使用/shell进入多标签分屏终端，掌握常用快捷键、鼠标模式与深浅主题切换。 |
| `04` | [审批边界与本地安全](zh/04-approvals.md) | `approvals` | 了解按影响分级确认、默认只读沙箱与账号级隔离保护机制。 |
| `05` | [跨机协作与通用智能体分工](zh/05-peers.md) | `peers` | 通过/peers配对可信主机，了解Aesy与Aeco两位内置通用智能体的职责划分。 |

## 目录说明

- [`book.toml`](book.toml)：手册元信息与有序章节清单。
- `zh/`：简体中文章节Markdown源文件。
- `en/`：英文章节Markdown源文件。

## 许可协议

本仓库原创内容采用[CC BY-NC 4.0](LICENSE)许可协议。商业用途须另行取得[书面授权](COMMERCIAL-LICENSE.md)。
