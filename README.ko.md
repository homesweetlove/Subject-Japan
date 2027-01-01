<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# SUBJECT:JAPAN — 한국 여행자를 위한 오프라인 일본 여행 앱

**SUBJECT:JAPAN**은 한국 여행자를 위한 오프라인 우선 일본 여행 유틸리티 앱(일본 여행 앱)이며, **React Native, Expo SDK 57, TypeScript**로 만들었습니다. 일본어 쇼핑 문장, 저장한 의류 사이즈, 기기 내 한국어↔일본어 번역(ML Kit), Suica/PASMO/ICOCA NFC 읽기, 면세·환율 계산기, 쿠폰, 여행 도구를 기기에 두고, 계정 서버는 없습니다.

[![Download Android test APK](https://img.shields.io/badge/Android-Download%20APK-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![View releases](https://img.shields.io/badge/GitHub-All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

[![Quality](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml)
![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-555555)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **프로젝트 상태 (2026년 11월 25일):** 핵심 기능 구현이 완료되었고, 개발자가 일본 여행 중(2026년 11월 21–23일) 실사용 테스트를 마쳤습니다. 최신 독립 실행 Android ARM64 테스트 APK는 11월 25일 `27e2ec8`에서 게시했습니다. 테스트 서명본이며 Play Store 배포본이 아닙니다. 서명된 iPhone 패키지는 없습니다. [릴리스 상태 및 SHA-256](docs/release-status.md).

[웹 테스트 스크린샷](https://homesweetlove.github.io/work.html#subject-japan) · [캡처 출처](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="사이즈 요청 보여주기"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="동전 선택"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="준비물 목록 확인"></a>

## 이 앱이 필요한 이유

일본 매장에서 대화하는 동안 쇼핑 문장을 찾고 같은 의류 사이즈를 반복해서 입력하기는 어렵습니다. 앱은 통신이 불안정할 때도 사이즈와 작성된 문장을 로컬에서 바로 쓸 수 있게 합니다. 핵심 흐름은 **사이즈 저장 → 쇼핑 문장 선택 → 일본어 보여주기 → 재시작 후 다시 쓰도록 즐겨찾기**입니다. 자유 입력 번역에는 전용 네이티브 빌드와 내려받은 기기 내 모델이 필요합니다.

예: 상의 사이즈 `44` 저장 → 사이즈/재고 → “Do you also have this in size 44?” → `この商品の44サイズはありますか？`

**계정 서버와 로그인은 없습니다.** 현재 가입 경험은 로컬 프로필 온보딩뿐입니다. 사이즈는 브랜드와 국가마다 다르므로 자동 환산하지 않습니다. 필요하면 `24 cm` 또는 `28 inch`처럼 단위를 포함합니다.

## 기능

### 번역과 쇼핑 문장 (일본어 번역)

- 상황별 내장 양방향 한국어/일본어 문장팩, 로컬 사이즈 치환, 전체 화면 “보여주기” 카드
- 전용 네이티브 앱에서 기기 내 **Google ML Kit** 모델로 자유 입력 한국어↔일본어 번역(API 키, Firebase 프로젝트, 유료 번역 API 없음)
- 카메라/사진 번역: 일본어/한국어 OCR → 편집 → 기기 내 번역(사진은 업로드하지 않음)
- 음성 대화: 기기 내 음성 인식 → 원문 확인 → 번역 → 시스템 TTS, 양방향 대화 기록
- 미리 작성한 문장팩 항목 23개에 세 가지 표현 수준을 제공합니다. ML Kit 자유 입력 번역에는 말투 제어 API가 없어 임의 문장의 정중함 변환은 지원하지 않습니다
- 원본 프로필 사이즈와 함께 선택적으로 일본 쇼핑용 사이즈 추정치를 표시하고, 한국/일본 의류·신발 사이즈 대조표를 제공합니다

### 카드와 멤버십 지갑

- NFC(FeliCa)로 실물 **Suica/PASMO/ICOCA** 카드를 읽고, 최근 잔액과 최대 20건의 거래 기록을 보관하며, 최대 20장의 카드 이름을 관리하고, 원화 환산을 표시합니다
- 카드 지갑: 사진이나 카메라에서 정적 QR 코드와 바코드(Visit Japan Web QR 코드 포함)를 스캔하거나, 회원번호 또는 HTTPS 링크를 입력합니다. 최대 40장이 기기에 남습니다. 정적 코드는 동적 QR 코드나 가맹점 인증을 대체하지 않습니다

### 쿠폰 (일본 쿠폰)

- 검색, 필터, 일본 시각 기준 만료 확인이 있는 공식 혜택 목록. 목록에는 11월 20일에 조건을 다시 확인한 혜택 13개가 있으며, Don Quijote, Bic Camera/Kojima, EDION, Sugi Pharmacy, Satsudora, Hankyu Guest/VIP, Mitsukoshi Isetan이 포함됩니다
- 쿠폰 새로고침은 요청 시, 또는 선택적으로 쿠폰 탭을 열 때 공개 버전 목록과 출처 확인 상태를 내려받아 검증하고, 더 새로운 유효 데이터가 없으면 오프라인 목록을 유지합니다
- 주변 쿠폰은 OpenStreetMap에 등록된 매장을 사용합니다. 동의하면 약 100 m 단위로 반올림한 좌표를 Overpass에 보냅니다. 실제 발급과 사용은 가맹점 조건을 따릅니다. [출처와 갱신 정책](docs/coupons.md)

### PAY와 면세 계산기 (면세·환율)

- 선택적 참고 환율 새로고침(기본값 꺼짐), 수동 환율, JPY↔KRW 환산
- 순차 할인 / 면세 / 추후 환급 / 수수료 / 캐시백 계산기, warikan(더치페이) 계산기, 받는 동전을 최소화하는 동전 지갑 최적화
- 2026-11-01부터의 환급 방식에 대한 새 면세 안내, 공항별 세관 키오스크와 현금 환급 안내, 매장 환급 방법, 면세 영수증 및 세관 한도 추적기(90일 기한, 한국의 $800 입국 허용)
- Android 전용 기기 내 OCR이 가격표와 영수증에서 엔화 금액을 제안하며, 사용자가 후보를 직접 선택합니다
- Travelog, Travel Wallet, Toss용 일본 ATM 수수료 및 트래블카드 출금 안내
- 일별·전체·분류별 합계와 원화 환산이 있는 지출 기록

### 여행 도구 (여행 일정·막차)

- **오늘:** 일본 시각, JMA 날씨(현재 기온과 3일 예보), 일본 공휴일, 진도 3 이상 JMA 지진, 다음 일정과 공항 막차 카운트다운
- 네이티브 앱의 로컬 알림: 저장한 막차 출발 30분 전과 출발 시각, 일정 항목 30분 / 1시간 / 2시간 전. 서버나 푸시 토큰은 없으며, 예약번호·메모·주소는 잠금 화면 알림에서 제외합니다
- 길찾기, 택시, 운행 상태, 일정과 예약 항목(최대 200개), 출발 카운트다운과 공항 알림
- 6개 공항의 공항 막차 타이머와 JST 시계. **막차 시각은 자동으로 수집하지 않습니다.** 공식 시간표에서 확인한 시각을 직접 입력합니다. [여행 기능 설계와 출처](docs/travel.md)
- 식당 문장, 오토오시 계산기, 알레르기 카드, 라멘 취향 빌더, 교통 패스 본전 계산기, 에티켓 안내(온천, 신사, 호텔), 긴급 SOS 연락처, JSON 백업, 준비물 체크리스트

**`27e2ec8`에서의 검증.** 일본 현지 테스트 이후 개발자는 쿠폰 새로고침 처리를 보완하고 Expo SDK 57 패치 버전을 맞췄습니다. 11월 25일 실행에서 타입 검사, 단위 테스트, Expo Doctor, 번들 생성, 브라우저 E2E가 통과했습니다. Android와 iOS 시뮬레이터 빌드가 통과했습니다. 서명된 iPhone 설치와 개별 하드웨어 기능은 별도 테스트가 필요합니다. [실행 이력](docs/release-status.md) · [기기 체크리스트](docs/device-validation.md)

**iPhone 버전을 프로덕션 준비 완료라고 하기 전에 아직 필요한 항목:** 서명된 iPhone 빌드, 양방향 오프라인 번역 확인, 카메라와 마이크 테스트, Apple NFC Tag Reading 권한 검증, 실제 Suica/PASMO/ICOCA 스캔, 알림 테스트.

## 아키텍처

공유 React Native 화면과 도메인 로직은 제공자 인터페이스 뒤에 있습니다. 로컬 Swift/Kotlin Expo 모듈이 ML Kit 번역, OCR, 음성 인식, NFC를 제공합니다. Android 전용 빌드는 Room에 데이터를 저장하고, iOS, Expo Go, 웹은 같은 v1 JSON 계약 아래 AsyncStorage를 사용합니다.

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

흐름은 UI → `translateText` → `TranslationProvider` → 네이티브 어댑터입니다. 내장 문장팩은 제공자 호출 전에 로컬에서 처리합니다. 제공자는 문장과 언어 쌍만 받으며 프로필 객체는 받지 않습니다. 동의 없이 원문을 보내는 자동 클라우드 대체 경로는 없습니다.

## 빠른 시작

Node.js 22.13 이상(Node 24로 검증)과 npm을 사용합니다.

```sh
npm ci
npm run web          # browser preview
npm start            # Expo development server
npm run android      # Android SDK/JDK environment: native build and run
npm run ios          # macOS + Xcode + CocoaPods: native build and run
```

네이티브 모듈을 변경하면 다시 빌드해야 합니다. 실제 iOS 기기에 배포하려면 Apple 서명이 필요합니다.

### Android 테스트 APK

[GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases)에서 [11월 25일 Android 테스트 APK](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk)를 내려받습니다. ARM64 Android 기기를 대상으로 하며 개발 서버나 Expo Go 없이 실행됩니다. 설치된 앱 이름은 **Subject Japan Test**입니다. 테스트 전용 패키지 `com.subjectjapan.app.preview`는 프로덕션 앱과 데이터를 분리합니다. APK는 Expo 템플릿 테스트 서명을 사용하며 Play Store 배포본이 아닙니다.

이후 테스트 APK는 GitHub Actions에서 **Android test APK → Run workflow**로 생성할 수 있습니다. 워크플로는 번들 포함, 서명, 패키지 ID를 검증한 뒤 APK와 SHA-256을 GitHub 프리릴리스에 게시합니다.

### 번역 모델

1. 전용 네이티브 앱에서 번역 화면을 엽니다.
2. Wi-Fi에 연결하고 `Download`를 누릅니다. 한국어와 일본어 모델은 각각 수십 메가바이트입니다.
3. 앱이 `Offline translation ready`를 표시한 뒤 자유 입력 번역을 사용합니다.
4. 설치 후에는 인터넷 없이 모델이 동작합니다. 내장 여행 문장은 모델 설치가 필요 없습니다.

모델 다운로드는 명시적인 버튼으로만 시작되며 셀룰러 데이터로는 허용되지 않습니다. ML Kit은 한국어↔일본어에서 영어를 중간 언어로 사용할 수 있어 번역 품질에 한계가 있습니다.

### EAS Build (선택)

`eas.json`에는 development, preview, production 프로필이 있습니다. Expo 계정 연결과 서명이 준비된 환경에서만 실행합니다.

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## 기술 스택

| 계층 | 선택 |
| --- | --- |
| 앱 | React Native 0.86, Expo SDK 57, React 19, TypeScript |
| 번역 | `modules/subject-translator`(Swift/Kotlin)를 통한 Google ML Kit 기기 내 번역 |
| 기기 기능 | `modules/subject-travel`: Android ML Kit / Apple Vision OCR, 음성 인식, NFC |
| 저장소 | Android Room(`modules/subject-local-store`), iOS, Expo Go, 웹의 AsyncStorage |
| 코드 | QR 및 바코드 스캔용 `@zxing/library` |
| 테스트 | Vitest, Playwright, Expo Doctor |
| CI | GitHub Actions: Quality, Native builds, Android test APK |

| 실행 환경 | 지원 |
| --- | --- |
| 전용 Android/iOS 빌드 | 일반 텍스트 기기 내 번역 + 모든 로컬 기능 |
| Expo Go | 내장 문장팩, 사이즈, 쿠폰, 막차 도구, 가이드(AsyncStorage) |
| 웹 | 내장 문장팩, 사이즈, 쿠폰, 막차 도구, 가이드(브라우저 저장소) |

최소 iOS 타깃은 16.4입니다. 웹과 Expo Go는 해당 기능을 쓸 수 없을 때 임의 텍스트를 번역된 것처럼 표시하지 않습니다.

## 저장소 구조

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

`android/`와 `ios/`는 `expo prebuild`가 생성하므로 Git에서 제외합니다. 네이티브 변경은 `modules/` 또는 Expo config plugin에 두어야 합니다.

## 검증

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS bundles and web output
npx playwright install chromium
npm run test:e2e                  # after build:bundles or build:web
```

`expo export`는 Swift/Kotlin 컴파일을 대체하지 않습니다. **Native builds** 워크플로는 Android debug APK와 iOS 시뮬레이터 앱을 컴파일합니다. 별도의 **Android test APK** 워크플로는 독립 실행 가능한 테스트 서명 ARM64 APK를 게시합니다. 실제 모델 다운로드, 비행기 모드 번역, 기기 동작은 [기기 검증 체크리스트](docs/device-validation.md)로 별도 확인합니다.

## 개인정보와 보안

프로필, 사이즈, 기록, 교통카드, 환율, 일정, 혜택, 막차 항목, 체크리스트는 기기에만 저장됩니다. 계정 서버, 로그인, 광고, 분석 SDK는 없습니다. 공개 쿠폰 목록과 출처 상태 요청은 외부 엔드포인트를 사용하며, 개인 프로필과 여행 기록은 로컬에 남습니다. Android 백업과 iOS AsyncStorage 백업은 비활성화되어 있습니다. 저장 계층은 암호화된 금고가 아니므로 비밀번호나 결제 정보에 사용하지 마세요. [개인정보 설계](docs/privacy.md)와 [서드파티 고지](THIRD_PARTY_NOTICES.md)를 참고하세요.

## 알려진 제한

- NFC는 실물 FeliCa 카드만 읽습니다. 같은 휴대폰의 Wallet 카드로 읽거나 결제하는 기능은 지원하지 않습니다.
- 손글씨, 세로쓰기, 작은 영수증 글자는 잘못 인식될 수 있으며, 사용자는 번역 전에 OCR 텍스트를 편집할 수 있습니다.
- 음성 인식에는 기기 내 인식 서비스가 있는 Android 12 이상, 또는 iOS `supportsOnDeviceRecognition`이 필요합니다. 앱은 서버 인식으로 대체하지 않습니다.
- 막차 카운트다운은 수동으로 입력한 시각을 사용하며 실시간 운휴나 지연을 반영하지 않습니다.
- 결제 결과는 참고 계산이며 매장 승인이나 카드 청구 금액을 보장하지 않습니다.

자세한 내용: [기기 기능 안내](docs/device-features.md) · [아키텍처](docs/architecture.md)

## 라이선스

프로젝트가 작성한 소스 코드는 [MIT License](LICENSE)로 제공되며, copyright © 2026 homesweetlove입니다. 의존성, 서드파티 콘텐츠, 공식 정보 출처는 각자의 조건을 유지합니다. [Third-party notices](THIRD_PARTY_NOTICES.md)를 참고하세요.
