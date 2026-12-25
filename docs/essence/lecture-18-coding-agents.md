---
title: "18 · Coding 与软件工程 Agent"
description: "软件工程 Agent 的表现由模型、工具接口、反馈循环与评测环境共同决定。"
pageClass: essence-page
outline: [2, 3]
---

# 18 · Coding 与软件工程 Agent

<div class="essence-deck">
<p class="essence-deck__thesis">软件工程 Agent 的表现由模型、工具接口、反馈循环与评测环境共同决定。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-18-coding-agents">对应详细讲义</a></span></p>
</div>

## 先记住

- **从代码补全走到仓库任务**。代码字符串相似并不能替代行为检查。
- **把 scaffold 当作可控变量**。SWE-agent、Claude Code 和 OpenHands 给模型提供的接口与工作环境各不相同。
- **留存可复核的运行结果**。用固定快照启动环境，定义终止条件，按测试和补丁判定结果。

## 自测

比较两种文件编辑接口时，让它们使用同一组问题和相同预算，并检查通过测试的补丁是否引入额外行为。

## 来源

[官方课件](https://web.stanford.edu/class/cs329z/slides/lecture18.pdf) · [课程录像](https://www.youtube.com/watch?v=kx6314HoVPI)
