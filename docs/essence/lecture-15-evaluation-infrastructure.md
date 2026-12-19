---
title: "15 · LLM 裁判与评测基础设施"
description: "让评分标准可检查，用人工样本校准裁判，并报告重复试验的稳定性。"
pageClass: essence-page
outline: [2, 3]
---

# 15 · LLM 裁判与评测基础设施

<div class="essence-deck">
<p class="essence-deck__thesis">让评分标准可检查，用人工样本校准裁判，并报告重复试验的稳定性。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-15-evaluation-infrastructure">对应详细讲义</a></span></p>
</div>

## 先记住

- **组合三类评分器**。测试、模式匹配和状态查询适合有确定判据的任务。
- **拆开评分设计和裁判校准**。单点评分给出每个产物是否达标，成对比较侧重相对偏好。
- **区分至少一次成功与次次成功**。pass@k 关心多次试验中至少有一次成功，适合允许挑选候选结果的场景。

## 自测

同一代理多次处理同一个工单时，记录两种指标，比较「偶尔能找出好答案」和「交给用户可重复使用」的差距。

## 来源

[官方课件](https://web.stanford.edu/class/cs329z/slides/lecture15.pdf) · [课程录像](https://www.youtube.com/watch?v=J61-q-mk9y0)
