# PiliGlass 0.2.6.h · 鸿蒙移植说明

## 版本命名

| 场景 | 写法 | 说明 |
|---|---|---|
| Release tag / 对外版本号 | `v0.2.6.h` / `0.2.6.h` | Git tag 允许点号与字母后缀，可直接使用 |
| HAP 文件名 | `PiliGlass-v0.2.6.h-ohos-arm64-unsigned.hap` | 未签名包，需 DevEco Studio 配签名 |
| `pubspec.yaml` 内部版本 | `0.2.6+1` | Flutter 只接受 `x.y.z+build` 三段数字，四段会报版本格式错误 |

`h` 取 HarmonyOS / HAP 之意，主版本 `0.2.6` 与上游 PiliGlass 最新版 `v0.2.6` 对齐。

## 基线

- 上游仓库：`Xstars3279/PiliGlass`，tag `v0.2.6`（2026-12-29 发布，GPL-3.0）
- 对应 PiliPlus 上游：2.2.1 / 2.2.2-pre
- 本机基线已包含完整 `lib/`、`assets/`、`shaders/`、`third_party/` 源码

## 为什么不能直接 `flutter build hap`

PiliGlass 主工程 `pubspec.yaml` 有 **91 个主依赖**，其中 **18 个是自定义 git fork**：

`audio_service`、`audio_service_mpris`、`audio_session`、`cached_network_image_ce`、`canvas_danmaku`、`catcher_2`、`chat_bottom_container`、`extended_nested_scroll_view`、`flutter_html`、`flutter_smart_dialog`、`flutter_sortable_wrap`、`font_awesome_flutter`、`get`、`material_design_icons_flutter`、`native_device_orientation`、`piliplus_share`、`super_sliver_list`、`webdav_client`

另有 `dependency_overrides` 将 `media_kit` 系列、`flutter_inappwebview_android/windows` 指向自定义分支。这些原生插件目前都没有 ohos 平台实现，直接 `flutter pub get` 会失败。

同时 PiliGlass 要求 `flutter: 3.50.4` / `Dart >=3.14.0`，而 CPF-Flutter 的鸿蒙适配版稳定线为 `3.44.9+ohos-1.0.0`（`3.50.0+ohos-0.0.1-pre` 尚在预览，三方插件仓未跟进）。

## 当前方案（可编译的鸿蒙入口）

采用与 `XRC111/plilplus-flutter-plus` 同源的思路：

1. `pubspec.harmony.yaml` 隔离主工程依赖，只保留纯 Dart 依赖（`dio`、`collection`、`intl`）+ `video_player` / `video_player_ohos`
2. `lib/harmony_main.dart` + `lib/harmony/*.dart` 重建业务层：B 站公开 API、图片缓存、视频播放、弹幕渲染、网格卡片与主题
3. `scripts/harmony/setup-sdk.sh` 与 `fix-profile.cjs` 负责 HarmonyOS Command Line Tools 安装与 `build-profile.json5` 版本对齐
4. `.github/workflows/build-harmonyos.yml` 在 `ubuntu-latest` 上完成 `flutter create --platforms=ohos` → `flutter build hap --release` → 上传 artifact / 发布 Release

已验证的构建工具链组合：`harmonycommando/flutter@oh-3.22.3` + HarmonyOS Command Line Tools `6.0.1.251`（API 21），另保留 CPF-Flutter 分支为候选。

## 后续：接回 PiliGlass 主工程

PiliGlass 的液态玻璃组件位于 `lib/common/widgets/liquid_glass/`（含 `glass_box.dart`、`glass_painters.dart`、`liquid_glass_navigation_bar.dart` 等），依赖 `material_ui`、`flex_seed_scheme` 及主工程内部工具类。接回完整 `lib/main.dart` 前需要：

1. 将 `media_kit` + libmpv 播放器、弹幕、WebView、后台音频、画中画、文件选择等原生插件补齐 ohos 实现（可参考 `dev4harmony/PiliPlus` 的 `ohos` 分支与 `CPF-Flutter` 插件仓）
2. 把 `flutter` 版本从 3.50.4 对齐到可用的 `ohos` 适配版本，并处理 `Platform.isOhos` 分支
3. 迁移 `lib/common/widgets/liquid_glass/` 与弹簧动效到鸿蒙入口，验证着色器与平台视图硬件合成
4. 真机验证与 DevEco Studio 签名

## 致谢

- `Xstars3279/PiliGlass`：本分支上游，液态玻璃与弹簧动效的来源，GPL-3.0
- `XRC111/plilplus-flutter-plus`：鸿蒙入口、构建脚本与工具链调研的开源基础，GPL-3.0
- `dev4harmony/PiliPlus`、`dev4harmony/PiliNara`：鸿蒙平台适配层参考，GPL-3.0
- `CPF-Flutter`：Flutter-OH SDK 与适配插件生态
