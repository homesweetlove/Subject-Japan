<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# SUBJECT:JAPAN — 面向韩国旅客的离线日本旅行应用

**SUBJECT:JAPAN** 是一款面向韩国旅客的离线优先日本旅行工具应用（일본 여행 앱），使用 **React Native、Expo SDK 57 和 TypeScript** 构建。它把日语购物短语、已保存的服装尺码、设备端韩语↔日语翻译（ML Kit）、Suica/PASMO/ICOCA NFC 读取、免税与汇率计算器、优惠券和旅行工具保存在设备上，并且没有账户服务器。

[![Download Android test APK](https://img.shields.io/badge/Android-Download%20APK-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![View releases](https://img.shields.io/badge/GitHub-All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

[![Quality](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml)
![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-555555)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **项目状态（2026年11月25日）：** 核心功能实现已完成，开发者已在日本行程中（2026年11月21–23日）完成实地测试。最新的独立运行 Android ARM64 测试 APK 于 11月25日从 `27e2ec8` 发布。该安装包为测试签名，不是 Play Store 发行版。目前没有已签名的 iPhone 安装包。[发布状态与 SHA-256](docs/release-status.md)。

[Web 测试截图](https://homesweetlove.github.io/work.html#subject-japan) · [截图来源](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="出示尺码询问"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="选择硬币"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="核对行李清单"></a>

## 为什么需要这个应用

在日本商店交谈时，查找购物短语并反复输入相同的服装尺码很困难。即使网络不佳，应用也会把尺码和已编写的短语保留在本地。核心流程是 **保存尺码 → 选择购物短语 → 出示日语 → 收藏以便重启后再次使用**。自由文本翻译需要专用原生构建以及已下载的设备端模型。

示例：保存上衣尺码 `44` → 尺码/库存 → “Do you also have this in size 44?” → `この商品の44サイズはありますか？`

**没有账户服务器或登录。** 当前的注册体验只是本地资料引导。由于尺码因品牌和国家而异，应用不会自动换算尺码。必要时请包含单位，例如 `24 cm` 或 `28 inch`。

## 功能

### 翻译与购物短语（일본어 번역）

- 按场景内置的双向韩语/日语短语包，支持本地尺码替换和全屏“出示”卡片
- 在专用原生应用中使用设备端 **Google ML Kit** 模型进行自由输入的韩语↔日语翻译（无需 API 密钥、Firebase 项目或付费翻译 API）
- 相机/照片翻译：日语/韩语 OCR → 编辑 → 设备端翻译（照片不会上传）
- 语音对话：设备端语音识别 → 原文确认 → 翻译 → 系统 TTS，并保留双向对话记录
- 23 条预写短语包条目提供三种表达级别。ML Kit 自由文本翻译没有语气控制 API，因此不支持任意礼貌程度转换
- 可在原始资料尺码旁显示可选的日本购物尺码估计，并提供韩国/日本服装与鞋码对照表

### 卡片与会员钱包

- 通过 NFC（FeliCa）读取实体 **Suica/PASMO/ICOCA** 卡，保留最新余额和最多 20 条交易记录，管理最多 20 张卡的名称，并显示韩元换算
- 卡片钱包：从照片或相机扫描静态二维码和条形码（包括 Visit Japan Web 二维码），或输入会员编号或 HTTPS 链接。最多 40 张卡保存在设备上。静态码不能替代动态二维码或商户认证

### 优惠券（일본 쿠폰）

- 带搜索、筛选和日本时间到期检查的官方优惠目录。目录包含 13 项已于 11月20日重新核对条款的优惠，包括 Don Quijote、Bic Camera/Kojima、EDION、Sugi Pharmacy、Satsudora、Hankyu Guest/VIP 和 Mitsukoshi Isetan
- 优惠券刷新会在按需请求时，或可选地在打开优惠券标签页时，下载并验证公开的版本化目录与来源核对状态；如果没有更新的有效数据，则保留离线目录
- 附近优惠券使用 OpenStreetMap 中登记的商店。在获得同意后，搜索会把约按 100 m 取整的坐标发送到 Overpass。实际发放与核销仍取决于商户条件。[来源与更新政策](docs/coupons.md)

### PAY 与免税计算器（면세·환율）

- 可选的参考汇率刷新（默认关闭）、手动汇率，以及 JPY↔KRW 换算
- 连续折扣 / 免税 / 事后退税 / 手续费 / 返现计算器、warikan（分账）计算器，以及尽量减少找回硬币的硬币钱包优化
- 针对 2026-11-01 起退税方式的新免税指南、各机场海关自助机与现金退税说明、商店退税方式，以及免税小票与海关限额追踪器（90 天期限、韩国 $800 入境免税额）
- 仅 Android 的设备端 OCR 会从价签和小票中建议日元金额；用户需明确选择候选值
- 面向 Travelog、Travel Wallet 和 Toss 的日本 ATM 手续费与旅行卡取现指南
- 带每日、总计和分类合计以及韩元换算的支出记录

### 旅行工具（여행 일정·막차）

- **今天：** 日本时间、JMA 天气（当前气温和 3 日预报）、日本公共假日、震度 3 以上的 JMA 地震、下一项行程和机场末班车倒计时
- 原生应用中的本地通知：已保存末班车发车前 30 分钟和发车时刻，以及行程项目前 30 分钟 / 1 小时 / 2 小时。没有服务器或推送令牌；预订编号、备注和地址不会出现在锁屏通知中
- 路线、出租车和列车状态；行程与预订条目（最多 200 条）；出发倒计时和机场提醒
- 六个机场的机场末班车计时器和 JST 时钟。**末班车时刻不会自动采集**；你需要输入从官方时刻表核实的时间。[旅行功能设计与来源](docs/travel.md)
- 餐厅短语、otoshi 计算器、过敏卡片、拉面偏好生成器、交通通票盈亏平衡计算器、礼仪指南（温泉、神社、酒店）、紧急 SOS 联系人、JSON 备份和行李清单

**在 `27e2ec8` 的验证。** 日本实地测试之后，开发者完善了优惠券刷新处理，并对齐了 Expo SDK 57 的补丁版本。11月25日的运行通过了类型检查、单元测试、Expo Doctor、打包生成和浏览器 E2E。Android 与 iOS 模拟器构建均已通过。已签名的 iPhone 安装和各项硬件功能仍需单独测试。[运行历史](docs/release-status.md) · [设备检查清单](docs/device-validation.md)

**在将 iPhone 版本称为可用于生产之前仍需完成：** 已签名的 iPhone 构建、双向离线翻译检查、相机和麦克风测试、Apple NFC Tag Reading 权限验证、真实 Suica/PASMO/ICOCA 扫描，以及通知测试。

## 架构

共享的 React Native 界面和领域逻辑位于提供方接口之后。本地 Swift/Kotlin Expo 模块提供 ML Kit 翻译、OCR、语音识别和 NFC。Android 专用构建将数据存储在 Room 中；iOS、Expo Go 和 Web 在同一 v1 JSON 契约下使用 AsyncStorage。

```mermaid
flowchart LR
  UI[React Native screens] --> TX[translateText]
  TX --> PACK[Built-in phrase packs]
  TX --> TP[TranslationProvider]
  TP --> ML[ML Kit Swift / Kotlin]
  UI --> TOOLS[subject-travel: OCR, speech, NFC]
  UI --> STORE[Local repository]
  STORE --> ROOM[Android Room]
  STORE --> AS[iOS / Expo Go / web AsyncStorage]
```

流程是 UI → `translateText` → `TranslationProvider` → 原生适配器。内置短语包会在任何提供方调用之前于本地处理。提供方只接收句子和语言对，不接收资料对象。不存在在未经同意的情况下发送原文的自动云端回退。

## 快速开始

使用 Node.js 22.13 或更高版本（已用 Node 24 验证）以及 npm。

```sh
npm ci
npm run web          # browser preview
npm start            # Expo development server
npm run android      # Android SDK/JDK environment: native build and run
npm run ios          # macOS + Xcode + CocoaPods: native build and run
```

更改原生模块后需要重新构建。部署到实体 iOS 设备需要 Apple 签名。

### Android 测试 APK

从 [GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases) 下载 [11月25日 Android 测试 APK](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk)。它面向 ARM64 Android 设备，无需开发服务器或 Expo Go 即可运行。安装后的应用名称是 **Subject Japan Test**。仅用于测试的软件包 `com.subjectjapan.app.preview` 会把数据与正式应用分开保存。该 APK 使用 Expo 模板测试签名，不是 Play Store 发行版。

之后的测试 APK 可通过 GitHub Actions 的 **Android test APK → Run workflow** 生成。该工作流会验证打包包含情况、签名和软件包 ID，然后将 APK 和 SHA-256 发布到 GitHub 预发布。

### 翻译模型

1. 在专用原生应用中打开翻译界面。
2. 连接 Wi-Fi 并点按 `Download`。韩语和日语模型各为数十兆字节。
3. 应用显示 `Offline translation ready` 后，即可使用自由输入翻译。
4. 安装完成后，模型可在无网络时工作。内置旅行短语不需要安装模型。

模型下载仅由明确的按钮触发，并且不允许通过蜂窝数据下载。ML Kit 在韩语↔日语之间可能使用英语作为中间语言，因此翻译质量存在限制。

### EAS Build（可选）

`eas.json` 包含 development、preview 和 production 配置。仅在已准备好 Expo 账户关联和签名的环境中运行。

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## 技术栈

| 层级 | 选择 |
| --- | --- |
| 应用 | React Native 0.86, Expo SDK 57, React 19, TypeScript |
| 翻译 | 通过 `modules/subject-translator`（Swift/Kotlin）进行 Google ML Kit 设备端翻译 |
| 设备功能 | `modules/subject-travel`：Android ML Kit / Apple Vision OCR、语音识别、NFC |
| 存储 | Android Room（`modules/subject-local-store`），以及 iOS、Expo Go 和 Web 上的 AsyncStorage |
| 码 | 用于二维码和条形码扫描的 `@zxing/library` |
| 测试 | Vitest, Playwright, Expo Doctor |
| CI | GitHub Actions: Quality, Native builds, Android test APK |

| 运行环境 | 支持范围 |
| --- | --- |
| 专用 Android/iOS 构建 | 通用文本设备端翻译 + 全部本地功能 |
| Expo Go | 内置短语包、尺码、优惠券、末班车工具、指南（AsyncStorage） |
| Web | 内置短语包、尺码、优惠券、末班车工具、指南（浏览器存储） |

最低 iOS 目标为 16.4。当该功能不可用时，Web 和 Expo Go 不会把任意文本显示为已翻译。

## 仓库结构

```text
App.tsx                           app shell, tabs, profile entry, serialized state changes
src/domain/models.ts              language/profile/translation/stored-data types
src/features/translation/         translation UI, input validation, provider contract, platform adapters
src/features/phrases/             bidirectional phrase packs by situation, local size substitution
src/features/profile/             first-run onboarding and user page
src/features/coupons/             official-benefit catalog, filters/date checks, nearby stores
src/features/today/               JMA weather, holidays, earthquakes, local notifications
src/features/trip/                airport routes, JST countdowns, itinerary, etiquette, emergency
src/features/cards/               FeliCa record validation/parsing, multi-card management
src/features/membership/          local membership codes and barcode rendering
src/features/pay/                 exchange-rate/discount/tax-free/refund/cashback calculations
src/features/tools/               OCR/voice/NFC native adapters
src/features/guides/              concert/guest-VIP guidance, packing checklist
src/storage/                      versioned local storage, validation, backup restore
src/ui/                           design system and shared components
modules/subject-translator/       ML Kit Swift/Kotlin Expo module
modules/subject-local-store/      Android Room local DB and Expo bridge
modules/subject-travel/           Android ML Kit / Apple Vision OCR, speech recognition, NFC
tests/                            unit tests
e2e/                              browser user-flow tests
.github/workflows/                quality checks and Android/iOS native compilation
docs/                             architecture, privacy, travel, coupons, release status
```

`android/` 和 `ios/` 由 `expo prebuild` 生成，因此不纳入 Git。原生更改必须放在 `modules/` 或 Expo config plugin 中。

## 验证

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS bundles and web output
npx playwright install chromium
npm run test:e2e                  # after build:bundles or build:web
```

`expo export` 不能替代 Swift/Kotlin 编译。**Native builds** 工作流会编译 Android debug APK 和 iOS 模拟器应用。单独的 **Android test APK** 工作流会发布可独立运行、测试签名的 ARM64 APK。真实模型下载、飞行模式翻译和设备行为需使用 [设备验证检查清单](docs/device-validation.md) 另行检查。

## 隐私与安全

资料、尺码、历史、交通卡、汇率、行程、优惠、末班车条目和清单仅存储在设备上。没有账户服务器、登录、广告或分析 SDK。公开优惠券目录和来源状态请求使用外部端点；个人资料和旅行记录保留在本地。Android 备份和 iOS AsyncStorage 备份已禁用。存储层不是加密保险库，因此请勿用于密码或支付信息。请参阅 [隐私设计](docs/privacy.md) 和 [第三方声明](THIRD_PARTY_NOTICES.md)。

## 已知限制

- NFC 仅读取实体 FeliCa 卡。不支持用同一部手机的 Wallet 卡读取或支付。
- 手写、竖排文字和很小的小票文字可能识别错误；用户可在翻译前编辑 OCR 文本。
- 语音识别需要带设备端识别服务的 Android 12+，或 iOS 的 `supportsOnDeviceRecognition`。应用不会回退到服务器识别。
- 末班车倒计时使用手动输入的时间，不会反映实时停运或延误。
- 支付结果是参考计算，不保证商店授权或银行卡扣款金额。

更多详情：[设备功能说明](docs/device-features.md) · [架构](docs/architecture.md)

## 许可证

项目编写的源代码以 [MIT License](LICENSE) 提供，copyright © 2026 homesweetlove。依赖项、第三方内容和官方信息来源仍适用各自的条款；请参阅 [Third-party notices](THIRD_PARTY_NOTICES.md)。
