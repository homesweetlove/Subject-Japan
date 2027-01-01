<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# SUBJECT:JAPAN — Offline Japan Travel App for Korean Travelers

**SUBJECT:JAPAN** is an offline-first Japan travel utility app (일본 여행 앱) for Korean travelers, built with **React Native, Expo SDK 57, and TypeScript**. It keeps Japanese shopping phrases, saved clothing sizes, on-device Korean↔Japanese translation (ML Kit), Suica/PASMO/ICOCA NFC reads, tax-free and exchange-rate calculators, coupons, and trip tools on the device, with no account server.

[![Download Android test APK](https://img.shields.io/badge/Android-Download%20APK-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![View releases](https://img.shields.io/badge/GitHub-All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

[![Quality](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml)
![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-555555)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **Project status (November 25, 2026):** Core feature implementation is complete, and the developer completed hands-on testing during a trip to Japan (November 21–23, 2026). The latest standalone Android ARM64 test APK was published November 25 from `27e2ec8`. It is test-signed, not a Play Store release. A signed iPhone package is not available. [Release status and SHA-256](docs/release-status.md).

[Web test screenshots](https://homesweetlove.github.io/work.html#subject-japan) · [Capture source](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="Show a size request"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="Choose coins"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="Check the packing list"></a>

## Why this app

Finding a shopping phrase and typing the same clothing sizes repeatedly is difficult during a conversation in a Japanese store. The app keeps sizes and authored phrases available locally, including when connectivity is poor. The central flow is **save sizes → choose a shopping phrase → show Japanese → favorite it for reuse after restart**. Free-text translation requires a dedicated native build and downloaded on-device models.

Example: save top size `44` → Size/Stock → “Do you also have this in size 44?” → `この商品の44サイズはありますか？`

**There is no account server or login.** The current sign-up experience is only local profile onboarding. Because sizing differs by brand and country, sizes are not automatically converted. Include units where necessary, such as `24 cm` or `28 inch`.

## Features

### Translation and shopping phrases (일본어 번역)

- Built-in bidirectional Korean/Japanese phrase packs by situation, with local size substitution and full-screen “show” cards
- Free-form Korean↔Japanese translation with on-device **Google ML Kit** models in the dedicated native app (no API key, Firebase project, or paid translation API)
- Camera/photo translation: Japanese/Korean OCR → edit → on-device translation (photos are not uploaded)
- Voice conversation: on-device speech recognition → original-text confirmation → translation → system TTS, with bidirectional conversation history
- 23 prewritten phrase-pack entries provide three expression levels. ML Kit free-form translation has no tone-control API, so arbitrary politeness conversion is not supported
- Optional Japan shopping size estimates alongside original profile sizes, plus a Korea/Japan clothing and shoe-size comparison table

### Cards and membership wallet

- Read physical **Suica/PASMO/ICOCA** cards by NFC (FeliCa), keep the latest balance and up to 20 transaction records, manage names for up to 20 cards, and show KRW conversion
- Card wallet: scan static QR codes and barcodes (including Visit Japan Web QR codes) from photos or the camera, or enter a membership number or HTTPS link. Up to 40 cards stay on the device. Static codes do not replace dynamic QR codes or merchant authentication

### Coupons (일본 쿠폰)

- Official-benefit catalog with search, filters, and Japan-time expiry checks. The catalog contains 13 benefits whose terms were rechecked on November 20, including Don Quijote, Bic Camera/Kojima, EDION, Sugi Pharmacy, Satsudora, Hankyu Guest/VIP and Mitsukoshi Isetan
- Coupon refresh downloads and validates the public versioned catalog and source-check status on demand, or optionally when opening the coupon tab, and keeps the offline catalog if no newer valid data is available
- Nearby coupons use stores registered in OpenStreetMap. With consent, searches send coordinates rounded to about 100 m to Overpass. Actual issuance and redemption remain subject to merchant conditions. [Sources and update policy](docs/coupons.md)

### PAY and tax-free calculators (면세·환율)

- Optional reference exchange-rate refresh (off by default), manual exchange rate, and JPY↔KRW conversion
- Sequential discount / tax-free / later-refund / fee / cashback calculator, warikan (split-bill) calculator, and a coin-wallet optimizer that minimizes received coins
- New tax-free guide for the refund method from 2026-11-01, per-airport customs kiosk and cash-refund guidance, shop refund methods, and a tax-free receipt and customs-limit tracker (90-day deadline, Korea's $800 entry allowance)
- Android-only on-device OCR suggests yen amounts from price tags and receipts; users choose candidates explicitly
- Japan ATM fee and travel-card withdrawal guide for Travelog, Travel Wallet, and Toss
- Spending log with daily, total, and category sums and won conversion

### Trip tools (여행 일정·막차)

- **Today:** Japan time, JMA weather (current temperature and 3-day forecast), Japanese public holidays, JMA earthquakes of intensity 3+, next-schedule and airport last-train countdowns
- Local notifications in the native app: 30 minutes before and at the saved last-train departure time, and 30 minutes / 1 hour / 2 hours before an itinerary item. No server or push token; reservation numbers, notes, and addresses are omitted from lock-screen notifications
- Directions, taxis, and train status; itinerary and reservation entries (up to 200); departure countdown and airport reminders
- Airport last-train timer and JST clock for six airports. **Last-train times are not collected automatically**; you enter times verified from the official timetable. [Travel feature design and sources](docs/travel.md)
- Restaurant phrases, otoshi calculator, allergy cards, ramen preference builder, transit-pass break-even calculator, etiquette guides (onsen, shrine, hotel), emergency SOS contacts, JSON backup, and a packing checklist

**Verification at `27e2ec8`.** After the Japan field test, the developer refined coupon refresh handling and aligned the Expo SDK 57 patch versions. The November 25 run passed type checking, unit tests, Expo Doctor, bundle generation and browser E2E. Android and iOS simulator builds passed. Signed iPhone installation and individual hardware features still need separate tests. [Run history](docs/release-status.md) · [Device checklist](docs/device-validation.md)

**Still required before calling the iPhone version production-ready:** a signed iPhone build, bidirectional offline-translation checks, camera and microphone tests, Apple NFC Tag Reading entitlement verification, genuine Suica/PASMO/ICOCA scans, and notification tests.

## Architecture

Shared React Native screens and domain logic sit behind provider interfaces. Local Swift/Kotlin Expo modules provide ML Kit translation, OCR, speech recognition, and NFC. Android dedicated builds store data in Room; iOS, Expo Go, and web use AsyncStorage under the same v1 JSON contract.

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

The flow is UI → `translateText` → `TranslationProvider` → native adapter. Built-in phrase packs are handled locally before any provider call. Providers receive only the sentence and language pair, not the profile object. There is no automatic cloud fallback that sends source text without consent.

## Quickstart

Use Node.js 22.13 or newer (validated with Node 24) and npm.

```sh
npm ci
npm run web          # browser preview
npm start            # Expo development server
npm run android      # Android SDK/JDK environment: native build and run
npm run ios          # macOS + Xcode + CocoaPods: native build and run
```

Native-module changes require a rebuild. Deploying to a physical iOS device requires Apple signing.

### Android test APK

Download the [November 25 Android test APK](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) from [GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases). It targets ARM64 Android devices and runs without a development server or Expo Go. The installed app name is **Subject Japan Test**. The test-only package `com.subjectjapan.app.preview` keeps its data separate from the production app. The APK uses Expo template test signing and is not a Play Store distribution.

Future test APKs can be generated from GitHub Actions with **Android test APK → Run workflow**. The workflow verifies bundle inclusion, signature, and package ID, then publishes the APK and SHA-256 to a GitHub prerelease.

### Translation models

1. Open the translation screen in the dedicated native app.
2. Connect to Wi-Fi and tap `Download`. Korean and Japanese models are each tens of megabytes.
3. After the app shows `Offline translation ready`, use free-form translation.
4. Once installed, the models work without internet. Built-in travel phrases do not require model installation.

Model downloads are triggered only by an explicit button and are not allowed over cellular data. ML Kit may use English as an intermediate language for Korean↔Japanese, so translation quality has limits.

### EAS Build (optional)

`eas.json` contains development, preview, and production profiles. Run these only where Expo account linkage and signing are prepared.

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## Tech Stack

| Layer | Choice |
| --- | --- |
| App | React Native 0.86, Expo SDK 57, React 19, TypeScript |
| Translation | Google ML Kit on-device translation via `modules/subject-translator` (Swift/Kotlin) |
| Device features | `modules/subject-travel`: Android ML Kit / Apple Vision OCR, speech recognition, NFC |
| Storage | Android Room (`modules/subject-local-store`), AsyncStorage on iOS, Expo Go, and web |
| Codes | `@zxing/library` for QR and barcode scanning |
| Tests | Vitest, Playwright, Expo Doctor |
| CI | GitHub Actions: Quality, Native builds, Android test APK |

| Runtime | Support |
| --- | --- |
| Dedicated Android/iOS build | General-text on-device translation + all local features |
| Expo Go | Built-in phrase packs, sizes, coupons, last-train tools, guides (AsyncStorage) |
| Web | Built-in phrase packs, sizes, coupons, last-train tools, guides (browser storage) |

Minimum iOS target is 16.4. Web and Expo Go do not present arbitrary text as translated when that feature is unavailable.

## Repository Structure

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

`android/` and `ios/` are excluded from Git because they are generated by `expo prebuild`. Native changes must live in `modules/` or Expo config plugins.

## Validation

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS bundles and web output
npx playwright install chromium
npm run test:e2e                  # after build:bundles or build:web
```

`expo export` does not replace Swift/Kotlin compilation. The **Native builds** workflow compiles an Android debug APK and an iOS simulator app. The separate **Android test APK** workflow publishes a standalone, test-signed ARM64 APK. Real model download, airplane-mode translation, and device behavior are checked separately with the [device validation checklist](docs/device-validation.md).

## Privacy and Security

Profiles, sizes, history, transit cards, exchange rates, itineraries, benefits, last-train entries, and checklists are stored only on the device. There is no account server, login, advertising, or analytics SDK. Public coupon catalog and source-status requests use external endpoints; personal profiles and travel records remain local. Android backup and iOS AsyncStorage backup are disabled. The storage layer is not an encrypted vault, so do not use it for passwords or payment information. See [privacy design](docs/privacy.md) and [third-party notices](THIRD_PARTY_NOTICES.md).

## Known Limitations

- NFC reads physical FeliCa cards only. Reading or paying with the same phone's Wallet card is not supported.
- Handwriting, vertical text, and tiny receipt text can be recognized incorrectly; users can edit OCR text before translation.
- Voice recognition requires Android 12+ with an on-device recognition service, or iOS `supportsOnDeviceRecognition`. The app does not fall back to server recognition.
- Last-train countdowns use manually entered times and do not reflect real-time suspensions or delays.
- Payment results are reference calculations and do not guarantee store authorization or card-billing amounts.

More detail: [device feature guidance](docs/device-features.md) · [architecture](docs/architecture.md)

## License

Project-authored source code is available under the [MIT License](LICENSE), copyright © 2026 homesweetlove. Dependencies, third-party content, and official information sources retain their own terms; see [Third-party notices](THIRD_PARTY_NOTICES.md).
