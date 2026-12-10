# Recipe 06 · Sticky Frosted Navbar & Full-Page Blur Mega Menu

- **Demo**：[../demos/06-sticky-glass-megamenu.html](../demos/06-sticky-glass-megamenu.html)
- **适用场景**：全局吸顶导航、多模块结构化悬停大菜单。

## 核心原理
1. 顶栏使用 `position: sticky/fixed` + `backdrop-filter: blur(22px) saturate(165%)`。
2. 独立全屏遮罩层 `.page-blur-backdrop`（`backdrop-filter: blur(14px)`），在菜单展开时将背景正文柔焦压暗。
3. 悬停离开时增加 `120~150ms` 延迟定时器，鼠标进入下拉面板即取消关闭，彻底消除闪退；同时支持 `Escape` 键与点击背景关闭。
