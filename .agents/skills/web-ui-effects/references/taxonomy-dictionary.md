# 高科技 Web UI 交互与动效标准词典（中英双索引）

> **核心理念**：叫得出准确名字，才能在需求沟通和 AI 编程中精准命中高级效果。本词典按视觉机制分为四大类，共收录 16 项标准动效（首批 9 项均已配套独立 Demo 与配方，后续持续扩充）。

---

## 一、 滚动叙事与空间纵深类（Scroll Choreography）

### 01. Multi-Layer Parallax & Soft-Focus Blur Reveal
- **中文名**：多层视差滚动 + 滚动柔焦渐显
- **视觉特征**：同一屏内不同层级按不同空间维度退场与入场——标题逐层上浮渐隐、行动按钮组沿 **Z 轴向屏幕深处缩进淡出（Z-Axis Depth Recession）**、指标卡片向左右两侧分翼错位飞出（Lateral Split）；新区块进入视口时从柔焦平滑锁定到清晰态，伴随 `90~120ms` 阶梯延迟。
- **核心技术原语**：`rAF + lerp` 直写 CSS 变量 `--hero-p`，`perspective(900px) translate3d(..., -Z) scale()` 与 `translate3d(±X, -Y, 0)` 组合纯 GPU 合成。
- **典型场景**：官网 Hero 首屏推镜退场、品牌理念章节、数据里程碑入场。
- **反模式**：禁止在滚动回调中直接读写 `offsetTop` 引发强制同步回流；禁止给移动的 `backdrop-filter` 卡片挂动态 `filter: blur()` 导致掉帧。

![效果示意](../assets/bg1.gif)

### 02. Scroll & Hover Mask Curtain Reveal
- **中文名**：滚动 / 悬停遮罩卷帘动画
- **视觉特征**：大区块切换或卡片 Hover 时，内容像精密光学快门/卷帘一样从一侧或底部平滑揭开，露出**明显区分于底卡的主色调光学渐变内层 + `2px` 亮色快门导边**，边界干净锐利。
- **核心技术原语**：GPU 加速的 `clip-path: inset(top right bottom left round radius)` + `border-top: 2px solid var(--tone)` + `color-mix(in srgb, var(--tone) 38%, ...)` 高对比底色区分。
- **典型场景**：大章节转场幕布、作品集/题库卡片 Hover 揭示核心参数、对比图滑动揭幕。
- **反模式**：卷帘层与底卡使用几乎相同的深色底色导致用户感知不到快门扫过；通过改变 `height / width` 模拟卷帘引发重排。

![效果示意](../assets/bg2.gif)

### 03. Scroll-Driven SVG Path Storytelling
- **中文名**：基于滚动的 S 型路径叙事动画（含端点仙女棒烟花与首尾帧避让）
- **视觉特征**：一条贯穿多屏的 S 型发光矢量路径随滚轮进度逐步向下“生长绘制”，路径前端白色光点持续闪烁并向四周喷射金黄仙女棒火花（带重力与周期性小爆裂）；**且在第一帧与最后一帧自动淡出隐藏**，避免遮挡首尾卡片正文；路径抵达各里程碑坐标时依次点亮卡片。
- **核心技术原语**：SVG `<path>` `getTotalLength()` + `stroke-dashoffset` + `getPointAtLength(len * p)` + 叠加透明 2D `<canvas>` 金黄烟花发射器 + 首尾 `edgeAlpha` 边界淡出。
- **典型场景**：5 门课程进阶链路、产品研发交付流、时间轴叙事。
- **反模式**：路径节点与卡片位置硬编码像素；在首帧或末帧仍持续强发光遮挡文字阅读。

![效果示意](../assets/bg4.gif)

### 09. WebGL / 3D Exploded Architecture Stack
- **中文名**：3D 分层架构爆炸拆解动画（Exploded View）
- **视觉特征**：将一张复杂的架构图/全景图拆分为 3–5 块半透明 3D 玻璃层板，默认紧凑叠放；随滚动或拖拽在 Z 轴优雅拉开间距，辅以垂直贯穿光纤和动态 SVG 折线引出当前激活层的详细说明。
- **核心技术原语**：`Three.js` 透视相机 + 多层纹理平面/Canvas 贴图 + 滚动进度插值 `layer.position.y/z`（或纯 CSS `perspective: 2200px; transform-style: preserve-3d` 轻量降级方案）。
- **典型场景**：AI Agent 学习全景图拆解、系统微内核架构展示、硬件/芯片分层透视。
- **反模式**：纯静态斜切图片冒充 3D；缺少焦点高亮导致所有层混成一团看不清文字。

![效果示意](../assets/bg5.gif)

---

## 二、 物理光学材质与边框类（Optical Materials）

### 05. Apple Liquid Glass Card (20/80 Rule)
- **中文名**：苹果水玻璃内容卡（二八法则 + 1px 折光细边）
- **视觉特征**：80% 面积为高通透中性液态玻璃（柔和磨砂透出底层微光，非死白/死黑不透明块），搭配 `1px` 顶部向底部衰减的折光细边和 `inset 0 1px 0` 顶部镜面高光；仅 20% 区域承载翡翠青、光学蓝、琥珀金等克制局部色场。
- **核心技术原语**：`backdrop-filter: blur(22px) saturate(160%)` + 伪元素 `mask-composite: exclude` 渐变 `1px` 边框 + 鼠标 `--mx/--my` 微弱镜面高光。
- **典型场景**：核心功能卡片、数据仪表卡、悬浮信息面板。
- **反模式**：严禁大面积紫粉荧光外发光；严禁在纯色单调背景上使用毛玻璃（背后无微弱光场变化时毛玻璃毫无质感）。

![效果示意](../assets/bg10.gif)

### 07. Conic-Gradient Shimmer Border
- **中文名**：精密流光边框（旋转锥形流光）
- **视觉特征**：一道细腻的高光弧沿着卡片 `1px` 圆角边缘匀速巡航流转，其余边框保持低对比发丝态，聚焦用户视线但不刺眼。
- **核心技术原语**：CSS `@property --shimmer-angle`（`<angle>`）+ `conic-gradient(from var(--shimmer-angle), ...)` 配合内层裁切遮罩，纯 CSS GPU 合成。
- **典型场景**：主 CTA 按钮/卡片、当前激活的备考路线、付费/核心推荐项。
- **反模式**：整页给 10 张卡片同时加高频七彩跑马流光（极其廉价，严格限制单屏 ≤ 1–2 处）。

![效果示意](../assets/bg11.gif)

---

## 三、 导航、信息流与微交互类（Navigation & Kinetic Flow）

### 06. Sticky Frosted Navbar & Full-Page Blur Mega Menu
- **中文名**：吸顶磨砂导航 + 全页虚化悬停大菜单
- **视觉特征**：顶部导航吸顶悬浮并随滚动收缩为磨砂玻璃态；鼠标悬停在主导航类目时，下方平滑展开结构化大菜单（含图标、简介、数据计数），同时整页正文覆盖一层柔和的高斯模糊遮罩，将注意力 100% 锁定在导航选择上。
- **核心技术原语**：`position: sticky/fixed` + 全屏 Backdrop 层（`backdrop-filter: blur(14px)` + `pointer-events` 过渡）+ 悬停意图延迟（`120ms` 防误触）+ 键盘 `Escape` 关闭。
- **典型场景**：多模块学习平台、SaaS 官网、文档与工作台混合站点。
- **反模式**：鼠标刚擦过菜单边缘就闪现闪退（无缓冲安全三角/延迟）；展开菜单时背景仍清晰杂乱导致文字重叠难读。

![效果示意](../assets/bg12.gif)

### 08. Edge-Faded Seamless Marquee
- **中文名**：边缘渐隐无缝横向跑马灯
- **视觉特征**：多轨道卡片或标签横向匀速无限循环滚动（可双轨反向），左右两端通过渐变透明遮罩自然融出融入，鼠标 Hover 时丝滑暂停方便阅读与点击。
- **核心技术原语**：双份内容无缝拼接 + `translate3d(-50%, 0, 0)` 线性 `@keyframes` + 容器 `mask-image: linear-gradient(90deg, transparent, #000 10%, #000 90%, transparent)` + `:hover { animation-play-state: paused }`。
- **典型场景**：技术栈 TAG 墙、真题覆盖公司墙、学员评价/成果流。
- **反模式**：滚动到末尾突然跳回起点（未无缝克隆）；左右生硬截断无渐隐遮罩。

![效果示意](../assets/bg13.gif)

---

## 四、 WebGL 粒子与动态视觉类（WebGL & Generative）

### 04. WebGL 3D Particle Morphing & Hover-Pause Horizontal Rail
- **中文名**：WebGL 3D 粒子形态变换 + 悬停暂停自动横滑展厅
- **视觉特征**：左半屏为无边框、无底色的悬浮 3D WebGL 粒子雕塑（9,000+ 颗 `size: 0.023` 软圆点微粒 + 冰青/电光蓝/极光绿双色顶点渐变），右半屏为光学 HUD 讲解舱；默认自动平滑横向推进，鼠标 Hover 立即暂停。每次切换时粒子在三维空间丝滑重组为下一个**完整、单一、高辨识度的科技建模雕塑**（如全息神经地球 → 富勒烯分子晶格 → 纯粹 DNA 双螺旋 → 连续量子超环面）。
- **核心技术原语**：懒加载 `Three.js` + `BufferGeometry` + `PointsMaterial`（自定义软圆 `CanvasTexture` + `vertexColors: true`）+ 安全视距（防旋转裁切上下边缘）+ 悬停暂停计时器。
- **反模式**：严禁把两个不同图形生硬叠在一起；严禁在右侧产品文案中写“粒子聚合为球体”等暴露动效表现层的词；严禁每帧重建 Geometry。

![效果示意](../assets/bg6.gif)

### 17. Per-Character In-Place 180° Y-Axis Flip
- **中文名**：单字原地绕 Y 轴 180° 波浪翻转变换
- **视觉特征**：将标题拆分为独立的单字 3D 翻转单元，随滚动进度按从左到右的阶梯延迟，每个汉字在原地绕自身 Y 轴旋转 180°，像精密翻牌/全息矩阵一样平滑切换为新标语（无矩形底色框遮挡）。
- **核心技术原语**：逐字配对 `front/back` span + `transform-style: preserve-3d` + `backface-visibility: hidden` + 纯 CSS `rotateY(calc(clamp(0, (var(--flip-p) - var(--char-delay)) / 0.34, 1) * 180deg))`（零 React 重渲染）。
- **反模式**：整行文本作为一块硬板翻转（显得笨重）；用 React `setState` 逐帧算角度导致卡顿。

![效果示意](../assets/bg3.gif)

### 18. Multi-Path CPU Circuit Traces
- **中文名**：芯片电路板多重路径动画
- **视觉特征**：中心核心芯片（`inset: 0; margin: auto` 零位移居中）通过 18–24 条远近错落的不对称单次 45° 倒角 PCB 走线向外发散；所有 45° 扇出统一收束在芯片外围内走廊，外侧按独立轨道排布大尺寸节点，**绝不出现短距离连续碎弯或内圈按钮遮挡外圈走线**；点击中心芯片时芯片保持 `0px` 零位移，同时通过 WAAPI `playbackRate` 无跳变加速全体流光并从中心向全部 20 条走线同步发射径向脉冲波。
- **核心技术原语**：SVG `pathLength="100"` + 内走廊单次 45° 倒角无遮挡走线 + WAAPI `anim.playbackRate` 无相位跳变超频 + 同步径向脉冲层。
- **反模式**：短距离内连续两次小拐弯；内圈按钮压在其他走线上；点击时改 `animation-duration` 引发流光跳帧，或全局 `button:active` 覆盖 `translate(-50%, -50%)` 导致芯片跳动位移。

![效果示意](../assets/bg8.gif)

### 19. Global 3D Warp-Speed Streaks
- **中文名**：全局 3D 曲速流光线条背景
- **视觉特征**：全屏固定透明 2D Canvas 持续绘制从深空中心向四周透视飞掠的 3D 速度渐变光线，随页面滚动或交互自动超频加速，营造持续空间速度感。
- **核心技术原语**：`position: fixed; pointer-events: none` 2D `<canvas>` + 透视投影 `sx = cx + (x / z) * fov` + 滚动增量阻尼加速。
- **反模式**：常驻高密度杂乱彩点遮挡正文阅读；未设 `pointer-events: none` 阻断页面点击。

![效果示意](../assets/bg7.gif)

### 20. Interactive Button Shockwave & Spark-Line Burst
- **中文名**：按钮点击冲击波与粒子线条爆炸（支持高频连点叠加）
- **视觉特征**：悬停按钮触发微弱单环火花，点击（尤其连续快速点击）时，在按钮中心瞬时爆发双层同心阻尼扩散冲击波圆环与 25–40 道带空气阻力的径向速度流光火花短线，多次快速连点在顶层 Canvas 中丝滑叠加绽放，且按钮本体零位移抖动。
- **核心技术原语**：解耦事件总线 `CustomEvent('optical-burst')` + 单一全屏 FX 2D `<canvas>` 内存粒子池 + 矢量速度尾迹 `(tx, ty) -> (x, y)` + 按钮 `:active` 中心锁定（[Recipe 11](../recipes/11-button-shockwave-burst.md)）。
- **反模式**：每次点击创建几十个 DOM 节点引发卡顿；未提高 `:not(:disabled):active` 权重导致居中按钮点击时向右下跳动。

![效果示意](../assets/bg9.gif)

---

## 五、 第二批前沿互联网动效储备（持续扩充词典）

| 编号 | 标准英文名 | 中文名 | 核心技法 |
| --- | --- | --- | --- |
| **10** | `Spotlight Card Tracking` | 鼠标径向聚光灯卡片 | 监听 `pointermove` 写 `--mx / --my`，`radial-gradient` 照亮边框与表层 |
| **11** | `Magnetic CTA Button` | 磁吸物理回弹按钮 | 鼠标进入引力半径按阻尼偏移按钮，离开时弹簧归零 |
| **12** | `Vernier Scroll Depth Rail` | 航天游标深度进度尺 | 右侧悬浮刻度条 + 实时百分比，当前幕刻度拉长点亮，宽内容区自动避让 |
| **13** | `Character Lockup Reveal` | 精密字符逐字锁定开场 | 标题拆分单字 `span`，结合 `blur + translateY + letter-spacing` 错峰落位 |
| **14** | `Shared-Element View Transitions` | 原生跨页视图无缝变形 | `document.startViewTransition()` + `view-transition-name` 共享元素补间 |
| **15** | `Bento Grid Micro-Demos` | Bento 网格内嵌微演示 | 静态大卡片内嵌入轻量循环 Canvas/SVG 状态机微交互，展示真实产品机理 |
| **16** | `Spring Physics Sheet / Drawer` | 阻尼弹簧物理抽屉 | 基于临界阻尼曲线（`cubic-bezier(0.32, 0.72, 0, 1)`）的移动端抽屉与弹窗 |
