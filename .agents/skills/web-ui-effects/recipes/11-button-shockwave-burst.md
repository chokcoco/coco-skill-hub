# Recipe 11 · Interactive Button Shockwave & Spark-Line Burst（按钮点击冲击波与粒子线条爆炸）

- **Demo**：[../demos/11-button-shockwave-burst.html](../demos/11-button-shockwave-burst.html)
- **生产组件参考**：`web/src/components/home/GlobalWarpCanvas.jsx`（`triggerOpticalBurst`）+ `web/src/components/home/AgentCircuitHub.jsx`
- **适用场景**：核心技术节点按钮、芯片中枢超频按钮、关键行动 CTA 的悬停轻反馈（`intensity: 0.55`）与**高频连续快速点击**高能爆发反馈（`intensity: 1.35 ~ 1.85`）。

## 为什么快速连点手感极佳？

1. **单一顶层透明 FX Canvas，零 DOM 抖动**：
   - 若用 DOM `<span>` 创建爆炸粒子，连续快速点击 10 次会瞬间插入 300+ 个 DOM 节点并引发样式重算与垃圾回收卡顿。
   - 本方案采用全屏单一 `position: fixed; inset: 0; pointer-events: none; z-index: 85` 的 2D `<canvas>`，所有点击通过轻量 `window.dispatchEvent(new CustomEvent('optical-burst', { detail: { x, y, color, intensity } }))` 推入内存数组 `shockwaves[]` 与 `sparks[]`，即使每秒狂点 15 次也能稳定满帧 120fps 叠加绽放！
2. **双层同心阻尼冲击波 + 速度方向流光火花线（非圆点）**：
   - **主色外环 + 冰白内环**：外环按 `sw.r += (sw.maxR - sw.r) * 0.13` 指数阻尼快速撑开并柔和消散（`sw.alpha *= 0.91`），瞬间给出精准的打击边界感。
   - **矢量速度尾巴（Vector Velocity Streaks）**：每颗火花不是死板的圆点，而是沿当前速度方向 `(vx, vy)` 反向拉出一条随生命周期缩短的流光短线 `(tx, ty) -> (x, y)`，辅以 `0.94` 空气阻力衰减，既有机械电火花的速度感，又在 40 帧内干净消散不留视觉噪音。
3. **按钮零位移锁定铁律（Zero-Displacement Active Guardrail）**：
   - **常见踩坑**：许多全局样式表写有 `button:not(:disabled):active { transform: translateY(1px); }`（选择器权重 `0,2,1`）。若按钮依赖 `left: 50%; top: 50%; transform: translate(-50%, -50%)` 居中，点击瞬间 `:active` 会覆盖掉 `translate(-50%, -50%)`，导致按钮向右下角剧烈跳动半个身位！
   - **标准解法**：
     1. 居中核心中枢按钮优先用 **`position: absolute; inset: 0; margin: auto; transform: none !important;`** 居中，点击只增强内外光晕与脉冲，**绝对保持 `0px` 位移**。
     2. 百分比坐标定位的节点按钮必须用高权重选择器保住偏移基准：`button.circuit-node:not(:disabled):active { transform: translate(-50%, -50%) scale(1.03); }`。
4. **可访问性兜底**：检测到 `prefers-reduced-motion: reduce` 时直接跳过 Canvas 循环，仅保留按钮边框高亮反馈。
