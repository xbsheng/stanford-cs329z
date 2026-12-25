---
title: "13 · 评测基础与基准设计"
description: "可解释的 Agent 基准要明确请求、环境、停止条件和评分器。"
pageClass: essence-page
outline: [2, 3]
---

# 13 · 评测基础与基准设计

<div class="essence-deck">
<p class="essence-deck__thesis">可解释的 Agent 基准要明确请求、环境、停止条件和评分器。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-13-benchmark-design">对应详细讲义</a></span></p>
</div>

## 先记住

- **从四元组开始**。把任务写成请求、环境、停止条件、评分器。
- **对照同一四元组下的不同基准**。SWE-bench 将问题和代码库状态绑定，再用测试评判补丁。
- **把任务质量和分数可信度分别检查**。有区分度的任务能揭示能力差距，验证器应兼容有效的多种解法。

## 自测

为同一份文件处理任务写两种有效实现，检查两种都能通过评分，并验证重置后重复运行。

## 来源

[官方课件](https://web.stanford.edu/class/cs329z/slides/lecture13.pdf) · [课程录像](https://www.youtube.com/watch?v=_iVIugwpiUI)
