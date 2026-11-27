# 04. Технический стек и архитектура iOS-приложения психологических практик

Дата исследования: 27 ноября 2026. Все версии и требования проверены по первичным источникам в этой сессии; там, где источник вторичный или проверить не удалось, стоит пометка **[не проверено]** или **[вторичный источник]**.

---

## 0. Короткий вывод

| Решение | Рекомендация |
|---|---|
| Инструменты | Xcode 27.2 (Swift 6.4, iOS 27.2 SDK) на Mac с Apple silicon и macOS Tahoe 26.6+ |
| Минимальная iOS | iOS 26.0; возможности iOS 27 — через `#available` |
| UI | SwiftUI, жизненный цикл `App`, стандартные компоненты (Liquid Glass достаётся автоматически) |
| Состояние | MV с `@Observable`, без TCA |
| Хранение | SwiftData локально, `cloudKitDatabase: .none`, за протоколами репозиториев |
| Модульность | Локальные Swift-пакеты: чистое ядро (движок шагов) + модули подходов (КПТ, гештальт) + фичи |
| Практики | Описываются данными (JSON + схема), рендерятся общим движком шагов |
| Тесты | Swift Testing для логики, XCTest только для UI-тестов |
| ИИ | Сейчас не делать; заложить протокол `CompanionEngine` и слой безопасности. Встроенная модель Apple русский не поддерживает |
| Синхронизация | Не CloudKit; позже собственный сервер в РФ. Сейчас — UUID, `updatedAt`, «надгробия» в моделях |
| Видео | Позже: LiveKit, самостоятельный хостинг в РФ |
| Сборка агентом | Логика — `swift test` на Linux; всё остальное — только Mac (xcodebuild, XcodeBuildMCP, `xcrun mcpbridge`) |

---

## 1. Состояние платформы на ноябрь 2026

### 1.1. Версии

- Последние релизы: iOS 27.2.1 (9 ноября), Xcode 27.2 (29 октября), в бете — iOS 27.3 beta 2 и Xcode 27.3 beta 2. Источник: [Apple Developer Releases](https://developer.apple.com/news/releases/).
- Xcode 27 содержит Swift 6.4 и SDK iOS 27, отлаживает на устройствах с iOS 17+, требует macOS Tahoe 26.6+. Источник: [Xcode 27 Release Notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes).
- Xcode 27 ставится и работает только на Mac с Apple silicon. Источник: тот же документ, раздел Intel Deprecation.
- Диапазон deployment target для Xcode 27.x — iOS 15–27; режимы языка Swift 6, 5, 4.2, 4. Источник: [Xcode Support](https://developer.apple.com/support/xcode/).
- Swift 6.4 вышел 15 сентября 2026. Источник: [Swift 6.4 Released](https://www.swift.org/blog/swift-6.4-released/).

### 1.2. Требования App Store

- С 28 апреля 2026 загрузки в App Store Connect должны быть собраны Xcode 26+ с SDK iOS 26. С 9 сентября 2026 приложения должны иметь target не ниже iOS 13. Источник: [Upcoming Requirements](https://developer.apple.com/news/upcoming-requirements/).
- Дата, когда обязательным станет SDK iOS 27, не объявлена; инженер Apple DTS прямо отказался её называть. Источник: [форум Apple, тред 839939](https://developer.apple.com/forums/thread/839939). Ожидание «апрель 2027» — экстраполяция, а не факт.
- При сборке с SDK iOS 27 ключ `UIDesignRequiresCompatibility` (отказ от Liquid Glass) игнорируется, а приложения без UIScene-жизненного цикла не запускаются. Источник: [форум Apple, тред 832543](https://developer.apple.com/forums/thread/832543), ответ инженера DTS. Для нового приложения на SwiftUI `App` это не проблема, но означает: «старый» дизайн не вариант.

### 1.3. Минимальная версия iOS — рекомендация iOS 26

- На 7 июня 2026 iOS 26 стояла на 79% всех iPhone и на 86% выпущенных за последние 4 года. Источник: [App Store usage](https://developer.apple.com/support/app-store/). Данных по доле iOS 27 Apple ещё не публиковала.
- iOS 27 поддерживает iPhone 11 и новее **[вторичный источник: [AppleInsider](https://appleinsider.com/articles/26/06/08/ios-27-keeps-iphone-11-and-newer-compatibility)]**.
- Аргументы за iOS 26: один дизайн-язык (Liquid Glass появился в iOS 26, см. [SwiftUI updates, June 2025](https://developer.apple.com/documentation/updates/swiftui)), Foundation Models доступен с iOS 26, нет старых пользователей.
- Что теряем, выбрав 26, а не 27: `PrivateCloudComputeLanguageModel`, Core AI, новые API SwiftData (см. ниже) — всё это закрывается `#available(iOS 27, *)`.
- Альтернатива — iOS 18 (есть `HKStateOfMind`, `#Index`/`#Unique` в SwiftData). Цена: два визуальных языка и двойное тестирование. Имеет смысл, только если аудитория в РФ заметно сидит на старых версиях; данных об этом у меня нет **[не проверено]**.

### 1.4. SwiftUI (iOS 27)

Источник: [SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui), [WWDC26 SwiftUI guide](https://developer.apple.com/wwdc26/guides/swiftui/).

- `@State` стал макросом: объект класса создаётся один раз за жизнь view (при сборке в Xcode 27).
- `ContentBuilder` заменяет разрозненные билдеры; заявлено ускорение сборки.
- Перетаскивание для переупорядочивания в любых контейнерах: `reorderable()`, `reorderContainer(for:isEnabled:move:)`.
- Свайп-действия вне `List`: `swipeActionsContainer()`.
- `alert` и `confirmationDialog` с привязкой к опциональному элементу или ошибке.
- Тулбары: `visibilityPriority`, `ToolbarOverflowMenu`, `topBarPinnedTrailing`, `toolbarMinimizationBehavior`.
- `AsyncImage` с HTTP-кэшем по умолчанию.
- Сентябрь 2026: `ArrangementView`, зарезервированные области и шарнир — под складной iPhone Duo.

### 1.5. SwiftData (iOS 27)

Источник: [SwiftData updates](https://developer.apple.com/documentation/updates/swiftdata).

- Секционирование результатов запроса (`sectionBy`).
- Хранение произвольных `Codable`-типов через опцию атрибута `codable`.
- `ResultsObserver` — живые обновления по критериям выборки вне view.
- `HistoryObserver` — наблюдение за удалёнными изменениями.
- Ранее: наследование моделей (2025); `#Index`, `#Unique`, история изменений, пользовательские хранилища `DataStore` (2024).

### 1.6. Liquid Glass

- В iOS 27 материал доработан на читаемость, пользователь получил ползунок прозрачности, приложения на Liquid Glass получают улучшения без пересборки **[вторичный источник: [MacRumors](https://www.macrumors.com/2026/06/10/how-liquid-glass-is-changing-in-ios-27/)]**.
- Страница Apple по iOS 27 говорит об обновлённых материалах, типографике и панелях вкладок/навигации. Источник: [What's new in iOS 27](https://developer.apple.com/ios/whats-new/).
- Практический вывод: использовать стандартные `TabView`, `NavigationStack`, тулбары и листы; собственные стеклянные поверхности (`glassEffect`) — минимально. Обязательно проверять экраны с настройками «Понижение прозрачности» и «Увеличение контраста».

### 1.7. Конкурентность

- Swift 6.2 ввёл «доступную конкурентность»: изоляция на главном акторе по умолчанию (флаг `-default-isolation MainActor`), async-функции исполняются в контексте вызывающего, `@concurrent` для явного ухода в пул. Источник: [Swift 6.2 Released](https://www.swift.org/blog/swift-6.2-released/).
- Swift 6.4 добавил async в `defer`, `withTaskCancellationShield`, непрерывные уведомления об изменениях `@Observable`-типов (SE-0506), атрибут `@diagnose`. Источник: [Swift 6.4 Released](https://www.swift.org/blog/swift-6.4-released/).
- Рекомендация: режим языка Swift 6 во всех пакетах. UI-пакеты — изоляция MainActor по умолчанию. Пакеты ядра — без изоляции по умолчанию, только `Sendable`-значения. Точный синтаксис настройки в `Package.swift` в этой сессии не сверял **[не проверено]**.

### 1.8. Swift Testing

- 6.2: exit-тесты, вложения, «сырые» идентификаторы как имена тестов. Источник: [Swift 6.2 Released](https://www.swift.org/blog/swift-6.2-released/).
- 6.4: совместимость с XCTest в обе стороны (`XCTAssert` внутри Swift Testing и `#expect` внутри XCTest), повтор отдельных тестов в `swift test`. Источник: [Swift 6.4 Released](https://www.swift.org/blog/swift-6.4-released/).
- Xcode 27: `swift test --maximum-repetitions/--repeat-until`, `XCUIVoiceOverService` для проверки VoiceOver в UI-тестах, шаблон launch-тестов по всем сочетаниям ориентации, локализации и оформления. Источник: [Xcode 27 Release Notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes).

---

## 2. ИИ: на устройстве и в облаке

### 2.1. Foundation Models framework

Источники: [WWDC26, сессия 241](https://developer.apple.com/videos/play/wwdc2026/241), [страница фреймворка](https://developer.apple.com/foundation-models-framework/), [What's new in iOS 27](https://developer.apple.com/ios/whats-new/).

- В iOS 27 встроенная модель переписана; появились изображения в запросе, системные инструменты (OCR, штрихкоды, поиск по Spotlight для локального RAG), `DynamicProfile` (смена инструкций, инструментов и модели внутри одной сессии), фреймворк Evaluations.
- Появился протокол `LanguageModel`: одна и та же `LanguageModelSession` работает со встроенной моделью, с моделью на Private Cloud Compute, с локальной открытой моделью и с облачными провайдерами.
- Готовые пакеты: [ClaudeForFoundationModels](https://github.com/anthropics/ClaudeForFoundationModels) (Anthropic), Gemini в firebase-ios-sdk, [coreai-models](https://github.com/apple/coreai-models), [mlx-swift-lm](https://github.com/ml-explore/mlx-swift-lm), а также [foundation-models-utilities](https://github.com/apple/foundation-models-utilities) с клиентом, совместимым с Chat Completions.
- Размер контекста встроенной модели: в документации указано 4K, в коде из сессии 241 — 8192. Расхождение в источниках Apple; надёжно — спрашивать `contextSize` в рантайме. Источники: [документ о PCC](https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute), [сессия 241](https://developer.apple.com/videos/play/wwdc2026/241).

### 2.2. Русский язык — не поддерживается

- Встроенная модель понимает только языки, поддерживаемые Apple Intelligence. Источник: [Supporting languages and locales](https://developer.apple.com/documentation/foundationmodels/supporting-languages-and-locales-with-foundation-models).
- В списке языков Apple Intelligence русского нет: английский, датский, нидерландский, французский, немецкий, итальянский, норвежский, португальский, испанский, шведский, турецкий, вьетнамский, китайский, японский, корейский. Источник: [How to get Apple Intelligence](https://support.apple.com/en-us/121115).
- Язык устройства и язык Siri должны совпадать и быть из этого списка. Источник: там же.
- На неподдерживаемом языке сессия бросает `LanguageModelError.unsupportedLanguageOrLocale`; перед вызовом нужно проверять `supportsLocale()`. Источник: [Supporting languages and locales](https://developer.apple.com/documentation/foundationmodels/supporting-languages-and-locales-with-foundation-models).
- Критично для mental health: защитные фильтры Apple работают только для поддерживаемых языков; короткая фраза на другом языке может пройти мимо и детектора языка, и фильтров. Источник: там же.
- Региональных запретов, кроме материкового Китая, страница поддержки не называет. Источник: [How to get Apple Intelligence](https://support.apple.com/en-us/121115). То есть в России преграда — язык, а не регион.
- Устройства: iPhone 15 Pro и новее, iPhone 16 и новее. Источник: там же.

**Вывод:** для русской версии встроенная модель Apple непригодна. Для будущей английской версии она — естественный первый вариант (офлайн, бесплатно, приватно).

### 2.3. Private Cloud Compute (PCC)

- `PrivateCloudComputeLanguageModel`: контекст 32K, уровни рассуждения, без ключей и аккаунтов, запросы не хранятся; доступно с iOS 27. Источник: [Adding server-side intelligence with PCC](https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute).
- Условия: участие в Small Business Program, меньше 2 млн первых загрузок, управляемый entitlement по заявке; для пользователя — дневной лимит, расширяемый подпиской iCloud+. Источник: [Accessing Private Cloud Compute](https://developer.apple.com/private-cloud-compute/).
- Доступность совпадает с доступностью Apple Intelligence. Источник: там же. Значит, русскоязычным пользователям PCC тоже фактически недоступен.
- Политики фильтров PCC разработчик настраивать не может. Источник: [Improving the safety of generative model output](https://developer.apple.com/documentation/foundationmodels/improving-the-safety-of-generative-model-output).

### 2.4. Локальные открытые модели

- Core AI — новый системный фреймворк для запуска собственных моделей на Apple silicon. Источник: [What's new in iOS 27](https://developer.apple.com/ios/whats-new/).
- `CoreAILanguageModel` из пакета `coreai-models` загружает экспортированную модель (`.aimodel` + токенизатор) в обычную `LanguageModelSession`; нужны iOS 27 и Xcode 27. Apple советует начинать с модели около 0,6 млрд параметров. Источник: [Running a Core AI model in a Foundation Models session](https://developer.apple.com/documentation/foundationmodels/running-a-core-ai-model-in-a-foundation-models-session).
- `MLXLanguageModel` в сессии 241 описан как вариант для GPU на Mac. Источник: [сессия 241](https://developer.apple.com/videos/play/wwdc2026/241).
- llama.cpp на iOS в этой сессии не проверял **[не проверено]**.
- Моя оценка, не факт из источника: модель такого размера не даст качества, приемлемого для поддерживающего разговора на русском, и у неё нет фильтров безопасности Apple. Какие модели реестра умеют русский, нужно проверять отдельно.

### 2.5. Облачные API из России

- Anthropic: России и Беларуси нет в списке поддерживаемых стран; всё, чего нет в списке, не поддерживается. Источник: [Supported countries](https://www.anthropic.com/supported-countries).
- OpenAI: России нет в списке; доступ или предоставление доступа вне списка грозит блокировкой аккаунта. Источник: [Supported countries](https://developers.openai.com/api/docs/supported-countries).
- Пакет Claude для Foundation Models предлагает три способа авторизации: App Attest (без бэкенда и без ключа в приложении), собственный прокси, ключ в коде только для симулятора. Источник: [ClaudeForFoundationModels](https://github.com/anthropics/ClaudeForFoundationModels).
- Правило App Store 5.1.2: передачу данных третьим лицам, включая сторонний ИИ, нужно явно раскрыть и получить разрешение. Источник: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Российские модели (YandexGPT, GigaChat): Yandex Cloud заявляет, что клиент-оператор поручает ему обработку персональных данных без отдельного договора. Источник: [Yandex Cloud, 152-ФЗ](https://yandex.cloud/ru/docs/troubleshooting/legal/how-to/fl-152). Условия хранения запросов к моделям, качество и цены не проверял **[не проверено]**.

**Вывод:** зарубежные API для сервиса с пользователями в РФ — это одновременно нарушение условий провайдера, трансграничная передача чувствительных данных и риск блокировки. Реалистичные варианты для русской версии: российский облачный LLM через собственный сервер-посредник либо отложить собеседника до английской версии.

### 2.6. Ограждения безопасности для ИИ-собеседника

Требования Apple. Источник: [Improving the safety of generative model output](https://developer.apple.com/documentation/foundationmodels/improving-the-safety-of-generative-model-output).

- Встроенных слоёв недостаточно: нужны собственные слои под контекст приложения.
- Инструкции имеют приоритет над запросом; пользовательский текст в инструкции не подставлять (защита от инъекций).
- Свой список запрещённых терминов, проверяемый на входе и выходе; его можно обновлять с сервера без релиза.
- Где возможно — закрытый выбор вместо свободного ввода и перечисления вместо свободного вывода.
- Таблица рисков по каждой ИИ-функции, набор враждебных тестов, повторный прогон при каждом обновлении модели, фреймворк Evaluations.
- Канал жалоб на вредный ответ.

Рекомендации APA (ноябрь 2025). Источник: [APA health advisory](https://apa.org/topics/artificial-intelligence-machine-learning/health-advisory-chatbots-wellness-apps).

- Постоянная и заметная пометка, что это ИИ, а не человек и не замена специалисту; ИИ не выдаёт себя за лицензированного профессионала.
- Обнаружение кризиса и протестированный путь эскалации к живой помощи.
- Против зависимости: напоминания о перерывах, ограниченная память, меньше «человечности», никакого отговаривания от реальных отношений.
- Против угодливости: не поддакивать, не подкреплять бредовые идеи.
- Приватность: самые защитные настройки по умолчанию, понятное удаление данных.
- Независимый аудит и регулярный человеческий разбор выборки диалогов.

Правила App Store. Источник: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).

- 1.4.1: медицинские приложения проверяют строже; нужно напоминать о консультации с врачом.
- 4.7: чат-боты упомянуты явно, ответственность за них несёт разработчик.

Что из этого следует для архитектуры: слой `SafetyPipeline` (детектор кризиса до и после модели, список запрещённого, жёсткий сценарий «кризис → экран помощи с телефонами») должен жить отдельно от провайдера модели и работать офлайн. Экран кризисной помощи полезен уже в первой версии, без всякого ИИ.

---

## 3. Системные интеграции

### 3.1. HealthKit

- `HKStateOfMind` (iOS 18+): вид (сиюминутная эмоция или настроение за день), валентность, метки, ассоциации. Источник: [HKStateOfMind](https://developer.apple.com/documentation/healthkit/hkstateofmind).
- С 2024 года в HealthKit есть типы для оценённых опросников PHQ-9 и GAD-7 (`HKPHQ9Assessment`, `HKGAD7Assessment`). Источник: [HealthKit updates](https://developer.apple.com/documentation/updates/healthkit).
- Минуты осознанности (`mindfulSession`) — давний категорийный тип; в этой сессии отдельно не сверял **[не проверено]**.
- Правило 5.1.3: данные здоровья нельзя использовать для рекламы и передавать третьим лицам для этих целей, нельзя писать в HealthKit ложные данные, личную медицинскую информацию нельзя хранить в iCloud. Источник: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Рекомендация: HealthKit — необязательный экспорт (дневник настроения → State of Mind, дыхательные практики → минуты осознанности, результаты GAD-7/PHQ-9), включаемый пользователем. Собственное хранилище остаётся источником истины. Лицензионные условия самих опросников не проверял **[не проверено]**.

### 3.2. App Intents, Siri, Shortcuts

Источник: [WWDC26 Apple Intelligence guide](https://developer.apple.com/wwdc26/guides/apple-intelligence/).

- iOS 27: схемы сущностей и намерений (контент попадает в семантический индекс Spotlight, действия доступны Siri без заранее заданных фраз), View Annotations API, фреймворк `AppIntentsTesting` для проверки без UI-автоматизации.
- Siri AI пока работает на шести языках без русского. Источник: [Apple Intelligence](https://www.apple.com/apple-intelligence/).
- Рекомендация: в первой версии — 3–4 намерения («начать практику», «записать настроение», «открыть дневник»). Они же обслуживают виджеты и Shortcuts, а Shortcuts работают независимо от языка Siri AI. Намерения должны вызывать сервисы ядра, а не код экранов.

### 3.3. Виджеты, Live Activities, уведомления, Apple Watch

- WidgetKit в iOS 27: настройка виджетов через App Intents и динамическое оформление. Источник: [What's new in iOS 27](https://developer.apple.com/ios/whats-new/).
- Агент в Xcode 27 умеет рендерить превью виджетов по таймлайну и состояния Live Activities. Источник: [Xcode 27 Release Notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes).
- Foundation Models пришёл на watchOS 27 только через PCC. Источник: [сессия 241](https://developer.apple.com/videos/play/wwdc2026/241).
- Рекомендации (инженерное суждение): виджет «настроение сегодня / серия дней»; Live Activity для практик с таймером (дыхание, экспозиция); локальные уведомления-напоминания без сервера. Текст уведомлений и виджетов на экране блокировки не должен раскрывать содержание — это приватные данные. Apple Watch отложить, но ядро держать без зависимости от UIKit, чтобы оно собиралось под watchOS.

### 3.4. Защита данных

- Четыре класса Data Protection; по умолчанию файл доступен после первой разблокировки. Для личных данных Apple рекомендует класс «complete» (доступ только при разблокированном устройстве). Источник: [Encrypting Your App's Files](https://developer.apple.com/documentation/uikit/encrypting-your-app-s-files).
- Следствие: с классом «complete» фоновые задачи, виджеты и намерения на заблокированном устройстве не прочтут базу. Решение: основная база — «complete»; для виджета — отдельный маленький файл со сводкой без чувствительного текста и с более мягким классом.
- Правило 2.5.13: распознавание лица для входа — через LocalAuthentication. Источник: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Рекомендации: блокировка приложения по Face ID через LocalAuthentication, скрытие содержимого в переключателе приложений, ключи и токены в Keychain, никакой сторонней аналитики с содержимым записей, экспорт и полное удаление данных из настроек.

### 3.5. CloudKit против собственного сервера

- SwiftData синхронизируется через CloudKit автоматически, но схема ограничена: нет уникальных ограничений, все связи опциональны, схема в продакшене только расширяется. Отключение: `ModelConfiguration(cloudKitDatabase: .none)`. Источник: [Syncing model data across a person's devices](https://developer.apple.com/documentation/swiftdata/syncing-model-data-across-a-persons-devices).
- У CloudKit есть шифруемые поля (`encryptedValues`), ключи — в связке ключей iCloud пользователя; по ним нельзя строить индексы, сброс связки означает потерю данных. Источник: [Encrypting User Data](https://developer.apple.com/documentation/cloudkit/encrypting-user-data).
- Против CloudKit: правило 5.1.3 запрещает хранить личную медицинскую информацию в iCloud ([Guidelines](https://developer.apple.com/app-store/review/guidelines/)); серверы iCloud не в России, что конфликтует с локализацией данных (см. раздел 5); у специалиста и будущего веб-кабинета нет доступа к приватной базе пользователя; оплата iCloud+ в РФ остановлена (см. 5.4).
- За CloudKit: ноль серверного кода и расходов, нет аккаунтов.
- Рекомендация: в первой версии синхронизации нет, данные только на устройстве. Позже — свой сервер с шифрованием содержимого записей на клиенте. Применимость правила 5.1.3 к дневнику настроения — вопрос трактовки, но риск отказа в ревью реален.

---

## 4. Модульная архитектура

### 4.1. Сравнение подходов

| Подход | Плюсы для «подключаемых модулей практик» | Минусы |
|---|---|---|
| Локальные Swift-пакеты по фичам + слой Core | Границы проверяет компилятор; чистые пакеты тестируются `swift test`, в том числе на Linux; новый подход = новый пакет | Нужна дисциплина графа зависимостей |
| TCA | Единый стиль, сильные тесты, композиция по модулям ([README](https://github.com/pointfreeco/swift-composable-architecture)) | Авторы сами признают, что шагов больше, чем в обычном SwiftUI; крупная сторонняя зависимость; для одного разработчика и ИИ-агентов — лишний слой. Актуальную версию и требования в этой сессии не установил **[не проверено]** |
| MV с `@Observable` | Родной для SwiftUI, минимум кода; в Swift 6.4 наблюдение стало точнее ([SE-0506](https://www.swift.org/blog/swift-6.4-released/)), `@State` создаёт объект один раз ([SwiftUI updates](https://developer.apple.com/documentation/updates/swiftui)) | Легко утащить логику во view, если не вынести её в ядро |
| Чистая архитектура целиком | Строгая изоляция домена | Избыточные слои и маппинги для приложения такого размера |

**Рекомендация:** локальные пакеты как способ модульности + MV с `@Observable` внутри фич + одна идея из чистой архитектуры: домен и движок практик — чистый Swift без импорта SwiftUI/SwiftData, доступ к данным через протоколы репозиториев. TCA не брать.

### 4.2. Практика как данные

Примеры и прототипы:

- ResearchKit (Apple, BSD): задача — упорядоченный список шагов (`ORKOrderedTask`, `ORKFormStep`, `ORKInstructionStep`), показываемый общим контроллером. Источник: [ResearchKit](https://github.com/ResearchKit/ResearchKit).
- ResearchKitOnFHIR (Стэнфорд, MIT): стандартный JSON FHIR Questionnaire превращается в шаги; условия `enableWhen` — в правила пропуска; на выходе — стандартный QuestionnaireResponse. Источник: [ResearchKitOnFHIR](https://github.com/StanfordBDHG/ResearchKitOnFHIR).
- SpeziQuestionnaire (Стэнфорд, MIT): SwiftUI-обёртка для показа FHIR-опросников. Источник: [SpeziQuestionnaire](https://github.com/StanfordSpezi/SpeziQuestionnaire).
- SwiftCurrent: поток экранов в JSON/YAML со схемой и версией; экраны декодируются через реестр типов. Последнее обновление документации — 2022, брать как идею, а не зависимость. Источник: [Server Driven Workflows](https://wwt.github.io/SwiftCurrent/Server%20Driven%20Workflows.html).

Что взять:

- Из ResearchKit — модель «задача → шаги → результаты» и разделение описания и показа. Сам ResearchKit не тянуть: UIKit и свой визуальный язык.
- Из FHIR — формат опросников: варианты ответов, условия показа, подсчёт баллов. Свои опросники хранить в совместимой по смыслу структуре.
- Из SwiftCurrent — реестр «тип шага → view» и версию схемы в каждом файле.

Собственный формат (набросок):

```json
{
  "schemaVersion": 1,
  "id": "cbt.thought-record",
  "module": "cbt",
  "kind": "exercise",
  "title": "thought_record.title",
  "estimatedMinutes": 10,
  "steps": [
    { "id": "situation", "type": "textInput", "prompt": "thought_record.situation.prompt", "required": true },
    { "id": "emotions", "type": "emotionPicker", "allowIntensity": true, "min": 1 },
    { "id": "thought", "type": "textInput", "prompt": "thought_record.thought.prompt" },
    { "id": "distortions", "type": "multiChoice", "optionsRef": "cbt.distortions" },
    { "id": "reframe", "type": "textInput", "prompt": "thought_record.reframe.prompt",
      "showIf": { "step": "distortions", "op": "notEmpty" } },
    { "id": "rerate", "type": "emotionPicker", "prefillFrom": "emotions" },
    { "id": "summary", "type": "summary", "compare": ["emotions", "rerate"] }
  ],
  "outputs": { "journalEntry": true, "metrics": ["emotionDelta"] }
}
```

Правила движка:

- Закрытый набор примитивов шагов: `info`, `textInput`, `singleChoice`, `multiChoice`, `scale`, `emotionPicker`, `timer`, `breathing`, `checklist`, `audio`, `summary`. Гештальт-практики (осознавание «здесь и сейчас», «пустой стул», незавершённые дела) собираются из тех же `info` + `textInput` + `timer` + `audio`.
- Переходы — простые декларативные условия (`showIf`, `next`), без языка выражений общего назначения. Полноценный DSL не нужен, пока не появится практика, которую нельзя описать условиями.
- Нестандартный шаг модуль добавляет кодом через реестр рендереров; это исключение, а не норма.
- Тексты — ключами; переводы лежат в модуле. Длинные психообразовательные статьи — отдельными Markdown-файлами по языкам.
- Результат прохождения сохраняется как «ответы по id шагов + версия определения практики». Тогда правка контента не ломает старые записи и статистику.
- Валидация всех JSON по схеме — тестом в CI; тест не требует Mac.
- Позже тот же формат можно доставлять с сервера без релиза. Интерпретация данных, а не загрузка кода, не должна конфликтовать с правилами App Store; сам пункт правил в этой сессии не сверял **[не проверено]**.

### 4.3. Структура пакетов

```
MindApp/
├─ App/                       Xcode-проект: точка входа, сборка зависимостей, entitlements
│  ├─ MindApp (iOS)           регистрирует модули и фичи
│  ├─ MindWidgets             расширение виджетов и Live Activities
│  └─ (позже) MindWatch
├─ Packages/
│  ├─ Core/                   ЧИСТЫЙ SWIFT, собирается на Linux
│  │  ├─ PracticeKit          схема практики (Codable), движок шагов, условия, подсчёт баллов
│  │  ├─ Domain               сущности (запись дневника, сессия практики, результат опросника), протоколы репозиториев
│  │  ├─ Insights             статистика и агрегаты
│  │  ├─ ModuleAPI            протокол PracticeModule, манифест, реестр
│  │  └─ SafetyKit            детектор кризиса, список запрещённого, справочник телефонов помощи
│  ├─ Platform/               ТОЛЬКО APPLE
│  │  ├─ Persistence          реализация репозиториев на SwiftData, миграции
│  │  ├─ Security             блокировка по Face ID, Keychain, классы защиты файлов
│  │  ├─ HealthBridge         экспорт в HealthKit
│  │  ├─ Notifications        локальные напоминания
│  │  ├─ DesignSystem         токены, компоненты, типографика
│  │  └─ PracticeUI           рендереры шагов (тип шага → SwiftUI view), плеер практики
│  ├─ Modules/                ПОДХОДЫ: в основном контент
│  │  ├─ ModuleCBT            JSON практик, опросники, статьи, переводы
│  │  └─ ModuleGestalt
│  ├─ Features/               ЭКРАНЫ
│  │  ├─ FeatureToday, FeatureLibrary, FeatureJournal, FeatureInsights, FeatureSettings
│  │  └─ AppIntentsKit        намерения поверх сервисов Domain
│  └─ Future/                 ПОЗЖЕ, интерфейсы — сейчас
│     ├─ CompanionKit         протокол CompanionEngine + провайдеры
│     ├─ AccountKit, SyncKit  аккаунт и синхронизация
│     ├─ BookingKit           каталог, расписание, оплата
│     └─ CallKitBridge        видео (LiveKit)
```

Правила зависимостей:

- `Core` не импортирует ничего из Apple, кроме Foundation.
- `Modules/*` зависят только от `Core/ModuleAPI` и `Core/PracticeKit` (плюс `PracticeUI`, если есть свой шаг).
- `Features/*` зависят от `Core` и `Platform`, но не друг от друга; навигацию между фичами связывает `App`.
- `Future/*` не знает о конкретных модулях практик.

Контракт модуля (смысл): идентификатор, название, список практик, опросников и статей, необязательные рендереры собственных шагов, необязательные правила статистики. Новый подход (ACT, схема-терапия) = новый пакет в `Modules/` + одна строка регистрации в `App`.

---

## 5. Бэкенд на будущее и правовые рамки РФ

Этот раздел — техническая разведка, не юридическая консультация. Перед запуском записи и оплат нужен юрист по персональным данным.

### 5.1. 152-ФЗ **[вторичный источник: [обзор на Sostav, 2026](https://www.sostav.ru/blogs/288674/82716)]**

- Локализация (ч. 5 ст. 18): данные граждан РФ собираются и хранятся в России; зарубежные системы на этапе первичного сбора запрещены; передача за рубеж — после записи в российскую базу и с уведомлением о трансграничной передаче. Штраф до 6 млн руб., повторно до 18 млн.
- Уведомление Роскомнадзора подаётся до начала обработки; штраф за отсутствие до 300 тыс. руб.
- С 1 сентября 2025 согласие оформляется отдельным документом.
- Утечка: штраф до 20 млн руб.; повторная — оборотный штраф 1–3%, от 25 до 500 млн руб.
- Требования к согласию на обработку данных о здоровье (специальная категория) в источнике не раскрыты **[не проверено]**. Исходить из худшего: записи дневника и результаты опросников — специальная категория.

Следствия:

- Пока данные только на устройстве и разработчик их не получает, обязанности оператора по этим данным, по моей оценке, не возникают; это нужно подтвердить у юриста **[не проверено]**.
- С появлением аккаунтов и синхронизации: сервер и база в РФ, уведомление Роскомнадзора, отдельное согласие, политика конфиденциальности.
- Firebase, Supabase Cloud, зарубежные аналитики и крэш-репортеры с идентификаторами пользователя для этих данных не подходят.

### 5.2. Варианты бэкенда

| Вариант | Оценка |
|---|---|
| CloudKit | Отклонён, см. 3.5 |
| Собственный сервер на российском облаке + PostgreSQL | Рекомендуется. Yandex Cloud заявляет готовность к поручению обработки ПДн ([источник](https://yandex.cloud/ru/docs/troubleshooting/legal/how-to/fl-152)); уровень аттестации и альтернативных провайдеров не проверял **[не проверено]** |
| Самостоятельно развёрнутые BaaS (Supabase, PocketBase) в РФ | Возможны, не проверял **[не проверено]** |
| Язык сервера | Swift на сервере позволяет делить пакет `Core` с приложением; Swift 6.4 улучшил сборку под Linux ([источник](https://www.swift.org/blog/swift-6.4-released/)). Конкретные фреймворки не сравнивал **[не проверено]** |

Принцип для чувствительных данных: содержимое записей шифруется на устройстве ключом пользователя; сервер хранит шифртекст и метаданные синхронизации. Это снижает ущерб от утечки и упрощает модель угроз.

### 5.3. Видеоконсультации

- LiveKit: сервер с открытым кодом, можно разворачивать самостоятельно; сквозное шифрование поддерживается и в собственном развёртывании; привязка к региону — только в их облаке; собственное развёртывание — один узел, примерно до 3000 участников в комнате. Источник: [LiveKit self-hosting](https://docs.livekit.io/transport/self-hosting).
- Swift SDK: Apache-2.0, собран Swift 6.1 с полной поддержкой строгой конкурентности, есть заметки по CallKit, пример установки — версия 2.19.0. Источник: [client-sdk-swift](https://github.com/livekit/client-sdk-swift).
- Правило 2.5.14: запись требует явного согласия и заметной индикации. Источник: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Рекомендация: LiveKit на собственном сервере в РФ, сквозное шифрование включено, запись сессий не делать. Другие решения (Jitsi, российские ВКС) не сравнивал **[не проверено]**.

### 5.4. Оплаты

- Правило 3.1.3(d): услуги «один на один» в реальном времени (в тексте правил среди примеров есть медицинские консультации) можно оплачивать не через покупки в приложении; групповые форматы — только через них. Источник: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/).
- Правило 3.1.1: цифровые функции и подписки (премиум-практики, доступ к ИИ) — только через покупки в приложении. Источник: там же.
- С 1 апреля 2026 Apple прекратила обработку платежей в App Store в России: без остатка на балансе новые покупки и продление подписок невозможны **[вторичный источник: [Comss.ru](https://www.comss.ru/page.php?id=20144)]**.
- В 2023 году Apple разрешила приложениям в российском App Store ссылки на внешнюю оплату через специальный entitlement, с комиссией 27% **[вторичный источник: [Skillbox Media](https://skillbox.ru/media/code/apple-razreshila-razrabotchikam-iz-rossii-prinimat-oplatu-po-vneshnim-ssylkam/)]**. Действует ли это сейчас — не проверено.
- ЮKassa iOS SDK: карты, СБП, SberPay, Alfa Pay, кошелёк ЮMoney; токенизация и 3-D Secure; минимум iOS 14. Источник: [ЮKassa, iOS SDK](https://yookassa.ru/developers/payment-forms/ios-sdk). Способ установки (SPM) и рекуррентные платежи не подтверждены **[не проверено]**.
- Вывод: консультации со специалистом оплачиваются через российского эквайера законно с точки зрения правил Apple. Монетизация цифровых функций в российском App Store сейчас под вопросом. Это продуктовое решение, а не техническое: нужна проверка в App Store Connect.

### 5.5. Риски аккаунта разработчика **[вторичные источники]**

- Российские карты для оплаты Apple Developer Program не подходят; работают зарубежные карты или посредники. Источник: [vc.ru, июнь 2026](https://vc.ru/services/2985790-sposoby-oplaty-apple-developer-program).
- Описаны блокировки аккаунтов российских разработчиков с долгими проверками. Источник: [iPhones.ru, февраль 2026](https://www.iphones.ru/iNotes/blokirovki-akkauntov-razrabotchikov-iz-rossii-stali-normoy-chto-proishodit-s-app-store).
- Следствие для архитектуры: ядро и контент не привязывать к App Store. Чистый Swift-`Core` и JSON-практики переносимы на веб или Android (Swift 6.4 официально собирается под Android и WebAssembly — [источник](https://www.swift.org/blog/swift-6.4-released/)).

### 5.6. Статус психологических услуг **[не проверено]**

Найденная подборка КонсультантПлюс относит психологические услуги в основном к социальным и не отвечает на вопрос о лицензировании ([источник](https://www.consultant.ru/law/podborki/psihologicheskie_uslugi/)). Граница с медицинской деятельностью (психотерапия, клиническая психология, телемедицина) требует юриста до запуска каталога специалистов.

### 5.7. Что закладывать сейчас, что отложить

Сейчас (дёшево, потом дорого):

- UUID у каждой записи, `createdAt`, `updatedAt`, мягкое удаление с отметкой времени, версия схемы — основа будущей синхронизации.
- Репозитории за протоколами; SwiftData не просачивается в фичи.
- Версия определения практики в каждом результате.
- Локальный профиль как сущность, к которой позже привяжется аккаунт.
- Точка сборки зависимостей и маршрутизация по ссылкам (`mindapp://practice/<id>`): пригодится намерениям, уведомлениям и будущей записи.
- String Catalog и ключи с первого дня; никаких строк в коде.
- Экран кризисной помощи и `SafetyKit`.
- Экспорт и полное удаление данных.
- Протоколы `CompanionEngine`, `BookingService`, `CallService` — пустые интерфейсы без реализации, чтобы зафиксировать границы.

Отложить:

- Аккаунты, сервер, синхронизацию, каталог специалистов, оплату, видео, ИИ-собеседника, Apple Watch, английский язык.

---

## 6. Сборка и проверка без ручного труда

### 6.1. Проект

- Тонкий Xcode-проект + локальные пакеты. Основной код в `Package.swift`, поэтому файл проекта меняется редко.
- Tuist описывает проекты манифестами на Swift и генерирует Xcode-проект. Источник: [Tuist, generated projects](https://docs.tuist.dev/guides/develop/projects). Для одного разработчика с пакетной структурой это необязательный слой; вернуться к вопросу, если появятся конфликты в файле проекта или понадобится кэш сборки.
- XcodeGen в этой сессии не проверял **[не проверено]**.

### 6.2. Локализация

- Xcode 27: агент переводит String Catalog (от одной фичи до всего проекта), сам добавляет языки и создаёт каталоги; есть MCP-инструменты для чтения и правки переводов; строки с комментарием «do not translate» помечаются автоматически; добавлены стилевые руководства по языкам. Источник: [Xcode 27 Release Notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes).
- Переход «русский → английский» при дисциплине ключей — в основном механическая задача. Терапевтические тексты после машинного перевода обязан вычитать человек.

### 6.3. Как ИИ-агенту собирать и тестировать

На Mac:

- MCP-сервер Xcode для внешних агентов: `claude mcp add --transport stdio xcode -- xcrun mcpbridge`; в настройках Intelligence нужно разрешить доступ; проект должен быть открыт в Xcode. Источник: [Giving external agents access to Xcode](https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode).
- В Xcode 27 агенты запускают симуляторы, ставят и запускают приложение, имитируют касания и снимают скриншоты; рендерят превью в вариантах (светлая/тёмная тема, ориентация, размер шрифта); управляют отладчиком, схемами и настройками сборки. Источник: [Xcode 27 Release Notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes).
- Предварительная версия MCP-сервера без открытого проекта: `sudo xcrun mcp-server enable`; для безлюдных сред есть флаг, разрешающий всё всем агентам, — Apple не рекомендует его для работы за столом. Источник: там же. Это ранний предварительный режим.
- Xcode 27 поддерживает Agent Client Protocol, плагины с навыками и MCP-серверами, а также слой контроля доступа агентов к файловой системе. Источник: там же.
- XcodeBuildMCP (Sentry, MIT): MCP-сервер и CLI для сборки, тестов, симуляторов и устройств; требует macOS 14.5+, Xcode 16+, Node 18+ (или Homebrew); есть навыки для агентов. Источник: [getsentry/XcodeBuildMCP](https://github.com/getsentry/XcodeBuildMCP).
- Базовый вариант без MCP — `xcodebuild` и `swift test` из терминала.

CI:

- GitHub Actions: `macos-latest` указывает на macOS 26 (arm64); есть предварительный образ `xcode-27`. Источник: [actions/runner-images](https://github.com/actions/runner-images). Установлен ли Xcode 27 на обычном образе macOS 26, не проверял **[не проверено]**.
- Минимальный конвейер: (1) Linux — `swift build` и `swift test` для `Core`, проверка JSON-контента по схеме, линтер; (2) macOS — `xcodebuild test` на симуляторе; (3) по тегу — архив и загрузка в TestFlight.
- SwiftLint и SwiftFormat в этой сессии не проверял (версии, работа на Linux, совместимость со Swift 6.4) **[не проверено]**.

### 6.4. Linux против Mac

| Возможно на Linux | Только на Mac |
|---|---|
| `swift build` / `swift test` пакетов `Core` (чистый Swift + Foundation). В Swift 6.4 Swift Build — сборщик по умолчанию с одинаковым поведением на всех платформах ([источник](https://www.swift.org/blog/swift-6.4-released/)) | Всё, что импортирует SwiftUI, SwiftData, HealthKit, App Intents, WidgetKit, ActivityKit |
| Swift Testing для логики движка, подсчёта баллов, статистики, `SafetyKit` | Симулятор, превью, UI-тесты, скриншоты |
| Проверка JSON-практик по схеме, целостности ключей локализации | Подпись, архив, загрузка в App Store Connect, TestFlight |
| Правка любого кода и контента как текста | Проверка Foundation Models, PCC, Core AI на реальном устройстве |
| Ядро Foundation Models, по словам Apple, открывается и работает там, где работает Swift, включая Linux-серверы ([сессия 241](https://developer.apple.com/videos/play/wwdc2026/241)); состояние репозитория не проверял **[не проверено]** | Xcode 27 — только Apple silicon и macOS 26.6+ ([источник](https://developer.apple.com/documentation/xcode-release-notes/xcode-27-release-notes)) |

В текущей Linux-среде, где писался отчёт, Swift не установлен (проверено командой `which swift`). Для работы агента над ядром на Linux понадобится тулчейн Swift 6.4.

Практическое следствие для структуры: чем больше логики в `Core`, тем большую часть работы агент проверяет сам без Mac. Это главный довод за чистое ядро.

---

## 7. Открытые вопросы для владельца продукта

1. Аккаунт Apple Developer: на кого оформлен и чем оплачивается. Это главный нетехнический риск (5.5).
2. Монетизация в российском App Store при остановленных платежах Apple (5.4). Нужна проверка действующих условий в App Store Connect.
3. Юрист по 152-ФЗ и статусу психологических услуг — до появления аккаунтов и каталога (5.1, 5.6).
4. ИИ-собеседник на русском: российский облачный LLM или ждать английской версии со встроенной моделью Apple (2.5).
5. Минимальная iOS: 26 по умолчанию; пересмотреть, если есть данные о старых устройствах у аудитории (1.3).
6. Лицензии на опросники (PHQ-9, GAD-7 и другие) и их русские валидированные версии (3.1).

## 8. Что не удалось проверить в этой сессии

- Синтаксис настроек изоляции в `Package.swift`.
- Текущие версии TCA, Tuist, XcodeGen, SwiftLint, SwiftFormat.
- llama.cpp на iOS; какие модели реестра `coreai-models` поддерживают русский.
- Условия YandexGPT и GigaChat по хранению запросов.
- Тип `mindfulSession` и детали ActivityKit и уведомлений в iOS 27.
- Доля iOS 27 среди устройств.
- Актуальность внешних платёжных ссылок для российского App Store.
- Требования 152-ФЗ к согласию на данные о здоровье; статус данных, хранящихся только на устройстве.
