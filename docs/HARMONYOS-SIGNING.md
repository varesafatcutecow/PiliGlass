# 纯血鸿蒙 HAP 签名：为什么云端能解、沙箱不能凭空签

## 结论先说

**纯血 HarmonyOS NEXT 商用真机只信任华为 AGC 签发的商用根证书链，以及绑定了目标设备 UDID 的调试 Profile。** 这不是某个工具的缺陷，而是系统安全设计。因此：

- 沙箱 / CI 没有你的华为开发者账号材料与目标设备 UDID，就不可能产出能在你手机上安装的 HAP；
- 任何声称"免账号、免 UDID、通用证书"的侧载方案，要么只适用于 OpenHarmony 设备 / 模拟器，要么冒用第三方签名身份，真机照样会以 `9568332 sign info inconsistent` 拒绝。

两条独立开源项目与华为官方文档口径一致：

- [guantw/HapSign](https://github.com/guantw/HapSign)：通过华为账号向 AGC 申请调试证书和 Profile，需要设备授权与登录。
- [LeonTing1010/hap-deploy-cli（HapLane）](https://github.com/LeonTing1010/hap-deploy-cli)README 原文：「纯血鸿蒙真机的信任只有 AGC 能发：证书 / Profile 须链到华为商用根……模拟器 / OpenHarmony 设备可用 SDK 自带的 OpenHarmony 测试证书本地自签，但只对模拟器 / OpenHarmony 有效，纯血真机拒（`9568332 sign info inconsistent`）。`verify` 成功不等于真机能装。」
- [华为开发者文档：应用调试签名](https://developer.huawei.com/consumer/cn/doc/App/agc-help-cert-faq-0000002329508280)：调试 Profile 必须绑定已登记的设备 UDID。

Release 中现有的 `PiliGlass-v0.2.6.h-ohos-arm64-ohos-debug-signed.hap` 就是用 OpenHarmony 社区测试链签的，`hap-sign-tool verify-app` 通过，但商用机不信任，仅用于签名结构验证和 OpenHarmony 开发环境。

## 解决办法：签名全部放到 GitHub Actions 云端跑

**你电脑上不需要安装 DevEco、不需要下载工具、不需要运行任何脚本。** 签名流水线在 [.github/workflows/sign-harmonyos.yml](../.github/workflows/sign-harmonyos.yml)，已接入 `ohos` 分支推送事件与手动触发：6 项 Secrets 到位后，推送分支或点一次 `Run workflow` 即自动调用华为官方 `hap-sign-tool.jar` 完成签名、验签并更新 Release 资产与正文；Secrets 未配置时流水线自动跳过，不影响其他构建。私钥只在签名 job 内存在，签完立即覆写删除，发布 job 不接触密钥。

### 只需要在浏览器做三件事

1. **在 AGC 准备材料**（https://developer.huawei.com/consumer/cn/hdc-console ，需实名认证；华为证书服务限制中国大陆 IP，签名前关掉代理）：
   - 在「HAP Provision Profile」里为包名 `io.github.piliglass.piliglass_ohos` 创建**调试 Profile**，选择已登记的设备，下载 `.p7b`；
   - 下载与该 Profile 关联的**调试证书** `.cer`，以及创建证书时的**密钥库** `.p12`（记下别名、密钥库密码、私钥密码）。
   - 设备 UDID：若手机此前已在 AGC 设备列表登记过，直接复用即可，**全程不插线**；若还没登记，需要在 AGC 添加设备时按页面指引取得一次 UDID（这是唯一可能需要碰手机的步骤，且只是读一个序列号，不是在本机跑签名程序）。

2. **把 6 项填入仓库 Secrets**：仓库页 → `Settings` → `Secrets and variables` → `Actions` → `New repository secret`：

   | Secret 名称 | 内容 |
   | --- | --- |
   | `OHOS_SIGNING_CERT_BASE64` | `.cer` 文件内容的单行 base64 |
   | `OHOS_SIGNING_PROFILE_BASE64` | `.p7b` 文件内容的单行 base64 |
   | `OHOS_SIGNING_KEYSTORE_BASE64` | `.p12` 文件内容的单行 base64 |
   | `OHOS_SIGNING_KEY_ALIAS` | `.p12` 中的私钥别名 |
   | `OHOS_SIGNING_KEYSTORE_PASSWORD` | 密钥库密码 |
   | `OHOS_SIGNING_KEY_PASSWORD` | 私钥密码 |

   本机生成单行 base64（只为生成一段文本，不执行签名）：`base64 -w0 application.cer`（macOS：`base64 application.cer | tr -d '\n'`）。

3. **云端自动签发**：Secrets 保存完成后，向 `ohos` 分支推送任意一次提交（或在 `Actions` → `Cloud sign HarmonyOS HAP` → `Run workflow` 手动触发）。完成后 Release `v0.2.6.h` 会多出 `PiliGlass-v0.2.6.h-ohos-arm64-agc-debug-signed.hap` 和对应 `.sha256`，旧的测试链签名包会被移除，避免误下载。

### 手机端安装与限制

- 需要 HarmonyOS 6.0.1（API 21）及以上、开启「开发者模式」。
- 未实名认证调试签名有效期 14 天，实名认证后 180 天，过期需重新签；到期前用同一套 Secrets 再点一次 `Run workflow` 即可。
- 侧载应用的后台保活、省电策略等系统开关可能受限，属鸿蒙系统层设计。

## 附：云端签名命令的本地验证

流水线用的签名参数已在本沙箱用 OpenHarmony 测试材料实测通过（`sign-app` + `verify-app Verify success`），命令形态：

```bash
java -jar hap-sign-tool.jar sign-app \
  -mode localSign -keyAlias "$ALIAS" -keyPwd "$KEY_PWD" \
  -appCertFile application.cer -profileFile profile.p7b \
  -inFile unsigned.hap -outFile signed.hap \
  -signAlg SHA256withECDSA -keystoreFile application.p12 \
  -keystorePwd "$STORE_PWD" -compatibleVersion 18 -signCode 1
java -jar hap-sign-tool.jar verify-app -inFile signed.hap \
  -outCertChain verified.cer -outProfile verified.p7b
```

换成 AGC 材料后命令不变，只是证书链从 OpenHarmony 测试根换成华为商用根、Profile 里的 UDID 换成你的设备，商用真机即可识别。
