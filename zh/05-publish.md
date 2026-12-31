---
title: "提交上架与发布管理"
summary: "从本地打包、发布GitHub Release到在开发者中心提交审核上架，以及版本更新与申请下架说明。"
slug: "publish"
num: "05"
order: 50
---

将智能体上架到Aegyce能力市场全程**无需自备证书**，只需完成四个清晰步骤：

## 1. 本地打包并完成自检

使用`agt`打包并验证完整性与摘要（开发者提交为领域专家，`agent.toml`保持默认`kind = "domain"`，`Aesy`与`Aeco`为官方内置）。若归档体积超过`0.5GiB`（`512MiB`），请提前准备好清晰的大体积内容说明（建议同步写入`agent.toml`的`large_package_reason`）：

```bash
agt pack ./my-agent --output my-agent-1.0.agt
agt verify my-agent-1.0.agt
sha256sum my-agent-1.0.agt > my-agent-1.0.agt.sha256
```

## 2. 发布GitHub Release

在你的智能体代码仓库创建与`agent.toml`两位版本号一致的GitHub Release（例如`v1.0`），将`my-agent-1.0.agt`与`my-agent-1.0.agt.sha256`作为Release资产上传。公开市场的原创非商业内容统一遵循**CC BY-NC 4.0**许可协议。

## 3. 在开发者中心提交上架

访问[**开发者中心（`https://console.aegyce.com/submit`）**](https://console.aegyce.com/submit)并登录，填写：

- **GitHub Release链接**（支持Release页面地址`.../releases/tag/v1.0`或直接`.agt`资产链接）；
- **中文简介**（必填）以及可选英文简介、展示名称与标签；
- **超大型安装包原因说明**（仅归档大于`0.5GiB`时必填）。

提交前请先在[个人资料页（`/profile`）](https://console.aegyce.com/profile)绑定个人GitHub账号（仅允许发布本人GitHub名下的公开开源仓库）。提交后，平台会实时核验仓库公开状态与归属，并以恒定内存流式拉取`.agt`归档，按归一化GitHub仓库地址计算确定性哈希主键`agent_uid`（SHA-256前16位小写hex，全局唯一），自动提取包内非唯一标识`package_slug`、两位版本号、发布者命名空间、Python版本、精确体积与`SHA-256`，并执行自动化安全预检（含校验`agent.toml`与`descriptor.pb`中的`kind = "domain"`）。

## 4. 管理员审核、官方签发与上线

管理员核验预检结果、权限声明与内容合规性并批准后，官方会在受保护的环境中签发正式签名包并同步发布至[Aegyce智能体市场](https://marketplace.aegyce.com)与`catalog.json`。

向用户提供安装命令时，按`发布者命名空间@包标识`填写，例如`agt install aegyce@app-compat`。要指定版本，在命令末尾加上`-v 1.0`或`--pkg-version 1.0`。

用户也可以通过Aegyce OS终端的`/agents`安装。两种方式都会在本地验签。对已安装且来源能与可信目录对应的智能体，可用`/agents inspect <agent_uid>`查看详情。`/agents model`只显示当前账号有权使用且能唯一定位智能体的运行时`agent_id`。

> 从认证仓库下载的签名包可在本地直接安装，详见[文件安装](https://docs.aegyce.com/dev-manual/interop?lang=zh)。本地调试未认证的包时，Aegyce OS会要求管理员确认。

## 标识规则、版本更新与下架管理

- **发布者**由包内命名空间、签名和认证策略共同确定。原生智能体由Aegyce签发。通过官方认证的非官方智能体标为第三方认证，其他包标为未认证。智能体的职责与来源分开显示。
- **同名规则**适用于同一发布者的全部仓库，名称和包标识都不能重复。不同发布者可以同名。展示名后的发布者后缀由系统添加。
- **更新**沿用源码仓库对应的`agent_uid`。同版重新签发时使用独立Release标签，已发布的文件保持原样。用户明确安装后，系统核验来源和签名，切换后续任务使用的内容。运行中的任务继续使用原内容。
- **随时申请下架**：在开发者中心「我发布的智能体」列表中可随时发起下架申请；管理员确认后，智能体将转为隐藏状态并从公开市场和`catalog.json`移除，同时保留历史记录。
