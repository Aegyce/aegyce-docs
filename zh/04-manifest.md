---
title: "拉取多仓库工作区"
summary: "使用repo工具同步Aegyce/manifest，一次性拉取公开工具链、市场目录与参考智能体仓库。"
slug: "manifest"
num: "04"
order: 40
---

通过`repo`工具订阅`Aegyce/manifest`，可以一次性拉取`agt`工具、能力市场目录与官方参考智能体等公开仓库，便于对照示例结构编写和验证自己的智能体：

```bash
mkdir aegyce-ws && cd aegyce-ws
repo init -u https://github.com/Aegyce/manifest.git
repo sync
```

同步完成后即可在本地直接参考官方智能体的`agent.toml`、Skill目录、工具脚本与测试组织方式。
