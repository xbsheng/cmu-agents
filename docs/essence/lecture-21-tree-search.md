---
title: "13a · 树搜索与规划"
description: "规划搜索的核心是状态、分支、价值判断与环境成本。"
pageClass: essence-page
outline: [2, 3]
---

# 13a · 树搜索与规划

<div class="essence-deck">
<p class="essence-deck__thesis">规划搜索的核心是状态、分支、价值判断与环境成本。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-21-tree-search">对应详细讲义</a></span></p>
</div>

## 先记住

- **从语言分支到环境状态**。Tree of Thoughts 在语言候选上扩展并估价中间状态；环境中的搜索还必须考虑动作可执行性、回滚和观测代价。
- **世界模型用来预演**。在内部预测某个动作的后果，可以先淘汰不合适的分支，减少实际交互。
- **把依赖图和递归分解也纳入规划**。当任务可分成相互独立的子问题时，依赖图帮助决定哪些步骤并行、哪些必须等待。

## 自测

在可重置的格子任务上比较贪心、有限宽度搜索和预演，分别报告扩展节点数、实际交互次数和成功率。

## 来源

[官方课件](https://www.cmu-agents.com/slides/2026-11-17-jy-koh.pdf) · [课程录像](https://www.youtube.com/watch?v=ynZna2zE-Dk)
