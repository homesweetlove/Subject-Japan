[![English](https://img.shields.io/badge/README-English-24292f?style=for-the-badge)](./README.md) [![한국어](https://img.shields.io/badge/README-%ED%95%9C%EA%B5%AD%EC%96%B4-24292f?style=for-the-badge)](./README.ko.md)

# SUBJECT:JAPAN

[![Android APK 바로 다운로드](https://img.shields.io/badge/Android-APK%20%EB%B0%94%EB%A1%9C%20%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![전체 릴리스](https://img.shields.io/badge/GitHub-%EC%A0%84%EC%B2%B4%20%EB%A6%B4%EB%A6%AC%EC%8A%A4-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

> **프로젝트 상태 (2026년 11월 25일):** 주요 기능 구현 완료 및 개발자 일본 현지 실사용 테스트 완료(2026년 11월 21~23일). 최신 Android ARM64 독립 실행 테스트 APK는 11월 25일 커밋 `27e2ec8`에서 빌드·게시했습니다. 테스트 서명본이며 Play Store 정식 배포본은 아닙니다. iPhone 설치 파일은 없습니다. [릴리스 정보 및 SHA-256](docs/release-status.md).

한국 여행자를 위한 일본 여행 유틸리티 앱입니다. 오프라인 쇼핑·번역, 여행 일정, 결제 계산, 쿠폰 혜택, 멤버십 지갑을 하나의 앱에서 제공합니다.

[웹 테스트 화면](https://homesweetlove.github.io/work.html#subject-japan) · [화면 캡처 출처](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="의류 사이즈 질문"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="거스름돈 계산"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="쇼핑 준비 목록"></a>

## 사용자 문제와 개발 동기

일본 매장에서 필요한 문장을 급히 찾거나, 사이즈를 매번 다시 입력하는 불편을 줄이기 위해 시작했습니다. 통신이 불안정한 여행 중에도 저장한 사이즈와 작성된 쇼핑 문장을 즉시 꺼내 직원에게 보여주는 것이 핵심입니다. 자유 입력 번역은 기기 내 모델이 준비된 전용 앱에서 처리합니다.

**핵심 흐름:** 내 사이즈 저장 → 번역의 사이즈/재고 문장 선택 → 일본어 확인·크게 보기 → 필요하면 즐겨찾기 → 앱을 다시 열어 재사용. 저장 실패 시 기존 데이터를 유지하고 오류를 안내합니다.

**커밋 `27e2ec8` 검증 결과** · 일본 현지 테스트 이후 에디온 쿠폰 출처와 갱신 오류 처리를 보완하고 Expo SDK 57의 패치 버전을 맞췄습니다. 11월 25일에는 타입 검사, 단위 테스트, Expo Doctor, 번들 생성, 브라우저 E2E, Android 및 iOS 시뮬레이터 빌드가 모두 통과했습니다. 서명된 iPhone 앱 설치와 기기별 기능은 별도로 검증해야 합니다. [검증 이력](docs/release-status.md) · [실기기 체크리스트](docs/device-validation.md)

**2026-11-05 정보 최신화:** 긴급 연락처(일본정부관광국 상담 050-3816-2787, 대사관·총영사관 근무시간 외 번호, 요코하마·고베 총영사관 추가), 교통 패스 가격(도쿄 서브웨이 티켓 1,000/1,500/2,000엔, 오사카 주유패스 3,500엔), 택시 요금표(도쿄 2026-04-20, 오사카 2025-11-05, 후쿠오카), 현금 인출기·트래블카드 안내, 쿠폰 종료일, 2026년 보조배터리 규정, 출국세 3,000엔을 공식 안내와 다시 대조했습니다.

## 구현 상태와 실기기 검증 범위

아래 목록은 구현된 기능과 UI 경로입니다. 개발자의 일본 현지 실사용 테스트는 완료했으며, 개별 기종·기능별 결과표는 별도로 기록하지 않았습니다. Android·iOS 네이티브 모듈의 번역, OCR, 기기 내 음성 인식, FeliCa 읽기는 기종·OS·언어팩·권한·서명에 따라 지원 범위가 달라집니다. Expo Go와 웹은 제한된 기능만 제공합니다.

**iPhone 출시 전 검증이 필요한 부분:** 실제 서명된 앱 설치, 한↔일 오프라인 번역, 카메라·마이크, Apple NFC capability와 실물 Suica/PASMO/ICOCA(기록이 20건보다 적은 카드 포함), 로컬 알림. 2026년 11월 25일 CI에서는 Android와 iOS 시뮬레이터 컴파일이 성공했지만, 실제 서명된 iPhone 배포와 실기기 기능 검증은 완료되지 않았습니다. [실기기 검증 체크리스트](docs/device-validation.md)를 참고하세요.

## 주요 기능

- 오늘(홈): 일본 시각, 선택한 도시의 현재 기온·3일 예보(일본 기상청 JMA, 무료·상업 이용 가능, 출처 표시), 다음 일정·공항 막차 카운트다운, 환율·교통카드 잔액, 번역·긴급 SOS·식당 카드·쿠폰 바로 가기
- 막차·일정 로컬 알림 (전용 앱): 막차 역 출발 30분 전·출발 시각, 일정 30분/1/2시간 전. 서버·푸시 토큰 없이 기기에서 예약하며 잠금화면 노출을 고려해 예약번호·메모·주소는 넣지 않음

- 카메라·사진 번역: 일본어/한국어 OCR → 편집 → 기기 내 번역 (사진은 업로드하지 않음)
- 음성 대화: 기기 내 음성 인식 → 원문 확인 → 번역 → 시스템 음성 읽기, 양방향 대화 기록
- 실물 Suica/PASMO/ICOCA NFC 읽기, 마지막 잔액·최대 20건 기록, 카드 20장 이름 관리, 원화 환산
- 카드 → 멤버십: 사진·카메라에서 인식한 QR·바코드(Visit Japan Web QR 포함), 직접 입력한 회원번호, 멤버십 링크를 기기에 최대 40개 저장. 동적 QR·공식 앱 인증은 대신하지 않음
- 프로필·쇼핑 체크리스트: 일본 쇼핑용 **참고 사이즈**와 원본 표기를 함께 표시. 실제 치수는 브랜드별 확인 필요
- 쿠폰: 공개 버전형 쿠폰 목록과 출처별 확인 상태를 수동으로 갱신하거나 탭 진입 시 자동 새로고침을 선택할 수 있습니다. 새 유효 목록이 없으면 기존 오프라인 목록을 유지하며, 실제 사용 가능 여부는 보장하지 않습니다.
- PAY & 금융 도우미:
  - Android 전용 사진 금액 인식: 가격표·영수증에서 엔화 후보를 기기 내 OCR로 추출. 선택한 값만 입력란에 반영하고 자동 구매·등록은 하지 않음
  - 참고 환율 자동 최신화(기본 꺼짐, 켜면 PAY 진입 시 6시간 이상 지난 값 갱신)·수동 환율, 입력/조회한 환율 기반 엔화-원화 환산표
  - 순차 할인·면세/추후 환급·수수료·캐시백 계산기
  - 새 면세(2026-11-01 환급 방식) 안내: 예전·새 방식 비교, 직접 그린 매장→공항 세관 기계→환급 3단계 그림, 공항 순서, 돌려받지 못하는 경우, 직원에게 보여줄 일본어, 관광청·일본정부관광국·일본 세관 한국어 안내 링크
  - 떠나는 공항별 세관 면세 기계 위치·현금 환급 기계·공식 안내(간사이·하네다·나리타·주부·후쿠오카·신치토세·나하), 나리타 보안검사 실시간 대기 시간 공식 페이지 연결, 출발 시각·영수증 수·붐비는 시간·연휴로 계산하는 "몇 시까지 공항 도착" (앱 추정치, 세관 기계 줄은 어느 공항도 공개하지 않음)
  - 지출 기록: 엔화 금액·분류·현금/카드·메모, 오늘·전체·분류별 합계와 원화 환산(기기에만 저장)
  - 출국 정보 한 번 입력(날짜·시각·공항): 오늘 화면 D-day·공항 도착 목표, 알림을 켜면 전날 20시 "면세품 챙기기"와 공항 도착 1시간 전 "짐 맡기기 전 세관 기계" 알림
  - 매장별 환급 방법(매장이 직접 발표한 내용만, 확인 날짜 표시), 소모품 영수증의 "일본에서 뜯지 마세요" 표시, 오늘 화면의 돌려받을 세금·가장 빠른 90일 마감 카드
  - 면세 기록 & 세관 한도 추적기: 영수증별 방식(예전/새)·세율(10%/8%), 돌려받을 세금·90일 마감·환급 상태(세관 확인 전/확인/받음), 같은 매장 같은 날 세금 뺀 5,000엔 확인, 대한민국 입국 세관 $800 한도 (주류 합계 2L·$400 — 2025-03-21부터 병 수 제한 없음, 담배 200개비, 향수 100ml 별도), 실제 달러 환율, $800 초과 시 입국 세금 어림(일반 20%, 자진 신고 30% 감면·최대 20만 원, 미신고 가산세 40%)
  - 동전 지갑 털기 계산기: 거스름돈 동전 개수를 최소화하는 스마트 지폐+동전 지불 조합 계산
  - 와리캉 (더치페이) 정산기: 1인당 엔화·원화 부담액 및 100엔 단위 올림/내림 정산
  - 일본 ATM 수수료 & 트래블카드(트래블로그·트래블월렛·토스) 무료 출금 가이드
  - 한·일 의류 & 신발 규격 대조표 (한국 mm/호수 ↔ 일본 cm/호수 ↔ US/EU)
- TRIP & 여행 유틸리티 20선:
  - 길찾기·택시·운행: 목적지 한 번 입력 → 구글 지도 대중교통·도보 길찾기, 우버 앱 목적지 채워 열기(우버가 예상 요금 표시), 택시 기사용 일본어 목적지 카드, 일정 장소·출국 공항 빠른 선택, 간토·간사이 실시간 운행 정보·JR 서일본 운행 정보
  - 오늘 화면: 일본 공휴일(2026·2027) 오늘·내일 안내, 기상청 최근 24시간 진도 3 이상 지진(날씨 도시를 고른 경우 자동, 아니면 눌러서 확인)
  - 식당 필수 표현 & 와사비 빼기 등 주문 카드 (전체화면 모달 지원)
  - 오토오시(お通し, 자릿세) 인원별 계산기 및 거절 가능 여부 가이드
  - 음식 알레르기 & 기피 식재료 일본어 문장 생성기 및 보여주기 카드
  - 라멘 취향 빌더: 면 익힘(카타메)·국물 진하기·마늘 양 주문서 자동 생성
  - 교통 패스 vs Suica(IC카드) 본전 비교 계산기 (도쿄 서브웨이 24/48/72시간권, 오사카 주유패스 등)
  - 신칸센 특대하물(대형 캐리어) 160cm 초과 사전 예약 필수 규정 및 위약금 안내
  - 도쿄 & 오사카 지하철 노선 기호·색상 식별표 및 주요 정차역 안내
  - 일본 택시 예상 요금 계산기 (심야 할증 20% 반영) & 자동문 탑승 매너
  - 일본 길거리 쓰레기 분리배출 요령 (자판기 재활용통 주의사항)
  - 온천 & 센토 목욕 에티켓 및 문신(타투) 허용 규정
  - 신사 & 사찰 테미즈야(손 씻기) 및 2배 2박수 1배 참배 순서
  - 호텔 & 료칸 매너, 유카타 좌우 깃 방향(왼쪽 깃 위) 및 짐 보관 일본어
  - 100V 전압 호환성(프리볼트 vs 220V 드라이기 고장 위험) 체커
  - Visit Japan Web (VJW) 단계별 등록 체크리스트 및 오프라인 캡처 팁
  - 일본 현지 eSIM / 로밍 데이터 장애 시 긴급 해결 가이드
  - 내 여행 데이터 JSON 백업(클립보드 1분 후 자동 삭제)과 검증 후 복원
  - 긴급 SOS & 지원 가이드: 경찰(110)·구급(119)·#7119·영사콜센터·주일 대사관/총영사관 긴급 원터치 연결, 응급 일본어 카드 전체화면, 지진 대응 요령
  - 쇼핑 & 필수 준비물 체크리스트: 드럭스토어·돈키호테 추천템 및 내 사이즈(상의/하의/신발) 퀵뷰 연동
  - 공항행 막차 타이머 & 실시간 JST 시계: 도쿄·오사카·후쿠오카·삿포로·나고야의 6개 공항, 일본 표준시(JST UTC+9) 실시간 시계, 카운트다운 동기화
  - 여행 일정·예약번호·메모 200개, 완료 체크·수정·삭제·지도 연결
  - J-pop/현지 공연 티켓팅 가이드: 해외 접수·추첨/선착순·결제 마감·수령·입장 체크리스트와 일본어 도움 문장

**막차 시각은 자동 수집하지 않습니다.** 이용일의 공식 시간표를 확인해 직접 등록하는 카운트다운입니다. 실시간 운휴·지연 반영과 항공편 탑승 가능 판정은 제공하지 않습니다. 전용 앱에서 알림을 켜면 역 출발 30분 전과 출발 시각에 기기 내 로컬 알림을 보냅니다(Android는 절전 상태에 따라 몇 분 늦을 수 있음). [여행 기능 설계와 출처](docs/travel.md)를 참고하세요.

예: 상의 `44` 저장 → 사이즈/재고 → `이 제품 44 사이즈도 있나요?` → `この商品の44サイズはありますか？`

쿠폰 목록은 11월 20일 조건을 재확인한 13개 혜택을 포함합니다. 돈키호테, 빅카메라·코지마, 에디온, 스기약국, 사츠도라, 한큐 게스트/VIP, 미츠코시이세탄 등이 포함되며 한큐 게스트 e카드 등록 안내로 연결합니다. 실제 쿠폰 발급·사용은 공식 매장 조건을 따르고, 앱에는 한국어 조건 요약을 보관합니다. [출처와 갱신 정책](docs/coupons.md)을 참고하세요.

**계정 서버와 로그인은 없습니다.** 현재 가입 경험은 로컬 프로필 온보딩입니다. 향후 인증을 추가하더라도 사이즈와 번역 기록은 별도 동의 없이 계정에 업로드하지 않는 구조입니다. 사이즈는 브랜드·국가 규격이 다르므로 자동 환산하지 않습니다. 단위가 필요한 값은 `24 cm`, `28 inch`처럼 입력합니다.

## 기술 선택

React Native + Expo SDK 57 + TypeScript. 공통 UI와 도메인 코드를 사용하면서 Expo 로컬 모듈로 Swift/Kotlin 네이티브 API를 연결합니다. 카메라·음성·NFC를 추가할 수 있도록 Expo Go만을 전제로 하지 않습니다. 현재 최소 iOS 타깃은 16.4이며 Android 타깃은 Expo SDK 기본 설정을 따릅니다.

공통 화면/도메인 → 제공자 인터페이스 → 로컬 Swift/Kotlin 모듈의 경계를 유지합니다. Android Room과 iOS AsyncStorage는 같은 v1 JSON 계약을 사용합니다. 데이터 이전과 상태 변경은 직렬화하고, 지원하지 않는 저장 버전은 자동 삭제하지 않습니다. [아키텍처](docs/architecture.md)

네트워크 없이 쓰는 문장팩은 빠르고 예측 가능하지만 자유로운 표현을 모두 다루지는 못합니다. 자유 번역의 로컬 모델은 최초 다운로드와 기기 저장 공간이 필요하며 문장팩의 말투 제어를 보장하지 않습니다. 하나의 공통 UI는 유지보수 비용을 줄이지만 실제 VoiceOver·Dynamic Type·Android 뒤로 가기 동작은 플랫폼별 검증이 필요합니다. 새 SDK 메이저 전환보다 현재 SDK의 호환 패치를 선택해 변경 범위를 줄였습니다.

| 실행 환경 | 지원 범위 |
| --- | --- |
| Android/iOS 전용 빌드 | 일반 텍스트 기기 내 번역 + 모든 로컬 기능 |
| Expo Go | 내장 문장팩·사이즈·쿠폰·막차·가이드 (AsyncStorage 저장) |
| 웹 | 내장 문장팩·사이즈·쿠폰·막차·가이드 (브라우저 저장) |

웹/Expo Go의 임의 문장을 번역한 것처럼 표시하지 않습니다. 지원하지 않는 경우 전용 앱 사용 안내를 표시합니다.

## 실행

### Android 테스트 APK 다운로드

[2026년 11월 25일 Android 테스트 APK](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk)를 [GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases)에서 내려받아 설치합니다. ARM64 Android 기기용이며 개발 서버나 Expo Go 없이 실행합니다. 설치된 앱 이름은 **Subject Japan Test**입니다. 처음 자유 입력 번역을 사용할 때는 Wi-Fi로 번역팩을 내려받습니다.

테스트 전용 패키지 `com.subjectjapan.app.preview`는 정식 앱과 데이터가 분리됩니다. APK는 Expo 템플릿의 테스트 서명을 사용하며 Play Store 배포본이 아닙니다. 키 파일은 저장소나 릴리스에 올리지 않습니다. 다음 테스트 APK도 GitHub Actions의 **Android test APK → Run workflow**에서 생성할 수 있으며, 번들 포함·서명·패키지 ID를 검사한 후 GitHub 프리릴리스에 APK와 SHA-256을 게시합니다.

Node.js 22.13 이상 (검증 환경: Node 24), npm을 사용합니다.

```sh
npm ci
npm run web          # 브라우저 미리보기
npm start           # Expo 개발 서버
npm run android     # Android SDK/JDK가 있는 환경: 네이티브 빌드 및 실행
npm run ios         # macOS + Xcode + CocoaPods: 네이티브 빌드 및 실행
```

네이티브 모듈 변경 후에는 다시 빌드해야 합니다. Android Studio/에뮬레이터 또는 USB 디바이스, iOS 시뮬레이터/기기가 필요합니다. iOS 기기 배포에는 Apple 서명이 필요합니다.

### 번역팩 설치

1. 전용 네이티브 앱에서 번역 화면을 엽니다.
2. Wi-Fi에 연결하고 `다운로드`를 누릅니다. 한국어·일본어 모델은 각각 수십 MB이며 첫 설치는 시간이 걸릴 수 있습니다.
3. `오프라인 번역 준비 완료` 이후 자유 입력을 번역합니다.
4. 모델 설치 후에는 인터넷 없이 번역할 수 있습니다. 내장 여행 문장은 모델 설치도 필요 없습니다.

모델 다운로드는 명시적인 버튼 동작에만 연결되며 셀룰러 다운로드를 허용하지 않습니다. ML Kit은 한국어↔일본어와 같은 비영어 언어 쌍에서 영어를 중간 언어로 사용할 수 있어 번역 품질에 한계가 있습니다. 출시 전 실제 여행 문장과 일본어 원어민 검수가 필요합니다.

API 키, Firebase 프로젝트 또는 유료 번역 API 설정은 필요 없습니다. Apple Translation도 검토 대상이지만 Android/iOS 공통 동작과 지원 OS 범위를 위해 현재는 ML Kit을 선택했습니다. 향후 클라우드 제공자는 `TranslationProvider` 구현으로 추가하고, 키는 앱에 포함하지 않고 별도 서버에 보관해야 합니다.

### EAS 빌드 (선택)

`eas.json`에 development/preview/production 프로필이 있습니다. Expo 계정·프로젝트 연결 및 서명 정보가 준비된 환경에서 실행합니다. 현재 저장소에는 계정 식별자나 인증서가 없습니다.

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## 프로젝트 구조

```text
App.tsx                           앱 셸, 탭, 프로필 진입, 직렬 상태 변경
src/domain/models.ts              언어/프로필/번역/저장 데이터 타입
src/features/translation/         번역 UI, 입력 검사, provider 계약 및 플랫폼 어댑터
src/features/phrases/             상황별 양방향 문장팩, 로컬 사이즈 치환
src/features/profile/             첫 실행 및 사용자 페이지
src/features/coupons/             공식 혜택 카탈로그, 필터/기간 판단, 목록·상세 화면
src/features/trip/                공항 노선, JST 카운트다운, 일정·예약 관리
src/features/cards/               FeliCa 기록 검증·해석, 여러 카드 관리
src/features/membership/          로컬 멤버십·바코드 생성
src/features/pay/                 환율·할인·면세·환급·캐시백 계산
src/features/tools/               OCR·음성·NFC 네이티브 어댑터
src/features/guides/              공연·게스트/VIP 안내, 준비 체크리스트
src/storage/                     버전 있는 로컬 저장소, 데이터 검증, 기록/즐겨찾기 정책, 백업 검증·복원
src/ui/                          디자인 시스템: 테마 토큰(흰 바탕·파랑 팔레트), ScreenHeader·SubNav·Card·Button 등 공통 컴포넌트
modules/subject-translator/       ML Kit Swift/Kotlin Expo 모듈
modules/subject-local-store/      Android Room 로컬 DB 및 Expo 브리지
modules/subject-travel/           Android ML Kit / Apple Vision OCR, 음성 인식, NFC
tests/                           제공자 경계·사이즈·저장소 단위 테스트
e2e/                             실제 브라우저 사용자 흐름 테스트
.github/workflows/                품질 검사 및 Android/iOS 네이티브 컴파일
docs/                            개인정보 처리 및 확장 계획
```

UI → `translateText` → `TranslationProvider` → 네이티브 어댑터 순서입니다. 문장팩은 외부 제공자 호출 전에 로컬에서 처리합니다. 제공자에는 문장과 언어 쌍만 전달하며 프로필 객체를 전달하지 않습니다. 사이즈 문장도 현재는 로컬 템플릿으로 처리합니다.

`android/`, `ios/`는 `expo prebuild` 생성물이라 Git에서 제외합니다. 네이티브 수정은 반드시 `modules/` 또는 Expo 설정 플러그인에 보관합니다.

## 검증

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS 번들 및 웹 산출물
npx playwright install chromium
npm run test:e2e                  # build:bundles 또는 build:web 이후
```

`expo export`는 Swift/Kotlin 컴파일을 대신하지 않습니다. GitHub Actions의 Native builds 워크플로는 Android debug APK와 iOS simulator용 앱을 컴파일합니다. 로컬 Windows에서는 iOS 네이티브 컴파일을 할 수 없습니다. 실제 모델 다운로드·비행기 모드 번역·디바이스 클립보드는 [기기 검증 체크리스트](docs/device-validation.md)로 별도 확인합니다.

**Native builds**는 Android/iOS 컴파일을 확인하며 Android 디버그 APK는 개발 서버가 필요합니다. 별도 **Android test APK** 워크플로는 독립 실행 가능한 ARM64 테스트 서명 APK와 체크섬을 릴리스에 게시합니다. 정식 배포 서명본은 아닙니다. 앱 코드가 변경되면 워크플로를 다시 실행하고 성공한 최신 다운로드 링크로 README를 갱신해야 합니다. [릴리스 안내](docs/release-status.md).

Quality 검사는 모든 코드 변경에 실행하며, 네이티브 컴파일은 모듈·플러그인·앱 설정·의존성 변경에 실행합니다. CI 워크플로 자체를 변경했거나 전체 네이티브 재검증이 필요하면 Native builds를 수동 실행합니다.

## 개인정보와 보안

프로필·사이즈·기록·교통카드·환율·일정·혜택·막차·체크리스트는 기기에만 보관합니다. Android 전용 빌드는 Room 2.8.5 DB를 사용하고 기존 AsyncStorage 데이터를 검증 후 자동 이전합니다. iOS·Expo Go·웹은 같은 저장소 계약의 AsyncStorage 구현을 사용합니다. 계정 서버, 로그인, 광고, 분석 SDK는 없습니다. 공개 쿠폰 목록·출처 상태 조회에는 외부 데이터 주소를 사용하며 개인 프로필과 여행 기록은 기기에 보관합니다. Android 백업과 iOS AsyncStorage 백업을 비활성화했습니다. 저장소는 앱 수준 암호화 저장소가 아니므로 비밀번호·결제정보 저장에 사용하지 않습니다. [개인정보 처리 설계](docs/privacy.md)와 [외부 구성요소 고지](THIRD_PARTY_NOTICES.md)를 참고하세요.

`.env*`, 인증서, 키스토어, 플랫폼 서비스 설정은 `.gitignore`로 제외합니다. Expo의 `EXPO_PUBLIC_*`는 공개 번들 값이므로 비밀키를 넣지 않습니다.

빌드 도구 `xcode`의 간접 의존성 `uuid`는 보안 권고 GHSA-w5hq-g745-h8pq를 해결하는 CommonJS 호환 버전 11.1.1로 고정했습니다. `xcode`에서 사용하는 v4 호출과 프로젝트 생성을 CI로 검증합니다. 상위 패키지에서 해결되면 override를 제거합니다.

## 라이선스

프로젝트에서 작성한 소스 코드는 [MIT 라이선스](LICENSE)(© 2026 homesweetlove)를 적용합니다. 외부 라이브러리·자료·상표는 각 권리자의 이용 조건이 우선합니다. [외부 구성요소 고지](THIRD_PARTY_NOTICES.md)를 참고하세요.

## 유지보수 및 알려진 제한

다섯 탭에 기존 기능을 연결했습니다(카드와 쿠폰은 한 탭). 하드웨어·외부 데이터 의존성은 다음과 같습니다.

- NFC: 실물 FeliCa 카드 읽기 전용. 동일 휴대폰 Wallet 카드 조회·충전·결제는 미지원입니다. iPhone 배포 서명에 NFC Tag Reading capability가 필요합니다. 역명 DB는 포함하지 않습니다.
- 사진: Android는 번들 ML Kit 일본어/한국어 OCR, iOS는 Vision. 손글씨·세로쓰기·영수증의 작은 글자는 인식 오류가 있을 수 있어 수정 후 번역합니다.
- 음성: Android 12 이상 및 기기 내 인식 서비스, iOS는 언어별 `supportsOnDeviceRecognition` 지원이 필요합니다. 지원하지 않으면 서버 인식으로 전환하지 않습니다. TTS는 기기 시스템 음성 서비스를 사용합니다.
- 정중함: 미리 작성한 문장팩 23개에 3가지 표현을 제공합니다. ML Kit 자유 입력 번역에는 말투 제어 API가 없어 임의 문장의 정중함 변환은 미지원입니다.
- 주변 쿠폰: OpenStreetMap에 등록된 매장 후보입니다. 검색할 때 동의 후 약 100m 단위 좌표를 Overpass에 전송하며, 지점의 쿠폰 사용 가능 여부를 보장하지 않습니다. 목록의 선택적 자동 갱신은 지원하지만 모든 쿠폰 수집이나 실시간 사용 가능 여부 확인은 제공하지 않습니다.
- 막차: 확인한 시간 수동 등록 방식입니다. 실시간 운행·자동 막차 검색은 별도 시간표 공급자가 필요합니다. 앱 종료 중 알림은 전용 앱의 로컬 알림으로 제공하며 웹/브라우저는 지원하지 않습니다.
- 결제: 참고 계산이며 매장 승인·카드사 청구 금액을 보장하지 않습니다. 2026-11-01 면세 환급 방식 안내와 관광청 출처를 제공합니다. 환급 방법·수수료·기간은 매장·환급 업체마다 달라 앱이 보장하지 않습니다.

기능별 사용법·제약과 공식 자료는 [기기 기능 안내](docs/device-features.md)에 정리했습니다.
세부 설계는 [확장 계획](docs/architecture.md)을 참고하세요.

공식 참고: [Expo 로컬 모듈](https://docs.expo.dev/modules/get-started/), [ML Kit 번역](https://developers.google.com/ml-kit/language/translation), [Android](https://developers.google.com/ml-kit/language/translation/android), [iOS](https://developers.google.com/ml-kit/language/translation/ios).

