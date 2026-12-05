---
layout: post
title: "AI 写文档很快，但交付前还差一道质量闸门"
permalink: zh-doc-quality-gate
categories: 开源
tags: [开源, 文档质量, Claude Code, Skill, Python, Markdown, Word]
description: "开源一个轻量的中文文档检查 Skill，同时支持 Markdown 和 Word DOCX。用确定性规则列出五类常见问题——标题跳级、编号断裂、中英文空格、代码块语言、术语不一致，只报告不修改原文，可接入 CI。"
author: Jay
---

> **这是极简速览版**，快速了解 + 直接收藏。  
> 完整介绍（含各领域详解、收录标准说明）请移步：[完整版文章](https://www.jay-r-j.top/zh-doc-quality-gate/)  

---

## 一句话定位

> **zh-doc-quality-gate** —— 中文文档交付前的质量闸门，五类结构与一致性问题一次扫出，只报告、不改原文，可挂进 CI。

**仓库地址**：[github.com/Jay-R-J/zh-doc-quality-gate](https://github.com/Jay-R-J/zh-doc-quality-gate)

---

## 为什么需要它

AI 几十秒就能写出一份中文文档，但写完不等于能交付。

一级标题后直接跳到三级标题，列表从 `1、2` 变成 `4`，正文写着 `使用Python开发`，代码块没标语言，前文叫「用户」后文变「客户」——这些不影响打开，却很影响专业度。

人工逐行查太费时间，让 AI 自查又常常只回一句「整体没问题」。所以我把这类检查做成了工具。

---

## 五条规则速览

| 规则 | 问题 |
|------|------|
| **标题层级** | 相邻标题跳级 |
| **编号连续** | 有序列表 / 章节编号中断 |
| **中英文空格** | `使用Python开发` 应为 `使用 Python 开发` |
| **代码块语言** | 围栏代码块没标语言 |
| **术语一致** | 正文没用术语表里的标准叫法 |

它不评价文章好坏，只把一眼可见、反复出现的低级问题挑出来。

---

## 适合谁

- 经常用 AI 写中文 Markdown / Word 文档的人
- 团队有术语表、需要统一叫法的人
- 想在 CI 加一道轻量检查、又不希望工具擅自动原文的人

---

## 求个 Star

规则会持续完善，欢迎提交 Issue 补充误报样本。

如果对你有用，麻烦去仓库点个 **Star**，让更多人看到它：

**[github.com/Jay-R-J/zh-doc-quality-gate](https://github.com/Jay-R-J/zh-doc-quality-gate)**

AI 提高写作速度，质量闸门守底线。

> 完整介绍（含各领域详解、收录标准说明）请移步：[完整版文章](https://www.jay-r-j.top/zh-doc-quality-gate/)  