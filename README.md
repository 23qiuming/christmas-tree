# Christmas Tree · 网页版（HTML）

把 [ZekangLi-Zico/Christmas-Tree](https://github.com/ZekangLi-Zico/Christmas-Tree) 的 Pygame 3D 圣诞树移植成**单文件网页版**：打开 `index.html` 就能看到一棵持续旋转的粒子圣诞树。

原版是 Python + Pygame 桌面程序，这里把同一套算法搬进浏览器，不需要装 Python、不需要装 pygame。

## 在线预览

部署在 GitHub Pages 后地址形如：`https://<你的用户名>.github.io/christmas-tree/`

## 原版 feature 的对应实现

| 原版（Pygame） | 网页版（Canvas 2D） |
| --- | --- |
| `gen_tree_points()`：70% 螺旋灯带 + 30% 蓬松填充，共 50000 粒 | 完全一致的角度、半径、分支波函数与配色 |
| `gen_ground_points()`：6 圈地面光环，4000 粒 | 同参数，高斯抖动 0.3 |
| `gen_star_points()`：1200 个空中亮点 | 同参数 |
| `gen_heart_points()`：树顶 3D 爱心，1000 粒 | 同隐式方程 `(x²+y²−1)³ − x²y³ ≤ 0` 采样 |
| `project_point()`：俯视相机 + 透视投影 | 同 `CAM_DIST=13 / CAM_HEIGHT=6 / PITCH=-0.25 / focal=H*0.63` |
| `pygame.draw.circle(radius 1~2)` | 2×2 实心像素点 + 轻量 bloom |
| 10 个大雪花 + 生命周期淡出 | 同逻辑，额外支持点击落一阵大雪 |
| `Merry Christmas` / `647` 文字 | 同位置，署名可在源码里改 |

## 可改的地方

打开 `index.html`，顶部几行：

```js
const TREE_POINTS = 50000;   // 粒子越多越"毛茸茸"，低端机可降到 30000
const SNOW_COUNT  = 10;      // 前景大雪花数量
const SIGNATURE   = "647";   // ← 改成你自己的名字；留空则不显示
const SPIN        = 0.27;    // 每秒旋转弧度
```

## 本地运行

```bash
# 直接双击也行；用本地服务器更稳
python -m http.server 8000
# 打开 http://localhost:8000
```

单文件、零依赖，不需要联网也能跑（字体用系统手写体兜底）。

## 性能

- 每帧 56200 个粒子做旋转 + 投影 + 2×2 写点，纯 CPU 约 4~5 ms
- 画面内部按 1600×900 渲染再等比缩放，任何屏幕比例都保持 16:9，上下/左右自动留黑边
