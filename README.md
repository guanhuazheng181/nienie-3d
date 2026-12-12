<div align="center">

[简体中文](./README.md) · [English](./README.en.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md)

# 捏捏乐 3D

**捏碎脆壳，听最后一声「咔嚓」。拉开软芯，松手看它 Q 弹地晃回来。**

[▶ 立即开玩](https://guanhuazheng181.github.io/nienie-3d/?lang=zh)　·　[↓ 下载离线版](https://github.com/guanhuazheng181/nienie-3d/releases/download/v1.1.0/nienie-3d.html)

<a href="https://guanhuazheng181.github.io/nienie-3d/?lang=zh"><img src="./demo.gif?v=110" width="800" alt="捏捏乐 3D"></a>

</div>

**8 只小动物 × 4 种硬壳 × 4 种软芯 ＝ 128 种搭配**


## 第一次怎么玩

1. 点「立即开玩」进入游戏。手机用手指，电脑用鼠标或空格键。
2. 点一下，裂纹从指尖开始蔓延。慢慢点，看着壳缝一点点撑开，也可以一直按住，等它整颗爆开。
3. 捏住软芯一角往斜对面快速拉，突然松手。它会弹过头，再左右晃几下。想再听一次碎裂声，点「重新裹壳」。

没有倒计时，也不用刷分。切换动物时，上一只的裂纹会留在原处。整个游戏装在一个 HTML 文件里，断网也能玩。

## 挑一个手感

| 想要的感觉 | 试试这组 | 留意这一刻 |
| --- | --- | --- |
| 干脆利落 | 蛋黄啵啵 · 蛋壳脆皮 × 软糯芯 | 第 5 下，弯曲的蛋壳翻着飞出去 |
| 多晃几下 | 蜜桃兔兔 · 冰晶壳 × 果冻芯 | 冰壳能撑 7 下，里面的果冻一松手就颤 |
| 酥脆绵滑 | 青提蛙蛙 · 威化壳 × 奶油芯 | 只要 4 下，碎块转到侧面还能看见夹心 |
| 慢慢回弹 | 香芋喵喵 · 彩糖壳 × 棉花芯 | 捏 6 下炸开彩糖，再把棉花芯压得扁扁的 |

打开声音试试。破壳时的脆响来自真实的鸡蛋、冰面和薄脆饼干录音。拿不定主意就点骰子，随机换一组壳和芯。

![捏捏乐 3D 动物阵容](./preview.jpg)

## 技术和素材


角色用 Three.js 程序化建模，外壳用 WebGL 绘制，声音用 Web Audio 混合。Three.js 的 MIT 许可已保留在 HTML 内。

游戏使用以下 Freesound [CC0](https://creativecommons.org/publicdomain/zero/1.0/) 录音片段。

- [FngerSounds — Egg cracking](https://freesound.org/s/250133/)
- [tiddles451 — squelching](https://freesound.org/s/547446/)
- [ReflektWave — Steps on ice](https://freesound.org/s/843071/)
- [cognito perceptu — dry crackle](https://freesound.org/s/723851/)
