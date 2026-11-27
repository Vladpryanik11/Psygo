# 06. iOS-приложение с Windows-компьютера: варианты стека и сборки (ноябрь 2026)

Дата проверки источников: 27.11.2026. Каждое утверждение сопровождается ссылкой. Пометки:
**[не проверено]** — первичного источника не нашёл или страница не открылась;
**[противоречиво]** — источники расходятся; **[вывод]** — моё умозаключение из приведённых фактов;
**[реклама]** — источник заинтересован (продаёт услугу).

---

## 0. Главное за минуту

1. **Mac технически не обязателен только для Expo (React Native) и для Flutter/нативного Swift через облачный CI.** Официальные инструкции Flutter, KMP и Capacitor требуют macOS с Xcode ([Flutter](https://docs.flutter.dev/deployment/ios), [KMP](https://kotlinlang.org/docs/multiplatform/quickstart.html), [Capacitor](https://capacitorjs.com/docs/getting-started/environment-setup)). Expo прямо заявляет, что сборка и отправка в стор работают с Windows ([EAS Submit](https://docs.expo.dev/submit/ios/), [dev build](https://docs.expo.dev/develop/development-builds/create-a-build/)).
2. **Платный Apple Developer Program нужен почти во всех сценариях «увидеть на своём iPhone»** — в том числе для Expo Go на iOS начиная с SDK 56 ([Expo: настройка окружения](https://docs.expo.dev/get-started/set-up-your-environment/), [SDK 56](https://expo.dev/changelog/sdk-56)). Без оплаты на iPhone попадает только веб-приложение/PWA.
3. **Самое узкое место для России — не Mac, а оформление и оплата Apple Developer Program.** С 1 апреля 2026 в России отключены оплата со счёта телефона и пополнение баланса Apple Account ([Apple Support](https://support.apple.com/en-in/126891)); на форуме Apple в 2026 году несколько нерешённых тем о том, что регистрация с российского Apple Account не проходит ([тема 850823](https://developer.apple.com/forums/thread/850823), [тема 826747](https://developer.apple.com/forums/thread/826747)).
4. **Встроенные покупки Apple для российских пользователей фактически не работают** (покупка проходит только при остатке на балансе Apple Account) ([Apple Support](https://support.apple.com/en-in/126891), [RevenueCat](https://www.revenuecat.com/blog/growth/russia-app-store-payment-block.md)). Оплату нужно проектировать вне App Store с самого начала.
5. **Актуальный Xcode 27 работает только на Apple silicon** ([форум Apple, цитата из release notes](https://developer.apple.com/forums/thread/829619)); минимальный годный б/у Mac — Mac mini M1 (2020), он поддерживает и macOS 27 ([Apple: совместимость macOS 27](https://support.apple.com/127255)).

---

## 1. Общие факты, от которых зависит всё остальное

### 1.1. Требования Apple к сборкам

- С 28 апреля 2026 в App Store Connect принимаются только сборки, сделанные Xcode 26+ с SDK iOS 26 ([Upcoming requirements](https://developer.apple.com/news/upcoming-requirements/)).
- Актуальные версии: Xcode 27.2 (стабильная) требует macOS Tahoe 26.6; Xcode 26.4–26.6 — macOS Tahoe 26.2; Xcode 26.0–26.3 — macOS Sequoia 15.6 ([Xcode: системные требования](https://developer.apple.com/xcode/system-requirements)).
- Xcode 27 ставится только на Mac с Apple silicon ([форум Apple](https://developer.apple.com/forums/thread/829619)).
- Срок, с которого потребуется Xcode 27, Apple пока не объявила ([Upcoming requirements](https://developer.apple.com/news/upcoming-requirements/)); по прошлым годам это обычно весна следующего года — **[вывод, не проверено]**.

### 1.2. Apple Developer Program

- Бесплатный Apple Account: установка на своё устройство только через Xcode, до 3 устройств, приложения живут 7 дней; TestFlight, App Store и «продвинутые» возможности (включая сертификаты) — только с платным членством ([Apple: сравнение членств](https://developer.apple.com/support/compare-memberships/)).
- Цена: $99/год по данным сторонних источников ([Expo](https://docs.expo.dev/build/setup/)); для российского аккаунта в теме форума указано 8 990 ₽/год ([тема 850823](https://developer.apple.com/forums/thread/850823)).
- **Оплата из России:**
  - Со счёта телефона и пополнением баланса — недоступно с 01.04.2026 ([Apple Support](https://support.apple.com/en-in/126891), [Медиазона](https://zona.media/news/2026/04/01/apple-id)).
  - Баланс Apple Account для оплаты членства не принимается; иностранная Visa в российском Apple Account отклонена; карты «Мир» отклонены — так описывает автор темы, поддержка Apple проблему не решила ([тема 850823](https://developer.apple.com/forums/thread/850823)). Аналогично: кнопка Enroll в приложении Apple Developer недоступна ([тема 826747](https://developer.apple.com/forums/thread/826747)).
  - Статьи о том, что работает оплата иностранной картой (Армения, Киргизия, Турция) или виртуальной долларовой картой, написаны продавцами таких карт — **[реклама, не проверено независимо]** ([vc.ru](https://vc.ru/services/2985790-sposoby-oplaty-apple-developer-program), [dtf](https://dtf.ru/howto/5389529-oplata-apple-developer-program)).
  - Карты Visa, выпущенные в России, за рубежом не работают с 2022 года ([Visa](https://usa.visa.com/about-visa/newsroom/press-releases.releaseId.18871.html)).
- **Риски аккаунта:** в феврале 2025 Apple закрыла россиянам Enterprise-программу; описаны блокировки аккаунтов российских разработчиков с долгими проверками ([iphones.ru, 12.02.2026](https://www.iphones.ru/iNotes/blokirovki-akkauntov-razrabotchikov-iz-rossii-stali-normoy-chto-proishodit-s-app-store)). Тема о регистрации гражданина РФ через американскую LLC осталась без ответа ([тема 813530](https://developer.apple.com/forums/thread/813530)).
- **Итог [вывод]:** официально регистрация не запрещена, но рабочий способ оплаты для нового российского аккаунта на ноябрь 2026 по первичным источникам не подтверждён. Это нужно проверить практически до выбора стека: попробовать оформить членство (Apple Account другой страны + иностранная карта либо помощь человека/юрлица за рубежом).

### 1.3. Оплата внутри приложения (важно для записи к психологу)

- Цифровой контент и подписки должны продаваться через встроенные покупки (п. 3.1.1); услуги «один на один» в реальном времени (пример Apple — репетиторство) можно оплачивать другими способами, а формат «один ко многим» требует встроенных покупок (п. 3.1.3(d)) ([App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)).
  **[вывод]** Индивидуальные видеоконсультации можно продавать через свою платёжную систему; курс, подписка и групповые встречи формально подпадают под встроенные покупки.
- В 2023 году Apple по решению по делу ФАС разрешила в российском App Store ссылки на внешнюю оплату (StoreKit External Purchase Link Entitlement (RU), комиссия 27%) ([Skillbox Media](https://skillbox.ru/media/code/apple-razreshila-razrabotchikam-iz-rossii-prinimat-oplatu-po-vneshnim-ssylkam/), [Код Дурова](https://kod.ru/apple-razreshila-oplatu-vne-app-store-v-rossii)). Гайдлайн 3.1.1(a) по-прежнему упоминает региональные entitlement-ы ([Guidelines](https://developer.apple.com/app-store/review/guidelines/)), но актуальную страницу Apple именно про Россию открыть не удалось (404) — **[действует ли сейчас — не проверено]**.
- Приложения для здоровья проверяются строже (п. 1.4.1); если есть регистрация — обязательно удаление аккаунта в приложении (п. 5.1.1(v)) ([Guidelines](https://developer.apple.com/app-store/review/guidelines/)).
- Для Android в России: RuStore Pay SDK имеет версии для React Native, Flutter и Kotlin ([RuStore Pay SDK](https://www.rustore.ru/help/sdk/pay)). Закон о RuStore для iOS вступил в силу 01.09.2025, но технически на iPhone не реализован ([iphones.ru](https://www.iphones.ru/iNotes/blokirovki-akkauntov-razrabotchikov-iz-rossii-stali-normoy-chto-proishodit-s-app-store)).

### 1.4. Доступность зарубежных сервисов из России

- GitHub не включает Россию в список регионов с ограничениями аккаунтов (ограничены Enterprise Server и Copilot) ([GitHub trade controls](https://docs.github.com/en/site-policy/other-site-policies/github-and-trade-controls)).
- Про Expo, Codemagic, Bitrise, Scaleway, MacStadium первичных подтверждений доступности регистрации из России не нашёл — **[не проверено]**. Платные тарифы у всех требуют зарубежной карты **[вывод из п. 1.2]**; бесплатные тарифы Expo и Codemagic карту не требуют ([Expo: Free не может уйти в перерасход](https://docs.expo.dev/billing/plans/), [Codemagic](https://docs.codemagic.io/billing/pricing/)), Bitrise требует карту для верификации даже на бесплатном ([Bitrise](https://bitrise.io/pricing)).

---

## 2. Вариант 1 — нативный Swift/SwiftUI без своего Mac

### 2.1. CI с macOS-раннерами

| Сервис | Бесплатно | Платно | Замечания |
|---|---|---|---|
| GitHub Actions | Публичные репозитории — бесплатно на стандартных раннерах; приватные: $12/мес включённого объёма (Free), $18 (Pro) ([GitHub billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)) | macOS 3–4 ядра: $0,062/мин ([тарифы](https://docs.github.com/en/billing/reference/actions-runner-pricing)) | $12 ≈ 190 минут macOS в месяц **[мой расчёт]**; без карты после исчерпания — блокировка |
| Codemagic | 500 мин/мес на macOS M2 для личного аккаунта ([Codemagic](https://docs.codemagic.io/billing/pricing/)) | M2 $0,095/мин, M4 $0,114/мин | Умеет сам создавать сертификаты по ключу App Store Connect API и отправлять в TestFlight ([подпись](https://docs.codemagic.io/yaml-code-signing/signing-ios/), [нативный iOS](https://docs.codemagic.io/yaml-quick-start/building-a-native-ios-app/)) |
| Bitrise | Hobby: 500 мин/мес, 1 приватное приложение, лимит 90 мин на сборку, нужна карта ([Bitrise](https://bitrise.io/pricing)) | Starter от $89–99/мес | — |
| Xcode Cloud | 25 часов/мес входит в членство ([Xcode Cloud](https://developer.apple.com/xcode-cloud/)) | 100 ч — $49,99/мес | Для настройки нужен Xcode 15+ с добавленным аккаунтом ([Apple docs](https://developer.apple.com/documentation/xcode/setting-up-your-project-to-use-xcode-cloud.md)) — без Mac не запустить **[вывод]** |

**Реально ли вести разработку только через CI.** Сборка, тесты на симуляторе, подпись и отправка в TestFlight автоматизируются ([Codemagic: тесты](https://docs.codemagic.io/yaml-testing/testing/), [Codemagic: публикация](https://docs.codemagic.io/yaml-quick-start/building-a-native-ios-app/)). Но каждый цикл «правка → результат» занимает минуты и расходует лимит; нет превью SwiftUI и интерактивной отладки. Автор статьи на Хабре (владелец сервиса аренды Mac, **[реклама]**) отмечает, что отладка подписи через CI медленная ([Хабр, 28.07.2026](https://habr.com/ru/articles/1064144/)). **[вывод]** Для ИИ-агента это рабочий, но самый медленный контур: 500 бесплатных минут — это порядка 50–100 прогонов в месяц.

### 2.2. Облачные Mac

| Сервис | Цена | Условия |
|---|---|---|
| Scaleway | Mac mini M1 €0,11/ч (€75/мес), M2 €0,17/ч, M4 €0,22/ч (€149/мес) ([Scaleway](https://www.scaleway.com/en/pricing/apple-silicon/)) | Минимум 24 часа аренды, SSH и VNC, Xcode предустановлен ([FAQ](https://www.scaleway.com/en/docs/apple-silicon/faq/)) |
| MacStadium | M2 8/256 — $109/мес, M4 16/256 — $149/мес ([MacStadium](https://www.macstadium.com/pricing)) | Помесячно |
| AWS EC2 Mac | Цены на странице не указаны | Минимальная аренда хоста 24 часа ([AWS](https://aws.amazon.com/ec2/dedicated-hosts/pricing/)) |
| MacinCloud | Сайт с ценами не открылся — **[не проверено]**; «от ~$30» по Хабру ([Хабр](https://habr.com/ru/articles/1064144/)) | В тарифе Pay-As-You-Go нет прав администратора ([MacinCloud help](https://macincloud.freshdesk.com/support/solutions/articles/8000044698-what-is-macincloud-s-pay-as-you-go-server-plan-)) |
| RunMini | Mac mini M4 16/256 — $109/мес ([RunMini](https://runmini.com/ru/tseny.html)) | Оператор и способы оплаты на сайте не раскрыты — **[не проверено]** |
| Selectel, RentAMac | Упомянуты на Хабре как принимающие рубли ([Хабр](https://habr.com/ru/articles/1064144/)) | Цены и наличие — **[не проверено]** |

**[вывод]** Аренда за €75–149/мес окупает покупку б/у Mac mini за 4–8 месяцев; имеет смысл только как разовая (сутки на Scaleway ≈ €3–5) или временная мера.

### 2.3. Swift на Windows/Linux

- Официальный тулчейн Swift 6.4.3 есть для Windows x64 (WinGet, нужен Visual Studio 2022 с Windows SDK) ([swift.org](https://www.swift.org/install/windows/)). Собирать и тестировать можно логику в Swift-пакетах без UI; SwiftUI/UIKit вне платформ Apple недоступны — **[общеизвестно, на странице не сказано]**.
- xtool — открытый инструмент, собирающий SwiftPM-пакет в iOS-приложение, подписывающий и ставящий его на устройство с Linux и WSL без Xcode; версия 2.0 в бете ([xtool README](https://raw.githubusercontent.com/xtool-org/xtool/HEAD/README.md)). Зрелость и пригодность для App Store — **[не проверено]**.

### 2.4. Итог по варианту

(а) На iPhone: сборка в CI → TestFlight (нужно членство) либо IPA + Sideloadly на Windows с бесплатным Apple ID (7 дней, до 3 приложений) ([Sideloadly FAQ](https://sideloadly.io/faq)) — сторонний инструмент, **[не проверено]**. (б) TestFlight/App Store: CI + членство. Android-версии нет вовсе — код придётся писать второй раз.

---

## 3. Вариант 2 — React Native + Expo

### 3.1. Что работает с Windows без Mac

- **Облачная сборка:** `eas build -p ios` собирает на серверах Expo; для сборки под устройство нужен платный Apple Developer аккаунт, подпись EAS ведёт сам ([dev build](https://docs.expo.dev/develop/development-builds/create-a-build/)).
- **Отправка:** EAS Submit работает на Windows, загружает в TestFlight, в CI — через ключ App Store Connect API ([EAS Submit](https://docs.expo.dev/submit/ios/)).
- **Сборка для симулятора** не требует Apple Developer аккаунта ([simulators](https://docs.expo.dev/build-reference/simulators/)).
- **Expo Simulators (облачный симулятор iOS):** удалённый симулятор на инфраструктуре Expo с превью в браузере; агент может открывать приложение, нажимать, вводить текст, читать дерево доступности и снимать скриншоты; есть официальный навык `eas-simulator` для ИИ-агентов ([Expo Simulators](https://docs.expo.dev/eas/simulators/introduction/)). Статус — ранний доступ по списку ожидания, команды экспериментальные, время сессий тарифицируется ([статья Expo](https://expo.dev/articles/testing-and-previewing/test-ios-app-without-mac)). Цены за минуту не нашёл — **[не проверено]**.
- **Maestro в EAS Workflows:** сквозные тесты на симуляторе iOS на Mac-ах Expo; статус alpha ([пример](https://docs.expo.dev/eas/workflows/examples/e2e-tests/), [статья](https://expo.dev/articles/testing-and-previewing/test-ios-app-without-mac)).

### 3.2. Проверка на своём iPhone

- **Expo Go:** для SDK 56 и 57 версии в App Store нет; на iPhone ставится через TestFlight или `eas go`, и для этого нужно активное платное членство ([SDK 56](https://expo.dev/changelog/sdk-56), [SDK 57](https://expo.dev/changelog/sdk-57), [настройка окружения](https://docs.expo.dev/get-started/set-up-your-environment/)). Expo сам называет Expo Go «песочницей», не годной для продакшена ([там же](https://docs.expo.dev/get-started/set-up-your-environment/)).
- **Development build:** сборка в EAS → установка по QR → включить Developer Mode → `npx expo start` на Windows, правки подхватываются сразу ([dev build](https://docs.expo.dev/develop/development-builds/create-a-build/)). Устройство регистрируется командой `eas device:create`; на новом членстве регистрация может занять 24–72 часа ([статья Expo](https://expo.dev/articles/testing-and-previewing/test-ios-app-without-mac)).
- **На Android** всё бесплатно: Expo Go ставится через Expo CLI на устройство или эмулятор ([SDK 57](https://expo.dev/changelog/sdk-57)).

### 3.3. Цены и лимиты EAS

- Free: 15 сборок iOS и 15 Android в месяц, низкий приоритет очереди, 1 одновременная macOS-сборка, до 60 минут Workflows, обновления для 1 000 активных пользователей, EAS Submit включён ([цены Expo](https://expo.dev/pricing.md)).
- Starter: $19/мес с кредитом $45; сборка iOS — $2 (medium) или $4 (large) ([цены Expo](https://expo.dev/pricing.md)).
- JS-правки можно доставлять обновлениями без новой сборки, что экономит лимит ([usage-based pricing](https://docs.expo.dev/billing/usage-based-pricing/)).

### 3.4. Зрелость

- Стабильная версия — SDK 57 (30.06.2026, React Native 0.86); SDK 58 в бете с 15.09.2026 (RN 0.88 RC, iOS 27) ([SDK 57](https://expo.dev/changelog/sdk-57), [SDK 58 beta](https://expo.dev/changelog/sdk-58-beta)).
- New Architecture включена всегда начиная с SDK 55, отключить нельзя; все пакеты `expo-*` её поддерживают ([New Architecture](https://docs.expo.dev/guides/new-architecture/)).
- SDK 56: минимальная iOS 16.4, минимальный Xcode 26.4 ([SDK 56](https://expo.dev/changelog/sdk-56)). Образ сборки EAS — Xcode 26.6, образ с Xcode 27 «скоро» ([SDK 58 beta](https://expo.dev/changelog/sdk-58-beta)).
- В SDK 56 была регрессия памяти Hermes v1, исправлена в SDK 57 (нужен `expo@57.0.17`+) ([SDK 56](https://expo.dev/changelog/sdk-56), [SDK 57](https://expo.dev/changelog/sdk-57)).

### 3.5. Библиотеки под задачи приложения

| Задача | Библиотека | Замечание |
|---|---|---|
| Аудио | `expo-audio` — воспроизведение, запись, фон, управление с экрана блокировки; есть в Expo Go ([docs](https://docs.expo.dev/versions/latest/sdk/audio/)) | — |
| Видео | `expo-video` — PiP, фон, кэш, DRM; есть в Expo Go ([docs](https://docs.expo.dev/versions/latest/sdk/video/)) | — |
| Локальное хранилище | `expo-sqlite` (обновлялась в SDK 56 и 58) ([SDK 56](https://expo.dev/changelog/sdk-56)) | Дневники и прогресс — офлайн |
| Чат | Stream Chat (`stream-chat-expo`): Expo SDK 53+, New Architecture, офлайн через op-sqlite; нужен dev build ([Stream](https://getstream.io/chat/docs/sdk/react-native/)) | Платный зарубежный сервис; доступность из РФ **[не проверено]** |
| Видеозвонки | LiveKit: `@livekit/react-native` + Expo-плагин; в Expo Go не работает, нужен dev build ([LiveKit](https://docs.livekit.io/transport/sdk-platforms/expo/)) | LiveKit — открытый сервер, можно разместить у себя **[общеизвестно]** |
| Уведомления | `expo-notifications`: локальные работают в Expo Go, push на Android — только в dev build ([docs](https://docs.expo.dev/versions/latest/sdk/notifications/)) | Push на iOS требует членства ([Apple](https://developer.apple.com/support/compare-memberships/)) |
| Подписки | RevenueCat `react-native-purchases` (нужен dev build) ([Expo blog](https://expo.dev/blog/how-to-build-seamless-subscriptions-with-expo-and-revenuecat)); `react-native-iap` v14 с New Architecture ([OpenIAP](https://opencollective.com/openiap/updates/react-native-iap-v14-0-0-reborn-with-new-architecture-support)) | Для РФ важнее RuStore Pay SDK для React Native ([RuStore](https://www.rustore.ru/help/sdk/pay)) и своя веб-оплата |

### 3.6. Итог

(а) На iPhone: dev build через EAS + членство; без членства — только Android, веб и облачный симулятор. (б) TestFlight/App Store: `eas build` + `eas submit`, полностью с Windows. Один код на iOS, Android и веб.

---

## 4. Вариант 3 — Flutter

- Официальная инструкция по выпуску iOS требует macOS и Xcode ([Flutter deployment](https://docs.flutter.dev/deployment/ios)). Актуальная стабильная версия — 3.50 ([release notes](https://docs.flutter.dev/release/release-notes)).
- Без Mac — через Codemagic: сборка на его Mac-ах, `flutter test`, подпись по ключу API, отправка в TestFlight ([Codemagic: Flutter](https://docs.codemagic.io/yaml-quick-start/building-a-flutter-app/)); интеграционные тесты на симуляторе iOS ([тесты](https://docs.codemagic.io/yaml-testing/testing/)); Maestro — через загрузку в Maestro Cloud ([интеграция](https://docs.codemagic.io/integrations/maestro-integration/)). Лимит — те же 500 бесплатных минут ([цены](https://docs.codemagic.io/billing/pricing/)).
- **Главное отличие от Expo [вывод]:** у Flutter нет официального способа запускать отладочную сборку на iPhone с Windows с мгновенным обновлением кода; каждая проверка на iPhone — полная сборка в CI и установка через TestFlight. На Windows при этом полноценно работают Android-эмулятор, веб и Windows-десктоп, а виджет-тесты и golden-тесты (сравнение скриншотов) идут локально без устройства — это удобно агенту.
- Зависимости: с Flutter 3.44 по умолчанию Swift Package Manager; реестр CocoaPods становится только для чтения 2 декабря 2026 — плагины без поддержки SwiftPM станут риском ([Flutter SwiftPM](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers)).
- Библиотеки: `livekit_client` 2.13.2 (октябрь 2026, официальный издатель, iOS/Android/Web/десктоп) ([pub.dev](https://pub.dev/packages/livekit_client)); RuStore Pay SDK для Flutter ([RuStore](https://www.rustore.ru/help/sdk/pay)). Типовые пакеты для аудио, видео, SQLite, push и покупок (`just_audio`, `video_player`, `drift`, `firebase_messaging`, `in_app_purchase`) существуют, но их актуальные версии я не проверял — **[не проверено]**.

(а) На iPhone: только TestFlight/ad hoc из CI + членство. (б) Стор: Codemagic + членство.

---

## 5. Вариант 4 — Kotlin Multiplatform / Compose Multiplatform

- KMP и Compose Multiplatform для iOS имеют статус Stable ([поддерживаемые платформы](https://kotlinlang.org/docs/multiplatform/supported-platforms.html)); идёт Compose Multiplatform 1.13 (пред-релиз, ноябрь 2026) ([что нового](https://kotlinlang.org/docs/multiplatform/whats-new-compose-113.html)).
- Для iOS-приложений нужен Mac с Xcode ([quickstart](https://kotlinlang.org/docs/multiplatform/quickstart.html)). Без Mac можно скомпилировать только klib-артефакты; финальные бинарники, тесты для Apple-целей, cinterop и CocoaPods требуют Mac ([публикация библиотек](https://kotlinlang.org/docs/multiplatform/multiplatform-publish-lib-setup.html)).
- **[вывод]** Без Mac возможен только через CI, при этом готовых облачных сервисов уровня EAS нет, а экосистема библиотек (чат, видеозвонки, подписки) для iOS-стороны у́же. Для ситуации «Windows + ИИ-агент» — худший из кросс-платформенных вариантов.

---

## 6. Вариант 5 — PWA или оболочка Capacitor

**PWA на iOS** (по сводке Максимилиано Фиртмана, обновлена 13.10.2026) ([firt.dev](https://firt.dev/notes/pwa-ios/)):
- Работает: установка на экран «Домой», Web Push (с iOS 16.4, только для установленного приложения), IndexedDB/Cache Storage, Media Session, запись звука, Payment Request.
- Не работает: фоновая синхронизация и фоновая загрузка, запрос на установку (пользователь ставит вручную через меню Safari).
- Mac, Apple Developer аккаунт и комиссия Apple не нужны; в App Store PWA не публикуется **[общеизвестно]**.
- WebRTC-звонки в браузере iOS возможны **[не проверено по первичному источнику]**.

**Capacitor 8:** для локальной сборки iOS нужен Mac и Xcode 26+; зависимости через SwiftPM; для сборки без Mac документация называет Ionic Appflow ([Capacitor](https://capacitorjs.com/docs/getting-started/environment-setup)); собрать можно и в обычном CI **[вывод]**. Статус и цены Appflow не проверял — **[не проверено]**.

**App Store:** приложение должно быть больше, чем «переупакованный сайт» (п. 4.2) ([Guidelines](https://developer.apple.com/app-store/review/guidelines/)). **[вывод]** Оболочка с офлайн-дневниками, уведомлениями и плеером пройти может, но риск отказа выше, чем у нативного UI.

(а) На iPhone: PWA — сразу и бесплатно по ссылке; Capacitor — как у Flutter. (б) Стор: только Capacitor + CI + членство.

---

## 7. Сравнительная таблица

| Критерий | Swift + CI | Expo (React Native) | Flutter + Codemagic | KMP/Compose | PWA / Capacitor |
|---|---|---|---|---|---|
| Mac обязателен | Нет (CI) или аренда | Нет — официально ([Expo](https://docs.expo.dev/submit/ios/)) | По документации да; обход через CI ([Flutter](https://docs.flutter.dev/deployment/ios)) | Да ([KMP](https://kotlinlang.org/docs/multiplatform/quickstart.html)) | PWA — нет; Capacitor — да/CI |
| Увидеть на своём iPhone | TestFlight из CI | Dev build + живое обновление с Windows | TestFlight из CI | TestFlight из CI | PWA — ссылка в Safari |
| Нужен ли $99 для iPhone | Да | Да (и для Expo Go) | Да | Да | PWA — нет |
| Бесплатный облачный лимит | 500 мин Codemagic / ~190 мин GitHub | 15 сборок iOS в месяц | 500 мин Codemagic | то же, что CI | — |
| Цикл правка → результат на iOS | Минуты (CI) | Секунды (JS), 10–20 мин при изменении нативной части **[оценка]** | Минуты (CI) | Минуты (CI) | Секунды |
| Android + RuStore | Нет | Да | Да | Да | Да (PWA/Capacitor) |
| Проверка агентом на Windows | Только логика в Swift-пакетах | Jest, веб-версия, Android-эмулятор, облачный симулятор iOS | Виджет- и golden-тесты, Android-эмулятор | Тесты общей логики на JVM | Playwright со скриншотами |
| Видеозвонки, чат, подписки | Нативные SDK | LiveKit, Stream, RevenueCat — через dev build | LiveKit и др. | Экосистема у́же | WebRTC в браузере |
| Риск отказа App Store | Низкий | Низкий | Низкий | Низкий | PWA не публикуется; оболочка — п. 4.2 |
| Зрелость | Высокая | Высокая (New Architecture обязательна) | Высокая | Stable, но моложе | Высокая, с ограничениями iOS |

---

## 8. Как ИИ-агент проверяет результат

| Стек | Локально на Windows | В облаке |
|---|---|---|
| Expo | Модульные тесты, запуск веб-версии и скриншоты браузером, Android-эмулятор | Сборка для симулятора без Apple-аккаунта ([docs](https://docs.expo.dev/build-reference/simulators/)); Expo Simulators — нажатия, дерево доступности, скриншоты ([docs](https://docs.expo.dev/eas/simulators/introduction/)); Maestro-сценарии ([docs](https://docs.expo.dev/eas/simulators/works-with/maestro.md)) |
| Flutter | `flutter test`, golden-скриншоты, Android-эмулятор | Интеграционные тесты на симуляторе в Codemagic ([docs](https://docs.codemagic.io/yaml-testing/testing/)) |
| Swift | `swift test` для пакетов без UI ([swift.org](https://www.swift.org/install/windows/)) | `xcodebuild test`, отчёты и артефакты в CI ([Codemagic](https://docs.codemagic.io/yaml-testing/testing/)) |
| PWA | Playwright/браузер | Не требуется |

**[вывод]** Самый быстрый контур — когда 90% проверок идут локально (веб или Android), а iOS-симулятор в облаке используется как контрольная точка. С собственным Mac агент получает локальный симулятор iOS и скриншоты без лимитов — это главный аргумент в пользу покупки Mac.

---

## 9. Дешёвый Mac

- **Нижняя граница — Apple silicon.** Xcode 27 не ставится на Intel ([форум Apple](https://developer.apple.com/forums/thread/829619)). macOS Tahoe 26 и macOS 27 поддерживают Mac mini начиная с M1 (2020); Intel Mac mini 2018 остался на macOS Sequoia 15 ([EveryMac](https://everymac.com/mac-answers/macos-26-tahoe-faq/macos-tahoe-macos-26-compatbility-list-system-requirements.html), [Apple: macOS 27](https://support.apple.com/127255)).
- Intel Mac на Sequoia 15.6 формально тянет только Xcode 26.0–26.3 ([Xcode requirements](https://developer.apple.com/xcode/system-requirements)); Expo SDK 56+ уже требует Xcode 26.4 ([SDK 56](https://expo.dev/changelog/sdk-56)). **[вывод]** Intel Mac покупать нельзя.
- **Подходящие модели:** Mac mini M1 (2020), M2 / M2 Pro (2023), M4 (2024); MacBook Air M1 (2020) и новее ([Apple](https://support.apple.com/127255)).
- **Цены в России:** б/у Mac mini M1 — от ~30 тыс. ₽, новый Mac mini M4 — от ~64 тыс. ₽ по Хабру (июль 2026, автор заинтересован) ([Хабр](https://habr.com/ru/articles/1064144/)); новый Mac mini M4 16/256 — 55,8 тыс. ₽, MacBook Air M1 8/256 — 58,9 тыс. ₽ (февраль 2026) ([Палач](https://click-or-die.ru/2026/02/macbook-pro-kruto-podeshevel-aktualnyj-macbook-air-stoit-okolo-100-tysyach-rublej-vot-czeny-na-vse-kompyutery-apple-v-rossii/)). Текущие цены на ноябрь 2026 — **[не проверено]**.
- MacBook Neo (A18 Pro, 8 ГБ) стоит от $599 в США и поддерживает macOS 27 ([MacRumors](https://www.macrumors.com/2026/03/04/apple-announces-low-cost-macbook-neo-with-a18-pro-chip/), [Apple](https://support.apple.com/127255)); 8 ГБ памяти для Xcode с симулятором — мало **[вывод]**.
- **[вывод]** Оптимум — Mac mini M4 16/256 (новый, ~56–64 тыс. ₽) либо б/у M1/M2 с 16 ГБ. Версии с 8 ГБ годятся только как сборочная машина.

---

## 10. Рекомендация

**Основной путь: React Native + Expo, разработка на Windows.**

1. Этап 1 (бесплатно): агент пишет приложение и проверяет его локально — тесты, веб-версия, Android-эмулятор. Контрольные сборки для симулятора iOS — в бесплатном лимите EAS (15 в месяц).
2. Параллельно, не откладывая: практическая проверка, удаётся ли оформить и оплатить Apple Developer Program (это единственный непредсказуемый шаг — см. п. 1.2).
3. Этап 2 ($99/год): dev build на свой iPhone, TestFlight через EAS Submit.
4. Этап 3: когда пойдут видеозвонки, чат и нативные модули — купить Mac mini M4 (или б/у M1/M2 с 16 ГБ), чтобы агент получил локальный симулятор и быструю диагностику.
5. Оплата: индивидуальные консультации — своя платёжная система (п. 3.1.3(d)); Android — RuStore Pay SDK; для курса и групп — веб-оплата вне приложения, с учётом правил 3.1.1.

**Почему не остальные:** Swift — нет Android и самый медленный контур без Mac; Flutter — сопоставим по качеству, но без Mac нет живой отладки на iPhone; KMP — требует Mac; PWA — хороший запасной вариант, если Apple-аккаунт оформить не удастся (iPhone-пользователи получают приложение по ссылке, оплата без Apple), но без App Store и с ограничениями фона.

**Что осталось непроверенным и требует практической проверки:** рабочий способ оплаты членства Apple из России; доступность регистрации в Expo/Codemagic с российского IP; тарифы и доступность Expo Simulators; актуальность российского entitlement на внешние ссылки оплаты.
