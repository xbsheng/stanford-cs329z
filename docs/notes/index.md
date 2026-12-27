---
pageClass: notes-index
---

<script setup>
import CourseTable from '../.vitepress/theme/components/CourseTable.vue'
</script>

# 课程笔记

本目录按讲次整理 Stanford CS329Z《Engineering AI Agents》的中文详细讲义。内容基于课程公开的 slides 二次整理，保留英文术语，并标注对应页码，方便回看原始课件。

> 想先快速过一遍？读 [精华版](../essence/)：19 张速读卡，每讲 5 分钟，保留核心判断、机制链与易错点。

## 基础与全景

<CourseTable module="foundations" />

## 构建模块

<CourseTable module="building" />

## 框架与设计

<CourseTable module="frameworks" />

## 系统与优化

<CourseTable module="systems" />

## 客座讲座

<CourseTable module="guests" />

## Agent 数据

<CourseTable module="data" />

## 评测与基础设施

<CourseTable module="evaluation" />

## 安全与应用

<CourseTable module="deployment" />

## 客座录像导读

<CourseTable module="guest-recordings" />

## 阅读约定

- **页码**：正文中的 `Slide N` 指该讲 PDF 的第 N 页，与课件页码一致。
- **图片**：关键 slides 以 WebP 格式、原 PDF 的 2 倍分辨率渲染，点击图片可查看大图。
- **术语**：中文叙述 + 英文术语；首次出现时给出英文原文，便于检索论文。
- **公式**：使用 KaTeX 渲染，记号尽量与课件保持一致。
- **范围**：笔记是二次整理，不替代原始课件；公式、数字与引用以 slides 为准。
- **讲次**：覆盖 17 讲公开 slides 和 2 场客座录像；材料及项目日程见 [课程日程](../schedule)。
