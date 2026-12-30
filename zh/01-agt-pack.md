---
title: "编写与打包.agt智能体"
summary: "无需自备证书，使用agt命令行工具完成初始化、打包与离线完整性校验。"
slug: "agt-pack"
num: "01"
order: 10
---

开发、测试和提交智能体均**无需自备或管理证书**。使用独立的`agt`命令行工具，即可快速初始化符合Aegyce 1.0两位版本规范与Python 3.12运行时声明的源码目录，并打包成可复现的`.agt`文件：

```bash
agt init ./my-agent --name my-agent --namespace acme --python 3.12
agt pack ./my-agent --output my-agent-1.0.agt
agt inspect my-agent-1.0.agt
agt verify my-agent-1.0.agt
sha256sum my-agent-1.0.agt > my-agent-1.0.agt.sha256
```

- `agt init`会生成规范的`agent.toml`（默认`kind = "domain"`领域专家）、`rules/AGENT.md`、`skills/starter/SKILL.md`、`knowledge/index.toml`、`memory/schema.toml`、`assets/icon.svg`、`README.md`与许可文件。开发者提交上架的智能体须保持`kind = "domain"`，`general`（Aesy）与`collaboration`（Aeco）仅保留给官方内置系统智能体。
- `agt pack`会自动校验两位版本号（`X.Y`）、Python显式次版本shebang、目录权限与安全规则，编译`META-INF/descriptor.pb`，并以恒定内存流式生成确定性`.agt`归档。
- `agt verify`在不指定`--trust-dir`时即可离线核验全部文件哈希、`descriptor.pb`一致性与安全策略；如需本地联调签名流程，可按需使用测试证书执行：

```bash
agt sign my-agent-1.0.agt --cert publisher.pem --key publisher.key
agt verify --trust-dir ./trust my-agent-1.0.agt
```
