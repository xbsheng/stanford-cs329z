---
title: "17 · Agent 安全与护栏"
description: "把安全要求落实到权限、审批、数据边界和执行证据。"
pageClass: essence-page
outline: [2, 3]
---

# 17 · Agent 安全与护栏

<div class="essence-deck">
<p class="essence-deck__thesis">把安全要求落实到权限、审批、数据边界和执行证据。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-17-agent-safety">对应详细讲义</a></span></p>
</div>

## 先记住

- **先明确资产与后果**。列出 Agent 能读取和修改的资源，检查错误目标、错误上下文、错误操作和错误完工报告四类问题。
- **让输入与权限走不同通道**。网页、文件和工具返回值都可能夹带指令。
- **把预防和监控连起来**。先检查计划涉及的权限和状态，再让受限执行器推进；敏感动作保留人工审批。

## 自测

给资料检索 Agent 增加外发功能时，应把读取范围、收件人确认和最终发送记录分别纳入检查。

## 来源

[官方课件](https://web.stanford.edu/class/cs329z/slides/lecture17.pdf) · [课程录像](https://www.youtube.com/watch?v=svGRZtwuUs4)
