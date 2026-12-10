# Recipe 03 · Scroll-Driven SVG Path Storytelling

- **Demo**：[../demos/03-scroll-svg-path.html](../demos/03-scroll-svg-path.html)
- **适用场景**：5 门实战课程 S 型成长链路、研发交付流、时间轴。

## 核心原理
1. 使用双层 `<path>`：底层低对比虚线轨道，顶层渐变发光实线。
2. 读取 `totalLen = path.getTotalLength()`，初始化 `strokeDasharray = totalLen`，随滚动进度 `p ∈ [0, 1]` 更新 `strokeDashoffset = totalLen * (1 - p)`。
3. 调用 `path.getPointAtLength(totalLen * p)` 将前沿白色光点 `<circle>` 精准锁定在路径末端，并按各节点阈值激活对应课程卡片。
4. **端点持续金黄烟花（仙女棒）+ 首尾帧自动隐藏**：
   - 在路径舞台上方叠加一层透明 2D `<canvas>`（`pointer-events: none`，由 `IntersectionObserver` 控制仅在入屏时运行），持续在当前白色端点处喷射带微重力的金黄/暖白火花短线与闪烁光晕；
   - 通过 `edgeAlpha = min(clamp((p - 0.015) / 0.045, 0, 1), clamp((0.985 - p) / 0.045, 0, 1))` 控制发射强度与白点透明度，**确保在第一帧（`p ≤ 0.015`）与最后一帧（`p ≥ 0.985`）自动隐藏**，不遮挡首尾卡片正文阅读。

## 护栏
- 窄屏（`≤ 820px`）自动退化为居中纵向卡片流并将背景路径降至低透明，确保无横向溢出。
