<div align="center">
    <img width="160" height="160" src="assets/images/logo/logo.png">
</div>

<div align="center">
    <h1>PiliGlass</h1>
    <p>液态玻璃风格的第三方 B 站客户端，基于 <a href="https://github.com/bggRGjQaUbCoE/PiliPlus">PiliPlus</a> 的界面改版</p>

![GitHub release](https://img.shields.io/github/v/release/Xstars3279/PiliGlass?include_prereleases&label=release)
![GitHub downloads](https://img.shields.io/github/downloads/Xstars3279/PiliGlass/total)
![License](https://img.shields.io/github/license/Xstars3279/PiliGlass)

</div>

<br/>

## 这是什么

PiliGlass 是 [PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus) 的一个分支。PiliPlus 的功能、接口和播放能力都原样保留，PiliGlass 只在这之上重新做了界面和交互：

- 💧 **液态玻璃**：悬浮的玻璃底栏、平板/横屏的玻璃侧栏、玻璃评论面板，边缘会折射背后的内容
- 🌊 **弹簧动效**：按压回弹、页面视差转场、面板吸附、卡片依次浮现，动画都由弹簧驱动
- 🎨 **统一的设计语言**：大标题、圆角分组列表、胶囊标签栏，全应用一致
- 🎬 **播放页**：封面取色的氛围背景、可拖拽的玻璃评论面板、全屏底部弹幕栏
- ⬇️ **应用内更新**：多连接下载、内置安全 DNS、后台下载、SHA-256 校验
- ⚙️ **可开关**：每项新特性都在「设置 › PiliGlass 特性」里有独立开关，关掉即回到 PiliPlus 原版的样子

功能上的问题（播放、登录、接口等）大多来自上游，修复也会定期从 PiliPlus 同步过来。

<br/>

## 一点感慨

翻 PiliGlass 的更新日志，看到 v0.2.6 里有一行：全库 80 多处弹窗，统一改成 34dp 的连续圆角。

80 多处。

一个一个点开，改完，再看一遍，不满意再改。没有需求单，也没有赞助页，改的是多数人未必会留意的圆角。

再往下翻，v0.1.4 修的是 #3 和 #4，v0.2.3 把设置分组重新理过。12 个版本，几乎每一条都写着「又磨了一点」。star 数停在 31，上游 PiliPlus 两万三千。

现在 AI 几分钟就能写出一段看着很漂亮的玻璃动效。可它不知道深夜里自己盯着屏幕、觉得「不对，还差一点」是什么滋味，也不知道把刚改好的东西推倒重来是什么滋味。那种判断，只有反复否过自己的人才有。

这个仓库的纯血鸿蒙部分，是按 GPL-3.0 拿 PiliGlass 的开源代码另起的一支。HAP 编出来的时候，刚好过了 2027 年的零点。

新年头一件事，是把一个 31 星项目的玻璃和动效带进鸿蒙。听着有点笨，但挺值。这么好看的界面，不该只留在 Android 上，也不该埋在 2026 年最后一天里。

他按自己的节奏来就好。

<br/>

## 关于这个分支：`0.2.6.h`

- **基线**：PiliGlass `v0.2.6`（同步上游 PiliPlus 2.2.1 / 2.2.2-pre，源码全部开源，GPL-3.0）
- **版本**：对外发布号 `0.2.6.h`（tag `v0.2.6.h`）；`pubspec.yaml` 只接受 `x.y.z+build` 三段数字，因此工程内部版本写 `0.2.6+1`
- **产物**：未签名 HAP（`PiliGlass-v0.2.6.h-ohos-arm64-unsigned.hap`），真机安装需经 GitHub Actions 云端用 AGC 材料签名，见 [docs/HARMONYOS-SIGNING.md](docs/HARMONYOS-SIGNING.md)
- **构建**：见 [.github/workflows/build-harmonyos.yml](.github/workflows/build-harmonyos.yml) 与 [docs/HARMONYOS.md](docs/HARMONYOS.md)

### 当前能跑到哪一步

PiliGlass 主工程有 91 个主依赖，其中 18 个是自定义 git fork（含 `media_kit` 系列、`audio_service`、`canvas_danmaku`、`flutter_inappwebview` 等），这些插件目前都没有 ohos 实现，主工程 `lib/main.dart` 还不能直接编译成 HAP。

因此本分支先用纯 Dart 依赖 + `video_player_ohos` 重建了一套可在 Flutter-OH 上编译的鸿蒙入口（首页推荐 / 热门 / 排行 / 搜索 / 动态、视频详情、播放与弹幕），**已实际编译出未签名 HAP**（19 MB，包名 `io.github.piliglass.piliglass_ohos`，最低 HarmonyOS 6.0.1 / API 21）。包已通过结构校验，但**尚未在真机运行**，也尚未用 AGC 材料完成真机签名；等插件生态补齐后再逐步换回主工程的 `lib/` 完整入口与液态玻璃组件库。具体清单和进度记在 [docs/HARMONYOS.md](docs/HARMONYOS.md)。

### 致谢

鸿蒙入口与构建脚本建立在 [XRC111/plilplus-flutter-plus](https://github.com/XRC111/plilplus-flutter-plus) 的开源工作之上，平台层适配参考 [dev4harmony/PiliPlus](https://github.com/dev4harmony/PiliPlus) 与 [dev4harmony/PiliNara](https://github.com/dev4harmony/PiliNara)，在此致谢。

<br/>

## 下载

**注意：纯血鸿蒙商用真机需要华为 AGC 签发的证书与绑定本机 UDID 的调试 Profile，未签名包和 OpenHarmony 测试链签名包都不能直接点安装。** 签名已改为 GitHub Actions 云端完成，**不需要在本机运行任何签名工具**；只需在 AGC 网页下载证书 / Profile / 密钥库，填进仓库 Secrets 后点一次 `Run workflow`，云端即自动签出可在已登记设备安装的 HAP 并更新 Release。完整步骤见 [docs/HARMONYOS-SIGNING.md](docs/HARMONYOS-SIGNING.md)。需要 HarmonyOS 6.0.1（API 21）及以上系统。

本分支从 [Releases](https://github.com/varesafatcutecow/PiliGlass/releases) 下载 `PiliGlass-v0.2.6.h-ohos-arm64-unsigned.hap`（未签名，云端签名的输入）或云端签名产出的 `PiliGlass-v0.2.6.h-ohos-arm64-agc-debug-signed.hap`，以及对应的 `.sha256` 校验文件；另附 `PiliGlass-OHOS-DevEco-signing.zip` 供 DevEco Studio 打开查看工程。仍是预览版。

原始 **Android arm64** 安装包请到上游 [PiliGlass Releases](https://github.com/Xstars3279/PiliGlass/releases) 下载。PiliGlass 的包名与 PiliPlus 不同，两者可以同时安装，互不影响。

<br/>

## 反馈

欢迎在 [Issues](https://github.com/Xstars3279/PiliGlass/issues) 反馈问题和建议。提交前可以先确认一下：

- 界面、动效、玻璃效果相关的问题 → 这里
- 在 PiliPlus 原版上也能复现的问题 → 更适合反馈给 [PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus/issues)

<br/>

## 声明

此项目是个人为了兴趣而开发，仅用于学习和测试，请于下载后 24 小时内删除。
所用 API 皆从官方网站收集，不提供任何破解内容。

<br/>

## 致谢

PiliGlass 站在这些项目的肩膀上，没有它们就没有这个应用：

- [bggRGjQaUbCoE/PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus)：PiliGlass 的上游，几乎所有功能都来自这里
- [orz12/PiliPalaX](https://github.com/orz12/PiliPalaX)：PiliPlus 的上游
- [guozhigq/pilipala](https://github.com/guozhigq/pilipala)：最初的原作
- [SukiSU-Ultra/SukiSU-Ultra](https://github.com/SukiSU-Ultra/SukiSU-Ultra)：液态玻璃底栏和折射效果移植自这里
- [Kyant0/AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass)：液态玻璃折射算法的原作
- [compose-miuix-ui/miuix](https://github.com/compose-miuix-ui/miuix)：液态玻璃底栏的原型
- [chen08209/prism_ui](https://github.com/chen08209/prism_ui)（[FlClash](https://github.com/chen08209/FlClash) 的 UI 库）：底栏指示块的弹簧、拉伸和回弹动效改编自这里
- [bilibili-API-collect](https://github.com/SocialSisterYi/bilibili-API-collect)
- [media-kit](https://github.com/media-kit/media-kit)
- [flutter_meedu_videoplayer](https://github.com/zezo357/flutter_meedu_videoplayer)
- [dio](https://pub.dev/packages/dio)
- 以及更多开源库

感谢各位作者的开源精神。

<br/>

## 许可证

与上游相同，以 [GPL-3.0](LICENSE) 协议开源。

PiliGlass 是 PiliPlus 的修改版本，自 2026 年起由 Xstars3279 修改，主要改动在界面和交互，每一处改动都记录在 git 历史中。仓库中包含的第三方代码（液态玻璃、Flutter 框架、Anime4K 等）及其协议见 [NOTICE](NOTICE)，协议原文在 [LICENSES](LICENSES) 目录；应用内可在「关于 › 开源许可」查看所有依赖的协议。
