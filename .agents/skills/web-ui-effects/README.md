# web-ui-effects

高科技感 Web UI 交互、物理光学材质与高级动效工程化 Skill。

它将顶级科技官网（Apple / Linear / Vercel / Stripe / One）的动效与光学质感拆解为**可命名、可预览、可组合、零布局抖动**的工程积木，附带中英文动效词典、光学玻璃 Design Token、11 套独立可运行 HTML Demo 实验室与 13 组实效动图示意。

## 核心内容

- **标准中英文动效词典**：[`references/taxonomy-dictionary.md`](references/taxonomy-dictionary.md) — 解决“说不出名字就做不出来”的 AI 提示词痛点；
- **光学材质 Design Token**：[`references/optical-glass-tokens.md`](references/optical-glass-tokens.md) — 80/20 苹果水玻璃法则、三层玻璃通透度、双主题 CSS 变量、严禁紫粉霓虹；
- **性能与无障碍护栏**：[`references/performance-guardrails.md`](references/performance-guardrails.md) — CLS 0.000、`rAF + lerp` 零重渲染、离屏暂停、`prefers-reduced-motion`；
- **独立 Demo 实验室**：[`demos/index.html`](demos/index.html) — 单文件离线可运行的 60fps 效果验证沙盒；
- **生产级配方**：[`recipes/`](recipes/) — 覆盖 React / CSS / Canvas / WebGL 的落地代码骨架与避坑指南。

## 已实现动效一览（13 组实效动图示意）

| 编号 | 动效名称 | 类别 | 实效示意 |
| --- | --- | --- | --- |
| 01 | 多层视差滚动 + 柔焦渐显（`Multi-Layer Parallax & Soft-Focus Blur Reveal`） | 滚动驱动 | [bg1.gif](assets/bg1.gif) |
| 02 | 遮罩卷帘动画 + 卡片内嵌微演示（`Scroll & Hover Mask Curtain Reveal` + `Bento Micro-Demos`） | 滚动 / 卡片 | [bg2.gif](assets/bg2.gif) |
| 03 | 单字原地绕 Y 轴 180° 波浪翻转（`Per-Character In-Place 180° Y-Axis Flip`） | 滚动 / 文字 | [bg3.gif](assets/bg3.gif) |
| 04 | 基于滚动的 S 型路径动画 + 端点烟花（`Scroll-Driven SVG Path Animation`） | 滚动路径 | [bg4.gif](assets/bg4.gif) |
| 05 | 3D 分层架构爆炸拆解（`WebGL / 3D Exploded Architecture Stack`） | 空间 3D | [bg5.gif](assets/bg5.gif) |
| 06 | WebGL 3D 粒子多形态演化 + 悬停暂停横滑（`WebGL 3D Particle Morphing Rail`） | WebGL 粒子 | [bg6.gif](assets/bg6.gif) |
| 07 | 全局 3D 曲速流光线条背景（`Global 3D Warp-Speed Streaks`） | 空间背景 | [bg7.gif](assets/bg7.gif) |
| 08 | 芯片电路板多重路径动画（`Multi-Path CPU Circuit Traces`） | 电路拓扑 | [bg8.gif](assets/bg8.gif) |
| 09 | 按钮点击冲击波与粒子线条爆炸（`Interactive Button Shockwave & Spark-Line Burst`） | 高能点击 | [bg9.gif](assets/bg9.gif) |
| 10 | 苹果水玻璃内容卡与双主题切换（`Apple Liquid Glass Card - 20/80 Rule`） | 光学材质 | [bg10.gif](assets/bg10.gif) |
| 11 | 精密旋转锥形流光边框（`Conic-Gradient Shimmer Border`） | 光学边框 | [bg11.gif](assets/bg11.gif) |
| 12 | 吸顶磨砂导航 + 全页虚化悬停大菜单（`Sticky Frosted Navbar & Full-Page Blur Mega Menu`） | 导航交互 | [bg12.gif](assets/bg12.gif) |
| 13 | 边缘渐隐无缝横向跑马灯（`Edge-Faded Seamless Marquee`） | 信息流 | [bg13.gif](assets/bg13.gif) |

## 目录结构

```text
web-ui-effects/
├── SKILL.md
├── README.md
├── assets/          # bg1.gif ~ bg13.gif 实效动图示意
├── demos/           # 独立可运行 HTML Demo 实验室
├── recipes/         # 生产级代码配方与避坑说明
└── references/      # 动效词典、光学玻璃 Token、性能护栏
```
