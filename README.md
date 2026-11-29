# 🎄 手势控制 3D 粒子圣诞树

`index.html` 是可直接部署的单文件页面，基于 [fuguther/gesture-christmas-tree-2](https://github.com/fuguther/gesture-christmas-tree-2)（MIT License）构建：Three.js + MediaPipe Hands + GSAP。

## 在线访问

https://qwe123asdfg.github.io/gesture-christmas-tree-2/

## 手势

- ✊ 握拳：粒子聚成圣诞树，移动手部可旋转
- 🖐 张开：粒子散开成星尘
- ☝️ 1 根手指：切换配色主题
- ✌️ 2 根手指：开关飘雪
- 🤟 3 根手指：放烟花

## 注意

摄像头只在 HTTPS 或 localhost 下可用，本地直接双击 html 会被浏览器拒绝摄像头权限，只能看到动画。

## 构建改动

- `vite.config.ts` 的 `base` 改为 `'./'`
- `new THREE.Float32Array(...)` 修正为 `new Float32Array(...)`
- 单文件版去掉了重复的 three.min.js CDN 引用
