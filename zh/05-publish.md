---
title: "提交上架与发布管理"
summary: "从本地打包、发布GitHub Release到在开发者中心提交审核上架，以及版本更新与申请下架说明。"
slug: "publish"
num: "05"
order: 50
---

将智能体上架到Aegyce能力市场全程**无需自备证书**，只需完成四个清晰步骤：

## 1. 本地打包并完成自检

使用`agt`打包并验证完整性与摘要。请确认包内`agent.toml`真实声明`kind = "domain"`（领域专家）——`general`（Aesy）与`collaboration`（Aeco）仅保留给官方内置系统智能体，平台不会在入库时改写类型，非`domain`包会在提交、预检与审核阶段直接被拒收；若归档体积超过`0.5GiB`（`512MiB`），请提前准备好清晰的大体积内容说明（建议同步写入`agent.toml`的`large_package_reason`）：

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

开发者中心提交表单**不设智能体类型选择项**——开发者提交上架的智能体统一为**领域专家（`domain`）**，`general`（Aesy）与`collaboration`（Aeco）仅保留给官方内置系统智能体。提交前请先在[个人资料页（`/profile`）](https://console.aegyce.com/profile)绑定个人GitHub账号（仅允许发布本人GitHub名下的公开开源仓库）。提交后，平台会实时核验仓库公开状态与归属，并以恒定内存流式拉取`.agt`归档，按归一化GitHub仓库地址计算确定性哈希主键`agent_uid`（SHA-256前16位小写hex，全局唯一），自动提取包内非唯一标识`package_slug`、两位版本号、发布者命名空间、Python版本、精确体积与`SHA-256`，并执行自动化安全预检（核验包内`agent.toml`与`descriptor.pb`真实声明`kind = "domain"`，绝不在入库时自动改写，非`domain`提交将直接驳回）。

## 4. 管理员审核、官方签发与上线

管理员核验预检结果、权限声明与内容合规性并批准后，由官方受保护签名环境签发正式签名包并同步发布至[**Aegyce能力市场（`https://marketplace.aegyce.com`）**](https://marketplace.aegyce.com)与`catalog.json`。上架后，用户可通过`agt install <agent_uid>`或Aegyce OS终端的`/agents`自动离线验签安装；对带可信目录身份的已装条目可执行`/agents inspect <agent_uid>`，而`/agents model`仍严格限定为当前登录账号授权视图下的运行时`agent_id`（未授权或歧义目标一律不透出）。由于开发者上架智能体统一为领域专家（`domain`），市场与开发者中心均不设类型筛选，仅提供关键词、标签与来源/状态筛选；官方内置的`Aesy`（`general`）与`Aeco`（`collaboration`）仍正常展示各自的系统角色。

> 未上架或本地调试阶段的`.agt`包同样可直接导入Aegyce OS测试，系统会明确提示未认证并由本机管理员确认后准入。

## 标识规则、版本更新与下架管理

- **区分`agent_uid`、`package_slug`与运行时`agent_id`**：`agent_uid`由归一化GitHub仓库URL的SHA-256前16位小写hex确定生成，是市场、`agt search`/`install`/`remove`与`/agents inspect <agent_uid>`的全局唯一主键；`package_slug`源自`.agt`内`agent.toml`/`descriptor.pb`，允许不同仓库重名或同slug并存（遇歧义时不静默任选）；Aegyce OS内按账号授权呈现的运行时`agent_id`用于本账号可见条目与`/agents model`授权边界。
- **同仓库更新**：从**同一GitHub开源仓库**提交新版本时，确定性仓库哈希主键`agent_uid`不变，审核通过后自动复用更新原有上架记录（保留排序与历史，此前已下架的记录也可借此恢复上架）。
- **不同仓库独立上架**：不同GitHub仓库自动对应不同`agent_uid`并独立上架，无需修改包内`package_slug`，完全允许不同智能体展示名或`package_slug`重名，也不限制`.agt`安装包文件名。
- **随时申请下架**：在开发者中心「我发布的智能体」列表中可随时发起下架申请；管理员确认后，智能体将转为隐藏状态并从公开市场和`catalog.json`移除，同时保留历史记录。
