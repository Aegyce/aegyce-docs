# Aegyce Docs

[![简体中文（当前）](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-8C2F39?style=flat-square)](README.zh-CN.md) [![English (available)](https://img.shields.io/badge/English-555555?style=flat-square)](README.md)

**Aegyce Docs**是[Aegyce OS](https://aegyce.com)（`1.0`）的官方统一文档手册仓库，为在线文档门户[**docs.aegyce.com**](https://docs.aegyce.com)提供内容来源。

全部官方手册统一存放在本仓库中，采用**单仓库多分支（一分支一手册）**架构：`main`分支存放仓库说明与贡献指南，每本手册独占一个与其URL标识一致的独立分支。

## 已发布手册分支

| 分支 | 手册名称 | 在线阅读 | 内容范围 |
| --- | --- | --- | --- |
| [`user-manual`](https://github.com/Aegyce/aegyce-docs/tree/user-manual) | 使用手册 | [docs.aegyce.com/user-manual/](https://docs.aegyce.com/user-manual/) | 面向Aegyce OS日常使用者，涵盖需求处理流程、全部28条斜杠命令、命令行模式、按影响确认的安全边界与跨机协作。 |
| [`dev-manual`](https://github.com/Aegyce/aegyce-docs/tree/dev-manual) | 开发手册 | [docs.aegyce.com/dev-manual/](https://docs.aegyce.com/dev-manual/) | 面向智能体开发者与维护者，涵盖零证书`.agt`打包、`.agt`封装格式与内部结构、跨AI工具复用、多仓库工作区同步与开发者中心上架流程。 |

## 手册分支目录结构

每个手册分支将手册内容直接放在分支根目录，便于`docs.aegyce.com`自动解析并同步发布：

```text
<manual-branch>/
├── book.toml                 # 手册清单（slug、双语标题/简介、可见性与章节索引）
├── zh/
│   ├── 01-<chapter-slug>.md  # 简体中文章节（含YAML frontmatter）
│   └── ...
├── en/
│   ├── 01-<chapter-slug>.md  # 英文章节（含YAML frontmatter）
│   └── ...
├── assets/                   # 可选配图目录（正文中以./assets/<file>引用）
├── README.md                 # 当前手册分支英文简介
├── README.zh-CN.md           # 当前手册分支中文简介
├── LICENSE                   # 完整未修改的CC BY-NC 4.0许可协议
└── COMMERCIAL-LICENSE.md     # 商业授权说明
```

### `book.toml`格式说明

```toml
slug = "example-manual"
title_zh = "示例手册"
title_en = "Example Manual"
summary_zh = "面向使用者的中文简介。"
summary_en = "Concise English summary for readers."
visibility = "public"

[[chapters]]
slug = "getting-started"
num = "01"
order = 10
title_zh = "快速开始"
title_en = "Getting Started"
summary_zh = "章节简要说明。"
summary_en = "Concise chapter summary."
zh = "zh/01-getting-started.md"
en = "en/01-getting-started.md"
```

各章节Markdown文件顶部保留对应的YAML frontmatter（`title`、`summary`、`slug`、`num`、`order`），正文直接书写内容即可（无需重复添加一级标题，文档站点会自动渲染章节标题）。若正文引用`assets/`下的相对图片路径（如`![示意图](./assets/flow.png)`），同步时会自动导入并重写为站点资源地址。

## 修改与新增手册

### 更新已有手册

1. 切换到目标手册分支（例如`git checkout user-manual`）。
2. 编辑`zh/`与`en/`下对应的Markdown章节（如新增、调整顺序或重命名章节，请同步更新`book.toml`）。
3. 向对应手册分支提交Pull Request；合并后，通过[**Aegyce控制台**](https://console.aegyce.com)自动或手动同步至[**docs.aegyce.com**](https://docs.aegyce.com)。

### 新增一本手册

1. 以新手册URL标识（小写字母、数字和连字符）创建干净的独立分支：

   ```bash
   git checkout --orphan <manual-slug>
   git rm -rf .
   ```

2. 在分支根目录添加`book.toml`、`zh/01-*.md`、`en/01-*.md`、`README.md`、`README.zh-CN.md`、`LICENSE`与`COMMERCIAL-LICENSE.md`。
3. 将该分支推送到`Aegyce/aegyce-docs`。
4. 在[**Aegyce控制台（`https://console.aegyce.com/docs`）**](https://console.aegyce.com/docs)绑定并同步该分支，并在`main`分支的索引表中补充该手册入口。

## 相关入口

- 在线文档门户：[docs.aegyce.com](https://docs.aegyce.com)
- 开发者与管理控制台：[console.aegyce.com](https://console.aegyce.com)
- Aegyce能力市场：[marketplace.aegyce.com](https://marketplace.aegyce.com)
- 官方网站：[aegyce.com](https://aegyce.com)

## 许可协议

本仓库原创内容采用[CC BY-NC 4.0](LICENSE)许可协议。商业用途须另行取得[书面授权](COMMERCIAL-LICENSE.md)。
