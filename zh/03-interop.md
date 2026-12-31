---
title: "跨AI工具复用.agt"
summary: "在独立Linux/macOS开发机上安装、校验并解包.agt文件，将技能和Python 3.12工具复用到其他AI工具。"
slug: "interop"
num: "03"
order: 30
---

## 安装智能体

可从[agt发布页](https://github.com/Aegyce/agt/releases/latest)获取适用于Linux x86_64、Linux aarch64和macOS aarch64的命令行工具。用`发布者@包标识`查找智能体，核对源码仓库后再安装。以Aegyce发布的AppCompat为例

```bash
agt search aegyce@app-compat
agt install aegyce@app-compat
agt list
```

agt默认按优先级查找软件源，安装首个匹配源中的最新版本。要安装1.0版，运行`agt install aegyce@app-compat -v 1.0`。`-v 1.0`也可写作`--pkg-version 1.0`。

也可以从认证仓库的Release页面下载签名包，复制到目标机器后直接安装。以AppCompat为例

```bash
agt verify ./app-compat-1.0.agt --json
agt install ./app-compat-1.0.agt
```

安装时会校验包内清单、签名和发布者。改名或跨机复制不会改变身份。离线校验只能使用本机已有的认证与吊销信息。可用`--trust-dir`指定独立可信渠道取得的最新[验签资料](https://github.com/Aegyce/aegyce-marketplace/tree/main/trust)。安装认证包无需`--allow-unsigned`。

`AppCompat @aegyce`是Aegyce签发的原生领域专家，随Aegyce OS内置。通过官方认证的其他发布者显示为“第三方认证”，其余包显示为“未认证”。独立安装时，已登记的来源按源码仓库隔离，例如`agents/github/aegyce/agent-app-compat/1-0/<归档摘要>/`。没有登记仓库时使用来源ID。

## 在其他工具中复用内容

若只需要查看或复用已通过校验的文件，可直接检查并解包。

```bash
agt inspect ./app-compat-1.0.agt
agt unpack ./app-compat-1.0.agt --output ./app-compat-bundle
```

## 区分三类智能体标识

| 标识 | 含义与唯一性 | 适用命令与边界 |
| :--- | :--- | :--- |
| **`agent_uid`** | 市场对归一化GitHub仓库URL（含`source_repository`优先规则）取SHA-256前16位小写hex生成的**全局唯一主键**（如Aesy为`e217771542f685d3`） | 用于`agt search`、`agt install <agent_uid>`、`agt remove <agent_uid>`，以及Aegyce OS终端对带可信目录身份的已装条目执行`/agents inspect <agent_uid>` |
| **`package_slug`** | 包内`agent.toml`和`descriptor.pb`声明的标识。同一发布者在不同仓库不得重名 | 多个发布者使用相同包标识时，即使指定版本也要写明发布者 |
| **账号可见的运行时`agent_id`** | Aegyce OS运行时按当前登录账号授权视图呈现的智能体标识 | `/agents model`仍严格仅限当前账号有权使用的条目，未授权或存在歧义的目标一律不透出 |

解包后可按需复用各个模块：

- **`rules/AGENT.md`与`rules/conditional/*.md`**：直接作为外部AI工具的系统指令或项目规则。
- **`skills/<skill>/SKILL.md`**：可直接接入支持Markdown Skill的AI工具，同级`references/`与`assets/`一并生效。
- **`tools/<tool>/tool.toml`与脚本**：按`agent.toml`中`[runtime.python]`声明的次版本（官方包统一为`python3.12`）运行，输入命令行参数或JSON，输出结构化JSON。
- **`knowledge/`、`memory/schema.toml`与`mcp/mcp.toml`**：按宿主AI工具的能力映射为参考知识库、会话记忆字段或MCP服务配置。

> 注意：解包到Aegyce OS之外使用时，工作区沙箱、钩子拦截与本地脱敏等系统级防护需由宿主AI工具自行配置落实。
