---
title: "11 · Agent 数据从哪里来"
description: "数据应覆盖任务、环境、轨迹和反馈，并在采集前确定它将用于训练还是评测。"
pageClass: essence-page
outline: [2, 3]
---

# 11 · Agent 数据从哪里来

<div class="essence-deck">
<p class="essence-deck__thesis">数据应覆盖任务、环境、轨迹和反馈，并在采集前确定它将用于训练还是评测。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-11-agent-data">对应详细讲义</a></span></p>
</div>

## 先记住

- **把数据按用途拆开**。任务定义目标，环境提供可操作的初始状态，轨迹记录动作和观察，反馈说明结果质量。
- **在真实度、规模和验证成本之间取舍**。真人示范能带入实际工作习惯，但采集成本高。
- **检查数据无意间教了什么**。如果奖励能靠绕开任务来提高，优化过程仍会追随它。

## 自测

例如给报销审核 Agent 留出一批从未参与调优的新政策。问答正确性用留出题衡量，工具失败与恢复能力另看完整轨迹。

## 来源

[官方课件](https://web.stanford.edu/class/cs329z/slides/lecture11.pdf) · [课程录像](https://www.youtube.com/watch?v=HbgZFwWj4vY)
