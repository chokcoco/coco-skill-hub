# Recipe 08 · Edge-Faded Seamless Marquee

- **Demo**：[../demos/08-seamless-marquee.html](../demos/08-seamless-marquee.html)
- **适用场景**：技术 TAG 词云墙、真实面经企业流、课程模块速览。

## 核心原理
1. 轨道内将原始条目完整渲染两份（`[...items, ...items]`），通过 `translate3d(0,0,0) → translate3d(-50%,0,0)` 实现零缝循环。
2. 外层视口使用 `mask-image: linear-gradient(90deg, transparent 0%, #000 10%, #000 90%, transparent 100%)` 柔化左右入场边。
3. `.marquee-viewport:hover .marquee-track { animation-play-state: paused; }`，方便阅读与点击跳转。
