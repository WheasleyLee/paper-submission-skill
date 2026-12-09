# 学术论文写作与投稿 · Paper Submission

**V0.1 · 种子试用版**

一份面向学术论文和研究提案的 Agent Skill。它从读者能否复述研究问题入手，检查方法与证据能支撑的结论，再针对写作、改稿和投稿计划提供下一步。适用于一般学术稿件，也提供机器人、VLA 和机制可解释性专项检查。

[阅读技能](skills/paper-submission/SKILL.md) · [查看审稿示例](examples/审稿示例.md) · [提交试用反馈](#试用反馈)

## 安装

### Codex 项目内安装

1. 下载或克隆本仓库。使用 GitHub 仓库页面的 **Code → Download ZIP** 也可以。
2. 把 `skills/paper-submission/` 整个目录复制到目标项目的 `.agents/skills/`。完成后应能找到 `.agents/skills/paper-submission/SKILL.md`。如果拿到的是单独的 `paper-submission-v0.1.zip` 安装包，解压后直接复制其中的 `paper-submission/`。
3. 在目标项目打开 Codex，使用 `$paper-submission`。若列表未刷新，重新打开 Codex。

项目内的安装只在该工作目录的 Skill 发现范围内生效。手动更新时，用新版本的完整技能目录替换旧版本。如有自定义规则，替换前先备份或合并。

## 使用

### 审查已有稿件

附上论文 PDF，或给出项目中的文件路径，并说明当前阶段和审核重点。

```text
用 $paper-submission 审查我附上的 Stage 1 Extended Abstract。
先用一句话复述研究问题，再按优先级列出最影响说服力的三点。
每点给出正文位置、证据缺口和最小可行修改，并提供一段可直接替换的英文。
把已完成的实验、初步结果和计划中的验证分开写。
```

### 从材料梳理论文提纲

```text
用 $paper-submission 根据我的研究笔记和实验结果整理一份论文提纲。
写出一个可检验的主问题、核心贡献及其证据、各章节要回答的问题。
标出哪些结论仍缺实验或引用。
```

### 制定投稿计划

```text
用 $paper-submission 制定这次投稿的倒排计划。
根据我提供的当届官方征稿页和当前进度核对篇幅、阶段和截止时区。
给出每个节点的交付物、负责人待确认项和冻结安排。
```

## 工作流程

| 阶段 | 主要产出 |
| --- | --- |
| 确认稿件和目标 | 稿件版本、投稿阶段、希望解决的问题和可以使用的材料 |
| 检查主线 | 一句话研究问题，标题、摘要、引言与主图的一致性 |
| 检查证据 | 关键主张及对应证据、适用范围、最需要补的验证 |
| 按任务交付 | 有定位的审稿意见、可替换文本、提纲或投稿倒排表 |
| 回读 | 核对实质修改涉及的章节和图表，标明仍需作者确认的信息 |

## 文件

```text
paper-submission-skill/
├── README.md
├── examples/
│   └── 审稿示例.md
└── skills/
    └── paper-submission/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── manuscript-review.md
            ├── mechanistic-evidence.md
            └── submission-checklist.md
```

`SKILL.md` 记录版本和主流程，参考文件按任务读取。`agents/openai.yaml` 提供 Codex 的展示名称与起始提示。完整审核需要能读取稿件的环境，核对当届要求时需要可访问的官方来源或作者提供的通知。

## 试用反馈

优先把在真实稿件上遇到的问题私下发给 Skill 维护者。请注明使用的版本、工具、稿件阶段，以及一条你认为最有用或最需要改的意见。若能提供脱敏的原句和期望修改，更容易复现。

```text
版本与工具：V0.1 / Codex
稿件阶段：
有帮助的一条及原因：
误判、遗漏或无法执行的一条：
希望它怎么判断或交付：
```

后续更新优先处理能复现的误判、重要遗漏和无法执行的建议。仓库的组织和使用说明参考 [expression_skill](https://github.com/IAIE-PhysicalAI/expression_skill/)。
