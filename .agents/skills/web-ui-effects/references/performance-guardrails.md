# 动效性能、0 CLS 与无障碍护栏规范（v1.1）

## 1. CLS 0.000（零累积布局偏移）
- 所有动态渲染区域（Canvas、WebGL、Marquee、Sticky 3D 舞台）在首帧即通过 `aspect-ratio` 或固定 `min-height` 占位，禁止加载后撑开页面。
- 每一大幕主体建议设置 `min-height: calc(100vh - var(--topbar-h))` 并垂直居中，防止下一幕标题提前探头窜入当前视口。
- 字体使用自托管或 `font-display: swap` + 合理系统兜底，避免字体切换引起标题换行。

## 2. 60–120fps 丝滑滚动铁律（实战避坑）
- **滚动零 React 重渲染**：严禁在 `scroll / rAF` 回调中每帧调用 `setState()` 更新连续进度（如 `scrollPct / progress`）。正确做法是：
  1. 用 `el.style.setProperty('--hero-p', smooth.toFixed(4))` 直接更新 CSS 自定义属性；
  2. 配合轻量阻尼插值（`smooth += (target - smooth) * 0.16`），消除鼠标滚轮步进锯齿感；
  3. 仅在离散整数阈值（如当前幕次 `activeAct`、激活层 `atlasIndex`）真正变化时才调用 `setState()`。
- **禁止对含 `backdrop-filter` 的移动卡片叠加动态 `filter: blur()`**：同时动态重算毛玻璃背景模糊与前景高斯模糊会导致 GPU 每帧重复光栅化而明显掉帧；滚动飞出卡片应仅使用 `translate3d / rotate / scale / opacity` 并加 `contain: layout style`。
- **离屏暂停**：每个 Canvas / WebGL / 粒子循环必须绑定 `IntersectionObserver`；离开视口或 `document.hidden === true` 时立即停止 `requestAnimationFrame`。
- **DPI 与 WebGL 上限**：WebGL `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`；单页活跃 WebGL 上下文严格 ≤ 2 个，卸载时完整 `dispose()` 几何体、材质、纹理与渲染器。

## 3. CSS `backdrop-filter` 包含块陷阱（移动端必看）
- 规范规定：任何设置了 `backdrop-filter`（或 `transform / filter`）的祖先元素都会为后代创建新的 `position: fixed` 包含块。
- **反模式**：若 `.topbar` 内嵌了移动端底部固定导航（`nav { position: fixed; bottom: 0 }`），给 `.topbar` 全尺寸加 `backdrop-filter` 会导致底部导航被劫持到顶部遮挡菜单按钮！
- **正解**：仅在 `@media (min-width: 901px)` 桌面端给 `.topbar` 开启 `backdrop-filter`，移动端使用实色底（或把 `backdrop-filter` 放到独立的 `::before` 伪元素且避免包裹固定定位子项）。

## 4. 响应式与无障碍降级
- `≤ 900px` 或触控设备上：降低 WebGL 粒子数量（如桌面 `9,600` → 移动 `3,800`），关闭鼠标跟随聚光灯，320px 视口严格零横向溢出。
- `prefers-reduced-motion: reduce`：禁用循环动画与滚动驱动位移，直接渲染清晰静态终态。
