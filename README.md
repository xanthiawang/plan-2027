# 2027 规划里的演示

都能直接打开，不用登录。

- [ORBITA 吉他](https://xanthiawang.github.io/plan-2027/orbita/)，能拆给朋友一起弹的 AI 吉他。用电脑打开，点一个和弦，在金色的弦上划过去就是扫弦。
- [临场 三局试玩](https://xanthiawang.github.io/plan-2027/linchang/)，用说话做出来的三个小游戏。

## 用到的开源代码

ORBITA 的 AI 键盘伴奏用的是 Google Magenta 的 [magentamusic.js](https://github.com/magenta/magenta-js) 和 chord_pitches_improv 模型，按 Apache License 2.0 使用，许可全文见 [orbita/vendor/LICENSE](orbita/vendor/LICENSE)。临场用的是 [three.js](https://threejs.org/)，按 MIT 许可使用，许可全文在网页源码末尾。
