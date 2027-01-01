<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# SUBJECT:JAPAN — Application de voyage au Japon hors ligne pour les voyageurs coréens

**SUBJECT:JAPAN** est une application utilitaire de voyage au Japon, conçue d’abord pour le hors ligne (일본 여행 앱), destinée aux voyageurs coréens et construite avec **React Native, Expo SDK 57 et TypeScript**. Elle conserve sur l’appareil les phrases d’achat en japonais, les tailles de vêtements enregistrées, la traduction coréen↔japonais sur l’appareil (ML Kit), les lectures NFC Suica/PASMO/ICOCA, les calculateurs de détaxe et de taux de change, les coupons et les outils de voyage, sans serveur de comptes.

[![Download Android test APK](https://img.shields.io/badge/Android-Download%20APK-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![View releases](https://img.shields.io/badge/GitHub-All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

[![Quality](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml)
![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-555555)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **État du projet (25 novembre 2026) :** L’implémentation des fonctions principales est terminée, et le développeur a réalisé des tests pratiques lors d’un voyage au Japon (21–23 novembre 2026). Le dernier APK de test Android ARM64 autonome a été publié le 25 novembre à partir de `27e2ec8`. Il est signé pour les tests et n’est pas une version Play Store. Aucun paquet iPhone signé n’est disponible. [État de la version et SHA-256](docs/release-status.md).

[Captures d’écran des tests web](https://homesweetlove.github.io/work.html#subject-japan) · [Source des captures](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="Afficher une demande de taille"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="Choisir des pièces"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="Vérifier la liste de bagages"></a>

## Pourquoi cette application

Trouver une phrase d’achat et saisir les mêmes tailles de vêtements à répétition est difficile pendant une conversation dans un magasin japonais. L’application garde les tailles et les phrases rédigées disponibles en local, y compris lorsque la connexion est mauvaise. Le flux central est **enregistrer les tailles → choisir une phrase d’achat → montrer le japonais → l’ajouter aux favoris pour la réutiliser après redémarrage**. La traduction de texte libre nécessite une compilation native dédiée et des modèles téléchargés sur l’appareil.

Exemple : enregistrer la taille de haut `44` → Taille/Stock → “Do you also have this in size 44?” → `この商品の44サイズはありますか？`

**Il n’y a ni serveur de comptes ni connexion.** L’expérience d’inscription actuelle n’est que l’accueil local du profil. Comme les tailles diffèrent selon la marque et le pays, elles ne sont pas converties automatiquement. Indiquez les unités lorsque c’est nécessaire, par exemple `24 cm` ou `28 inch`.

## Fonctionnalités

### Traduction et phrases d’achat (일본어 번역)

- Packs de phrases bidirectionnels coréen/japonais intégrés par situation, avec substitution locale des tailles et cartes « montrer » en plein écran
- Traduction libre coréen↔japonais avec des modèles **Google ML Kit** sur l’appareil dans l’application native dédiée (pas de clé API, de projet Firebase ni d’API de traduction payante)
- Traduction caméra/photo : OCR japonais/coréen → modification → traduction sur l’appareil (les photos ne sont pas envoyées)
- Conversation vocale : reconnaissance vocale sur l’appareil → confirmation du texte d’origine → traduction → TTS système, avec historique de conversation bidirectionnel
- 23 entrées de packs de phrases préécrites offrent trois niveaux d’expression. La traduction libre ML Kit n’a pas d’API de contrôle du ton, donc la conversion arbitraire de politesse n’est pas prise en charge
- Estimations optionnelles des tailles d’achat au Japon à côté des tailles d’origine du profil, plus un tableau de correspondance des tailles de vêtements et de chaussures Corée/Japon

### Cartes et portefeuille d’adhésions

- Lire les cartes physiques **Suica/PASMO/ICOCA** par NFC (FeliCa), conserver le dernier solde et jusqu’à 20 enregistrements de transactions, gérer les noms de jusqu’à 20 cartes et afficher la conversion en KRW
- Portefeuille de cartes : scanner des QR codes statiques et des codes-barres (y compris les QR codes Visit Japan Web) depuis des photos ou la caméra, ou saisir un numéro d’adhésion ou un lien HTTPS. Jusqu’à 40 cartes restent sur l’appareil. Les codes statiques ne remplacent pas les QR codes dynamiques ni l’authentification du commerçant

### Coupons (일본 쿠폰)

- Catalogue d’avantages officiels avec recherche, filtres et contrôle d’expiration à l’heure du Japon. Le catalogue contient 13 avantages dont les conditions ont été revérifiées le 20 novembre, notamment Don Quijote, Bic Camera/Kojima, EDION, Sugi Pharmacy, Satsudora, Hankyu Guest/VIP et Mitsukoshi Isetan
- L’actualisation des coupons télécharge et valide le catalogue public versionné et l’état de vérification des sources à la demande, ou éventuellement à l’ouverture de l’onglet coupons, et conserve le catalogue hors ligne si aucune donnée valide plus récente n’est disponible
- Les coupons à proximité utilisent les magasins enregistrés dans OpenStreetMap. Avec consentement, les recherches envoient à Overpass des coordonnées arrondies à environ 100 m. L’émission et l’utilisation réelles restent soumises aux conditions du commerçant. [Sources et politique de mise à jour](docs/coupons.md)

### PAY et calculateurs de détaxe (면세·환율)

- Actualisation optionnelle du taux de change de référence (désactivée par défaut), taux de change manuel et conversion JPY↔KRW
- Calculateur de remise séquentielle / détaxe / remboursement ultérieur / frais / cashback, calculateur de warikan (addition partagée) et optimiseur de porte-monnaie qui minimise les pièces reçues
- Nouveau guide de détaxe pour la méthode de remboursement à partir du 2026-11-01, indications sur les bornes douanières et le remboursement en espèces par aéroport, méthodes de remboursement des magasins, et suivi des reçus de détaxe et de la limite douanière (délai de 90 jours, franchise d’entrée de $800 de la Corée)
- L’OCR sur l’appareil, uniquement sur Android, suggère des montants en yens à partir des étiquettes de prix et des reçus ; l’utilisateur choisit explicitement les candidats
- Guide des frais de distributeur au Japon et des retraits par carte de voyage pour Travelog, Travel Wallet et Toss
- Journal des dépenses avec totaux quotidiens, globaux et par catégorie, et conversion en wons

### Outils de voyage (여행 일정·막차)

- **Aujourd’hui :** heure du Japon, météo JMA (température actuelle et prévisions sur 3 jours), jours fériés japonais, séismes JMA d’intensité 3+, comptes à rebours du prochain rendez-vous et du dernier train vers l’aéroport
- Notifications locales dans l’application native : 30 minutes avant et à l’heure de départ du dernier train enregistré, et 30 minutes / 1 heure / 2 heures avant un élément d’itinéraire. Aucun serveur ni jeton push ; les numéros de réservation, notes et adresses sont omis des notifications de l’écran de verrouillage
- Itinéraires, taxis et état des trains ; entrées d’itinéraire et de réservation (jusqu’à 200) ; compte à rebours de départ et rappels d’aéroport
- Minuteur du dernier train vers l’aéroport et horloge JST pour six aéroports. **Les horaires du dernier train ne sont pas collectés automatiquement** ; vous saisissez les horaires vérifiés dans l’horaire officiel. [Conception et sources des fonctions de voyage](docs/travel.md)
- Phrases de restaurant, calculateur d’otoshi, cartes d’allergie, générateur de préférences de ramen, calculateur de seuil de rentabilité des pass de transport, guides d’étiquette (onsen, sanctuaire, hôtel), contacts SOS d’urgence, sauvegarde JSON et liste de bagages

**Vérification à `27e2ec8`.** Après le test sur le terrain au Japon, le développeur a affiné le traitement de l’actualisation des coupons et aligné les versions de correctif d’Expo SDK 57. L’exécution du 25 novembre a réussi la vérification des types, les tests unitaires, Expo Doctor, la génération des bundles et l’E2E navigateur. Les compilations Android et du simulateur iOS ont réussi. L’installation iPhone signée et les fonctions matérielles individuelles nécessitent encore des tests séparés. [Historique des exécutions](docs/release-status.md) · [Liste de contrôle de l’appareil](docs/device-validation.md)

**Encore requis avant de considérer la version iPhone prête pour la production :** une compilation iPhone signée, des vérifications de traduction hors ligne bidirectionnelle, des tests de caméra et de microphone, la vérification de l’entitlement Apple NFC Tag Reading, des scans réels de Suica/PASMO/ICOCA et des tests de notifications.

## Architecture

Les écrans React Native partagés et la logique métier se trouvent derrière des interfaces de fournisseur. Les modules Expo locaux Swift/Kotlin fournissent la traduction ML Kit, l’OCR, la reconnaissance vocale et le NFC. Les compilations Android dédiées stockent les données dans Room ; iOS, Expo Go et le web utilisent AsyncStorage sous le même contrat JSON v1.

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

Le flux est UI → `translateText` → `TranslationProvider` → adaptateur natif. Les packs de phrases intégrés sont traités en local avant tout appel au fournisseur. Les fournisseurs reçoivent uniquement la phrase et la paire de langues, pas l’objet de profil. Il n’existe pas de repli cloud automatique qui envoie le texte source sans consentement.

## Démarrage rapide

Utilisez Node.js 22.13 ou plus récent (validé avec Node 24) et npm.

```sh
npm ci
npm run web          # browser preview
npm start            # Expo development server
npm run android      # Android SDK/JDK environment: native build and run
npm run ios          # macOS + Xcode + CocoaPods: native build and run
```

Les modifications des modules natifs nécessitent une recompilation. Le déploiement sur un appareil iOS physique nécessite une signature Apple.

### APK de test Android

Téléchargez l’[APK de test Android du 25 novembre](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) depuis [GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases). Il cible les appareils Android ARM64 et s’exécute sans serveur de développement ni Expo Go. Le nom de l’application installée est **Subject Japan Test**. Le paquet réservé aux tests `com.subjectjapan.app.preview` conserve ses données séparément de l’application de production. L’APK utilise la signature de test du modèle Expo et n’est pas une distribution Play Store.

Les futurs APK de test peuvent être générés depuis GitHub Actions avec **Android test APK → Run workflow**. Le workflow vérifie l’inclusion du bundle, la signature et l’identifiant du paquet, puis publie l’APK et le SHA-256 dans une préversion GitHub.

### Modèles de traduction

1. Ouvrez l’écran de traduction dans l’application native dédiée.
2. Connectez-vous au Wi-Fi et appuyez sur `Download`. Les modèles coréen et japonais font chacun plusieurs dizaines de mégaoctets.
3. Lorsque l’application affiche `Offline translation ready`, utilisez la traduction de texte libre.
4. Une fois installés, les modèles fonctionnent sans internet. Les phrases de voyage intégrées ne nécessitent pas l’installation des modèles.

Les téléchargements de modèles ne sont déclenchés que par un bouton explicite et ne sont pas autorisés via les données cellulaires. ML Kit peut utiliser l’anglais comme langue intermédiaire pour le coréen↔japonais, donc la qualité de traduction a des limites.

### EAS Build (optionnel)

`eas.json` contient les profils development, preview et production. Exécutez-les uniquement là où la liaison du compte Expo et la signature sont préparées.

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## Pile technique

| Couche | Choix |
| --- | --- |
| Application | React Native 0.86, Expo SDK 57, React 19, TypeScript |
| Traduction | Traduction Google ML Kit sur l’appareil via `modules/subject-translator` (Swift/Kotlin) |
| Fonctions de l’appareil | `modules/subject-travel` : OCR Android ML Kit / Apple Vision, reconnaissance vocale, NFC |
| Stockage | Android Room (`modules/subject-local-store`), AsyncStorage sur iOS, Expo Go et le web |
| Codes | `@zxing/library` pour le scan des QR et codes-barres |
| Tests | Vitest, Playwright, Expo Doctor |
| CI | GitHub Actions : Quality, Native builds, Android test APK |

| Environnement d’exécution | Prise en charge |
| --- | --- |
| Compilation Android/iOS dédiée | Traduction de texte général sur l’appareil + toutes les fonctions locales |
| Expo Go | Packs de phrases intégrés, tailles, coupons, outils de dernier train, guides (AsyncStorage) |
| Web | Packs de phrases intégrés, tailles, coupons, outils de dernier train, guides (stockage du navigateur) |

La cible iOS minimale est 16.4. Le web et Expo Go n’affichent pas un texte arbitraire comme traduit lorsque cette fonction n’est pas disponible.

## Structure du dépôt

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

`android/` et `ios/` sont exclus de Git parce qu’ils sont générés par `expo prebuild`. Les modifications natives doivent résider dans `modules/` ou dans des plugins de configuration Expo.

## Validation

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS bundles and web output
npx playwright install chromium
npm run test:e2e                  # after build:bundles or build:web
```

`expo export` ne remplace pas la compilation Swift/Kotlin. Le workflow **Native builds** compile un APK de débogage Android et une application de simulateur iOS. Le workflow distinct **Android test APK** publie un APK ARM64 autonome signé pour les tests. Le téléchargement réel des modèles, la traduction en mode avion et le comportement de l’appareil sont vérifiés séparément avec la [liste de validation de l’appareil](docs/device-validation.md).

## Confidentialité et sécurité

Les profils, tailles, historiques, cartes de transport, taux de change, itinéraires, avantages, entrées de dernier train et listes sont stockés uniquement sur l’appareil. Il n’y a ni serveur de comptes, ni connexion, ni publicité, ni SDK d’analytique. Les requêtes du catalogue public de coupons et de l’état des sources utilisent des points de terminaison externes ; les profils personnels et les enregistrements de voyage restent locaux. La sauvegarde Android et la sauvegarde AsyncStorage iOS sont désactivées. La couche de stockage n’est pas un coffre chiffré, ne l’utilisez donc pas pour des mots de passe ou des informations de paiement. Voir la [conception de la confidentialité](docs/privacy.md) et les [mentions relatives aux tiers](THIRD_PARTY_NOTICES.md).

## Limitations connues

- Le NFC lit uniquement les cartes FeliCa physiques. La lecture ou le paiement avec la carte Wallet du même téléphone n’est pas pris en charge.
- L’écriture manuscrite, le texte vertical et le texte minuscule des reçus peuvent être mal reconnus ; l’utilisateur peut modifier le texte OCR avant la traduction.
- La reconnaissance vocale nécessite Android 12+ avec un service de reconnaissance sur l’appareil, ou iOS `supportsOnDeviceRecognition`. L’application ne bascule pas vers la reconnaissance serveur.
- Les comptes à rebours du dernier train utilisent des horaires saisis manuellement et ne reflètent pas les suspensions ou retards en temps réel.
- Les résultats de paiement sont des calculs de référence et ne garantissent ni l’autorisation du magasin ni les montants facturés par la carte.

Plus de détails : [guide des fonctions de l’appareil](docs/device-features.md) · [architecture](docs/architecture.md)

## Licence

Le code source rédigé pour le projet est disponible sous la [MIT License](LICENSE), copyright © 2026 homesweetlove. Les dépendances, contenus tiers et sources d’information officielles conservent leurs propres conditions ; voir [Third-party notices](THIRD_PARTY_NOTICES.md).
