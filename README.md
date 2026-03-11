# 水滴网格动画 (Water Drop Grid Animation)

基于 Three.js 的网格十字 + 小矩形动画，模拟从中心向外扩散的「水滴」式运动。

## 效果

- 网格上每个交叉点有灰色十字架
- 小彩色矩形在波前经过时出现、拉长、然后消失（露出十字）
- 使用棋盘距离实现方形扩散；其余位置有轻微背景呼吸动画

## 运行

用浏览器直接打开 `index.html` 即可（需联网以加载 Three.js CDN）。

## 技术

- Three.js (r170)
- 2D 正交相机 + InstancedMesh 绘制十字与矩形

## 参考

灵感来自 [Twitter 动画](https://x.com/i/status/1208087197469085696)。
