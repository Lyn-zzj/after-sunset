# 落日之后 · After Sunset

[English](README.en.md)　·　**[下载第十版 HTML ↓](https://github.com/Lyn-zzj/after-sunset/releases/download/v10/after-sunset-v10.html)**　·　[四个发行版](https://github.com/Lyn-zzj/after-sunset/releases)　·　[下载 19 秒实机对照 MP4](https://raw.githubusercontent.com/Lyn-zzj/after-sunset/main/media/coast-road.mp4)

在澄湾市，你可以开着敞篷车沿海岸兜风，也可以把车停在站外，坐城铁去花店。在邮局领到一卷没人认领的底片后，沿着旧照片找回三个机位。等你走进影院，银幕上放的就是你亲手拍下的画面。

[![同一条海滨路，左边是第一版，右边是第十版。点击下载 19 秒实机视频](media/coast-road.webp)](https://raw.githubusercontent.com/Lyn-zzj/after-sunset/main/media/coast-road.mp4)

*同一条海滨路，左为首版，右为第十版。实机录制，固定操作与机位，分屏剪辑。*

我让 Codex 里的 GPT-6.3 Astra 把城市、车辆、剧情和声音全部装进一个 HTML 文件。第十版内嵌 515 份资源，三篇手记和电台主线共 55 段任务，断网也能走到结局。

## 第一次上路

**用电脑下载上方的 HTML，保存后用桌面 Chrome 打开，点「驶入澄湾」。** 只需一个文件，无需安装或启动服务器。游戏使用中文、键盘和鼠标，需要 WebGL 2。手机上建议先看视频。

**[个人非商业使用许可](LICENSE.md)**　仅供个人免费体验、技术学习与研究。欢迎分享仓库链接。商用、二次发行、重新打包销售或对外部署运营须另获授权。

| 版本 | 单文件下载 | 上下车 | 值得一试 |
| --- | ---: | :---: | --- |
| [第十版](https://github.com/Lyn-zzj/after-sunset/releases/tag/v10) | **[356.80 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v10/after-sunset-v10.html)** | `F` | 在雨里合篷、坐城铁、拍下电影结尾 |
| [第七版](https://github.com/Lyn-zzj/after-sunset/releases/tag/v7) | [218.92 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v7/after-sunset-v7.html) | `F` | 贴着橱窗走，看玻璃后货架的纵深 |
| [第二版](https://github.com/Lyn-zzj/after-sunset/releases/tag/v2) | [70.88 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v2/after-sunset-v2.html) | `E` | 按 `G` 进驾驶席，看树影扫过车身 |
| [第一版](https://github.com/Lyn-zzj/after-sunset/releases/tag/v1) | [9.88 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v1/after-sunset-v1.html) | `E` | 从海边一路开到港口，看看最初的城市 |

每版单独下载即可。GitHub 自动提供的 **Source code** 压缩包只含仓库资料，游戏在 **Assets** 下的 `.html` 文件里。可用 [SHA-256 校验值](SHA256SUMS) 核对下载。

四个版本均已用桌面 Chrome 断网测试启动、上车和加速。首版会尝试从 `dl.polyhaven.org` 获取四张高清贴图，离线时使用内置贴图。其余三版默认使用内置贴图，在暂停菜单中可选联网 4K 地表。

## 在第十版里试试这两件事

| 雨中的驾驶席 | 穿过楼群的城铁 |
| --- | --- |
| ![落潮驾驶席的前窗积水与雨刷](media/rain.jpg) | ![一号线列车的车厢和乘客](media/train.jpg) |

**听雨声。** 按 `Esc` 进「海岸车库」，换上「落潮」。按 `F` 上车，`V` 切驾驶席，`F6` 切到海滨阵雨。停稳后按 `O` 收放软篷，戴耳机听车窗合上那一刻。

**拍电影。** 按 `I` 打开手记，跟踪「第零场」。从白沙邮局出发，沿着三张旧照片找回取景点。试着让一辆车闯进镜头，再去夏日影院看看。

| 在街上取景 | 在影院入座 |
| --- | --- |
| ![透过取景框拍影院门头](media/camera.jpg) | ![夏日影院里亮起第零场片头](media/cinema.jpg) |

`WASD` 移动或驾驶，鼠标拖动环视，`E` 互动，`↑` 接听来电，`M` 打开地图，`F1` 查看键位。进度保存在本机浏览器。换电脑、换浏览器或移动文件前，先在 `Esc` 菜单里复制存档码。任务照片请单独另存。

## 十次交付

![第一、二、七、十版的海滨路实机截图与文件体积](media/versions.jpg)

| 版本 | 当时解决的问题 |
| --- | --- |
| V1 | 跑通三个街区、开车和步行切换、电台任务与存档。 |
| V2 | 更换人物和车辆模型，加入驾驶席和地面细节。 |
| V3 | 补上行人反应、车辆碰撞和落水后的处理。 |
| V4 | 改进近身动作和闪避，沿岸多了夜市和冲浪店。 |
| V5 | 雨天路面能映出车灯，雨刷可以刮开挡风玻璃上的水。 |
| V6 | 仪表、转速和换挡声开始跟随油门一起变化。 |
| V7 | 调整脚步、衣料和橱窗光照，走近店面能看到玻璃后的陈设。 |
| V8 | 加入剧情配音、街区环境声和随负载变化的引擎声。 |
| V9 | 白沙湾居民有了作息，照相馆和影院串成第一篇手记。 |
| V10 | 城铁连起三片街区，车库扩至六款车，15 处室内可进入。 |

## 这次实验怎么算

我确定玩法和交付条件，试玩后提修改意见，授权使用云端显卡。首版使用 `max` 档，从第二版开启持久模式。GPT-6.3 Astra 在 Codex 中编写和修改代码、处理素材、构建文件并运行测试。

- **47 小时 04 分**是从提出需求到第十版交付的跨度。主会话各轮合计约 32 小时 20 分，其中持久模式约 30 小时 31 分，包含工具运行与等待。最后一轮约 10 小时 48 分，作者没有追加指令。
- **13.40 亿 Token** 来自主会话、6 个子会话和 1 个分支的本机记录，按响应编号去重，计入上下文压缩。98.94% 的输入命中缓存，输出约 351 万 Token。
- **49.8 帧/秒** 是第十版在 Apple M4、桌面 Chrome、1080p 窗口下断网漫游十分钟的平均值。实际绘制 2496 × 1404，最慢 1% 帧折算约 22.7 帧/秒。引擎使用 WebGL 2，部分效果可用 WebGPU 增强。

第十版通过了 125 组回归测试。实机追逐时，几辆警车仍可能挤在同一个位置。快速转身时人物动作偶尔生硬，远处很多楼也只有外观。欢迎在 [Issues](https://github.com/Lyn-zzj/after-sunset/issues) 留下版本、浏览器和复现步骤。

---

**Lynz · 微信公众号「有效位View」**

[《GPT-6.3 持久模式实测 30 小时：13.4 亿 Token 把单个 HTML 做成一座开放城市》](https://mp.weixin.qq.com/s/L8cbmHVANva4iS1j8mS-Uw)

本仓库公开四份原始可玩文件和实测资料。开发工程、构建工具与测试脚本保留在本地。第三方素材的署名与许可见 [制作与素材](CREDITS.md) 及各版标题页。
