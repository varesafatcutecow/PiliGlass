# 纯血鸿蒙 HAP 签名：云端自动签名与真机安装

## 结论先说

**纯血 HarmonyOS NEXT 商用真机只信任华为 AGC 签发的商用根证书链，以及绑定了目标设备 UDID 的调试 Profile。** 这不是某个工具的缺陷，而是系统安全设计。因此：

- 沙箱 / CI 没有你的华为开发者账号材料与目标设备 UDID，就不可能产出能在你手机上安装的 HAP；
- 任何声称「免账号、免 UDID、通用证书」的侧载方案，要么只适用于 OpenHarmony 设备 / 模拟器，要么冒用第三方签名身份，真机照样会以 `9568332 sign info inconsistent` 拒绝。

两条独立开源项目与华为官方文档口径一致：

- [guantw/HapSign](https://github.com/guantw/HapSign)：通过华为账号向 AGC 申请调试证书和 Profile，需要设备授权与登录。
- [LeonTing1010/hap-deploy-cli（HapLane）](https://github.com/LeonTing1010/hap-deploy-cli) README 原文：「纯血鸿蒙真机的信任只有 AGC 能发：证书 / Profile 须链到华为商用根……模拟器 / OpenHarmony 设备可用 SDK 自带的 OpenHarmony 测试证书本地自签，但只对模拟器 / OpenHarmony 有效，纯血真机拒（`9568332 sign info inconsistent`）。`verify` 成功不等于真机能装。」
- [华为开发者文档：应用调试签名](https://developer.huawei.com/consumer/cn/doc/App/agc-help-cert-faq-0000002329508280)：调试 Profile 必须绑定已登记的设备 UDID。

此前 Release 曾附带的 `PiliGlass-v0.2.6.h-ohos-arm64-ohos-debug-signed.hap` 是用 OpenHarmony 社区测试链签的，`hap-sign-tool verify-app` 通过，但商用机不信任，现已从 Release 移除，避免误下载。

## 解决办法：签名全部放到 GitHub Actions 云端跑

**你电脑上不需要安装 DevEco、不需要下载工具、不需要运行任何脚本。** 签名流水线在 [.github/workflows/sign-harmonyos.yml](../.github/workflows/sign-harmonyos.yml)，已接入 `ohos` 分支推送事件与手动触发：4 项必填 Secrets 到位后，推送分支或点一次 `Run workflow`，即自动定位华为官方 `hap-sign-tool.jar`、从 `.p12` 识别私钥别名与 RSA/ECDSA 算法、完成签名与 `verify-app` 验签，然后自动把签名 HAP 上传到 Release 并删除原来的未签名 HAP、同步改写下载说明。Secrets 未配置时流水线自动跳过，不影响其他构建。私钥只在签名 job 内存在，签完立即覆写删除，发布 job 不接触密钥。

整条「签名 → 验签 → 上传签名包 → 替换未签名包 → 改写正文」链路已在隔离测试仓库用真实 GitHub Actions 端到端跑通（`sign` 与 `publish` 两个 job 全绿），产物 SHA-256 一致。

### 只需要在浏览器做三件事

1. **在 AGC 准备材料**（https://developer.huawei.com/consumer/cn/hdc-console ，需实名认证；华为证书服务限制中国大陆 IP，网页下载时需关闭代理）：
   - 在「HAP Provision Profile」为包名 `io.github.piliglass.piliglass_ohos` 创建**调试（Debug）Profile**，把目标手机的 UDID 加入设备列表，下载 `.p7b`；
   - 下载与该 Profile 关联的**调试证书** `.cer`，以及创建证书时的**密钥库** `.p12`（记下密钥库密码）。
   - 设备 UDID：若手机此前已在 AGC 设备列表登记过，直接复用即可，**全程不插线**；若未登记，在 AGC 添加设备时按页面指引获取一次 UDID（只是读一个设备序列号，不是在本机跑签名程序）。
   - 发布（Release）Profile 用于上架与分发，不绑定设备 UDID，不保证能直接侧载到真机；本分支目标是真机安装，请使用调试 Profile。

2. **把 4 项必填填入仓库 Secrets**：仓库页 → `Settings` → `Secrets and variables` → `Actions` → `New repository secret`：

   | Secret 名称 | 必填 | 内容 |
   | --- | --- | --- |
   | `OHOS_SIGNING_CERT_BASE64` | 是 | `.cer` 文件内容的 base64（单行、带换行均可） |
   | `OHOS_SIGNING_PROFILE_BASE64` | 是 | `.p7b` 文件内容的 base64 |
   | `OHOS_SIGNING_KEYSTORE_BASE64` | 是 | `.p12` 文件内容的 base64 |
   | `OHOS_SIGNING_KEYSTORE_PASSWORD` | 是 | `.p12` 密钥库密码 |
   | `OHOS_SIGNING_KEY_ALIAS` | 否 | `.p12` 中应用私钥别名；留空时云端自动从 `.p12` 识别 |
   | `OHOS_SIGNING_KEY_PASSWORD` | 否 | 私钥密码；留空时默认与密钥库密码相同 |
   | `OHOS_SIGNING_COMPATIBLE_VERSION` | 否 | 签名兼容版本，默认 `18` |

   本机生成单行 base64（只为生成一段文本，不执行签名）：`base64 -w0 application.cer`（macOS：`base64 application.cer | tr -d '\n'`）。

3. **云端自动签发**：Secrets 保存完成后，向 `ohos` 分支推送任意一次提交（或在 `Actions` → `Cloud sign HarmonyOS HAP` → `Run workflow` 手动触发）。完成后 Release `v0.2.6.h` 会产出 `PiliGlass-v0.2.6.h-ohos-arm64-agc-debug-signed.hap` 与对应 `.sha256`，并自动移除未签名 HAP，实现「把装不上的包换成签名包」。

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
  -signAlg "$SIGN_ALG" -keystoreFile application.p12 \
  -keystorePwd "$STORE_PWD" -compatibleVersion "$COMPAT" -signCode 1
java -jar hap-sign-tool.jar verify-app -inFile signed.hap \
  -outCertChain verified.cer -outProfile verified.p7b
```

其中 `$SIGN_ALG` 由 `.p12` 私钥算法自动决定（ECDSA → `SHA256withECDSA`，RSA → `SHA256withRSA`）。换成 AGC 材料后命令不变，只是证书链从 OpenHarmony 测试根换成华为商用根、Profile 里的 UDID 换成你的设备，商用真机即可识别。
