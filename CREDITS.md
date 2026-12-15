# 制作与素材 · Credits

《落日之后》是 Lynz 在「有效位View」记录的一次独立游戏实验。作者确定玩法和交付条件，试玩各版并提出修改意见。GPT-6.3 Astra 在 Codex 中完成实现、构建和测试。各版本保留当时的资源和署名，标题页的「制作与素材」可直接查看。

Lynz directed and tested the project for 有效位View. GPT-6.3 Astra worked in Codex on implementation, builds and tests. Open **制作与素材** on each title screen for that build’s credits. The screenshots and driving comparison in this repository come from the game.

The original project has no blanket open-source license. The following components and assets retain their own terms.

[游戏的个人非商业使用许可 · Personal Noncommercial License for the game](LICENSE.md)

## 角色与场景 · People and environments

- **V1** · [Casual People by Vinish.dev](https://vinish.dev/free-3d-models/casual-people), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Man in Hoodie, Woman in Denim Jacket, Man in Shorts and Cap, and Woman in Summer Dress. Changes include proportions, animation timing and clothing colors.
- **V2, V7, V10** · [Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox) (MIT). Adaptations include mesh refinement, poses, expressions, stride and material changes.
- **V7, V10** · Motion data from the [CMU Graphics Lab Motion Capture Database](https://mocap.cs.cmu.edu/), funded by NSF EIA-0196217. Jump and boxing motions were retargeted to the game skeleton and adjusted at runtime.
- **All four builds** · [Poly Haven](https://polyhaven.com/license) (CC0). Depending on the version, assets include skies, ground textures, plants, props and interior panoramas.

## 车辆 · Vehicles

V2, V7 and V10 use models distributed via [SceneView](https://github.com/sceneview/sceneview/blob/main/assets/CREDITS.md). The models below are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| Model | Creator |
| --- | --- |
| [1975 Porsche 911 (930) Turbo](https://sketchfab.com/3d-models/free-1975-porsche-911-930-turbo-8568d9d14a994b9cae59499f0dbed21e) | Lionsharp Studios / Karol Miklas, vehicle design by Porsche AG |
| [1995 Fiat Punto GT](https://sketchfab.com/3d-models/free-1995-fiat-punto-gt-48db6facb4b64e99b60f36b8c01185e1) | Lionsharp Studios / Karol Miklas |
| [2020 Peugeot 2008](https://sketchfab.com/3d-models/2020-peugeot-2008-93efd164d3374295a8ac04c36e329429) | David_Holiday |
| [Bicycle](https://sketchfab.com/3d-models/bicycle-197dd882a69846e0825e80566996cbba) | TheDrone |
| [Old Scooter](https://sketchfab.com/3d-models/old-scooter-5e9b5072b2224ba982366490ad5f31d9) | Nadia Ribitis |

Materials, scale, steering, plates, geometry and lighting were adapted for the game. The two-wheelers were reassembled and rigged for riding. These credits also apply to depictions of the models in the gameplay recordings.

## 声音 · Sound

V10 includes edited field recordings and synthesized dialogue. [Idle and Rev – Engine.wav](https://freesound.org/people/wikusv/sounds/232272/) by **wikusv**, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), was excerpted, equalized, synchronized to engine cycles and mixed with other sounds. The other 28 Freesound recordings are CC0. See **制作与素材 → 录音与作者** for the individual links and credits.

Dialogue and radio announcements were synthesized with [Kokoro v1.1](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh) and edited for playback. The voice model is not distributed with the game.

## 组件 · Software

[Three.js r170](https://github.com/mrdoob/three.js/blob/r170/LICENSE) (MIT) powers all four builds. V2, V7 and V10 also include [fflate](https://github.com/101arrowz/fflate) (MIT). V7 and V10 use [Basis Universal](https://github.com/BinomialLLC/basis_universal) (Apache 2.0). The corresponding license texts are embedded in the HTML files.
