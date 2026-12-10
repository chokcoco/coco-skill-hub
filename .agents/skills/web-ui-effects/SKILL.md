---
name: web-ui-effects
description: 高科技感 Web UI 交互、物理光学材质与高级动效工程化 Skill。提供标准中英文动效词典（解决“说不出名字就做不出来”的痛点）、苹果水玻璃二八法则材质系统、单屏单主角编排铁律、独立可运行 Demo 实验室与 React/CSS/Canvas/WebGL 生产级配方。触发词：视差滚动、柔焦渐显、遮罩卷帘、滚动路径动画、3D 粒子变形、苹果水玻璃、毛玻璃卡片、吸顶磨砂导航、全页虚化悬停菜单、流光边框、无缝跑马灯、3D 分层拆解、高科技首页、动效重构、web-ui-effects、optical glass、scrollytelling。
---

# Web UI Effects · 高科技光学材质与动效词典 Skill

本 Skill 将互联网顶级科技官网（Apple / Linear / Vercel / Stripe / One）的动效与光学质感拆解为**可命名、可预览、可组合、零布局抖动**的工程积木。

## 一、 四条工程铁律（执行前必读）

1. **先命名，再编码（对外隐形）**：在研发沟通与选型时永远使用标准中英文动效名（见 [references/taxonomy-dictionary.md](references/taxonomy-dictionary.md)）；但**面向最终用户的页面标题与正文禁止暴露动效术语**（例如不要写“3D 分层拆解”“S 型路径动画”“粒子聚合为球体”）。
2. **单屏单主角铁律（Restraint Iron Rule）**：**每一屏（`min-height: calc(100vh - 顶栏)`）最多只有 1 个核心动效主角**，并锁定满屏高度防止下一屏标题提前探头。
3. **苹果水玻璃「二八法则」+ 分层通透度 + 禁紫粉霓虹**：
   - 工作台卡片玻璃：`rgba(13,21,40,0.72)` 保证长文可读；悬浮大菜单/折射面板必须降至 `0.56~0.68` 透明度 + `blur(30px) saturate(190%)` 才能透出真实折射毛玻璃质感；3D 堆叠层板采用四色半透明玻璃区分层级。
   - 暗色长文阅读对比度基准：标题 `#F3F7FF`、正文 `#D3DEEF`、次级信息 `#9EB0CA`。
   - **严禁**廉价大面积紫粉渐变、过曝霓虹外发光与深色模式下的浅色残留闪白。
4. **0 CLS 与 60–120fps 零重渲染底线**（详见 [references/performance-guardrails.md](references/performance-guardrails.md)）：
   - 滚动连续动画必须用 `rAF` + 阻尼 lerp 直写 CSS 变量，禁止每帧 React `setState`；禁止对含 `backdrop-filter` 的移动元素叠加动态 `filter: blur()`；桌面端 `backdrop-filter` 避免劫持移动端 `position: fixed` 底栏。

## 二、 核心动效选型速查表

### 第一批：核心生产配方与实效动图（13 种已落地效果均含 `assets/bg1~13.gif` 示意）

| 编号 | 标准英文名 | 中文名 | 最佳承载场景 | 配方与 Demo | 效果示意 |
| --- | --- | --- | --- | --- | --- |
| **01** | `Multi-Layer Parallax & Soft-Focus Blur Reveal` | 多层视差滚动（含 Z 轴景深缩退 + 分翼退场）+ 柔焦渐显 | Hero 首屏推镜、叙事章节入场 | [recipes/01-parallax-blur-reveal.md](recipes/01-parallax-blur-reveal.md) · [Demo](demos/01-parallax-blur-reveal.html) | [bg1.gif](assets/bg1.gif) |
| **02** | `Scroll & Hover Mask Curtain Reveal` + `Bento Micro-Demos` | 滚动/悬停遮罩卷帘动画 + 卡片内嵌微演示 | 大区块切换揭幕、高对比度网格卡片揭示 | [recipes/02-scroll-curtain-mask.md](recipes/02-scroll-curtain-mask.md) · [Demo](demos/02-scroll-curtain-mask.html) | [bg2.gif](assets/bg2.gif) |
| **03** | `Scroll-Driven SVG Path Animation` | 基于滚动的 S 型路径动画（含端点金黄烟花与首尾隐藏） | 多步骤串联、阶段/里程碑路线图 | [recipes/03-scroll-svg-path.md](recipes/03-scroll-svg-path.md) · [Demo](demos/03-scroll-svg-path.html) | [bg4.gif](assets/bg4.gif) |
| **04** | `WebGL 3D Particle Morphing Rail` | WebGL 3D 粒子变形 + 悬停暂停横滑 | 核心能力/技术栈多形态演化展示 | [recipes/04-webgl-particle-morph.md](recipes/04-webgl-particle-morph.md) · [Demo](demos/04-webgl-particle-morph.html) | [bg6.gif](assets/bg6.gif) |
| **05** | `Apple Liquid Glass Card (20/80 Rule)` | 苹果水玻璃内容卡（1px 折光边 + 双主题） | 核心特性卡、数据卡、悬浮面板 | [recipes/05-apple-liquid-glass.md](recipes/05-apple-liquid-glass.md) · [Demo](demos/05-apple-liquid-glass.html) | [bg10.gif](assets/bg10.gif) |
| **06** | `Sticky Frosted Navbar & Full-Page Blur Mega Menu` | 吸顶磨砂导航 + 全页虚化悬停菜单 | 站点全局顶栏、多模块直达导览 | [recipes/06-sticky-glass-megamenu.md](recipes/06-sticky-glass-megamenu.md) · [Demo](demos/06-sticky-glass-megamenu.html) | [bg12.gif](assets/bg12.gif) |
| **07** | `Conic-Gradient Shimmer Border` | 精密流光边框 | 核心 CTA、主推方案、精选高亮卡 | [recipes/07-shimmer-conic-border.md](recipes/07-shimmer-conic-border.md) · [Demo](demos/07-shimmer-conic-border.html) | [bg11.gif](assets/bg11.gif) |
| **08** | `Edge-Faded Seamless Marquee` | 边缘渐隐无缝横向跑马灯 | 技术 TAG 墙、合作伙伴/评价流 | [recipes/08-seamless-marquee.md](recipes/08-seamless-marquee.md) · [Demo](demos/08-seamless-marquee.html) | [bg13.gif](assets/bg13.gif) |
| **09** | `WebGL / 3D Exploded Architecture Stack` | 3D 分层架构爆炸拆解 + 动态引线 | 系统架构图、全景学习图分层讲解 | [recipes/09-webgl-3d-exploded-layers.md](recipes/09-webgl-3d-exploded-layers.md) · [Demo](demos/09-webgl-3d-exploded-layers.html) | [bg5.gif](assets/bg5.gif) |
| **10** | `Multi-Path CPU Circuit Traces` | 芯片电路板多重路径动画 | 展示庞大技术栈/多节点能力辐射网络 | [recipes/10-multipath-cpu-circuit.md](recipes/10-multipath-cpu-circuit.md) · [Demo](demos/10-multipath-cpu-circuit.html) | [bg8.gif](assets/bg8.gif) |
| **11** | `Interactive Button Shockwave & Spark-Line Burst` | 按钮点击冲击波与粒子线条爆炸 | 核心节点/中枢高频快速连点高能爆发反馈 | [recipes/11-button-shockwave-burst.md](recipes/11-button-shockwave-burst.md) · [Demo](demos/11-button-shockwave-burst.html) | [bg9.gif](assets/bg9.gif) |
| **17** | `Per-Character In-Place 180° Y-Axis Flip` | 单字原地绕 Y 轴 180° 波浪翻转 | 核心标语、品牌主张随滚动逐字翻牌切换 | 见 [词典 #17](references/taxonomy-dictionary.md#17-per-character-in-place-180-y-axis-flip) | [bg3.gif](assets/bg3.gif) |
| **19** | `Global 3D Warp-Speed Streaks` | 全局 3D 曲速流光线条背景 | 科技官网底层空间速度感与滚动超频反馈 | 见 [词典 #19](references/taxonomy-dictionary.md#19-global-3d-warp-speed-streaks) | [bg7.gif](assets/bg7.gif) |

### 第二批：进阶前沿交互词典（持续扩充中）
详见 [references/taxonomy-dictionary.md](references/taxonomy-dictionary.md)，收录：`Spotlight Card Tracking`（鼠标径向聚光灯）、`Magnetic CTA Button`（磁吸物理按钮）、`Vernier Scroll Depth Rail`（航天游标进度尺）、`Character Lockup Reveal`（逐字锁定开场）、`Shared-Element View Transitions`（共享元素视图过渡）、`Bento Micro-Demos`（网格内嵌微演示）、`Spring Physics Drawer`（阻尼弹簧抽屉）。

## 三、 标准工作流

1. **选型规划**：读取 [references/taxonomy-dictionary.md](references/taxonomy-dictionary.md)，按页面区块分配唯一“动效主角”，确保相邻两屏节奏有张有弛。
2. **引入光学材质令牌**：读取 [references/optical-glass-tokens.md](references/optical-glass-tokens.md)，建立统一暗/亮双色 CSS 变量，禁止硬编码杂乱渐变色。
3. **先跑独立 Demo，再装配生产**：需要新动效时，先在 `demos/` 下制作单文件可交互 Demo 并在浏览器验证 60fps 与视觉质感，沉淀到 `recipes/` 后再集成至目标业务框架（React/Vue/Vanilla）。
4. **验收门禁**：检查 [references/performance-guardrails.md](references/performance-guardrails.md) 中的 CLS、离屏暂停、WebGL dispose、移动端 320px 零横向溢出与 `prefers-reduced-motion`。
