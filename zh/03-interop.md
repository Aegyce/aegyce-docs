---
title: "跨AI工具复用.agt"
summary: "在独立Linux/macOS开发机上安装、校验并解包.agt文件，将技能和Python 3.12工具复用到其他AI工具。"
slug: "interop"
num: "03"
order: 30
---

因为`.agt`内部由标准ZIP与纯文本TOML、Markdown、Python脚本构成，任何Linux或macOS开发机都可以直接安装、离线验签并解包官方认证智能体：

```bash
# 一键按agent_uid检索、安装与管理市场智能体（自动离线校验SHA-256与官方信任链）
agt search
agt install e217771542f685d3
agt list
agt remove e217771542f685d3

# 或对已下载的.agt文件手动验签、查看并解包
agt verify --trust-dir ./trust aesy-1.0.agt
agt inspect aesy-1.0.agt
agt unpack aesy-1.0.agt --output ./aesy-bundle
```

## 区分三类智能体标识

| 标识 | 含义与唯一性 | 适用命令与边界 |
| :--- | :--- | :--- |
| **`agent_uid`** | 市场对归一化GitHub仓库URL（含`source_repository`优先规则）取SHA-256前16位小写hex生成的**全局唯一主键**（如Aesy为`e217771542f685d3`） | 用于`agt search`、`agt install <agent_uid>`、`agt remove <agent_uid>`，以及Aegyce OS终端对带可信目录身份的已装条目执行`/agents inspect <agent_uid>` |
| **`package_slug`** | `.agt`归档内`agent.toml`/`descriptor.pb`声明的包标识，**非全局唯一**（允许不同GitHub仓库重名或同slug并存） | 搜索与安装遇到同名或同slug歧义时严禁静默任选，须结合`OWNER/REPO`改用`agent_uid`精确定位 |
| **账号可见的运行时`agent_id`** | Aegyce OS运行时按当前登录账号授权视图呈现的智能体标识 | `/agents model`仍严格仅限当前账号有权使用的条目，未授权或存在歧义的目标一律不透出 |

解包后可按需复用各个模块：

- **`rules/AGENT.md`与`rules/conditional/*.md`**：直接作为外部AI工具的系统指令或项目规则。
- **`skills/<skill>/SKILL.md`**：可直接接入支持Markdown Skill的AI工具，同级`references/`与`assets/`一并生效。
- **`tools/<tool>/tool.toml`与脚本**：按`agent.toml`中`[runtime.python]`声明的次版本（官方包统一为`python3.12`）运行，输入命令行参数或JSON，输出结构化JSON。
- **`knowledge/`、`memory/schema.toml`与`mcp/mcp.toml`**：按宿主AI工具的能力映射为参考知识库、会话记忆字段或MCP服务配置。

> 注意：解包到Aegyce OS之外使用时，工作区沙箱、钩子拦截与本地脱敏等系统级防护需由宿主AI工具自行配置落实。
