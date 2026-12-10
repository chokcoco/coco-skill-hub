# Recipe 07 · Conic-Gradient Shimmer Border

- **Demo**：[../demos/07-shimmer-conic-border.html](../demos/07-shimmer-conic-border.html)
- **适用场景**：核心 CTA 容器、当前主推路线或焦点按钮。

## 核心原理
1. 声明 CSS `@property --shimmer-angle { syntax: "<angle>"; initial-value: 0deg; inherits: false; }`。
2. 外层容器 `padding: 1.5px`，背景设为 `conic-gradient(from var(--shimmer-angle), transparent 250deg, #63A4FF 305deg, #B8D8FF 330deg, #34D399 348deg, transparent 360deg)`，配 `5.5s linear infinite` 旋转动画。
3. 内层容器用实色/高不透明度背景覆盖内部，仅透出 1.5px 流光边线。单屏严格限制 ≤ 2 处。
