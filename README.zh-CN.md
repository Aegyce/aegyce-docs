# Aegyce OS开发手册（1.0）

[![简体中文（当前）](https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-8C2F39?style=flat-square)](README.zh-CN.md) [![English (available)](https://img.shields.io/badge/English-555555?style=flat-square)](README.md)

本分支（`dev-manual`）存放**Aegyce OS 1.0开发手册**的官方双语文档源文件，在线发布于[**docs.aegyce.com/dev-manual/**](https://docs.aegyce.com/dev-manual/)。仓库目录规范与新增手册流程请参阅[`main`](https://github.com/Aegyce/aegyce-docs/tree/main)分支。

> 面向智能体开发者与维护者，涵盖零证书.agt打包、.agt封装格式与内部结构、跨AI工具复用、多仓库工作区同步，以及通过开发者中心提交上架的完整流程。

## 章节目录

| 编号 | 章节 | 标识 | 简介 |
| --- | --- | --- | --- |
| `01` | [编写与打包.agt智能体](zh/01-agt-pack.md) | `agt-pack` | 无需自备证书，使用agt命令行工具完成初始化、打包与离线完整性校验。 |
| `02` | [.agt封装格式与内部结构](zh/02-agt-format.md) | `agt-format` | 全面解析.agt确定性ZIP64目录结构、agent.toml清单规范、META-INF校验模型与流式安全护栏。 |
| `03` | [跨AI工具复用.agt](zh/03-interop.md) | `interop` | 在独立Linux/macOS开发机上安装、校验并解包.agt文件，将技能和Python 3.12工具复用到其他AI工具。 |
| `04` | [拉取多仓库工作区](zh/04-manifest.md) | `manifest` | 使用repo工具同步Aegyce/manifest，一次性拉取公开工具链、市场目录与参考智能体仓库。 |
| `05` | [提交上架与发布管理](zh/05-publish.md) | `publish` | 从本地打包、发布GitHub Release到在开发者中心提交审核上架，以及版本更新与申请下架说明。 |

## 目录说明

- [`book.toml`](book.toml)：手册元信息与有序章节清单。
- `zh/`：简体中文章节Markdown源文件。
- `en/`：英文章节Markdown源文件。

## 许可协议

本仓库原创内容采用[CC BY-NC 4.0](LICENSE)许可协议。商业用途须另行取得[书面授权](COMMERCIAL-LICENSE.md)。
