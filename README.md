# Christmas Tree v17.6 🎄

Grand Luxury Tree v17.6.5 粉色爱心版 —— 单文件 3D 粒子圣诞树（Three.js + MediaPipe Hands）。粒子已改为粉色爱心 + 粉色珠光球，灯光与顶部装饰同步改为粉色系。

在线访问：https://cjw-nb.github.io/christmas-tree-v17.6/

## 说明

- 全部逻辑在 `index.html` 一个文件里，纯静态部署，无需构建。
- 依赖走外网 CDN：`three@0.160`、`@mediapipe/tasks-vision@0.10.3`、Google Fonts，以及 MediaPipe 手势模型。
- 手势控制需要摄像头权限，必须走 https（GitHub Pages 满足）；建议距离 20–30cm、手倾斜约 45°、光线充足。
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 抓取照片 / 方向键旋转；鼠标可拖标题、调粒子密度与雪花。

## 来源

原始版本抓取自飞书文档「12.13号圣诞树代码🎄V17.6版本」，参考仓库：https://github.com/Hwescon/christmas-tree-v17.6

## 内置照片

photos/p1.jpg 到 p6.jpg 已内置在圣诞树正面两侧，按树的表面高度成列排布；点「抓取照片 (X)」可把某张照片拉到镜头前放大。
（顺带把左侧「场景定制」面板隐藏了，只保留「交互中控」和「资源管理」。）
