---
title: "10b · 多 Agent 交互"
description: "多 Agent 的价值取决于可独立分解的工作、可信的共享进度和协调成本。"
pageClass: essence-page
outline: [2, 3]
---

# 10b · 多 Agent 交互

<div class="essence-deck">
<p class="essence-deck__thesis">多 Agent 的价值取决于可独立分解的工作、可信的共享进度和协调成本。</p>
<p class="essence-deck__meta"><span>5 分钟</span><span><a href="../notes/lecture-18-multi-agent-systems">对应详细讲义</a></span></p>
</div>

## 先记住

- **并行采样与交互是不同实验**。独立生成多个结果后选优，是扩展推理计算的基线。
- **为异步协作设置交付条件**。子 Agent 可在自己的上下文处理探索任务，主 Agent 接收可验证的证据和结论。
- **检查模拟用户和涌现行为**。用户模拟便于做多轮试验，但长期针对同一个模拟器优化可能学会它的固定模式。

## 自测

给三个 Agent 安排三个可独立查证的子问题，再与单 Agent 及无通信并行采样比较准确性、总成本和完成时间。

## 来源

[官方课件](https://www.cmu-agents.com/slides/lecture-18-multi-agent-systems.pdf) · [课程录像](https://www.youtube.com/watch?v=t3zeTlQBt3Y)
