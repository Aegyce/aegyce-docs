---
title: ".agt封装格式与内部结构"
summary: "全面解析.agt确定性ZIP64目录结构、agent.toml清单规范、META-INF校验模型与流式安全护栏。"
slug: "agt-format"
num: "02"
order: 20
---

`.agt`（`format_version = "agt/1"`）是Aegyce定义的自包含、字节级可复现ZIP归档格式。无论在Aegyce OS内部还是独立Linux/macOS开发机上，一个`.agt`单文件即可完整承载智能体的规则、技能、工具、知识库、记忆结构、MCP配置、二进制索引与数字签名。

## 1. 完整ZIP64目录结构

归档内仅允许相对路径（长度不超过255字节，禁止符号链接、硬链接、隐藏点文件与上级路径引用），文件权限仅限`0644`或`0755`。打包时所有业务文件按字典序排列在前，元数据目录`META-INF/`按字典序紧随其后：

```text
<agent>-1.0.agt (ZIP 2.0 / >=4GiB自动升级ZIP64，确定性排序)
├── agent.toml                  # 主清单：标识、两位版本号、源坐标、规则、Python运行时与权限
├── README.md                   # 智能体使用说明
├── LICENSE                     # 许可协议原文（官方原创包为CC BY-NC 4.0）
├── COMMERCIAL-LICENSE.md       # 可选商业授权说明
├── rules/
│   ├── AGENT.md                # 基础运行规则入口（[rules].entry）
│   └── conditional/*.md        # 按阶段、意图、Skill或路径条件加载的补充规则
├── skills/
│   └── <skill-id>/
│       ├── SKILL.md            # 带YAML frontmatter的Skill说明
│       ├── references/*        # 可选参考文档（md/yaml/json/txt/csv/tsv）
│       ├── scripts/*           # 可选Skill辅助脚本（.py/.sh）
│       └── assets/*            # 可选只读资源（svg/png/webp等）
├── tools/
│   └── <tool-id>/
│       ├── tool.toml           # 工具名称、描述、入参Schema、运行方式与权限声明
│       └── <entrypoint>        # 受控Python脚本或源码文件（.py/.sh/.c/.rs等）
├── knowledge/
│   ├── index.toml              # 知识库索引清单
│   └── *                       # 只读知识文档或SQLite离线知识库（.md/.json/.sqlite3等）
├── memory/
│   ├── schema.toml             # 结构化记忆定义（schema_version = "aegyce-memory/1"）
│   └── shared/<id>.toml        # 可选脱敏共享记忆条目
├── mcp/
│   ├── mcp.toml                # 可选MCP服务声明（传输方式、命令参数与环境变量引用）
│   └── servers/*               # 可选本地MCP服务脚本
├── hooks/                      # 可选生命周期钩子（pre_task/post_tool/pre_finish）
├── scripts/                    # 共享辅助脚本与依赖清单（requirements*.txt等）
├── assets/
│   └── icon.svg                # 智能体图标与其他只读视觉资源
└── META-INF/                   # 完整性清单、编译索引与数字签名区
    ├── descriptor.pb           # 由.toml配置确定性编译的Protobuf索引（ZIP Store无压缩）
    ├── manifest.json           # 规范化JSON清单（tree_sha256、descriptor_sha256与逐文件哈希）
    ├── signature.cms           # 可选：针对manifest.json的分离式RFC 5652 CMS Ed25519签名
    ├── signer.der              # 可选：签名者叶子X.509 DER证书
    └── chain/01.der..08.der    # 可选：中间CA证书链（最多8级）
```

> 打包与校验会主动拦截`venv`、`site-packages`、`__pycache__`、`node_modules`、`session`/`sessions`、`private`、`user-memory`等本地运行或依赖残留目录，同时拒绝预编译原生二进制（ELF/PE/Mach-O、`.so`/`.dll`/`.dylib`/`.pyc`等）与任何私钥文件或密钥片段。

## 2. `agent.toml`清单、两位版本号与Python约束

`agent.toml`采用严格字段校验（拒绝未知字段），声明智能体身份、运行依赖与权限边界：

```toml
schema_version = "aegyce-agent/1"
agent_id = "my-agent"
version = "1.0"
display_name = "My Agent"
summary = "Focused diagnostic and automation agent."
icon = "assets/icon.svg"
kind = "domain"                     # 开发者提交固定为domain；general/collaboration仅官方内置
knowledge = "knowledge/index.toml"
memory = "memory/schema.toml"
skills = ["starter"]
# 归档超过0.5GiB（512MiB）时建议在包内同步声明大体积说明：
# large_package_reason = "Bundles an offline reference SQLite corpus (680 MiB)."

[source]
namespace = "acme"                  # 小写字母/数字/连字符；system为系统保留名
name = "my-agent"
architecture = "aegyce-agent-v1"

[routing]
domains = ["diagnostics"]
intents = ["my-agent-workflow"]
keywords = ["diagnostics"]
scope = ["my-agent"]
excludes = []

[rules]
entry = "rules/AGENT.md"

[runtime.python]
version = "3.12"                    # 受控次版本：3.11 | 3.12（默认）| 3.13 | 3.14

[permissions]
capabilities = ["knowledge.read", "memory.read"]
```

- **开发者智能体固定为领域专家（`kind = "domain"`）**：开发者提交至能力市场的智能体必须在归档内`agent.toml`真实声明`kind = "domain"`（平台入库时按包内清单原样解析，绝不静默改写）。`general`（Aesy）与`collaboration`（Aeco）仅保留给官方内置系统智能体，开发者提交、自动化预检或审核阶段发现非`domain`类型将直接拒收。
- **严格两位版本号（`X.Y`）**：`version`必须采用两位格式（如`1.0`，可按需附`-prerelease`或`+build`后缀），**直接拒绝三位版本号（如`1.0.0`）且不设兼容回退**。
- **受控Python次版本与Shebang规则**：Aegyce OS 1.0内置受控Python `3.11`、`3.12`（默认推荐）、`3.13`与`3.14`。包内所有`.py`脚本要么**省略shebang**（由受控解释器以`-I`隔离参数拉起），要么显式声明与`[runtime.python].version`一致的次版本shebang（例如`#!/usr/bin/env python3.12`）；裸写`#!/usr/bin/env python`或`#!/usr/bin/env python3`会在打包和校验阶段被直接拒绝。

## 3. `META-INF/`完整性与验签模型

`META-INF/`将「快速读取」「全量防篡改」与「来源认证」拆分为清晰的三层：

1. **`META-INF/descriptor.pb`（编译态快速索引）**：打包时将`agent.toml`及包内各`tool.toml`、`knowledge/index.toml`、`memory/schema.toml`、`mcp/mcp.toml`与`hooks`确定性编译为Protobuf二进制文件，并以**ZIP Store（无压缩）**存储。这样`agt inspect`和Aegyce OS无需解压整个归档、也无需执行任何脚本即可瞬时读取全部元信息。校验时`agt verify`会重新编译包内`.toml`配置并逐字节比对，确保`descriptor.pb`与源码完全一致。
2. **`META-INF/manifest.json`（全文件完整性清单）**：以规范化紧凑JSON记录`format_version`、`source`、`agent_source_id`、`version`、`descriptor_sha256`、聚合目录哈希`tree_sha256`（串联每个文件的路径、权限位、字节长度与SHA-256），以及每一个业务文件的独立SHA-256摘要。改动包内任意一个字节都会立即导致校验失败。
3. **`META-INF/signature.cms`、`signer.der`与`chain/*.der`（分离式签名与信任链）**：签名使用纯Rust实现的RFC 5652 CMS Ed25519（对规范化`manifest.json`计算SHA-512摘要并签名），随包携带签名者叶子X.509 DER证书与最多8级中间CA证书链。离线验签时依次核对签名、完整证书链（`trust/publishers.pem`）、吊销列表（`trust/revocations.pem`）与发布者策略（`trust/policy.json`）。

## 4. 无硬上限ZIP64流式打包与安全护栏

`.agt`面向从小巧脚本包到携带离线知识库或模型资源的超大型智能体统一设计：

- **不设人为体积上限（自动ZIP64）**：单条目与偏移量小于`4GiB`时输出严格规范的ZIP 2.0归档；任意条目或偏移量达到`4GiB`时自动切换为标准ZIP64扩展记录，同时限定归档总条目数不超过`2048`个。
- **超`0.5GiB`大体积风险披露**：当`.agt`归档体积严格超过`0.5GiB`（`512MiB` / `536,870,912`字节）时，`agt inspect`、`agt verify`、`agt install`及市场页面均会醒目提示超大型安装包风险与实际体积，并要求提供清晰的`large_package_reason`说明大体积内容的来源与用途。
- **解压体积异常膨胀拦截（100倍上限）**：单文件解压后超过`1MiB`时，拦截体积膨胀超过`100`倍（`uncompressed > compressed * 100`）的异常条目，防止解包撑爆磁盘与内存，同时避免极小文本误报。
- **恒定内存流式处理**：打包、全文件完整性校验、签名与解包均按`64KiB`分块流式读写磁盘，无需把数百MiB乃至数GiB的归档一次性载入内存（内置内存缓存严格限制在`64MiB`以内，大包自动旁路直读）。

## 5. 常用查看、校验与解包命令

```bash
# 零解压瞬时查看元信息、技能、工具、Python版本与签名状态（支持--json）
agt inspect my-agent-1.0.agt
agt inspect --json my-agent-1.0.agt

# 恒定内存离线校验：全文件SHA-256、descriptor.pb一致性与全部安全护栏
agt verify my-agent-1.0.agt

# 指定公开信任目录执行完整签名链、吊销列表与命名空间校验
agt verify --trust-dir ./trust my-agent-1.0.agt

# 安全解包到空目录（拒绝路径穿越与符号链接；可附--verify-trust-dir先验签再解包）
agt unpack my-agent-1.0.agt --output ./unpacked-agent
agt unpack my-agent-1.0.agt --output ./unpacked-agent --verify-trust-dir ./trust
```
