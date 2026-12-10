# Recipe 02 · Scroll & Hover Mask Curtain Reveal

- **Demo**：[../demos/02-scroll-curtain-mask.html](../demos/02-scroll-curtain-mask.html)
- **适用场景**：大区块 Sticky 转场幕布、课程/特性卡片 Hover 揭示第二层技术摘要。

## 核心原理
1. **Hover 卡片卷帘**：覆盖层默认 `clip-path: inset(100% 0 0 0 round 20px)`，`:hover / :focus-within` 过渡到 `clip-path: inset(0% 0 0 0 round 20px)`，缓动 `cubic-bezier(0.22, 1, 0.36, 1)`。
2. **滚动区块卷帘**：外层设 `height: 180vh~220vh`，内层 `position: sticky; top: 0; height: 100vh`；计算滚入进度 `p ∈ [0, 1]`，实时设置顶层场景 `clipPath = inset((1 - p) * 100% 0 0 0)`。

## 护栏
- 严禁通过 `height` 或 `max-height` 模拟卷帘；保持圆角与容器一致避免边缘锯齿。
