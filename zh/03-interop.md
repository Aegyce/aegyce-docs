---
title: "跨AI工具复用.agt"
summary: "在独立Linux/macOS开发机上安装、校验并解包.agt文件，将技能和Python 3.12工具复用到其他AI工具。"
slug: "interop"
num: "03"
order: 30
---

因为`.agt`内部由标准ZIP与纯文本TOML、Markdown、Python脚本构成，任何Linux或macOS开发机都可以直接安装、离线验签并解包官方认证智能体：

```bash
# 一键检索、安装与管理市场智能体（自动离线校验SHA-256与官方信任链）
agt search
agt install aesy
agt list
agt remove aesy

# 或对已下载的.agt文件手动验签、查看并解包
agt verify --trust-dir ./trust aesy-1.0.agt
agt inspect aesy-1.0.agt
agt unpack aesy-1.0.agt --output ./aesy-bundle
```

解包后可按需复用各个模块：

- **`rules/AGENT.md`与`rules/conditional/*.md`**：直接作为外部AI工具的系统指令或项目规则。
- **`skills/<skill>/SKILL.md`**：可直接接入支持Markdown Skill的AI工具，同级`references/`与`assets/`一并生效。
- **`tools/<tool>/tool.toml`与脚本**：按`agent.toml`中`[runtime.python]`声明的次版本（官方包统一为`python3.12`）运行，输入命令行参数或JSON，输出结构化JSON。
- **`knowledge/`、`memory/schema.toml`与`mcp/mcp.toml`**：按宿主AI工具的能力映射为参考知识库、会话记忆字段或MCP服务配置。

> 注意：解包到Aegyce OS之外使用时，工作区沙箱、钩子拦截与本地脱敏等系统级防护需由宿主AI工具自行配置落实。
