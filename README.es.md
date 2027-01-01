<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# SUBJECT:JAPAN — Aplicación de viaje a Japón sin conexión para viajeros coreanos

**SUBJECT:JAPAN** es una aplicación de utilidades de viaje a Japón con prioridad sin conexión (일본 여행 앱) para viajeros coreanos, construida con **React Native, Expo SDK 57 y TypeScript**. Conserva en el dispositivo frases de compras en japonés, tallas de ropa guardadas, traducción coreano↔japonés en el dispositivo (ML Kit), lecturas NFC de Suica/PASMO/ICOCA, calculadoras de tax-free y tipo de cambio, cupones y herramientas de viaje, sin servidor de cuentas.

[![Download Android test APK](https://img.shields.io/badge/Android-Download%20APK-2EA44F?style=for-the-badge&logo=android&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) [![View releases](https://img.shields.io/badge/GitHub-All%20Releases-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/homesweetlove/Subject-Japan/releases)

[![Quality](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/Subject-Japan/actions/workflows/ci.yml)
![Expo SDK 57](https://img.shields.io/badge/Expo-SDK%2057-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Web-555555)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

> **Estado del proyecto (25 de noviembre de 2026):** La implementación de las funciones principales está completa, y el desarrollador completó pruebas prácticas durante un viaje a Japón (21–23 de noviembre de 2026). El APK de prueba Android ARM64 independiente más reciente se publicó el 25 de noviembre desde `27e2ec8`. Está firmado para pruebas y no es una versión de Play Store. No hay un paquete de iPhone firmado. [Estado de la versión y SHA-256](docs/release-status.md).

[Capturas de prueba web](https://homesweetlove.github.io/work.html#subject-japan) · [Origen de las capturas](https://github.com/homesweetlove/Subject-Japan/tree/6cd62527554d16e200705649f5426a7246679364)

<a href="https://homesweetlove.github.io/assets/japan/22-show.png"><img src="https://homesweetlove.github.io/assets/japan/22-show.png" width="30%" alt="Mostrar una solicitud de talla"></a>
<a href="https://homesweetlove.github.io/assets/japan/35-pay-coins.png"><img src="https://homesweetlove.github.io/assets/japan/35-pay-coins.png" width="30%" alt="Elegir monedas"></a>
<a href="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png"><img src="https://homesweetlove.github.io/assets/japan/48-trip-checklist.png" width="30%" alt="Revisar la lista de equipaje"></a>

## Por qué esta aplicación

Encontrar una frase de compras y escribir las mismas tallas de ropa una y otra vez es difícil durante una conversación en una tienda japonesa. La aplicación mantiene las tallas y las frases redactadas disponibles en local, incluso cuando la conectividad es mala. El flujo central es **guardar tallas → elegir una frase de compras → mostrar el japonés → marcarla como favorita para reutilizarla tras reiniciar**. La traducción de texto libre requiere una compilación nativa dedicada y modelos descargados en el dispositivo.

Ejemplo: guardar la talla de prenda superior `44` → Talla/Stock → “Do you also have this in size 44?” → `この商品の44サイズはありますか？`

**No hay servidor de cuentas ni inicio de sesión.** La experiencia de alta actual es solo la incorporación local del perfil. Como las tallas varían según la marca y el país, no se convierten automáticamente. Incluya unidades cuando sea necesario, como `24 cm` o `28 inch`.

## Funciones

### Traducción y frases de compras (일본어 번역)

- Paquetes de frases bidireccionales coreano/japonés integrados por situación, con sustitución local de tallas y tarjetas de “mostrar” a pantalla completa
- Traducción libre coreano↔japonés con modelos **Google ML Kit** en el dispositivo en la aplicación nativa dedicada (sin clave de API, proyecto de Firebase ni API de traducción de pago)
- Traducción con cámara/foto: OCR de japonés/coreano → edición → traducción en el dispositivo (las fotos no se suben)
- Conversación por voz: reconocimiento de voz en el dispositivo → confirmación del texto original → traducción → TTS del sistema, con historial de conversación bidireccional
- 23 entradas de paquetes de frases preescritas ofrecen tres niveles de expresión. La traducción libre de ML Kit no tiene API de control de tono, por lo que no se admite la conversión arbitraria de cortesía
- Estimaciones opcionales de tallas de compras en Japón junto a las tallas originales del perfil, más una tabla comparativa de tallas de ropa y calzado de Corea/Japón

### Tarjetas y cartera de membresías

- Leer tarjetas físicas **Suica/PASMO/ICOCA** por NFC (FeliCa), conservar el último saldo y hasta 20 registros de transacciones, gestionar nombres de hasta 20 tarjetas y mostrar la conversión a KRW
- Cartera de tarjetas: escanear códigos QR estáticos y códigos de barras (incluidos los códigos QR de Visit Japan Web) desde fotos o la cámara, o introducir un número de membresía o un enlace HTTPS. Hasta 40 tarjetas permanecen en el dispositivo. Los códigos estáticos no sustituyen a los códigos QR dinámicos ni a la autenticación del comercio

### Cupones (일본 쿠폰)

- Catálogo de beneficios oficiales con búsqueda, filtros y comprobación de caducidad en hora de Japón. El catálogo contiene 13 beneficios cuyas condiciones se volvieron a comprobar el 20 de noviembre, incluidos Don Quijote, Bic Camera/Kojima, EDION, Sugi Pharmacy, Satsudora, Hankyu Guest/VIP y Mitsukoshi Isetan
- La actualización de cupones descarga y valida el catálogo público versionado y el estado de comprobación de fuentes bajo demanda, u opcionalmente al abrir la pestaña de cupones, y conserva el catálogo sin conexión si no hay datos válidos más recientes
- Los cupones cercanos usan tiendas registradas en OpenStreetMap. Con consentimiento, las búsquedas envían a Overpass coordenadas redondeadas a unos 100 m. La emisión y el canje reales siguen sujetos a las condiciones del comercio. [Fuentes y política de actualización](docs/coupons.md)

### PAY y calculadoras de tax-free (면세·환율)

- Actualización opcional del tipo de cambio de referencia (desactivada de forma predeterminada), tipo de cambio manual y conversión JPY↔KRW
- Calculadora de descuento secuencial / tax-free / reembolso posterior / comisión / cashback, calculadora de warikan (cuenta dividida) y un optimizador de monedero que minimiza las monedas recibidas
- Nueva guía de tax-free para el método de reembolso a partir del 2026-11-01, orientación de quioscos de aduana y reembolso en efectivo por aeropuerto, métodos de reembolso de las tiendas, y un rastreador de recibos tax-free y del límite aduanero (plazo de 90 días, franquicia de entrada de $800 de Corea)
- El OCR en el dispositivo solo en Android sugiere importes en yenes a partir de etiquetas de precio y recibos; el usuario elige los candidatos de forma explícita
- Guía de comisiones de cajeros automáticos en Japón y de retirada con tarjetas de viaje para Travelog, Travel Wallet y Toss
- Registro de gastos con sumas diarias, totales y por categoría, y conversión a wones

### Herramientas de viaje (여행 일정·막차)

- **Hoy:** hora de Japón, tiempo de JMA (temperatura actual y previsión de 3 días), festivos públicos japoneses, terremotos de JMA de intensidad 3+, cuenta atrás de la siguiente cita y del último tren al aeropuerto
- Notificaciones locales en la aplicación nativa: 30 minutos antes y a la hora de salida del último tren guardado, y 30 minutos / 1 hora / 2 horas antes de un elemento del itinerario. No hay servidor ni token de push; los números de reserva, las notas y las direcciones se omiten en las notificaciones de la pantalla de bloqueo
- Indicaciones, taxis y estado de los trenes; entradas de itinerario y reserva (hasta 200); cuenta atrás de salida y recordatorios de aeropuerto
- Temporizador del último tren al aeropuerto y reloj JST para seis aeropuertos. **Las horas del último tren no se recogen automáticamente**; usted introduce las horas verificadas en el horario oficial. [Diseño y fuentes de las funciones de viaje](docs/travel.md)
- Frases de restaurante, calculadora de otoshi, tarjetas de alergias, generador de preferencias de ramen, calculadora de umbral de rentabilidad de pases de transporte, guías de etiqueta (onsen, santuario, hotel), contactos SOS de emergencia, copia de seguridad JSON y lista de equipaje

**Verificación en `27e2ec8`.** Tras la prueba de campo en Japón, el desarrollador refinó el tratamiento de la actualización de cupones y alineó las versiones de parche de Expo SDK 57. La ejecución del 25 de noviembre superó la comprobación de tipos, las pruebas unitarias, Expo Doctor, la generación de paquetes y el E2E del navegador. Las compilaciones de Android y del simulador de iOS se superaron. La instalación firmada en iPhone y las funciones de hardware individuales aún necesitan pruebas aparte. [Historial de ejecuciones](docs/release-status.md) · [Lista de comprobación del dispositivo](docs/device-validation.md)

**Aún se requiere antes de considerar la versión de iPhone lista para producción:** una compilación de iPhone firmada, comprobaciones de traducción sin conexión bidireccional, pruebas de cámara y micrófono, verificación del entitlement Apple NFC Tag Reading, escaneos reales de Suica/PASMO/ICOCA y pruebas de notificaciones.

## Arquitectura

Las pantallas compartidas de React Native y la lógica de dominio se sitúan detrás de interfaces de proveedor. Los módulos Expo locales en Swift/Kotlin proporcionan traducción ML Kit, OCR, reconocimiento de voz y NFC. Las compilaciones dedicadas de Android almacenan los datos en Room; iOS, Expo Go y la web usan AsyncStorage bajo el mismo contrato JSON v1.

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

El flujo es UI → `translateText` → `TranslationProvider` → adaptador nativo. Los paquetes de frases integrados se tratan en local antes de cualquier llamada al proveedor. Los proveedores reciben solo la frase y el par de idiomas, no el objeto de perfil. No hay un respaldo automático en la nube que envíe el texto de origen sin consentimiento.

## Inicio rápido

Use Node.js 22.13 o posterior (validado con Node 24) y npm.

```sh
npm ci
npm run web          # browser preview
npm start            # Expo development server
npm run android      # Android SDK/JDK environment: native build and run
npm run ios          # macOS + Xcode + CocoaPods: native build and run
```

Los cambios en módulos nativos requieren una recompilación. El despliegue en un dispositivo iOS físico requiere firma de Apple.

### APK de prueba de Android

Descargue el [APK de prueba de Android del 25 de noviembre](https://github.com/homesweetlove/Subject-Japan/releases/download/android-test-45522816079/Subject-Japan-android-test-arm64.apk) desde [GitHub Releases](https://github.com/homesweetlove/Subject-Japan/releases). Está dirigido a dispositivos Android ARM64 y se ejecuta sin servidor de desarrollo ni Expo Go. El nombre de la aplicación instalada es **Subject Japan Test**. El paquete solo de prueba `com.subjectjapan.app.preview` mantiene sus datos separados de la aplicación de producción. El APK usa la firma de prueba de la plantilla de Expo y no es una distribución de Play Store.

Los futuros APK de prueba se pueden generar desde GitHub Actions con **Android test APK → Run workflow**. El flujo de trabajo verifica la inclusión del paquete, la firma y el ID del paquete, y luego publica el APK y el SHA-256 en una versión preliminar de GitHub.

### Modelos de traducción

1. Abra la pantalla de traducción en la aplicación nativa dedicada.
2. Conéctese a Wi-Fi y pulse `Download`. Los modelos de coreano y japonés ocupan cada uno decenas de megabytes.
3. Cuando la aplicación muestre `Offline translation ready`, use la traducción de texto libre.
4. Una vez instalados, los modelos funcionan sin internet. Las frases de viaje integradas no requieren instalar modelos.

Las descargas de modelos se inician solo con un botón explícito y no se permiten por datos móviles. ML Kit puede usar el inglés como idioma intermedio para coreano↔japonés, por lo que la calidad de la traducción tiene límites.

### EAS Build (opcional)

`eas.json` contiene los perfiles development, preview y production. Ejecútelos solo donde estén preparados el vínculo de la cuenta de Expo y la firma.

```sh
npx eas-cli build --platform android --profile preview
npx eas-cli build --platform ios --profile development
```

## Pila tecnológica

| Capa | Elección |
| --- | --- |
| Aplicación | React Native 0.86, Expo SDK 57, React 19, TypeScript |
| Traducción | Traducción en el dispositivo de Google ML Kit mediante `modules/subject-translator` (Swift/Kotlin) |
| Funciones del dispositivo | `modules/subject-travel`: OCR de Android ML Kit / Apple Vision, reconocimiento de voz, NFC |
| Almacenamiento | Android Room (`modules/subject-local-store`), AsyncStorage en iOS, Expo Go y web |
| Códigos | `@zxing/library` para el escaneo de QR y códigos de barras |
| Pruebas | Vitest, Playwright, Expo Doctor |
| CI | GitHub Actions: Quality, Native builds, Android test APK |

| Entorno de ejecución | Soporte |
| --- | --- |
| Compilación dedicada Android/iOS | Traducción de texto general en el dispositivo + todas las funciones locales |
| Expo Go | Paquetes de frases integrados, tallas, cupones, herramientas de último tren, guías (AsyncStorage) |
| Web | Paquetes de frases integrados, tallas, cupones, herramientas de último tren, guías (almacenamiento del navegador) |

El objetivo mínimo de iOS es 16.4. La web y Expo Go no presentan texto arbitrario como traducido cuando esa función no está disponible.

## Estructura del repositorio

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

`android/` e `ios/` se excluyen de Git porque los genera `expo prebuild`. Los cambios nativos deben residir en `modules/` o en plugins de configuración de Expo.

## Validación

```sh
npm run typecheck
npm test
npx expo-doctor
npm run build:bundles             # Android/iOS JS bundles and web output
npx playwright install chromium
npm run test:e2e                  # after build:bundles or build:web
```

`expo export` no sustituye la compilación de Swift/Kotlin. El flujo de trabajo **Native builds** compila un APK de depuración de Android y una aplicación de simulador de iOS. El flujo de trabajo independiente **Android test APK** publica un APK ARM64 independiente firmado para pruebas. La descarga real de modelos, la traducción en modo avión y el comportamiento del dispositivo se comprueban por separado con la [lista de validación del dispositivo](docs/device-validation.md).

## Privacidad y seguridad

Los perfiles, las tallas, el historial, las tarjetas de transporte, los tipos de cambio, los itinerarios, los beneficios, las entradas de último tren y las listas se almacenan solo en el dispositivo. No hay servidor de cuentas, inicio de sesión, publicidad ni SDK de analítica. Las solicitudes del catálogo público de cupones y del estado de las fuentes usan endpoints externos; los perfiles personales y los registros de viaje permanecen en local. La copia de seguridad de Android y la de AsyncStorage en iOS están desactivadas. La capa de almacenamiento no es una bóveda cifrada, así que no la use para contraseñas ni información de pago. Consulte el [diseño de privacidad](docs/privacy.md) y los [avisos de terceros](THIRD_PARTY_NOTICES.md).

## Limitaciones conocidas

- NFC lee solo tarjetas FeliCa físicas. No se admite leer ni pagar con la tarjeta Wallet del mismo teléfono.
- La escritura a mano, el texto vertical y el texto diminuto de los recibos pueden reconocerse de forma incorrecta; el usuario puede editar el texto OCR antes de traducir.
- El reconocimiento de voz requiere Android 12+ con un servicio de reconocimiento en el dispositivo, o iOS `supportsOnDeviceRecognition`. La aplicación no recurre al reconocimiento en servidor.
- Las cuentas atrás del último tren usan horas introducidas manualmente y no reflejan suspensiones ni retrasos en tiempo real.
- Los resultados de pago son cálculos de referencia y no garantizan la autorización de la tienda ni los importes de facturación de la tarjeta.

Más detalle: [orientación de funciones del dispositivo](docs/device-features.md) · [arquitectura](docs/architecture.md)

## Licencia

El código fuente escrito para el proyecto está disponible bajo la [MIT License](LICENSE), copyright © 2026 homesweetlove. Las dependencias, el contenido de terceros y las fuentes oficiales de información conservan sus propios términos; consulte [Third-party notices](THIRD_PARTY_NOTICES.md).
