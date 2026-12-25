# 花灯湾

船上的两位乘客看着鲸形花灯飞过屋顶。转过身，海湾另一侧还有一座连拱桥。

![金色鲸灯从小船上方升起，掠过月亮，飞向山城。](preview.gif)

[下载离线全景播放器](https://github.com/Haihe2026/iris-360-lantern-bay/archive/refs/heads/main.zip) · [观看 8 秒短片](demo.mp4) · [English](README.md)

### 找找身后的拱桥

1. 解压后，用新版浏览器打开 **index.html**。无需安装依赖、登录或配置密钥。
2. 点 **Play** 跟着鲸灯飞。暂停后拖动画面，也可以选中画面后用方向键转动镜头。点 **Level view** 把地平线放回中间。
3. 在出发画面点 **Turn 180°**。桥中央的拱洞跨过全景图左右两端的接缝。沿着灯串来回拖动，检查桥栏能否连成一线。
4. 面朝鲸灯时，向左转能找到风车，向右转能看到山峰和方帆船。换方向后播放，镜头会保留你选择的相对角度。**Departure** 回到开场，**Flight** 跳到结尾。

[无声短片](demo.mp4)记录其中一条镜头路线，1280 × 720，每秒 24 帧。[全景图](example.png)是开场时刻的完整球面，展开为 4096 × 2048 的 PNG。上方动图是缩小预览。

### 换成自己的全景图

展开 **Open your own panorama**，选择有权使用的 2:1 等距柱状全景图，支持 PNG、JPEG 和 WebP。可以先试包内的 **example.png**。浏览器会将图片缩放到 4096 × 2048，播放时镜头扫过静态画面。点 **Departure** 或 **Flight** 可切回原动画。文件留在当前标签页内。

**Save view** 保存当前取景，输出 1280 × 720 的透视图。**Save 360°** 保存当前时刻完整的 2:1 全景 PNG，转动视线不会改变整张图。外部播放器若未自动识别，请手动选择等距柱状投影。手机内存有限时建议关闭其他标签页。实时预览分辨率低于导出分辨率。

### 做一张起飞前后对照图

保存[出发](before.png)和[飞越山城](after.png)两张图。进入 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=lantern_bay&utm_campaign=before-after-studio&utm_content=before-after-studio)，选入两图，选择 **Side by side**，将画面完整放入后导出 PNG。以钟楼屋顶为标记，观察鲸灯升高了多少。网页工具负责静帧排版，动画和球面取景由离线播放器完成。

[全景创作提示词](prompts.md) · [继续试做其他动态作品](https://github.com/Haihe2026/awesome-ai-motion-examples)

### 画面原理与来源

代码按经纬度画出海湾，每帧重绘花灯、小船、风车叶片和波光。屏幕上的每个像素都对应从相机出发的一条射线。经度首尾相接，纬度从天空延伸到水面，颜色取自周围四个像素。视点固定，可以转头环顾，无法平移到物体背后。

[iris-360 Dev 模型卡](https://huggingface.co/speridlabs/iris-360) · [Sperid Labs 授权条款](https://huggingface.co/speridlabs/iris-360/blob/main/LICENSE.md)

本练习由 iris-360 Dev 的发布启发。作者提供文字或照片生成 360° 全景图的模型，权重另受非商业许可约束。花灯湾由 Teruns 用 JavaScript 自行绘制，未运行模型，未包含模型代码、权重或第三方画作。本仓库的原创代码、插画、短片和文档采用 [MIT 许可](LICENSE)。
