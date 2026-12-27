# 3D 贪吃蛇 (snake3d-game)

基于 [Three.js](https://threejs.org/) 的网页版 3D 贪吃蛇小游戏，单文件、零构建，浏览器直接打开 `snake3d.html` 即可游玩。

## 玩法

| 操作 | 按键 |
| --- | --- |
| 移动 | `↑ ↓ ← →` 或 `W A S D` |
| 暂停 / 继续 | `空格` |
| 重新开始 | `R` 或 `Enter`（游戏结束后） |

移动端支持触屏滑动和屏幕虚拟按键。

## 特性

- 17×17 棋盘，带围墙、网格、实时阴影与雾效
- 蛇身 HSL 渐变着色，移动采用插值平滑
- 食物旋转 + 脉动 + 浮动动画，相机轻微跟随蛇头
- 方向输入缓冲队列（最多 3 个），禁止 180° 掉头
- 吃食物后逐渐加速，最高分保存在 localStorage
- 填满棋盘触发胜利结局

## 运行

直接用浏览器打开 `snake3d.html`（需联网加载 Three.js CDN），或启动本地服务器：

```bash
python3 -m http.server 8080
# 然后访问 http://localhost:8080/snake3d.html
```

## 自定义

在 `snake3d.html` 中可调整：

- `N`：棋盘大小（默认 17）
- `tickMs` 初始值与加速曲线：`Math.max(80, 200 - score * 4)`
- 配色：`scene.background`、蛇身 `paint()`、围墙 `wallMat`