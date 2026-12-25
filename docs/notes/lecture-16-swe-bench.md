---
title: "16 · SWE-bench 如何做出来"
description: "仓库级代码任务可以从真实问题抽取，但可复现环境和可信验证需要额外投入。"
outline: [2, 3]
---

# 16 · SWE-bench 如何做出来

> 2026-11-16 · Guest Lecture: SWE-bench · [课程录像](https://www.youtube.com/watch?v=heiGKFgvJvk)

[对应速读卡](../essence/lecture-16-swe-bench)

## 本讲速览

仓库级代码任务可以从真实问题抽取，但可复现环境和可信验证需要额外投入。

## 用 GitHub issue 和 PR 定义任务

讲者回顾 SWE-bench 如何将问题描述和代码库快照组合成待修复任务。关联 PR 提供了历史上可行的修复与测试信号。执行后应检查修复相关测试是否转为通过，并检查原有行为是否回归。

## 先把环境做成可运行的实验

现场回顾指出，早期评测要为仓库准备可执行的环境。依赖版本、初始提交和测试命令一旦改变，同一份补丁的结果也可能变化。复现时先确认基准任务能运行，再解释 Agent 的得分。

## 分辨基准、harness 和数据子集

录像把 SWE-bench、SWE-agent 和 SWE-bench Verified 放在同一条演进线上。SWE-bench 定义任务，SWE-agent 研究如何让模型用接口处理它们，Verified 关注经人工筛查的任务子集。比较结果前应标出数据版本和 harness。

## 自测

为一条仓库任务标出问题描述、代码快照和回归测试，再写出两种有效实现都能通过的验收判据。
