# meetingtime

> 模拟一个 12 人公司核心团队 + 理性反对者的产品圆桌会议。多轮、多维度辩论你的产品创意，每轮和你对齐，最终产出可执行的需求。

一个 Claude Code 插件（marketplace）。把一个模糊的产品想法，经过一场结构化的多角色辩论，变成一份干净的**项目需求描述**，直接喂给 [Superpowers](https://github.com/obra/superpowers) 的 `/brainstorm` 继续细化与落地。

## 它做什么

- **12 人阵容**：主持人/CPO（Claude 本人）、CEO、PM、技术架构、UX 设计、市场增长、商业财务、数据分析、运营客户成功、法务合规、QA 质量，外加一位**理性反对者**（魔鬼代言人）。
- **每轮全员发言**，互相质疑；反对者每轮集中反驳浮现的共识。
- **每轮停下来与你对齐**：共识 / 未决分歧 / 需你拍板。
- **两种模式**：A 编排器并行派发（默认、稳）；B 原生 Agent Teams 真对话（进阶）。
- **完全自包含**：内置 **126 个专家提示词**（vendored from wshobson/agents），可按产品领域给任何角色升级路由，无需另装任何市场。

## 两份产出

1. `proceedings.html` —— 议论纲领，给你浏览器里看全程辩论。
2. `requirements.md` —— **纯产品需求、无技术细节**，喂给 `/brainstorm`。技术细节留到执行层设计。

## 安装

```
/plugin marketplace add TonyLu6/meetingtime
/plugin install meetingtime
```

重启 / 新开会话后即可使用：

```
/meetingtime
```

然后给一句话创意、选模式 A/B，跟着每轮辩论与对齐走即可。产出写到 `./.meetingtime/<主题>/`。

## 完整链路

```
/meetingtime（多角色辩论 → 需求）
   → /brainstorm（Superpowers 细化）
   → /writing-plans 或 /gsd:new-project（技术细节 + 计划）
   → 执行
```

## 许可

- 编排逻辑（`skills/meetingtime/SKILL.md`、HTML 模板）：MIT © TonyLu6
- `assets/experts/` 内 126 个专家提示词：MIT © Seth Hobson，来自 [wshobson/agents](https://github.com/wshobson/agents)。详见 `plugins/meetingtime/NOTICE.md`。
