---
title: "提交上架与发布管理"
summary: "从本地打包、发布GitHub Release到在开发者中心提交审核上架，以及版本更新与申请下架说明。"
slug: "publish"
num: "05"
order: 50
---

将智能体上架到Aegyce能力市场全程**无需自备证书**，只需完成四个清晰步骤：

## 1. 本地打包并完成自检

使用`agt`打包并验证完整性与摘要；若归档体积超过`0.5GiB`（`512MiB`），请提前准备好清晰的大体积内容说明（建议同步写入`agent.toml`的`large_package_reason`）：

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

提交后，平台会以恒定内存流式拉取`.agt`归档，自动提取`agent_id`、两位版本号、发布者命名空间、Python版本、精确体积与`SHA-256`，并执行自动化安全预检。

## 4. 管理员审核、官方签发与上线

管理员核验预检结果、权限声明与内容合规性并批准后，由官方受保护签名环境签发正式签名包并同步发布至[**Aegyce能力市场（`https://marketplace.aegyce.com`）**](https://marketplace.aegyce.com)与`catalog.json`。上架后，用户可通过`agt install`或Aegyce OS终端的`/agents`自动离线验签安装。

> 未上架或本地调试阶段的`.agt`包同样可直接导入Aegyce OS测试，系统会明确提示未认证并由本机管理员确认后准入。

## 版本更新与下架管理

- **同仓库更新**：同一开发者从**同一代码仓库**提交新版本时，审核通过后自动复用原有智能体上架记录（此前已下架的记录也可借此恢复上架）。
- **更换代码仓库**：如果智能体迁移到了新的代码仓库，不能复用原记录，须修改包内`agent_id`作为新智能体重新提交上架。
- **随时申请下架**：在开发者中心「我发布的智能体」列表中可随时发起下架申请；管理员确认后，智能体将转为隐藏状态并从公开市场和`catalog.json`移除，同时保留历史记录。
