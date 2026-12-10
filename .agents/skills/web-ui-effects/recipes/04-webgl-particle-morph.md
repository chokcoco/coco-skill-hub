# Recipe 04 · WebGL 3D Particle Morphing & Hover-Pause Horizontal Rail

- **Demo**：[../demos/04-webgl-particle-morph.html](../demos/04-webgl-particle-morph.html)
- **适用场景**：AI 核心能力多形态演化展厅（左 3D 粒子变形 + 右文案自动横滑，Hover 暂停）。

## 核心原理
1. **懒加载 WebGL**：生产环境通过 `const THREE = await import('three')` 在组件进入视口后再加载 Three.js，首屏零体积负担。
2. **多形态采样器**：预计算 N 组长度为 `COUNT * 3` 的 `Float32Array` 顶点数组（球体、环形轨道、双螺旋、立方晶格等）。
3. **平滑 Morphing**：切换状态时将源坐标与目标坐标写入缓冲属性或按 `smoothstep` 插值（`mix(from, to, t)`），配合缓慢自转与鼠标微倾斜。
4. **悬停暂停横滑**：容器监听 `mouseenter / focusin` 暂停自动推进定时器，`mouseleave / focusout` 恢复；支持底部刻度点点击直达任意形态。

## 护栏
- 粒子数：桌面 `2,400~3,600`，移动端 `≤ 1,200`；`IntersectionObserver` 离屏立即停止 `rAF`；卸载时完整 `dispose()`。
