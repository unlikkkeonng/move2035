# MOVE 2035 · 移动生活舱交互设计

[在线体验座舱原型](https://unlikkkeonng.github.io/move2035/) · 建议用电脑浏览器横屏体验，三维地图需要 WebGL 2。

这是《未来出行与交通愿景设计》的课程作业，收录了 MOVE 2026 小组项目中我负责的 **07.C 座舱交互设计**。

我们设想，到了 2035 年，家里的一间房可以离开住宅，载着人去另一个地方。乘客可以在里面工作、听歌，也可以一直看着窗外。我从一个很具体的场景开始设计。**路过江边时，乘客临时想去听一场演出，怎么把刚刚看到的地方加进行程？**

在这套设计里，玻璃屏在窗外对应的位置标出演出地点。乘客可以先把地点交给数字伙伴 **youyou** 记住。等想好要不要去，再到舱内大屏上比较附近的泊位，看看改道会晚多久到家。只有乘客确认后，路线才会改变。

## 怎么体验

打开网页，向下滚动，看时钟上的「20:35」穿过彩雾变成「2035」。也可以点右上角的「直接体验」，从大屏首页开始。

- **首页**　切换时间和天气，观察彩雾的颜色和运动。时钟中间的两点是 youyou 的眼睛。
- **地图**　把 youyou 拖到河边，查看附近可以停靠的地点，比较不同泊位。
- **联系**　拨动星轨选一个人，点「发起会合」，选好地点后滚动小时和分钟，约一个出发时间。
- **休闲**　点中央的专辑封套，打开黑胶唱片。再点唱片，看它变成声音雕塑。

网页主要演示大屏和 youyou 的交互。玻璃屏、实体旋钮与座舱设备的联动属于设计设想。联系人、会合邀请、泊位与行程都是演示数据，音乐界面模拟播放进度，不包含歌曲音频。

## 动效与代码来源

| 用在什么地方 | 来源 | 在这个项目里做了什么 |
| --- | --- | --- |
| 首页彩雾 | [LUMEN](https://github.com/Leonxlnx/lumenshaders) · Leonxlnx | 在 [Soft Bloom](https://github.com/Leonxlnx/lumenshaders/blob/main/js/shaders.js) 和 [Halo 色板](https://github.com/Leonxlnx/lumenshaders/blob/main/js/palettes.js) 的基础上，调整了光团的运动范围、昼夜配色和天气变化。打开应用时，彩雾从中间散到屏幕边角。 |
| 首页早期视觉实验 | [FLUID](https://github.com/enonforetsam/fluid) · KrackedDevs | 改编了生成等高线的算法，尝试不同的流动纹理。 |
| 联系人与唱片转场 | [Anime.js 4.1.3](https://github.com/juliangarnier/anime) · Julian Garnier | 编排头像、星星和唱片的运动。选中联系人后，周围的星星从各自的位置出发，沿不同长度的弧线收拢到头像旁。 |
| 会合时间选择器 | [React Wheel Picker 1.2.4](https://github.com/ncdai/react-wheel-picker) · ncdai | 把滚轮的圆柱投影、惯性和吸附逻辑移植到 SVG，数字越靠近中线，字号和字重越大。 |
| 三维地图 | [Three.js r180](https://github.com/mrdoob/three.js) · three.js authors | 用于城市、轨道、泊位的三维显示和视角切换。 |

以上开源项目采用 MIT 许可。下方保留各项目的版权声明和许可正文，适用范围为相应的第三方代码。

<details>
<summary>MIT License · 版权声明及许可全文</summary>

```text
MIT License

LUMEN — Copyright (c) 2026 Leonxlnx
FLUID — Copyright (c) 2026 KrackedDevs
Anime.js — Copyright (c) 2025 Julian Garnier
React Wheel Picker — Copyright (c) 2025 ncdai
Three.js — Copyright © 2010-2025 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to
deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
IN THE SOFTWARE.
```

</details>

## 交互参考

介绍页的滚动节奏和文字转场参考了[支付宝 AI Pay](https://aipay.alipay.com/)。联系人星轨参考了 [Codrops 的 SVG 路径动画](https://tympanus.net/codrops/2022/01/19/animate-anything-along-an-svg-path/)，时间滚轮参考了 [Keen Slider 的时间选择示例](https://keen-slider.io/examples#timepicker)。

休闲页参考了 [Vinyls 的唱片抽出动效](https://60fps.design/shots/vinyls-record-slide-out-interaction)、[MD Vinyl 的播放与暂停动效](https://60fps.design/shots/md-vinyl-player-play-pause-interaction)和 [Codrops 的三维音频可视化案例](https://tympanus.net/codrops/2025/06/18/coding-a-3d-audio-visualizer-with-three-js-gsap-web-audio-api/)。

## 模型、数据与图像

- **城市模型**　部分轨道、列车、穹顶和天线来自 [Kenney Space Kit](https://github.com/Hidencod/tge-assets) 和 [kayquer Low Poly City Kit](https://github.com/kayquer/kit-cidade-lowpoly)，采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。
- **天气数据**　城市查询与天气数据来自 [Open-Meteo](https://open-meteo.com/)，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。界面将温度取整，并将天气代码转换为彩雾与雨雪效果。
- **字体**　Inter、DM Sans、Bodoni Moda、Noto Sans CJK SC 和 Noto Serif CJK SC，采用 [SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)。

<details>
<summary>联系人头像 · 10 张照片的摄影师与原作链接</summary>

照片来自 Unsplash，适用 [Unsplash License](https://unsplash.com/license)。

| 画面 | 摄影师与原作 |
| --- | --- |
| 成都兴隆湖，水光 | [Pic Kaca](https://unsplash.com/photos/sparkling-sunlight-on-blue-water-surface-osI_OMgyOac) |
| 粉色花朵 | [Jason Leung](https://unsplash.com/photos/a-close-up-of-a-bunch-of-pink-flowers-tLGn7_soNjM) |
| 黑白小猫 | [Artem Makarov](https://unsplash.com/photos/a-black-and-white-kitten-sitting-on-top-of-a-bed-NKvlpdHEOpY) |
| 云雾中的山峦 | [Florin Beudean](https://unsplash.com/photos/green-trees-on-mountain-during-daytime-RVz1-jch434) |
| 巴库的文化中心 | [Yura Timoshenko](https://unsplash.com/photos/a-large-white-building-with-a-sky-background-eZGGH4pHhSU) |
| 夕阳里的金毛 | [iridial](https://unsplash.com/photos/golden-retriever-in-golden-hour-light-rI080xx-PoU) |
| 阳光穿过林冠 | [Anais Lauret](https://unsplash.com/photos/sunlight-filtering-through-lush-green-forest-canopy-tjgNyRSNFbs) |
| 云间的彩色热气球 | [Marcel Frerick](https://unsplash.com/photos/colorful-hot-air-balloon-soaring-in-a-cloudy-blue-sky-HgEDXNy7evU) |
| 唱针与黑胶唱片 | [Koen Sweers](https://unsplash.com/photos/a-close-up-of-a-record-players-turntable-ixLkoRhYKd8) |
| 粉紫色的云层 | [Fareed Akhyear Chowdhury](https://unsplash.com/photos/pink-and-purple-clouds-against-a-deep-blue-sky-LGmI-DPvNYc) |

</details>

<details>
<summary>唱片架 · 7 张专辑封面出处</summary>

封面用于课程原型的唱片展示，版权由各自权利人保留。下列链接指向专辑页面，封面不适用上面的 MIT 许可。

- [张悬《城市》](https://music.apple.com/tw/album/%E5%9F%8E%E5%B8%82/317557859)
- [张悬《My Life Will…》](https://music.apple.com/tw/album/my-life-will/300117892)
- [张悬《神的游戏》](https://music.apple.com/tw/album/%E7%A5%9E%E7%9A%84%E9%81%8A%E6%88%B2/547978486)
- [惘闻《十万个为什么》](https://music.apple.com/cn/album/%E5%8D%81%E8%90%AC%E5%80%8B%E7%82%BA%E4%BB%80%E9%BA%BC/1536917160)
- [惘闻《八匹马》](https://genjingrecords.bandcamp.com/album/eight-horses)
- [惘闻《看不见的城市》](https://wangwen.bandcamp.com/album/invisible-city)
- [张悬《亲爱的…我还不知道》](https://music.apple.com/tw/album/%E8%A6%AA%E6%84%9B%E7%9A%84-%E6%88%91%E9%82%84%E4%B8%8D%E7%9F%A5%E9%81%93/312524587)

</details>
