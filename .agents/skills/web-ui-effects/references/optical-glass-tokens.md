# 光学仪器 × 苹果水玻璃材质设计令牌（Optical Glass Tokens v1.1）

本规范融合 `one.stormzhang.ai` 的深空精密光学感与苹果 Liquid Glass「二八法则」，经实际全站暗/亮双主题生产验证，区分**工作台阅读玻璃**、**高通透悬浮折射玻璃**与**多层差异化色场玻璃**三套材质层级。

## 1. 核心色彩二八法则

- **80% 中性通透基座**：深钛黑 / 深空蓝黑（暗色）或霜白 / 浅雾灰（浅色），承担阅读与容器骨架。
- **20% 克制光学色场**：仅用于局部环境光晕、当前激活态、路径光点与关键指标：
  - 主光学蓝：`#63A4FF`（暗色亮高光 `#B8D8FF` / 浅色主强调 `#2952CC`）
  - 翡翠青（通过/运行/编排）：`#34D399`
  - 琥珀金（亮点/提示/起手式）：`#F4B854`
  - 星辰靛蓝（扩展/认知层）：`#A5B4FC`
- **绝对禁区**：禁止 `#7C3AED` + `#EC4899` 廉价紫粉荧光渐变背景、禁止大半径霓虹外发光。

## 2. 双主题 CSS 变量配方（含暗色长文高对比文字阶梯）

```css
:root,
html[data-theme="dark"] {
  color-scheme: dark;
  --og-bg-void: #050811;
  --og-bg-elevated: #090F1E;
  --og-surface-solid: #0D1528;

  /* 工作台卡片玻璃（保证长文与列表可读） */
  --og-surface-glass: rgba(13, 21, 40, 0.72);
  --og-surface-glass-strong: rgba(10, 16, 32, 0.88);
  --og-surface-glass-hover: rgba(19, 31, 58, 0.86);

  /* 高通透悬浮折射玻璃（用于 Mega Menu / 悬浮窗，透出背后色彩与模糊轮廓） */
  --og-surface-glass-refract: linear-gradient(155deg, rgba(19, 31, 60, 0.56), rgba(10, 17, 36, 0.64));
  --og-backdrop-veil: rgba(5, 8, 17, 0.28);

  /* 暗色长文高对比阅读文字阶梯（实测护眼基准） */
  --og-text-heading: #F3F7FF;    /* 标题、卡片题名、强强调 */
  --og-text-primary: #F1F5FB;    /* 主交互文字 */
  --og-text-prose: #D3DEEF;      /* 长文正文、Markdown 段落与列表 */
  --og-text-secondary: #9EB0CA;  /* 副标题、描述、次级信息 */
  --og-text-muted: #7286A6;      /* 元数据、时间戳、弱提示 */

  --og-border-hairline: rgba(226, 236, 255, 0.11);
  --og-border-refract: rgba(255, 255, 255, 0.24);
  --og-specular-top: inset 0 1px 0 rgba(255, 255, 255, 0.16);
  --og-shadow-glass: 0 20px 50px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.12);

  --og-accent: #63A4FF;
  --og-accent-bright: #B8D8FF;
  --og-accent-soft: rgba(99, 164, 255, 0.14);
  --og-emerald: #34D399;
  --og-amber: #F4B854;
  --og-indigo: #A5B4FC;
  --og-grid-line: rgba(226, 236, 255, 0.032);
}

html[data-theme="light"] {
  color-scheme: light;
  --og-bg-void: #F3F6FB;
  --og-bg-elevated: #FFFFFF;
  --og-surface-solid: #FFFFFF;

  --og-surface-glass: rgba(255, 255, 255, 0.78);
  --og-surface-glass-strong: rgba(255, 255, 255, 0.92);
  --og-surface-glass-hover: rgba(255, 255, 255, 0.96);
  --og-surface-glass-refract: linear-gradient(155deg, rgba(255, 255, 255, 0.68), rgba(244, 248, 255, 0.74));
  --og-backdrop-veil: rgba(15, 23, 42, 0.14);

  --og-text-heading: #0F172A;
  --og-text-primary: #10182B;
  --og-text-prose: #26334D;
  --og-text-secondary: #475569;
  --og-text-muted: #64748B;

  --og-border-hairline: rgba(15, 23, 42, 0.1);
  --og-border-refract: rgba(255, 255, 255, 0.95);
  --og-specular-top: inset 0 1px 0 rgba(255, 255, 255, 0.95);
  --og-shadow-glass: 0 16px 40px rgba(15, 23, 42, 0.08), inset 0 1px 0 rgba(255, 255, 255, 0.95);

  --og-accent: #2952CC;
  --og-accent-bright: #1D4ED8;
  --og-accent-soft: rgba(41, 82, 204, 0.1);
  --og-emerald: #059669;
  --og-amber: #D97706;
  --og-indigo: #4F46E5;
  --og-grid-line: rgba(15, 23, 42, 0.036);
}
```

## 3. 多层 3D 堆叠差异化通透玻璃色场（Exploded Stack Tokens）

用于 3D 分层架构图时，各层应赋予独立色相与半透明玻璃基底（非激活态 `opacity: 0.42`，激活态 `opacity: 0.92`），避免死实不透明：

| 层级 | 色调 `--plate-tone` | 玻璃基底 `--plate-bg` | 激活基底 `--plate-bg-active` |
| --- | --- | --- | --- |
| Stage 01（琥珀） | `#F4B854` | `rgba(44, 33, 18, 0.72)` | `rgba(56, 40, 20, 0.80)` |
| Stage 02（翡翠） | `#34D399` | `rgba(14, 42, 36, 0.72)` | `rgba(16, 52, 44, 0.80)` |
| Stage 03（深蓝） | `#63A4FF` | `rgba(16, 32, 62, 0.72)` | `rgba(20, 42, 82, 0.80)` |
| Stage 04（靛蓝） | `#A5B4FC` | `rgba(28, 30, 56, 0.72)` | `rgba(36, 38, 72, 0.80)` |

## 4. 苹果水玻璃 1px 折光细边 & 悬浮大菜单标准类

```css
/* 工作台卡片水玻璃 */
.og-glass-card {
  position: relative;
  background: var(--og-surface-glass);
  backdrop-filter: blur(22px) saturate(160%);
  -webkit-backdrop-filter: blur(22px) saturate(160%);
  border: 1px solid var(--og-border-hairline);
  box-shadow: var(--og-shadow-glass);
  border-radius: 20px;
  overflow: hidden;
}

/* 悬浮大菜单高通透真毛玻璃（透明度 56%~68% + 高饱和模糊） */
.og-refract-panel {
  background: var(--og-surface-glass-refract);
  backdrop-filter: blur(30px) saturate(190%);
  -webkit-backdrop-filter: blur(30px) saturate(190%);
  border: 1px solid var(--og-border-refract);
  box-shadow: 0 28px 70px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.32);
}
```

## 5. 全站深色模式迁移必查清单（避免局部闪白与低对比）

1. **顶栏与导航**：桌面端 `<nav>` 必须 `background: transparent` 与 `.topbar` 融为一体；禁止给桌面导航条单独加实色底。
2. **局部 Tab**：筛选 Tab（如「全部题目 / 待复习」）去背景块，仅保留下划线与文字高亮。
3. **易遗漏白底组件**：右上角统计卡、列表项 `:hover`、折叠面板、搜索输入框、TAG 胶囊、分类图标底块、引用块 `blockquote`、练习建议/痛点提示框、表格表头 `th`、卡片底部分割线 `border-top`。
4. **独立作用域变量**：子模块若定义了自有变量（如 `--project-bg / --project-sheet / --project-ink`），必须在 `html[data-theme="dark"]` 下统一覆写。
5. **长文阅读层级**：暗色下 Markdown 标题必须用 `#F3F7FF`，正文用 `#D3DEEF`，禁止沿用浅色模式的深灰文字导致看不清。

## 6. 标准运动缓动曲线

```css
:root {
  --og-ease-fluid: cubic-bezier(0.22, 1, 0.36, 1);
  --og-ease-spring: cubic-bezier(0.32, 0.72, 0, 1);
  --og-ease-snap: cubic-bezier(0.16, 1, 0.3, 1);
}
```
