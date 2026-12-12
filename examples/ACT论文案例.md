# 用 ACT 论文练习审稿和写提纲

材料取自 Zhao 等人于 2023 年公开的 [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware（arXiv v1）](https://arxiv.org/abs/2304.13705v1)。页码按 PDF 顺序计。以下意见和提纲是根据公开版本写出的示范，实验数字可逐项回查。

## 审查已有稿件

打开[第 8 页表 I、表 II](https://arxiv.org/pdf/2304.13705v1#page=8)，再看第 9 页 V-C。把 PDF 附到对话中，输入下面这段话。

```text
用 $paper-submission 只检查第 8 页表 I、表 II 和第 9 页 V-C 的实机任务数量。
指出最值得改的一处问题，给出核对过程和所有需要同步修改的英文句子。
```

### 示例输出

**表 II 的表注和 V-C 的正文都少算了一项任务。** 第 8 页 V-B 说明共有 6 项实机任务。表 I 已列出 Slide Ziploc 和 Slot Battery，另两项标有 sim，属于仿真任务。余下 4 项可以在表 II 和下一页正文逐一配对。

| 表 II 任务 | ACT 最后一步 | 成功率 |
| --- | --- | ---: |
| Open Cup | Open Lid | 84% |
| Thread Velcro | Insert | 20% |
| Prep Tape | Hang | 64% |
| Put On Shoe | Secure | 92% |

第 8 页表 II 表注中搜索 `remaining 3`，将第一句替换为下句，保留后面的基线说明。

> Final and intermediate success rates (%) for the four remaining real-world tasks.

第 9 页 V-C 中搜索 `3 remaining`，将该句同步替换为下句。

> Table II reports results for the other four real-world tasks.

复核时，表 I 的 2 项实机任务加上表 II 的 4 项应与 V-B 的 6 项一致。两处修改只涉及任务计数。

## 从材料梳理论文提纲

以下输入由公开论文的表 I、表 II 和[第 9 页 VI-A](https://arxiv.org/pdf/2304.13705v1#page=9) 整理而成。可以直接复制整段试用。

```text
用 $paper-submission 把以下记录整理成一句研究问题和五节提纲。
每节写清要回答的问题、证据位置和结论边界。最后给一句英文结果句。

平台与方法：ALOHA 双臂平台，ACT 一次预测一段动作。
表 I：实机 Slide Ziploc、Slot Battery 的 ACT 最终成功率分别为 88%、96%，
四个基线在这两项的最终成功率均为 0%。实机每项使用 1 个随机种子，评估 25 次。
表 II：ACT 在 Open Cup、Thread Velcro、Prep Tape、Put On Shoe 的最终成功率
依次为 84%、20%、64%、92%。这张表只与 BeT 比较。Thread Velcro 的三个阶段为 92%、40%、20%。
V-C：作者观察到夹爪过早闭合而错过带尾，以及穿入时未对准环口。
VI-A：关闭时间集成后，两项仿真任务各用两类示范数据，四种设置的平均成功率
在动作块长度 k=1 时为 1%，k=100 时为 44%，继续增大 k 后略降。
```

### 示例输出

**研究问题**　在低成本双臂平台上，ACT 相对基线能提高哪些精细操作的完成率，哪些操作仍容易失败？

| 章节 | 读者需要回答的问题 | 证据和写法 |
| --- | --- | --- |
| 引言 | 为什么要跟踪任务的最后一步？ | 用穿魔术贴引入。92% 的试验能抬起物体，只有 20% 完成穿入。 |
| 方法 | 动作块改变了什么？ | 说明单步预测与成段预测的区别，解释如何用长度 k 检验这项设计。 |
| 实机结果 | 相对哪些方法、在哪些任务上有提升？ | 表 I 报告两项任务与四个基线的比较。表 II 的另外四项只比较 BeT。分别报告各任务终点。 |
| 消融 | 成段预测的贡献有多大？ | VI-A 中四种仿真设置的平均成功率提高 43 个百分点。实机上该组件的独立贡献还需匹配条件的消融。 |
| 局限与讨论 | 哪一步最值得继续研究？ | 表 II 中从抬起到抓取下降 52 个百分点。V-C 报告夹爪过早闭合。要判断提高视觉对比度能否改善抓取，还需控制其他条件进行验证。 |

**可用于结果段的英文句子**

> ACT completed 96% of battery insertion trials and 20% of Velcro threading trials. In the latter task, 92% of trials reached the lifting stage, but only 40% reached the grasping stage.

**复核要点**　三个阶段的百分比都以全部试验为分母。抓取阶段的 40% 已包含前一步的损失，不能再与 92% 相乘。
