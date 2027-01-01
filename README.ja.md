<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# SUBJECT:JAPAN — 韓国人旅行者向けオフライン日本旅行アプリ

**SUBJECT:JAPAN** は、韓国人旅行者向けのオフライン優先の日本旅行ユーティリティアプリ（일본 여행 앱）で、**React Native、Expo SDK 57、TypeScript** で構築されています。日本語の買い物フレーズ、保存した衣類サイズ、端末上の韓国語↔日本語翻訳（ML Kit）、Suica/PASMO/ICOCA の NFC 読み取り、免税・為替計算機、クーポン、旅行ツールを端末内に保持し、アカウントサーバーはありません。

[![Download Android test APK](https://img.shields.io/badge/Android-Download%20APK-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![View releases](https://img.shields.io/badge/GitHub-All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

[![Quality](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml)
![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-555555)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **プロジェクト状況（2026年11月25日）:** コア機能の実装は完了しており、開発者は日本旅行中（2026年11月21–23日）に実地テストを完了しました。最新のスタンドアロン Android ARM64 テスト APK は、11月25日に `27e2ec8` から公開されました。テスト署名であり、Play Store のリリースではありません。署名済みの iPhone パッケージはありません。[リリース状況と SHA-256](docs/release-status.md)。

[Web テストのスクリーンショット](https://homesweetlove.github.io/work.html#subject-japan) · [キャプチャ元](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="サイズの依頼を見せる"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="硬貨を選ぶ"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="持ち物リストを確認する"></a>

## このアプリが必要な理由

日本の店舗で会話している最中に買い物フレーズを探し、同じ衣類サイズを何度も入力するのは難しいです。アプリは通信が不安定なときでも、サイズと作成済みフレーズをローカルで使えるようにします。中心となる流れは **サイズを保存 → 買い物フレーズを選ぶ → 日本語を見せる → 再起動後に再利用できるようお気に入りにする** です。自由入力の翻訳には、専用のネイティブビルドとダウンロード済みの端末上モデルが必要です。

例: トップスのサイズ `44` を保存 → サイズ/在庫 → “Do you also have this in size 44?” → `この商品の44サイズはありますか？`

**アカウントサーバーやログインはありません。** 現在の登録体験は、ローカルのプロフィールオンボーディングのみです。サイズはブランドや国によって異なるため、自動換算はしません。必要に応じて `24 cm` や `28 inch` のように単位を含めてください。

## 機能

### 翻訳と買い物フレーズ（일본어 번역）

- 場面別の内蔵双方向韓国語/日本語フレーズパック、ローカルでのサイズ置換、全画面の「見せる」カード
- 専用ネイティブアプリでの端末上 **Google ML Kit** モデルによる自由入力の韓国語↔日本語翻訳（API キー、Firebase プロジェクト、有料翻訳 API は不要）
- カメラ/写真翻訳: 日本語/韓国語 OCR → 編集 → 端末上翻訳（写真はアップロードしません）
- 音声会話: 端末上の音声認識 → 原文の確認 → 翻訳 → システム TTS、双方向の会話履歴
- 事前作成のフレーズパック項目 23 件に、3 段階の表現レベルがあります。ML Kit の自由入力翻訳には口調制御 API がないため、任意の丁寧さ変換はサポートしません
- 元のプロフィールサイズと並べて、任意の日本向け買い物サイズ推定を表示し、韓国/日本の衣類・靴サイズ対照表も提供します

### カードと会員ウォレット

- NFC（FeliCa）で実物の **Suica/PASMO/ICOCA** カードを読み取り、最新残高と最大 20 件の取引記録を保持し、最大 20 枚のカード名を管理し、KRW 換算を表示します
- カードウォレット: 写真またはカメラから静的 QR コードとバーコード（Visit Japan Web の QR コードを含む）をスキャンするか、会員番号または HTTPS リンクを入力します。最大 40 枚が端末に残ります。静的コードは動的 QR コードや加盟店認証の代わりにはなりません

### クーポン（일본 쿠폰）

- 検索、フィルター、日本時間での期限確認がある公式特典カタログ。カタログには 11月20日に条件を再確認した特典 13 件が含まれ、Don Quijote、Bic Camera/Kojima、EDION、Sugi Pharmacy、Satsudora、Hankyu Guest/VIP、Mitsukoshi Isetan があります
- クーポン更新は、要求時または任意でクーポンタブを開いたときに、公開のバージョン付きカタログと出典確認状況をダウンロードして検証し、より新しい有効なデータがなければオフラインカタログを保持します
- 周辺クーポンは OpenStreetMap に登録された店舗を使います。同意すると、約 100 m 単位に丸めた座標を Overpass に送信します。実際の発行と利用は加盟店の条件に従います。[出典と更新方針](docs/coupons.md)

### PAY と免税計算機（면세·환율）

- 任意の参考為替レート更新（デフォルトはオフ）、手動為替レート、JPY↔KRW 換算
- 順次割引 / 免税 / 後日還付 / 手数料 / キャッシュバック計算機、割り勘計算機、受け取る硬貨を最小化するコインウォレット最適化
- 2026-11-01 からの還付方式に関する新しい免税ガイド、空港別の税関キオスクと現金還付の案内、店舗の還付方法、免税レシートと税関限度額トラッカー（90日の期限、韓国の $800 入国許容量）
- Android 専用の端末上 OCR が値札とレシートから円の金額を提案し、ユーザーが候補を明示的に選びます
- Travelog、Travel Wallet、Toss 向けの日本 ATM 手数料とトラベルカード出金ガイド
- 日次・合計・カテゴリ別の合計とウォン換算がある支出ログ

### 旅行ツール（여행 일정·막차）

- **今日:** 日本時間、JMA 天気（現在気温と 3 日予報）、日本の祝日、震度 3 以上の JMA 地震、次の予定と空港終電のカウントダウン
- ネイティブアプリのローカル通知: 保存した終電出発の 30 分前と出発時刻、予定項目の 30 分 / 1 時間 / 2 時間前。サーバーやプッシュトークンはなく、予約番号・メモ・住所はロック画面通知から除外します
- 経路、タクシー、運行状況、旅程と予約項目（最大 200 件）、出発カウントダウンと空港リマインダー
- 6 空港向けの空港終電タイマーと JST 時計。**終電時刻は自動収集しません。** 公式時刻表で確認した時刻を入力します。[旅行機能の設計と出典](docs/travel.md)
- レストランフレーズ、お通し計算機、アレルギーカード、ラーメン好みビルダー、交通パス損益分岐計算機、マナーガイド（温泉、神社、ホテル）、緊急 SOS 連絡先、JSON バックアップ、持ち物チェックリスト

**`27e2ec8` での検証。** 日本での実地テスト後、開発者はクーポン更新処理を改善し、Expo SDK 57 のパッチバージョンを揃えました。11月25日の実行では、型チェック、ユニットテスト、Expo Doctor、バンドル生成、ブラウザ E2E が合格しました。Android と iOS シミュレーターのビルドが合格しました。署名済み iPhone へのインストールと個別のハードウェア機能は、別途テストが必要です。[実行履歴](docs/release-status.md) · [端末チェックリスト](docs/device-validation.md)

**iPhone 版を本番準備完了と呼ぶ前に、まだ必要なもの:** 署名済み iPhone ビルド、双方向オフライン翻訳の確認、カメラとマイクのテスト、Apple NFC Tag Reading エンタイトルメントの検証、実物の Suica/PASMO/ICOCA スキャン、通知テスト。

## アーキテクチャ

共有の React Native 画面とドメインロジックは、プロバイダーインターフェースの背後にあります。ローカルの Swift/Kotlin Expo モジュールが ML Kit 翻訳、OCR、音声認識、NFC を提供します。Android 専用ビルドは Room にデータを保存し、iOS、Expo Go、Web は同じ v1 JSON 契約のもとで AsyncStorage を使います。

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

流れは UI → `translateText` → `TranslationProvider` → ネイティブアダプターです。内蔵フレーズパックは、プロバイダー呼び出しの前にローカルで処理されます。プロバイダーは文と言語ペアのみを受け取り、プロフィールオブジェクトは受け取りません。同意なしに原文を送る自動クラウドフォールバックはありません。

## クイックスタート

Node.js 22.13 以降（Node 24 で検証）と npm を使います。

```sh
npm ci
npm run web          # browser preview
npm start            # Expo development server
npm run android      # Android SDK/JDK environment: native build and run
npm run ios          # macOS + Xcode + CocoaPods: native build and run
```

ネイティブモジュールを変更した場合は再ビルドが必要です。実機の iOS デバイスへの配布には Apple の署名が必要です。

### Android テスト APK

[GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases) から [11月25日の Android テスト APK](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) をダウンロードします。ARM64 Android 端末向けで、開発サーバーや Expo Go なしで動作します。インストール後のアプリ名は **Subject Japan Test** です。テスト専用パッケージ `com.subjectjapan.app.preview` は、本番アプリとデータを分離します。APK は Expo テンプレートのテスト署名を使い、Play Store 配布ではありません。

今後のテスト APK は、GitHub Actions の **Android test APK → Run workflow** から生成できます。ワークフローはバンドルの包含、署名、パッケージ ID を検証し、APK と SHA-256 を GitHub のプレリリースに公開します。

### 翻訳モデル

1. 専用ネイティブアプリで翻訳画面を開きます。
2. Wi-Fi に接続し、`Download` をタップします。韓国語と日本語のモデルはそれぞれ数十メガバイトです。
3. アプリが `Offline translation ready` を表示したら、自由入力翻訳を使います。
4. インストール後、モデルはインターネットなしで動作します。内蔵の旅行フレーズはモデルのインストールを必要としません。

モデルのダウンロードは明示的なボタン操作でのみ開始され、モバイルデータ通信では許可されません。ML Kit は韓国語↔日本語で英語を中間言語として使う場合があり、翻訳品質には限界があります。

### EAS Build（任意）

`eas.json` には development、preview、production のプロファイルがあります。Expo アカウント連携と署名が準備できている環境でのみ実行してください。

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## 技術スタック

| 層 | 選択 |
| --- | --- |
| アプリ | React Native 0.86, Expo SDK 57, React 19, TypeScript |
| 翻訳 | `modules/subject-translator`（Swift/Kotlin）経由の Google ML Kit 端末上翻訳 |
| 端末機能 | `modules/subject-travel`: Android ML Kit / Apple Vision OCR、音声認識、NFC |
| ストレージ | Android Room（`modules/subject-local-store`）、iOS、Expo Go、Web の AsyncStorage |
| コード | QR およびバーコードスキャン用の `@zxing/library` |
| テスト | Vitest, Playwright, Expo Doctor |
| CI | GitHub Actions: Quality, Native builds, Android test APK |

| 実行環境 | サポート |
| --- | --- |
| 専用 Android/iOS ビルド | 一般テキストの端末上翻訳 + すべてのローカル機能 |
| Expo Go | 内蔵フレーズパック、サイズ、クーポン、終電ツール、ガイド（AsyncStorage） |
| Web | 内蔵フレーズパック、サイズ、クーポン、終電ツール、ガイド（ブラウザストレージ） |

最小 iOS ターゲットは 16.4 です。Web と Expo Go は、その機能が使えないときに任意のテキストを翻訳済みとして表示しません。

## リポジトリ構成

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

`android/` と `ios/` は `expo prebuild` が生成するため Git から除外しています。ネイティブの変更は `modules/` または Expo config plugin に置く必要があります。

## 検証

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS bundles and web output
npx playwright install chromium
npm run test:e2e                  # after build:bundles or build:web
```

`expo export` は Swift/Kotlin のコンパイルの代わりにはなりません。**Native builds** ワークフローは Android debug APK と iOS シミュレーターアプリをコンパイルします。別の **Android test APK** ワークフローは、スタンドアロンのテスト署名 ARM64 APK を公開します。実際のモデルダウンロード、機内モード翻訳、端末の動作は、[端末検証チェックリスト](docs/device-validation.md) で別途確認します。

## プライバシーとセキュリティ

プロフィール、サイズ、履歴、交通カード、為替レート、旅程、特典、終電項目、チェックリストは端末にのみ保存されます。アカウントサーバー、ログイン、広告、分析 SDK はありません。公開クーポンカタログと出典状況のリクエストは外部エンドポイントを使い、個人プロフィールと旅行記録はローカルに残ります。Android バックアップと iOS AsyncStorage バックアップは無効です。ストレージ層は暗号化された保管庫ではないため、パスワードや支払い情報には使わないでください。[プライバシー設計](docs/privacy.md) と [サードパーティ通知](THIRD_PARTY_NOTICES.md) を参照してください。

## 既知の制限

- NFC は実物の FeliCa カードのみを読み取ります。同じ端末の Wallet カードでの読み取りや支払いはサポートしません。
- 手書き、縦書き、小さなレシート文字は誤認識されることがあり、ユーザーは翻訳前に OCR テキストを編集できます。
- 音声認識には、端末上認識サービスがある Android 12 以上、または iOS の `supportsOnDeviceRecognition` が必要です。アプリはサーバー認識にフォールバックしません。
- 終電カウントダウンは手動入力の時刻を使い、リアルタイムの運休や遅延は反映しません。
- 支払い結果は参考計算であり、店舗の承認やカード請求額を保証しません。

詳細: [端末機能ガイド](docs/device-features.md) · [アーキテクチャ](docs/architecture.md)

## ライセンス

プロジェクトが作成したソースコードは [MIT License](LICENSE) で提供され、copyright © 2026 homesweetlove です。依存関係、サードパーティコンテンツ、公式情報源はそれぞれの条件を維持します。[Third-party notices](THIRD_PARTY_NOTICES.md) を参照してください。
