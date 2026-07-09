# 对抗式自审 · 3-critic(quality bonus,可降级)

> 产出 spec / 手册 / 图后,派**看不到抓取过程的新上下文** subagent 做对抗审查——本轮在 奢侈品腕表站 上跑过,抓出真错(缩放方向反了、canvas 定位、字体身份当实测等)。**subagent 不可用就跳过并明说**,不是硬门。

## 派三个 critic(并行)

给每个 critic:待审的 spec/手册/图路径 + 一份**实测硬数据摘要(真值基准)**。要求务实、对抗、别客套,按 schema 输出 `{verdict, issues[{severity,section,problem,fix,needsLiveVerify,verifyJs}], missing[]}`。

| critic | 审什么 |
|---|---|
| **准确性** | 逐条把 spec/手册里的数字(scrollTop/视差系数/缩放/尺寸/颜色/字体规格)与真值核对;夸大、或真值无支撑、或把 `inferred` 标成 `measured` 的,列 issue。给出可回浏览器实测的 IIFE。 |
| **完整性** | 对照需求(动效 timeline 够不够全、素材位置全不全、three.js/canvas 该轻的轻了没、"同图缩放≠两张图"讲清没);列欠覆盖。 |
| **可复用性** | 设想别人只拿这份 spec/手册去复刻:配方能否落地?缺 Lenis↔ScrollTrigger 接线、视差系数→tween 换算、代码骨架、坑提示会让人卡住? |

## 消费 critic 结果

- `needsLiveVerify:true` 的项:**回浏览器跑它给的 IIFE 实测确认**,再改。
- 高危(数值错/自相矛盾/把估当实测):必改。
- 改完可选二次审(最多 3 轮)。
- **降级**:subagent 不可用 → 跳过,并在产物里注一句「未过对抗自审,置信度自评」。

## 编排态(SPAWNED)

被 workflow/agent 无人值守调用时:自审照跑(它本就是子 agent 友好),但**不弹 AskUserQuestion**,结论直接进完成报告。
