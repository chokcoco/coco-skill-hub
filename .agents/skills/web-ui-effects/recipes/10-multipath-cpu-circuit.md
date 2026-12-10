# Recipe 10 · Multi-Path CPU Circuit Traces（芯片电路板多重路径动画）

- **Demo**：[../demos/10-multipath-cpu-circuit.html](../demos/10-multipath-cpu-circuit.html)
- **生产组件参考**：`web/src/components/home/AgentCircuitHub.jsx`
- **适用场景**：展示技术栈广度与复杂度（如 AI Agent 20+ 核心概念交织成网）、中心引擎连接多插件/多模型/多协议架构。

## 核心原理与工程铁律
1. **统一 SVG 坐标空间 + 中心芯片零位移居中**：
   - 以 `viewBox="0 0 1280 680"` 为基准，中心芯片采用 **`position: absolute; inset: 0; margin: auto; transform: none !important;`** 居中（绝不依赖 `translate(-50%, -50%)`），彻底避免全局 `button:not(:disabled):active` 覆盖 `transform` 引发点击位移跳动。
2. **内走廊单次 45° 倒角扇出 + 独立轨道防遮挡铁律**：
   - **禁止短距连续碎弯**：每条走线最多仅包含 3 段长线段（引脚直出段 `36~46px` → **唯一一次 45° 斜切长倒角** → 直入按钮内侧边缘的长引线），杜绝过孔附近连续两次小拐弯。
   - **禁止按钮压线遮挡**：所有 45° 扇出斜线必须在内圈空走廊（无任何按钮的净空区）内完成变轨，外侧近距与远距错落节点各自独占无重叠的水平/垂直通道，从几何上保证**任何按钮都不会挡住其他线条**。
3. **双层流光脉冲 + 点击中心同步径向脉冲波**：
   - 常驻流光采用 `pathLength="100"` 双层路径（主色长脉冲 + 白芯高速火花）。
   - 点击中心芯片时：通过 Web Animations API `anim.playbackRate = 2.85` **无相位跳变地丝滑加速**现有流光，同时渲染一层 `delay: 0s` 的全链路同步向外脉冲层（`.circuit-sync-burst` + 中心扩散 SVG 冲击波环），实现 20 条电路从芯片核心同时向外激射的视觉高潮！
