# ORBITA 能弹的演示

能拆给朋友一起弹的 AI 吉他。合起来是一把琴，拆开是主体、钢琴颈和波纹鼓三件，每件都能在网页上直接弹，没人弹的那几件交给 AI。

在线弹 https://xanthiawang.github.io/orbita-demo/

用电脑浏览器打开，点一个和弦，在金色的弦上划过去就是扫弦。点「开始合奏」以后，AI 会接上其余两件。第一次合奏要加载约 8 MB 的模型。

话筒只用来听音高，声音在浏览器里处理，不会上传。

## 用到的开源代码

AI 键盘伴奏用的是 Google Magenta 的 [magentamusic.js](https://github.com/magenta/magenta-js) 和它的 chord_pitches_improv 模型，按 Apache License 2.0 使用，许可全文见 [vendor/LICENSE](vendor/LICENSE)。
