# 贪吃蛇 Snake

一个用纯 HTML + JavaScript 单文件实现的浏览器贪吃蛇游戏。无依赖、无构建，打开 `index.html` 即可游玩。

在线预览：https://snake-game-iksjkgim.devinapps.com

## 特性

- 方向键 / WASD 控制
- 空格 / P 暂停，R 重开
- 三档难度（简单 / 普通 / 困难）
- 每吃 5 个食物速度提升一档
- 最高分使用 `localStorage` 本地保存
- 响应式布局，移动端也能看

## 本地运行

直接在浏览器打开 `index.html`，或用任意静态服务器：

```bash
python3 -m http.server 8000
# 然后访问 http://localhost:8000
```
