# Gesture Christmas Tree

手势控制的 3D 粒子圣诞树（Three.js + MediaPipe Hands）。

## 在线地址

- 基础版（无照片）：https://qwe123asdfg.github.io/gesture-christmas-tree-2/
- 照片版（捏合手势把照片从树里拉出来）：https://qwe123asdfg.github.io/gesture-christmas-tree-2/photo/

> 摄像头只在 https 或 localhost 下可用，GitHub Pages 是 https，直接用即可。

## 照片版怎么用

1. 打开照片版链接，点 `ENABLE GESTURE` 允许摄像头。
2. 张开手掌：树散开成星云；握拳：重新聚成树；拇指+食指捏合：随机把一张照片放大到眼前。
3. 右下角按钮：📷 开关摄像头 / 🎄 树形 / ✨ 星云 / 🔍 随机照片 / 🙈 隐藏界面（方便录屏）；键盘 `H` 也能隐藏界面。

## 换成自己的照片

- 临时预览：页面上的 `ADD LOCAL FILES` / `SELECT LOCAL FOLDER` 直接选本地图片（不落盘，刷新就没了）。
- 长期替换：把 `photo/photos/p1.jpg` ~ `p6.jpg` 换成自己的图片（同名即可），提交推送到 main 分支，Pages 会自动重建。

## 目录

- `index.html` —— 基础版（单文件）
- `photo/index.html` —— 照片版；`photo/photos/` 示例照片；`photo/vendor/` Three.js / MediaPipe 本地依赖
