---
title: "12b · 重排与 Critic 模型"
description: "推理时搜索要同时提升候选覆盖和识别正确结果的能力。"
pageClass: essence-page
outline: [2, 3]
---

# 12b · 重排与 Critic 模型

<div class="essence-deck">
<p class="essence-deck__thesis">推理时搜索要同时提升候选覆盖和识别正确结果的能力。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-20-reranking-and-critics">对应详细讲义</a></span></p>
</div>

## 先记住

- **先分解生成和选择**。并行采样能提升候选中有正确答案的概率。
- **把反馈接入迭代精炼**。可以让模型在当前轨迹基础上继续改进，反馈来自环境、工具或模型评论。
- **对齐成本再比较 harness**。可比较采样、选择、复用轨迹等策略，也能搜索外层 harness。

## 自测

固定总生成预算，比较八个独立候选与四个各迭代一次的候选，分别测出候选有正确答案的比例和最终成功率。

## 来源

[官方课件](https://www.cmu-agents.com/slides/lecture-20-search-basics.pdf) · [课程录像](https://www.youtube.com/watch?v=0ju3yJP47JM)
