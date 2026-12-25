---
title: "12 · 数据选择与质量"
description: "先判断任务是否值得训练，再判断哪条轨迹值得模仿。"
pageClass: essence-page
outline: [2, 3]
---

# 12 · 数据选择与质量

<div class="essence-deck">
<p class="essence-deck__thesis">先判断任务是否值得训练，再判断哪条轨迹值得模仿。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-12-data-quality">对应详细讲义</a></span></p>
</div>

## 先记住

- **选择模型还有提升空间的任务**。通过多个独立尝试估计任务成功率，区分已经稳定解决、偶尔能解和当前完全无解的任务。
- **沿验证范围筛选轨迹**。验证终态只说明拿到了认可的结果。
- **比较规模和质量**。对照课件中的 AgentRefine 与 SWE-smith，一个关注反思和恢复轨迹，另一个从软件环境生成可验证任务。

## 自测

一个测试环境中所有 Agent 都失败时，先用参考解验证环境和评分器，再决定是否把它当作高难训练样本。

## 来源

[官方课件](https://web.stanford.edu/class/cs329z/slides/lecture12.pdf) · [课程录像](https://www.youtube.com/watch?v=y2cwbmOy12U)
