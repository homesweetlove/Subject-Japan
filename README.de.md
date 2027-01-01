<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# SUBJECT:JAPAN — Offline-Japan-Reise-App für koreanische Reisende

**SUBJECT:JAPAN** ist eine offline-first Japan-Reise-Utility-App (일본 여행 앱) für koreanische Reisende, gebaut mit **React Native, Expo SDK 57 und TypeScript**. Sie hält japanische Einkaufsphrasen, gespeicherte Kleidergrößen, geräteinterne Koreanisch↔Japanisch-Übersetzung (ML Kit), Suica/PASMO/ICOCA-NFC-Lesungen, Tax-free- und Wechselkursrechner, Coupons und Reisewerkzeuge auf dem Gerät, ohne Kontoserver.

[![Download Android test APK](https://img.shields.io/badge/Android-Download%20APK-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![View releases](https://img.shields.io/badge/GitHub-All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

[![Quality](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml)
![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-555555)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **Projektstatus (25. November 2026):** Die Umsetzung der Kernfunktionen ist abgeschlossen, und der Entwickler hat während einer Japanreise (21.–23. November 2026) praktische Tests abgeschlossen. Das neueste eigenständige Android-ARM64-Test-APK wurde am 25. November aus `27e2ec8` veröffentlicht. Es ist testsigniert und kein Play-Store-Release. Ein signiertes iPhone-Paket ist nicht verfügbar. [Release-Status und SHA-256](docs/release-status.md).

[Web-Test-Screenshots](https://homesweetlove.github.io/work.html#subject-japan) · [Aufnahmequelle](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="Eine Größenanfrage zeigen"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="Münzen wählen"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="Die Packliste prüfen"></a>

## Warum diese App

Eine Einkaufsphrase zu finden und dieselben Kleidergrößen während eines Gesprächs in einem japanischen Geschäft wiederholt einzugeben, ist schwierig. Die App hält Größen und verfasste Phrasen lokal verfügbar, auch wenn die Verbindung schlecht ist. Der zentrale Ablauf ist **Größen speichern → eine Einkaufsphrase wählen → Japanisch zeigen → als Favorit speichern, um sie nach einem Neustart wiederzuverwenden**. Freitextübersetzung erfordert einen dedizierten nativen Build und heruntergeladene geräteinterne Modelle.

Beispiel: Oberteilgröße `44` speichern → Größe/Bestand → “Do you also have this in size 44?” → `この商品の44サイズはありますか？`

**Es gibt keinen Kontoserver und kein Login.** Die aktuelle Registrierungserfahrung ist nur das lokale Profil-Onboarding. Weil Größen je nach Marke und Land abweichen, werden Größen nicht automatisch umgerechnet. Geben Sie bei Bedarf Einheiten an, etwa `24 cm` oder `28 inch`.

## Funktionen

### Übersetzung und Einkaufsphrasen (일본어 번역)

- Eingebaute bidirektionale Koreanisch/Japanisch-Phrasenpakete nach Situation, mit lokaler Größeneinsetzung und Vollbild-„zeigen“-Karten
- Freie Koreanisch↔Japanisch-Übersetzung mit geräteinternen **Google ML Kit**-Modellen in der dedizierten nativen App (kein API-Schlüssel, kein Firebase-Projekt, keine kostenpflichtige Übersetzungs-API)
- Kamera-/Fotoübersetzung: Japanisch/Koreanisch-OCR → bearbeiten → geräteinterne Übersetzung (Fotos werden nicht hochgeladen)
- Sprachgespräch: geräteinterne Spracherkennung → Bestätigung des Originaltexts → Übersetzung → System-TTS, mit bidirektionalem Gesprächsverlauf
- 23 vorformulierte Phrasenpaket-Einträge bieten drei Ausdrucksstufen. Die freie ML-Kit-Übersetzung hat keine API zur Tonsteuerung, daher wird eine beliebige Höflichkeitsumwandlung nicht unterstützt
- Optionale Schätzungen japanischer Einkaufsgrößen neben den ursprünglichen Profilgrößen sowie eine Vergleichstabelle für Korea/Japan-Kleidungs- und Schuhgrößen

### Karten und Mitgliedschafts-Wallet

- Physische **Suica/PASMO/ICOCA**-Karten per NFC (FeliCa) lesen, den letzten Saldo und bis zu 20 Transaktionsdatensätze behalten, Namen für bis zu 20 Karten verwalten und die KRW-Umrechnung anzeigen
- Karten-Wallet: statische QR-Codes und Barcodes (einschließlich Visit Japan Web QR-Codes) aus Fotos oder der Kamera scannen oder eine Mitgliedsnummer bzw. einen HTTPS-Link eingeben. Bis zu 40 Karten bleiben auf dem Gerät. Statische Codes ersetzen keine dynamischen QR-Codes und keine Händlerauthentifizierung

### Coupons (일본 쿠폰)

- Katalog offizieller Vorteile mit Suche, Filtern und Ablaufprüfung in Japan-Zeit. Der Katalog enthält 13 Vorteile, deren Bedingungen am 20. November erneut geprüft wurden, darunter Don Quijote, Bic Camera/Kojima, EDION, Sugi Pharmacy, Satsudora, Hankyu Guest/VIP und Mitsukoshi Isetan
- Die Coupon-Aktualisierung lädt den öffentlichen versionierten Katalog und den Quellenprüfstatus auf Anforderung oder optional beim Öffnen des Coupon-Tabs herunter und validiert ihn und behält den Offline-Katalog, wenn keine neueren gültigen Daten verfügbar sind
- Coupons in der Nähe nutzen in OpenStreetMap eingetragene Geschäfte. Mit Einwilligung senden Suchen auf etwa 100 m gerundete Koordinaten an Overpass. Die tatsächliche Ausstellung und Einlösung bleibt den Händlerbedingungen unterworfen. [Quellen und Aktualisierungsrichtlinie](docs/coupons.md)

### PAY und Tax-free-Rechner (면세·환율)

- Optionale Aktualisierung des Referenzwechselkurses (standardmäßig aus), manueller Wechselkurs und JPY↔KRW-Umrechnung
- Rechner für sequenziellen Rabatt / Tax-free / spätere Erstattung / Gebühr / Cashback, warikan-Rechner (Rechnung teilen) und ein Münzbörsen-Optimierer, der erhaltene Münzen minimiert
- Neuer Tax-free-Leitfaden für die Erstattungsmethode ab 2026-11-01, Hinweise zu Zollkiosken und Barerstattung je Flughafen, Erstattungsmethoden der Geschäfte sowie ein Tax-free-Beleg- und Zollgrenzen-Tracker (90-Tage-Frist, Koreas Einfuhrfreibetrag von $800)
- Geräteinterne OCR nur unter Android schlägt Yen-Beträge aus Preisschildern und Belegen vor; Nutzer wählen Kandidaten ausdrücklich aus
- Leitfaden zu japanischen ATM-Gebühren und Travel-Card-Abhebungen für Travelog, Travel Wallet und Toss
- Ausgabenprotokoll mit Tages-, Gesamt- und Kategoriesummen sowie Won-Umrechnung

### Reisewerkzeuge (여행 일정·막차)

- **Heute:** Japan-Zeit, JMA-Wetter (aktuelle Temperatur und 3-Tage-Vorhersage), japanische gesetzliche Feiertage, JMA-Erdbeben der Intensität 3+, Countdowns zum nächsten Termin und zum letzten Flughafenzug
- Lokale Benachrichtigungen in der nativen App: 30 Minuten vor und zur gespeicherten Abfahrtszeit des letzten Zugs sowie 30 Minuten / 1 Stunde / 2 Stunden vor einem Reiseplaneintrag. Kein Server und kein Push-Token; Reservierungsnummern, Notizen und Adressen werden in Sperrbildschirm-Benachrichtigungen ausgelassen
- Wegbeschreibungen, Taxis und Zugstatus; Reiseplan- und Reservierungseinträge (bis zu 200); Abfahrtscountdown und Flughafenerinnerungen
- Timer für den letzten Flughafenzug und JST-Uhr für sechs Flughäfen. **Zeiten des letzten Zugs werden nicht automatisch erfasst**; Sie geben Zeiten ein, die Sie im offiziellen Fahrplan geprüft haben. [Design und Quellen der Reisefunktionen](docs/travel.md)
- Restaurantphrasen, Otoshi-Rechner, Allergiekarten, Ramen-Präferenz-Builder, Break-even-Rechner für Verkehrspässe, Etikette-Leitfäden (Onsen, Schrein, Hotel), Notfall-SOS-Kontakte, JSON-Backup und Packliste

**Verifizierung bei `27e2ec8`.** Nach dem Feldtest in Japan hat der Entwickler die Coupon-Aktualisierung verfeinert und die Patch-Versionen von Expo SDK 57 angeglichen. Der Lauf vom 25. November bestand Typprüfung, Unit-Tests, Expo Doctor, Bundle-Erzeugung und Browser-E2E. Android- und iOS-Simulator-Builds waren erfolgreich. Signierte iPhone-Installation und einzelne Hardwarefunktionen müssen noch gesondert getestet werden. [Laufhistorie](docs/release-status.md) · [Geräte-Checkliste](docs/device-validation.md)

**Noch erforderlich, bevor die iPhone-Version als produktionsreif bezeichnet werden kann:** ein signierter iPhone-Build, Prüfungen der bidirektionalen Offline-Übersetzung, Kamera- und Mikrofontests, Prüfung des Apple-NFC-Tag-Reading-Entitlements, echte Suica/PASMO/ICOCA-Scans und Benachrichtigungstests.

## Architektur

Gemeinsame React-Native-Bildschirme und Domänenlogik liegen hinter Provider-Schnittstellen. Lokale Swift/Kotlin-Expo-Module stellen ML-Kit-Übersetzung, OCR, Spracherkennung und NFC bereit. Dedizierte Android-Builds speichern Daten in Room; iOS, Expo Go und Web verwenden AsyncStorage unter demselben v1-JSON-Vertrag.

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

Der Ablauf ist UI → `translateText` → `TranslationProvider` → nativer Adapter. Eingebaute Phrasenpakete werden lokal behandelt, bevor ein Provider aufgerufen wird. Provider erhalten nur den Satz und das Sprachpaar, nicht das Profilobjekt. Es gibt keinen automatischen Cloud-Fallback, der Quelltext ohne Einwilligung sendet.

## Schnellstart

Verwenden Sie Node.js 22.13 oder neuer (validiert mit Node 24) und npm.

```sh
npm ci
npm run web          # browser preview
npm start            # Expo development server
npm run android      # Android SDK/JDK environment: native build and run
npm run ios          # macOS + Xcode + CocoaPods: native build and run
```

Änderungen an nativen Modulen erfordern einen Neuaufbau. Die Bereitstellung auf einem physischen iOS-Gerät erfordert eine Apple-Signatur.

### Android-Test-APK

Laden Sie das [Android-Test-APK vom 25. November](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) von [GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases) herunter. Es zielt auf ARM64-Android-Geräte und läuft ohne Entwicklungsserver oder Expo Go. Der installierte App-Name ist **Subject Japan Test**. Das nur für Tests bestimmte Paket `com.subjectjapan.app.preview` hält seine Daten getrennt von der Produktions-App. Das APK verwendet die Testsignatur der Expo-Vorlage und ist keine Play-Store-Verteilung.

Künftige Test-APKs können aus GitHub Actions mit **Android test APK → Run workflow** erzeugt werden. Der Workflow prüft Bundle-Einbindung, Signatur und Paket-ID und veröffentlicht dann das APK und SHA-256 in einem GitHub-Prerelease.

### Übersetzungsmodelle

1. Öffnen Sie den Übersetzungsbildschirm in der dedizierten nativen App.
2. Verbinden Sie sich mit Wi-Fi und tippen Sie auf `Download`. Die koreanischen und japanischen Modelle sind jeweils mehrere zehn Megabyte groß.
3. Nachdem die App `Offline translation ready` anzeigt, verwenden Sie die Freitextübersetzung.
4. Nach der Installation funktionieren die Modelle ohne Internet. Eingebaute Reisephrasen erfordern keine Modellinstallation.

Modell-Downloads werden nur durch eine ausdrückliche Schaltfläche ausgelöst und sind über Mobilfunkdaten nicht erlaubt. ML Kit kann für Koreanisch↔Japanisch Englisch als Zwischensprache verwenden, daher hat die Übersetzungsqualität Grenzen.

### EAS Build (optional)

`eas.json` enthält die Profile development, preview und production. Führen Sie diese nur dort aus, wo Expo-Kontoverknüpfung und Signatur vorbereitet sind.

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## Tech-Stack

| Schicht | Wahl |
| --- | --- |
| App | React Native 0.86, Expo SDK 57, React 19, TypeScript |
| Übersetzung | Geräteinterne Google-ML-Kit-Übersetzung über `modules/subject-translator` (Swift/Kotlin) |
| Gerätefunktionen | `modules/subject-travel`: Android ML Kit / Apple Vision OCR, Spracherkennung, NFC |
| Speicher | Android Room (`modules/subject-local-store`), AsyncStorage unter iOS, Expo Go und Web |
| Codes | `@zxing/library` für QR- und Barcode-Scans |
| Tests | Vitest, Playwright, Expo Doctor |
| CI | GitHub Actions: Quality, Native builds, Android test APK |

| Laufzeit | Unterstützung |
| --- | --- |
| Dedizierter Android/iOS-Build | Geräteinterne Übersetzung allgemeinen Texts + alle lokalen Funktionen |
| Expo Go | Eingebaute Phrasenpakete, Größen, Coupons, Werkzeuge für den letzten Zug, Leitfäden (AsyncStorage) |
| Web | Eingebaute Phrasenpakete, Größen, Coupons, Werkzeuge für den letzten Zug, Leitfäden (Browserspeicher) |

Das minimale iOS-Ziel ist 16.4. Web und Expo Go stellen beliebigen Text nicht als übersetzt dar, wenn diese Funktion nicht verfügbar ist.

## Repository-Struktur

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

`android/` und `ios/` sind von Git ausgeschlossen, weil sie von `expo prebuild` erzeugt werden. Native Änderungen müssen in `modules/` oder in Expo-Config-Plugins liegen.

## Validierung

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS bundles and web output
npx playwright install chromium
npm run test:e2e                  # after build:bundles or build:web
```

`expo export` ersetzt keine Swift/Kotlin-Kompilierung. Der Workflow **Native builds** kompiliert ein Android-Debug-APK und eine iOS-Simulator-App. Der separate Workflow **Android test APK** veröffentlicht ein eigenständiges, testsigniertes ARM64-APK. Echter Modell-Download, Übersetzung im Flugmodus und Geräteverhalten werden gesondert mit der [Gerätevalidierungs-Checkliste](docs/device-validation.md) geprüft.

## Datenschutz und Sicherheit

Profile, Größen, Verlauf, Verkehrskarten, Wechselkurse, Reisepläne, Vorteile, Einträge zum letzten Zug und Checklisten werden nur auf dem Gerät gespeichert. Es gibt keinen Kontoserver, kein Login, keine Werbung und kein Analytics-SDK. Anfragen zum öffentlichen Coupon-Katalog und zum Quellenstatus nutzen externe Endpunkte; persönliche Profile und Reisedatensätze bleiben lokal. Android-Backup und iOS-AsyncStorage-Backup sind deaktiviert. Die Speicherschicht ist kein verschlüsselter Tresor, verwenden Sie sie daher nicht für Passwörter oder Zahlungsinformationen. Siehe [Datenschutzdesign](docs/privacy.md) und [Hinweise zu Drittanbietern](THIRD_PARTY_NOTICES.md).

## Bekannte Einschränkungen

- NFC liest nur physische FeliCa-Karten. Lesen oder Zahlen mit der Wallet-Karte desselben Telefons wird nicht unterstützt.
- Handschrift, vertikaler Text und winziger Belegtext können falsch erkannt werden; Nutzer können OCR-Text vor der Übersetzung bearbeiten.
- Spracherkennung erfordert Android 12+ mit einem geräteinternen Erkennungsdienst oder iOS `supportsOnDeviceRecognition`. Die App fällt nicht auf Servererkennung zurück.
- Countdowns zum letzten Zug verwenden manuell eingegebene Zeiten und spiegeln keine Echtzeit-Ausfälle oder Verspätungen wider.
- Zahlungsergebnisse sind Referenzberechnungen und garantieren weder die Autorisierung im Geschäft noch die Kartenabrechnungsbeträge.

Weitere Details: [Hinweise zu Gerätefunktionen](docs/device-features.md) · [Architektur](docs/architecture.md)

## Lizenz

Der vom Projekt verfasste Quellcode ist unter der [MIT License](LICENSE) verfügbar, copyright © 2026 homesweetlove. Abhängigkeiten, Inhalte Dritter und offizielle Informationsquellen behalten ihre eigenen Bedingungen; siehe [Third-party notices](THIRD_PARTY_NOTICES.md).
