# Recipe 09 · WebGL / 3D Exploded Architecture Stack

- **Demo**：[../demos/09-webgl-3d-exploded-layers.html](../demos/09-webgl-3d-exploded-layers.html)
- **适用场景**：AI Agent 开发学习全景图 4 阶段拆解、系统架构分层透视。

## 核心原理
1. 外层轨道设为 `height: 260vh~300vh`，内层 `position: sticky; top: 0; height: 100vh`，将用户锁定在视口内按滚动进度逐层拆解。
2. **Three.js WebGL 模式**（生产首选）：按需懒加载 `three`，用 4 块带高分辨率 CanvasTexture / 切图纹理的半透明 `PlaneGeometry` + 细边框 `EdgesGeometry` 沿 Y/Z 轴分层展开，鼠标拖拽/移动轻微旋转相机，当前激活层放大高亮并向前微推。
3. **CSS 3D 降级模式**：`perspective: 2100px; transform: rotateX(56deg) rotateZ(-30deg)` 叠放玻璃板，无 WebGL 环境或移动端自动无缝降级。
