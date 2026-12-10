# Recipe 01 · Multi-Layer Parallax & Soft-Focus Blur Reveal

- **Demo**：[../demos/01-parallax-blur-reveal.html](../demos/01-parallax-blur-reveal.html)
- **适用场景**：首屏 Z 轴推镜、核心数据与章节渐进锁定。

## 核心原理
1. **零重渲染 `rAF + lerp` CSS 变量驱动**：滚动监听仅采集目标进度，经阻尼插值后写入 `--hero-p`，由纯 CSS `transform` 与 `opacity` 合成。
2. **双轴对比退场（Lateral Split + Z-Axis Depth Recession）**：
   - 行动按钮组（CTA Row）：沿 Z 轴向屏幕深处缩进淡出：`perspective(900px) translate3d(0, calc(var(--hero-p) * 16px), calc(var(--hero-p) * -320px)) scale(calc(1 - var(--hero-p) * 0.38))`；
   - 底部数据卡组（4 张 KPI 卡）：向左外、左内、右内、右外四向分翼错位飞出（`±130px ~ ±280px` + 轻微倾角），形成丰富的空间纵深层次。
3. **柔焦渐显**：结合 `IntersectionObserver`（`threshold: 0.16`），从 `opacity: 0; filter: blur(10px); transform: translate3d(0, 26px, 0)` 过渡至清晰终态，配合 `--stagger: 0/90/180ms`（注意：含 `backdrop-filter` 的移动视差卡片禁止叠加动态 `filter: blur()`）。

## 护栏
- 单屏模糊元素不超过 6 个，模糊半径 `≤ 12px`；`prefers-reduced-motion: reduce` 时跳过视差与模糊，直接显示终态。
