# After Sunset · 落日之后

[简体中文](README.md)　·　**[Download V10 ↓](https://github.com/Lyn-zzj/after-sunset/releases/download/v10/after-sunset-v10.html)**　·　[All four releases](https://github.com/Lyn-zzj/after-sunset/releases)　·　[Download 19-second MP4](https://raw.githubusercontent.com/Lyn-zzj/after-sunset/main/media/coast-road.mp4)

Take a convertible up the coast, park outside the station and ride the train to a flower shop. Or pick up an unclaimed roll of film at the post office. If you follow that thread to the cinema, the photos you took on the way will appear on the big screen.

[![The first and tenth builds on the same coastal road. Download the 19-second gameplay video.](media/coast-road.webp)](https://raw.githubusercontent.com/Lyn-zzj/after-sunset/main/media/coast-road.mp4)

*V1 on the left, V10 on the right. Recorded in-game with scripted controls and camera positions, then edited into a split screen.*

I asked GPT-6.3 Astra in Codex to deliver an explorable city in a single HTML file. The tenth build contains 515 embedded assets. You can finish all 55 objectives across three local stories and the radio campaign offline.

## First drive

**Download the HTML on a computer, open the saved file in desktop Chrome and click 驶入澄湾 to start.** The game is in Chinese. It requires WebGL 2, a keyboard and a mouse. There is no installer or local server. On a phone, try the video above.

**[Personal Noncommercial License](LICENSE.md)** · Free for personal play, technical learning and research. Please share the repository link. Commercial use, redistribution, repackaging for sale and hosting the game for others require separate permission.

| Build | Download | Enter or exit car | What to try |
| --- | ---: | :---: | --- |
| [V10](https://github.com/Lyn-zzj/after-sunset/releases/tag/v10) | **[356.80 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v10/after-sunset-v10.html)** | `F` | Close the roof in a downpour, ride the train or photograph a story. |
| [V7](https://github.com/Lyn-zzj/after-sunset/releases/tag/v7) | [218.92 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v7/after-sunset-v7.html) | `F` | Walk past a storefront and watch the shelves shift behind the glass. |
| [V2](https://github.com/Lyn-zzj/after-sunset/releases/tag/v2) | [70.88 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v2/after-sunset-v2.html) | `E` | Press `G` for the cockpit and drive through the palm shadows. |
| [V1](https://github.com/Lyn-zzj/after-sunset/releases/tag/v1) | [9.88 MiB](https://github.com/Lyn-zzj/after-sunset/releases/download/v1/after-sunset-v1.html) | `E` | Drive from the beach to the port in the first build. |

Pick one **.html** file under **Assets**. GitHub’s automatic Source code archives contain the repository materials only. [SHA-256 checksums](SHA256SUMS) are available for all four files.

Each build passed an offline launch, enter-car and acceleration test in desktop Chrome. V1 tries to fetch four textures from `dl.polyhaven.org` and uses embedded textures offline. V2, V7 and V10 use embedded textures by default. Optional 4K ground textures can be enabled in the pause menu.

## Two stops in V10

| Rain on the windshield | Riding Line 1 |
| --- | --- |
| ![Wipers clearing the convertible windshield](media/rain.jpg) | ![Passengers inside a train](media/train.jpg) |

**Listen to the roof close.** Press `Esc`, open 海岸车库 (garage) and choose 落潮 (convertible). Get in with `F`, switch to the cockpit with `V` and use `F6` to cycle to 海滨阵雨 (rain). Come to a stop and press `O` to toggle the roof. Headphones help you hear the change as the windows close.

**Put a car in the film.** Press `I` to open the journal and follow 第零场. Start at 白沙邮局 (post office) and find the viewpoints in three old photos. Let a passing car slip into one of your shots, then take a seat at 夏日影院 (cinema).

| Framing the cinema | Watching the opening titles |
| --- | --- |
| ![The marquee seen through the in-game viewfinder](media/camera.jpg) | ![The story’s opening titles on the cinema screen](media/cinema.jpg) |

Use `WASD` to move or drive, drag to look around, `E` to interact, `↑` to take calls, `M` for the map and `F1` for key bindings. Saves are local to the browser. Before moving the file or switching browsers or computers, copy the save code under `Esc → 存档码`. Export favorite photos separately.

## Ten iterations

![V1, V2, V7 and V10 on the coastal road, with file sizes in MiB](media/versions.jpg)

| Build | What changed |
| --- | --- |
| V1 | Three connected districts, driving, walking, radio missions and saves. |
| V2 | New characters, vehicles, a cockpit view and detailed road surfaces. |
| V3 | Pedestrian reactions, collisions and recovery after driving into water. |
| V4 | Close-range movement, a night market and a surf shop along the coast. |
| V5 | Headlights reflect on wet roads and wipers clear water from the glass. |
| V6 | Instruments, engine pitch and gear changes respond to the throttle. |
| V7 | Revised foot placement, cloth movement and lit interiors behind shop windows. |
| V8 | Voiced dialogue, distinct neighborhood soundscapes and engine audio that responds to load. |
| V9 | Residents follow routines. A photo studio and a cinema anchor the first local story. |
| V10 | Rail service connects three districts. Six cars and 15 accessible interiors. |

## How the experiment ran

I set the goals, played the builds, gave feedback and authorized cloud GPU jobs. The first build used the `max` setting. Persistent mode started with V2. GPT-6.3 Astra worked in Codex to write and revise code, process assets, build the files and run tests.

- **47 h 04 min** elapsed from the first request to delivery of V10. Main-session turns took about 32 h 20 min combined, including 30 h 31 min in persistent mode. These totals include tool calls and waiting. No new instructions were given during the final 10 h 48 min turn.
- **1.340 billion tokens** were recorded locally across the main session, six sub-sessions and one branch. Counts include context compaction and were deduplicated by response ID. Cached input accounted for 98.94% of input tokens. Output totaled about 3.51 million tokens.
- **49.8 fps** was the ten-minute offline average on an Apple M4 in desktop Chrome with a 1080p window. V10 rendered at 2496 × 1404. The 1% low was about 22.7 fps. WebGL 2 renders the main scene, with optional WebGPU enhancements.

V10 passed 125 regression checks. During a chase, several police cars could still overlap. Quick turns can look stiff, and many distant buildings are façades. To report an issue, include your build, browser and reproduction steps in [Issues](https://github.com/Lyn-zzj/after-sunset/issues).

---

**Lynz · WeChat official account「有效位View」**

Chinese article · [《GPT-6.3 持久模式实测 30 小时：13.4 亿 Token 把单个 HTML 做成一座开放城市》](https://mp.weixin.qq.com/s/L8cbmHVANva4iS1j8mS-Uw)

This repository shares four original playable builds and the experiment notes. The development project, build tools and test scripts remain private. See [Credits](CREDITS.md) and the title screen of each build for third-party attributions and licenses.
