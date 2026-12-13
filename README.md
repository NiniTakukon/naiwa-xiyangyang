# 奶蛙骑喜羊羊摇摇车 · SVG 动画

纯手写 SVG + CSS 动画作品：网络迷因「奶蛙（Naiwa）」坐进小卖部门口的经典蓝白「喜羊羊投币摇摇车」。

![奶蛙骑喜羊羊摇摇车预览](./naiwa_xiyangyang.svg)

## 在线预览（GitHub Pages）

- 交互式网页预览：https://ninitakukon.github.io/naiwa-xiyangyang/
- 纯 SVG 独立动画：https://ninitakukon.github.io/naiwa-xiyangyang/naiwa_xiyangyang.svg

## 特性

- **奶蛙造型还原**：明黄梨形无脖轮廓、凸出灰绿大眼、奶白圆肚皮（带惯性晃动）、渐变深橄榄褐四指手脚。
- **经典喜羊羊摇摇车**：标志性卷毛刘海与螺旋羊角、随惯性摆动的金色铃铛、蓝白球鞋、红塑料方向盘、跑马灯 LED、1 元投币口与低音抖动喇叭。
- **网页交互功能（`index.html`）**：
  - 点击「投币 1元」或画面投币口：触发金色 1 元硬币投入动画并轮播经典儿歌歌词。
  - 三档摇摆速度：`慢摇` / `标准` / `甩飞`。
  - 表情切换（或直接点击奶蛙）：在**原版呆滞凝视**与**捧腹大笑**之间切换。
  - 复古八音盒音效开关（Web Audio API 合成，零外部音频依赖）。
  - 一键导出当前状态的独立 `.svg` 动画文件。

## 文件说明

- `naiwa_xiyangyang.svg`：纯 SVG + CSS 独立动画文件，直接在浏览器打开即可循环播放。
- `index.html`：零依赖单页交互展示，支持深色/浅色主题自适应，可直接部署到 GitHub Pages。
