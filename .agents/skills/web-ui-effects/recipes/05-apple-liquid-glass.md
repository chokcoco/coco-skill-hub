# Recipe 05 · Apple Liquid Glass Card (20/80 Rule)

- **Demo**：[../demos/05-apple-liquid-glass.html](../demos/05-apple-liquid-glass.html)
- **适用场景**：特性展示卡、数据指标卡、悬浮内容面板。

## 核心原理
1. **80/20 配色**：80% 中性通透液态玻璃基底（`backdrop-filter: blur(22px) saturate(160%)`），20% 克制局部光学色场（蓝/翡翠/琥珀），**严禁紫粉霓虹**。
2. **1px 折光细边**：通过 `::after` 伪元素 + `padding: 1px` + `mask-composite: exclude` 绘制顶部亮、底部消隐的 1px 折光轮廓。
3. **镜面高光追踪**：监听 `pointermove` 写 `--mx / --my`，仅在 Hover 时显露微弱径向镜面反射。
