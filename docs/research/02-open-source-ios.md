# 02. Открытые репозитории для iOS-приложения психологических практик (Swift/SwiftUI)

Дата исследования: 27 ноября 2026.

## Как проверялись данные

- **Лицензия** — прочитана из файла LICENSE в самом репозитории (`git clone --depth 1` в `/home/claude/vendor/`, только чтение, ничего не запускалось).
- **Дата последнего коммита** — `git log -1` ветки по умолчанию на момент клонирования.
- **Стек приложений** — подсчёт `import`-ов по Swift-файлам репозитория (число файлов с `import SwiftData`, `import CoreData` и т. д.) и `Package.resolved`.
- **Звёзды** — со страницы github.com. GitHub ограничил частоту запросов, поэтому для части репозиториев стоит «не проверено».
- API GitHub (`gh`) в сессии недоступен; открытые issues, релизы и точные версии не проверялись.

Обозначения: «н/п» — не проверено.

---

## 1. Открытые приложения по теме

### 1.1. Главный вывод по разделу

Открытого **нативного Swift/SwiftUI-приложения именно по КПТ** (дневник мыслей + искажения) найти не удалось. Два известных открытых КПТ-приложения — Quirk и его форк FreeCBT — написаны на React Native и лицензированы под GPL-3.0. Гештальт-практик («пустой стул», диалог частей) в открытом коде не найдено вовсе. Значит:

- доменную логику КПТ и гештальта придётся писать самим;
- у Quirk/FreeCBT можно взять только **идеи потока** (структуру экранов, порядок шагов), но не код и не тексты;
- нативные образцы стоит брать из смежных жанров: дневники, трекеры настроения, медитация, привычки.

### 1.2. КПТ-приложения (не Swift, только как идея)

| Репозиторий | Лицензия | Звёзды | Последний коммит | Стек | Что подсмотреть |
|---|---|---|---|---|---|
| [Flaque/quirk](https://github.com/Flaque/quirk) | GPL-3.0 | 2.3k | 2021-01-06 (README: больше не поддерживается) | React Native / TypeScript, 0 Swift-файлов | Поток записи мысли: автоматическая мысль → искажения → оспаривание → альтернативная мысль. Файлы `src/distortions.ts`, `src/thoughts.ts`, экраны `AutomaticThoughtScreen`, `DistortionScreen`. Есть `src/locals/ru.json` |
| [erosson/freecbt](https://github.com/erosson/freecbt) | GPL-3.0 | 154 | 2026-01-09 | React Native + Expo, TypeScript | Живой форк Quirk. Модель искажений вынесена в `expo54/src/model/distortion*.ts` с тестами; есть русская локаль `expo54/src/locals/ru.json` |

Тексты описаний искажений и переводы в этих репозиториях тоже под GPL-3.0 — копировать их в закрытое приложение нельзя. Список когнитивных искажений как таковой — общее знание из литературы по КПТ, формулировки надо писать свои.

### 1.3. How We Feel

Официальный исходный код приложения How We Feel в открытом доступе **не найден**. Поиск выдаёт только страницы App Store и сторонний репозиторий [dainfloop/how-we-feel](https://github.com/dainfloop/how-we-feel) — 7 файлов, без Swift, без лицензии, последний коммит 2024-11-04; к оригинальному приложению отношения, судя по содержимому, не имеет. Использовать How We Feel можно только как UX-референс (круг эмоций по осям «приятность × энергия»), глядя на само приложение.

### 1.4. Нативные Swift/SwiftUI-приложения

| Репозиторий | Лицензия | Звёзды | Последний коммит | Стек (по коду) | Что подсмотреть |
|---|---|---|---|---|---|
| [marcusraitner/pulse](https://github.com/marcusraitner/pulse) | MIT | 14 | 2026-10-25 | SwiftUI (44 файла), SwiftData (26), `@Observable`, CloudKit, HealthKit, FoundationModels, String Catalogs, без сторонних пакетов; есть unit- и UI-тесты | Лучший «чистый» образец под MIT. Микро-дневник с оценкой от −2 до +2, вечерняя рефлексия, обзоры недели и месяца, напоминания. Запись настроения в Apple Health: `Pulse/Services/HealthMoodLogger.swift` (HKStateOfMind). ИИ-инсайты на устройстве через Foundation Models |
| [intrepidkarthi/dailyvox](https://github.com/intrepidkarthi/dailyvox) | MIT | н/п | 2026-11-27 | SwiftUI (56) + немного UIKit, Core Data + CloudKit (32), `ObservableObject`, WidgetKit, App Intents, FoundationModels, String Catalogs; 32 файла тестов. В репозитории также Android-версия | Голосовой дневник с транскрипцией на устройстве, без сетевого доступа. Образец записи аудио, виджетов, Core Data + CloudKit |
| [knorthfield/nano-buddha](https://github.com/knorthfield/nano-buddha) | MIT | 1 | 2026-11-03 | SwiftUI, iOS 26+, без сторонних пакетов, XcodeGen (`project.yml`), WidgetKit, App Intents, HealthKit, watchOS/tvOS | Маленький аккуратный таймер медитации: звук чаши, запись Mindful Minutes в Health, запуск из виджета, Siri и Shortcuts. Образец для модуля осознавания и дыхания |
| [zamai/open-habit](https://github.com/zamai/open-habit) | MIT | 3 | 2026-11-26 | SwiftUI, модуль `OpenHabitCore`, CloudKit, WidgetKit, App Intents, Watch Connectivity; 11 файлов тестов | Трекер привычек: интерактивные виджеты, календарь месяца, история за год, JSON-экспорт и импорт, offline-first. Близко к поведенческой активации |
| [Mattbusel/chain](https://github.com/Mattbusel/chain) | MIT | н/п | 2026-10-23 | SwiftUI (14 файлов), `@Observable`, WidgetKit, App Intents, HealthKit | Компактный трекер привычек: интерактивные виджеты, «заморозка» серии, счётчики отказа от привычки |
| [kilo-studio/drift](https://github.com/kilo-studio/drift) | MIT | 0 | 2026-05-28 | SwiftUI, SwiftData (10), Swift Charts (5), WidgetKit, App Intents, iOS 26 | Логирование одним касанием (Action Button, Shortcuts), дашборд на Swift Charts, анимации на Canvas + TimelineView. Образец для графиков и «живого» фона |
| [codeanurag/ibreathe](https://github.com/codeanurag/ibreathe) | MIT | н/п | 2025-07-24 | SwiftUI (7 файлов), `ObservableObject`, HealthKit, тесты | Минимальное дыхательное упражнение |
| [jakublipinski/Silent-Bell](https://github.com/jakublipinski/Silent-Bell) | Apache-2.0 | н/п | 2026-09-23 | SwiftUI, 12 Swift-файлов, String Catalog | Случайные «тихие» напоминания об осознавании тактильным сигналом — идея для гештальт-модуля |
| [pointfreeco/syncups](https://github.com/pointfreeco/syncups) | MIT | 345 | 2026-06-11 | SwiftUI, `@Observable`, swift-dependencies, swift-navigation, swift-sharing; без TCA | Эталон архитектуры без тяжёлого фреймворка: навигация от состояния, управляемые зависимости, полные тесты |
| [StanfordSpezi/SpeziTemplateApplication](https://github.com/StanfordSpezi/SpeziTemplateApplication) | MIT | н/п | 2026-06-28 | SwiftUI, Spezi-модули, Firebase, ResearchKit, HealthKit | Шаблон медицинского приложения: онбординг, согласие с подписью, опросники, расписание задач, уведомления |
| [StanfordBDHG/HealthGPT](https://github.com/StanfordBDHG/HealthGPT) | MIT | н/п | 2026-07-13 | SwiftUI, Spezi, SpeziLLM | Чат с LLM поверх данных Health — образец для будущего ИИ-собеседника |
| [drpeterrohde/MoodSnap](https://github.com/drpeterrohde/MoodSnap) | **GPL-3.0** | 62 | 2023-02-08 | Чистый SwiftUI (99 файлов), `ObservableObject`, HealthKit, WidgetKit, TPPDF | Дневник настроения с аналитикой для людей с расстройствами настроения. Только идеи: какие метрики и графики показывать, PDF-отчёт для специалиста |
| [lokii49/mirror](https://github.com/lokii49/mirror) | **AGPL-3.0** | 0 | 2026-11-15 | SwiftUI (138), SwiftData (114), CloudKit, llama.cpp на устройстве, RevenueCat, 10 языков, 160 файлов тестов | Только идеи: шифрование записей перед сохранением (ключ в Keychain), локальный LLM, оповещение при трёх негативных записях подряд, `HealthMoodWriter.swift` |
| [soma-intelligence/prism](https://github.com/soma-intelligence/prism) | **AGPL-3.0** | н/п | 2026-11-23 | SwiftUI (470 файлов), `@Observable`, HealthKit, WidgetKit, Supabase (опционально), 238 файлов тестов | Только идеи: структура большого приложения на `@Observable`, мост к State of Mind (`Core/Mind/MindHealthBridge.swift`), режим «без аккаунта» |
| [walktalkmeditate/pilgrim-ios](https://github.com/walktalkmeditate/pilgrim-ios) | **GPL-3.0** | 13 | 2026-10-29 | SwiftUI + Combine, Core Data (CoreStore), WhisperKit, Mapbox | Только идеи: дыхательный круг, голосовые заметки с транскрипцией на устройстве |
| [johnlarkin1/odozi](https://github.com/johnlarkin1/odozi) | **PolyForm Noncommercial 1.0.0** | н/п | 2026-11-25 | SwiftUI (149), SwiftData (71), Swift Charts, WidgetKit, Lottie; 54 файла тестов | Только идеи, коммерческое использование запрещено. Дневник с инсайтами по записям |
| [banghuazhao/habit-diary](https://github.com/banghuazhao/habit-diary) | **CC BY-NC 4.0** | н/п | 2026-04-28 | н/п | Некоммерческая лицензия — только идеи |
| [imrichardwu/mood](https://github.com/imrichardwu/mood) | **нет файла лицензии** | н/п | 2026-07-30 | SwiftUI (13 файлов), Charts | Без лицензии код брать нельзя |
| [Dimillian/IceCubesApp](https://github.com/Dimillian/IceCubesApp) | **AGPL-3.0** | н/п | 2026-10-13 | SwiftUI, модульные Swift-пакеты | Не по теме, но известный образец модульной SwiftUI-архитектуры. Только идеи |
| [pointfreeco/isowords](https://github.com/pointfreeco/isowords) | **своя лицензия** (не MIT) | н/п | 2024-08-16 | TCA | Большой образец на TCA. Лицензия разрешает учебное использование целиком и использование *части* кода в коммерческом проекте, не являющемся копией игры. Читать внимательно |

Не Swift, но по теме: [mrzmyr/pixy-mood-tracker-app](https://github.com/mrzmyr/pixy-mood-tracker-app) (MIT, React Native, коммит 2026-11-24) — трекер «год в пикселях»; [meditohq/medito-app](https://github.com/meditohq/medito-app) (AGPL-3.0, коммит 2026-11-27) — медитации, не Swift.

### 1.5. Примеры и фреймворки Apple

| Что | URL | Лицензия | Комментарий |
|---|---|---|---|
| HealthKit State of Mind | [WWDC24 «Explore wellbeing APIs in HealthKit»](https://developer.apple.com/wwdc24/10109), [Visualizing HealthKit State of Mind in visionOS](https://developer.apple.com/documentation/HealthKit/visualizing-healthkit-state-of-mind-in-visionos) | Образцы Apple обычно идут под MIT-подобной лицензией в `LICENSE.txt` архива; для этого образца не проверено | Отдельного iOS-проекта на странице сессии нет, только фрагменты кода. `HKStateOfMind`: вид (эмоция/настроение), валентность −1…+1, метки, ассоциации. Там же — чтение и запись результатов GAD-7 и PHQ-9 в Health |
| [apple/sample-backyard-birds](https://github.com/apple/sample-backyard-birds) | github | MIT-подобная (Apple), `LICENSE.txt` | Коммит 2023-12-06. Эталон SwiftData + виджеты + StoreKit |
| [apple/sample-food-truck](https://github.com/apple/sample-food-truck) | github | MIT-подобная (Apple) | Коммит 2023-02-10. Swift Charts, мультиплатформенная навигация |

---

## 2. Библиотеки-кирпичи

### 2.1. Опросники и «медицинский» каркас

| Библиотека | Лицензия | Звёзды | Коммит | Плюсы | Минусы |
|---|---|---|---|---|---|
| [ResearchKit/ResearchKit](https://github.com/ResearchKit/ResearchKit) | BSD-3-Clause (Apple) | 5.8k | 2026-09-23 | Готовые шаги опросов, форматы ответов, согласие, активные задачи | Ядро на Objective-C/UIKit; SwiftUI только частично (папки `SwiftUI Views` в `ResearchKitUI`). Внешний вид плохо кастомизируется под «тёплый» дизайн. Готовых PHQ-9/GAD-7 в репозитории не найдено |
| [carekit-apple/CareKit](https://github.com/carekit-apple/CareKit) | BSD-3-Clause (Apple) | 2.5k | 2026-04-02 | Модель «план ухода → задачи → исходы», хранилище `OCKStore` на Core Data, пакеты CareKit / CareKitUI / CareKitStore / CareKitFHIR | UI в основном на UIKit-контроллерах + Combine; модель заточена под клинический уход, а не под дневник мыслей |
| [StanfordSpezi/Spezi](https://github.com/StanfordSpezi/Spezi) | MIT | 260 | 2026-11-22 | Модульный каркас, активно развивается | Тянет большой граф зависимостей (в шаблоне — Firebase, FHIR, ResearchKit и др.) |
| [StanfordSpezi/SpeziQuestionnaire](https://github.com/StanfordSpezi/SpeziQuestionnaire) | MIT | н/п | 2026-04-14 | Опросники в формате FHIR Questionnaire, есть `SpeziQuestionnaireCatalog` | Требует iOS 18; зависит от форка `StanfordBDHG/ResearchKit` и FHIRModels |
| [StanfordBDHG/ResearchKitOnFHIR](https://github.com/StanfordBDHG/ResearchKitOnFHIR) | MIT | н/п | 2026-11-16 | Описывать опросник JSON-ом (FHIR), а не кодом | Избыточно, если FHIR не нужен |
| [StanfordSpezi/SpeziScheduler](https://github.com/StanfordSpezi/SpeziScheduler) | MIT | н/п | 2026-07-13 | Расписание задач и уведомления | Привязка к Spezi |
| [StanfordSpezi/SpeziOnboarding](https://github.com/StanfordSpezi/SpeziOnboarding) | MIT | н/п | 2025-12-14 | Готовые экраны онбординга | — |
| [StanfordSpezi/SpeziLLM](https://github.com/StanfordSpezi/SpeziLLM) | MIT | н/п | 2026-09-08 | Единый слой для LLM: локальные модели, OpenAI, Anthropic, Gemini, Realtime, «fog» | Привязка к Spezi, iOS 17+ |
| [StanfordSpezi/SpeziChat](https://github.com/StanfordSpezi/SpeziChat) | MIT | н/п | 2026-02-23 | Готовый чат-UI для LLM | — |

**Рекомендация.** Для дневника мыслей, экспозиции и гештальт-упражнений ResearchKit/CareKit не подходят: это свои формы на SwiftUI. Шкалы (PHQ-9, GAD-7) проще сделать собственным лёгким движком опросников на SwiftUI с JSON-описанием, а результаты писать в HealthKit. Важно: сами опросники PHQ-9/GAD-7 принадлежат Pfizer — условия использования и утверждённые русские переводы надо проверить отдельно. Spezi стоит брать точечно (SpeziLLM, SpeziChat) или как образец, а не как фундамент.

### 2.2. Графики, анимации, аудио

| Библиотека | Лицензия | Звёзды | Коммит | Плюсы | Минусы |
|---|---|---|---|---|---|
| Swift Charts | Системный фреймворк Apple | — | — | Нет зависимости, доступность и Dynamic Type из коробки | Нет экзотических типов графиков |
| [airbnb/lottie-ios](https://github.com/airbnb/lottie-ios) | Apache-2.0 | 26.9k | 2026-11-23 | Огромная база готовых анимаций, SwiftUI-обёртка | Анимации не интерактивны; лицензии самих файлов анимаций проверять отдельно |
| [rive-app/rive-ios](https://github.com/rive-app/rive-ios) | MIT | н/п | 2026-11-27 | Интерактивные анимации с машиной состояний — хорошо для дыхательного круга и персонажа | Редактор Rive — отдельный платный продукт; бинарный рантайм |
| [EmergeTools/Pow](https://github.com/EmergeTools/Pow) | MIT | н/п | 2026-02-20 | Готовые SwiftUI-переходы и эффекты | Давно не обновлялся |
| [simibac/ConfettiSwiftUI](https://github.com/simibac/ConfettiSwiftUI) | MIT | н/п | 2026-01-05 | Конфетти за завершение практики | Мелочь, легко написать самим |
| AVFoundation / AVAudioEngine | Системный | — | — | Достаточно для звуков, фоновых дорожек, записи голоса | — |
| [AudioKit/AudioKit](https://github.com/AudioKit/AudioKit) | MIT | н/п | 2026-07-25 | Синтез и обработка звука | Избыточно для проигрывания дорожек |
| [dmrschmidt/DSWaveformImage](https://github.com/dmrschmidt/DSWaveformImage) | MIT | н/п | 2026-05-17 | Волна звука для голосовых заметок | — |

### 2.3. Архитектура и зависимости

| Библиотека | Лицензия | Звёзды | Коммит | Плюсы | Минусы |
|---|---|---|---|---|---|
| [pointfreeco/swift-composable-architecture](https://github.com/pointfreeco/swift-composable-architecture) | MIT | 14.9k | 2026-11-04 | Строгая однонаправленная архитектура, исчерпывающие тесты, iOS 16+ | Высокий порог входа, макросы замедляют сборку, сильная привязка всего кода. ИИ-агенты часто пишут устаревший синтаксис TCA |
| [pointfreeco/swift-dependencies](https://github.com/pointfreeco/swift-dependencies) | MIT | н/п | 2026-10-30 | Внедрение зависимостей в стиле `@Environment`, работает без TCA | — |
| [pointfreeco/swift-navigation](https://github.com/pointfreeco/swift-navigation) | MIT | н/п | 2026-08-31 | Навигация от состояния (enum-назначения) | — |
| [pointfreeco/swift-sharing](https://github.com/pointfreeco/swift-sharing) | MIT | н/п | 2026-10-07 | `@Shared` — общее состояние с сохранением | — |
| [hmlongco/Factory](https://github.com/hmlongco/Factory) | MIT | н/п | 2026-11-07 | Простой DI-контейнер | Альтернатива swift-dependencies, обе сразу не нужны |
| [nalexn/clean-architecture-swiftui](https://github.com/nalexn/clean-architecture-swiftui) | MIT | н/п | 2025-07-14 | Образец Clean Architecture на SwiftUI | Учебный пример, не библиотека |

**Рекомендация.** Для небольшой команды с ИИ-агентами: `@Observable`-модели + swift-dependencies + swift-navigation (подход из `pointfreeco/syncups`). TCA — только при готовности вложиться в обучение.

### 2.4. Хранение

| Вариант | Лицензия | Звёзды | Коммит | Плюсы | Минусы |
|---|---|---|---|---|---|
| SwiftData | Системный | — | — | Нет зависимости, синхронизация с CloudKit, используется в большинстве свежих образцов (Pulse, Drift, Mirror) | Привязан к версии iOS; миграции и сложные запросы ограничены; труднее тестировать |
| [groue/GRDB.swift](https://github.com/groue/GRDB.swift) | MIT | 8.6k | 2026-11-02 | Зрелый SQLite-слой, явные миграции, полнотекстовый поиск, шифрование через SQLCipher | Больше ручного кода |
| [pointfreeco/sqlite-data](https://github.com/pointfreeco/sqlite-data) | MIT | 1.9k | 2026-11-09 | Построен на GRDB; `@Table`, `@FetchAll`/`@FetchOne` как замена `@Model`/`@Query`; синхронизация и шаринг через CloudKit; iOS 16+; работает вне SwiftUI-вью | Молодая библиотека (лицензия 2025 года), зависит от swift-dependencies, swift-structured-queries и др. |
| Core Data | Системный | — | — | Проверен годами, CloudKit | Устаревающий API |

**Рекомендация.** Дневник мыслей — чувствительные данные. Два разумных пути: (а) SwiftData — быстрее старт, меньше кода; (б) sqlite-data/GRDB — контроль над схемой, миграциями и шифрованием. Для MVP достаточно SwiftData + файловая защита iOS (Data Protection) + Face ID на вход; если нужно шифрование базы или сложная аналитика — sqlite-data.

### 2.5. Тесты, качество, локализация

| Библиотека | Лицензия | Коммит | Комментарий |
|---|---|---|---|
| [pointfreeco/swift-snapshot-testing](https://github.com/pointfreeco/swift-snapshot-testing) | MIT | 2026-10-21 | Снапшот-тесты экранов: светлая/тёмная тема, Dynamic Type, русская и английская локали |
| [apple/swift-testing](https://github.com/apple/swift-testing) | Apache-2.0 | 2026-11-19 | Современный фреймворк тестов (`@Test`, `#expect`), встроен в Xcode |
| [realm/SwiftLint](https://github.com/realm/SwiftLint) | MIT | 2026-11-24 | Линтер |
| [nicklockwood/SwiftFormat](https://github.com/nicklockwood/SwiftFormat) | MIT | 2026-11-14 | Форматирование |
| String Catalogs (`.xcstrings`) | Системный | — | Стандарт локализации в Xcode; плюрализация для русского из коробки. Используется в Pulse, Mirror, DailyVox |
| [SwiftGen/SwiftGen](https://github.com/SwiftGen/SwiftGen) | MIT | **2022-02-04** | Не обновлялся с 2022 года — не брать; Xcode сам генерирует символы для ресурсов и строк |
| [tuist/tuist](https://github.com/tuist/tuist) | MIT (кроме `server/`, `kura/`, `atlas/` — MPL-2.0) | 2026-11-27 | Генерация Xcode-проекта, удобно для агентов (нет конфликтов в `.pbxproj`). Альтернатива — XcodeGen, как в nano-buddha |

### 2.6. На будущее: ИИ-собеседник

| Библиотека | Лицензия | Коммит | Комментарий |
|---|---|---|---|
| Foundation Models (Apple) | Системный | — | Модель на устройстве; уже используется в Pulse и DailyVox. Приватно, бесплатно, но только новые устройства и ограниченное качество на русском (не проверено) |
| [jamesrochabrun/SwiftAnthropic](https://github.com/jamesrochabrun/SwiftAnthropic) | MIT | 2026-04-17 | Клиент API Anthropic |
| [MacPaw/OpenAI](https://github.com/MacPaw/OpenAI) | MIT | 2026-11-24 | Клиент OpenAI-совместимых API |
| [jamesrochabrun/SwiftOpenAI](https://github.com/jamesrochabrun/SwiftOpenAI) | MIT | 2026-10-05 | То же |
| [ml-explore/mlx-swift](https://github.com/ml-explore/mlx-swift) | MIT | 2026-11-17 | Локальные модели на Apple Silicon |
| [huggingface/swift-transformers](https://github.com/huggingface/swift-transformers) | Apache-2.0 | 2026-11-06 | Токенизаторы, загрузка моделей |
| [gonzalezreal/textual](https://github.com/gonzalezreal/textual) | MIT | 2026-06-15 | Рендер Markdown в ответах; преемник swift-markdown-ui (тот — MIT, коммит 2025-12-28) |
| [exyte/Chat](https://github.com/exyte/Chat) | MIT | 2026-11-27 | SwiftUI чат-UI, 1.9k звёзд |

Ключи API нельзя хранить в приложении — нужен свой прокси-сервер. Для психологического ИИ-собеседника обязательны кризисный протокол и дисклеймеры; это требование и App Review, и этики.

### 2.7. На будущее: видеозвонки

| Решение | Клиент iOS | Лицензия клиента | Сервер | Цена облака | Самостоятельный хостинг |
|---|---|---|---|---|---|
| **LiveKit** | [livekit/client-sdk-swift](https://github.com/livekit/client-sdk-swift) (456 звёзд, коммит 2026-11-25), [components-swift](https://github.com/livekit/components-swift) | Apache-2.0 | [livekit/livekit](https://github.com/livekit/livekit) — Apache-2.0, коммит 2026-11-27 | Build: $0, 5 000 минут; Ship: от $50/мес, 150 000 минут, далее $0.0005/мин ([источник](https://livekit.com/pricing.md)) | Да, полностью открытый сервер |
| **Jitsi** | [jitsi/jitsi-meet](https://github.com/jitsi/jitsi-meet) (30.3k), [jitsi-meet-ios-sdk-releases](https://github.com/jitsi/jitsi-meet-ios-sdk-releases) | Apache-2.0 | Открытый, Debian-пакеты и Docker | JaaS от 8x8 — цена не проверена | Да |
| **Daily** | [daily-co/daily-client-ios](https://github.com/daily-co/daily-client-ios) (коммит 2026-10-20) | BSD-2-Clause (клиент) | Закрытый | 10 000 бесплатных минут в месяц ([источник](https://www.daily.co/pricing/)); цена за минуту не проверена | Нет |
| **Agora** | [AgoraIO/AgoraRtcEngine_iOS](https://github.com/AgoraIO/AgoraRtcEngine_iOS) (коммит 2026-11-27) | Репозиторий-обёртка под MIT; сам движок — закрытый бинарник | Закрытый | 10 000 бесплатных минут в месяц, далее $0.59 за 1 000 минут ([источник](https://www.agora.io/en/pricing/)) | Нет |
| **Stream** | [GetStream/stream-video-swift](https://github.com/GetStream/stream-video-swift) (коммит 2026-11-26) | **Проприетарная** «Source Code License Agreement»: только для действующих клиентов Stream, не конкурентов | Закрытый | $100 кредитов бесплатно; звонки $0.30 за 1 000 участнико-минут в аудиокачестве ([источник](https://getstream.io/video/pricing/)) | Нет |

**Доступность из России.** Напрямую по каждому провайдеру не проверено. Общий фон: с 12 сентября 2024 года американским компаниям запрещено оказывать ИТ-консалтинг, поддержку и облачные услуги юридическим лицам в России ([источник](https://hromadske.ua/en/world/231193-us-tightens-sanctions-against-russia-in-the-it-sector)). Пример того, как это выглядит на практике: Sentry с 10 сентября 2024 года блокирует доступ из России и закрыл платные аккаунты российских клиентов ([источник](https://intercom.help/sentryio/en/articles/13964968)). LiveKit, Daily, Stream — американские компании, поэтому облачные тарифы для российского юрлица и оплата российской картой с высокой вероятностью недоступны; это надо проверять у каждого перед выбором.

**Рекомендация.** LiveKit с самостоятельным хостингом: клиент и сервер под Apache-2.0, можно развернуть на своём сервере вне зависимости от облака вендора, есть SwiftUI-компоненты. Jitsi — запасной вариант, если хватит готового интерфейса комнаты. Stream и Agora — не открытые решения, несмотря на публичные репозитории.

### 2.8. На будущее: чат и запись к специалисту

| Библиотека | Лицензия | Коммит | Комментарий |
|---|---|---|---|
| [exyte/Chat](https://github.com/exyte/Chat) | MIT | 2026-11-27 | Чат-UI на SwiftUI: вложения, реакции, свайпы. Бэкенд свой |
| [MessageKit/MessageKit](https://github.com/MessageKit/MessageKit) | MIT | 2026-11-22 | UIKit-чат, зрелый |
| [GetStream/stream-chat-swiftui](https://github.com/GetStream/stream-chat-swiftui) | **Проприетарная** | 2026-11-25 | Только для клиентов Stream |
| [supabase/supabase-swift](https://github.com/supabase/supabase-swift) | MIT | 2026-11-26 | Auth, Postgres, Realtime — на нём можно сделать чат и бронирование; Supabase можно развернуть самим |
| [firebase/firebase-ios-sdk](https://github.com/firebase/firebase-ios-sdk) | Apache-2.0 | 2026-11-26 | Сервис Google; доступность для российского юрлица не проверена |
| [calcom/cal.diy](https://github.com/calcom/cal.diy) (репозиторий `calcom/cal.com` теперь отдаёт Cal.diy) | MIT | 2026-11-13 | Открытая «community edition» планировщика без enterprise-кода. README прямо предупреждает: рекомендовано для личного, не продакшен-использования. Веб-сервис, не iOS-библиотека |
| [airbnb/HorizonCalendar](https://github.com/airbnb/HorizonCalendar) | Apache-2.0 | 2026-10-19 | Календарь-сетка для выбора даты, есть SwiftUI-обёртка |
| [richardtop/CalendarKit](https://github.com/richardtop/CalendarKit) | MIT | 2026-09-12 | Дневной вид со слотами, UIKit |
| [kizitonwose/Calendar](https://github.com/kizitonwose/Calendar) | MIT | 2026-08-13 | Это Android-библиотека — в iOS не пригодится |

### 2.9. Прочее

| Библиотека | Лицензия | Коммит | Комментарий |
|---|---|---|---|
| [RevenueCat/purchases-ios](https://github.com/RevenueCat/purchases-ios) | MIT | 2026-11-27 | Подписки; сервис американский, доступность для российского юрлица не проверена. Альтернатива — чистый StoreKit 2 |
| [TelemetryDeck/SwiftSDK](https://github.com/TelemetryDeck/SwiftSDK) | MIT | 2026-08-01 | Приватная аналитика |
| [getsentry/sentry-cocoa](https://github.com/getsentry/sentry-cocoa) | MIT | 2026-11-27 | SDK открыт, но облако Sentry блокирует Россию (см. выше); возможен самостоятельный хостинг |
| [kishikawakatsumi/KeychainAccess](https://github.com/kishikawakatsumi/KeychainAccess) | MIT | 2023-11-12 | Не обновлялся с 2023 года; проще написать тонкую обёртку самим |

---

## 3. Наборы навыков для ИИ-агентов

### 3.1. obra/superpowers

[github.com/obra/superpowers](https://github.com/obra/superpowers) — MIT (Jesse Vincent), 321.4k звёзд, коммит 2026-11-03, версия плагина 7.0.2. Ставится плагином в Claude Code, Codex, Cursor, Gemini CLI, Copilot CLI и другие.

15 навыков — это **процесс**, а не знания о языке:

| Навык | Суть | Польза для iOS-проекта |
|---|---|---|
| brainstorming | Уточнение замысла до кода | Высокая: проектирование каждого модуля практик |
| writing-plans / executing-plans | План из спецификации и его исполнение | Высокая |
| subagent-driven-development, dispatching-parallel-agents | Раздача независимых задач субагентам | Средняя: параллельная сборка в Xcode мешает |
| test-driven-development | Красный-зелёный-рефакторинг | Высокая для доменной логики (модели записей, подсчёт шкал), слабее для UI |
| systematic-debugging | Поиск первопричины до исправления | Высокая |
| verification-before-completion | Не заявлять «готово» без запуска проверок | Высокая: заставляет реально собрать и прогнать тесты |
| requesting-code-review / receiving-code-review | Ревью | Средняя |
| using-git-worktrees, finishing-a-development-branch | Изоляция веток | Средняя |
| writing-skills, using-superpowers, diagnosing-superpowers | Мета-навыки | Низкая |

Про Swift/Xcode внутри ничего нет — нужен в паре с iOS-специфичными навыками.

### 3.2. mattpocock/skills

[github.com/mattpocock/skills](https://github.com/mattpocock/skills) — MIT (Matt Pocock), 329.3k звёзд, коммит 2026-11-25. Небольшие компонуемые навыки, разбиты на `engineering`, `productivity`, `misc`, `in-progress`.

| Пригодится | Что делает |
|---|---|
| `grill-me`, `grilling`, `grill-with-docs` | Жёсткое интервью по плану; второй вариант попутно ведёт глоссарий и ADR |
| `domain-modeling` | GLOSSARY.md и ADR. Очень уместно: в проекте много терминов (автоматическая мысль, искажение, иерархия экспозиции, «части») |
| `to-spec`, `to-tickets`, `implement`, `implement-spec` | Разговор → спецификация → тикеты → реализация |
| `wayfinder` | Планирование объёма, не влезающего в одну сессию |
| `tdd`, `diagnosing-bugs`, `code-review` | Аналоги навыков superpowers |
| `codebase-design`, `improve-codebase-architecture` | «Глубокие модули», поиск мест для упрощения |
| `prototype` | Одноразовый прототип для проверки модели состояния или UI |
| `research` | Исследование по первичным источникам с записью в репозиторий |
| `handoff`, `writing-for-agents` | Передача контекста, написание AGENTS.md/CLAUDE.md |
| `git-guardrails-claude-code` | Хуки, блокирующие опасные git-команды |

Не пригодятся: `migrate-to-shoehorn`, `setup-pre-commit` (Husky/Prettier), `scaffold-exercises`, `setup-ts-deep-modules` — они про TypeScript и курсы автора.

`tdd`/`diagnosing-bugs`/`code-review` пересекаются с superpowers. Ставить оба набора целиком — значит получить дубли триггеров; лучше выбрать один набор как основной процесс и добрать из второго недостающее.

### 3.3. Навыки и правила именно для Swift/SwiftUI/iOS

| Репозиторий | Лицензия | Звёзды | Коммит | Что внутри |
|---|---|---|---|---|
| [twostraws/SwiftUI-Agent-Skill](https://github.com/twostraws/SwiftUI-Agent-Skill) | MIT (Paul Hudson) | 6.4k | 2026-10-26 | `swiftui-pro`: современные API, навигация, состояние, анимации, производительность, VoiceOver; ловит типовые ошибки LLM (устаревшие API, кнопки без доступности) |
| [twostraws/SwiftData-Agent-Skill](https://github.com/twostraws/SwiftData-Agent-Skill) | MIT | н/п | 2026-10-19 | `swiftdata-pro` |
| [twostraws/Swift-Concurrency-Agent-Skill](https://github.com/twostraws/Swift-Concurrency-Agent-Skill) | MIT | н/п | 2026-05-17 | `swift-concurrency-pro` |
| [twostraws/Swift-Testing-Agent-Skill](https://github.com/twostraws/Swift-Testing-Agent-Skill) | MIT | н/п | 2026-05-17 | `swift-testing-pro` |
| [twostraws/SwiftAgents](https://github.com/twostraws/SwiftAgents) | **нет файла лицензии** | н/п | 2026-03-05 | Один `AGENTS.md` — краткий свод правил (iOS 26, Swift 6.2, `@Observable`, без UIKit, без сторонних библиотек без спроса). Удобная основа для своего AGENTS.md, но лицензии нет — писать свой по мотивам |
| [AvdLee/SwiftUI-Agent-Skill](https://github.com/AvdLee/SwiftUI-Agent-Skill) | MIT (Antoine van der Lee) | 3.9k | 2026-11-06 | `swiftui-expert-skill`: состояние, композиция, производительность, графики, Liquid Glass, доступность, разбор трасс Instruments |
| [AvdLee/Swift-Concurrency-Agent-Skill](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) | MIT | н/п | 2026-11-06 | Гонки данных, акторы, миграция на Swift 6 |
| [AvdLee/Swift-Testing-Agent-Skill](https://github.com/AvdLee/Swift-Testing-Agent-Skill) | MIT | н/п | 2026-04-22 | Swift Testing, миграция с XCTest |
| [AvdLee/Core-Data-Agent-Skill](https://github.com/AvdLee/Core-Data-Agent-Skill) | MIT | н/п | 2026-03-02 | Нужен только при выборе Core Data |
| [Dimillian/Skills](https://github.com/Dimillian/Skills) | MIT (Thomas Ricouard) | 4.0k | 2026-03-29 | `swiftui-ui-patterns`, `swiftui-view-refactor` (MV вместо MVVM), `swiftui-performance-audit`, `swiftui-liquid-glass`, `swift-concurrency-expert`, `ios-debugger-agent` (работает через XcodeBuildMCP), `app-store-changelog`. Часть навыков заточена под Codex |
| [CharlesWiltgen/Axiom](https://github.com/CharlesWiltgen/Axiom) | MIT | 1.2k | 2026-11-08 | Большой плагин: по README 289 навыков, 44 агента, 18 команд; есть разделы health, data, accessibility, payments, shipping, testing, и свои утилиты сборки, логов и UI-проверки симулятора. Мощно, но тяжело — расходует контекст |
| [getsentry/XcodeBuildMCP](https://github.com/getsentry/XcodeBuildMCP) (то же по адресу `cameroncooke/XcodeBuildMCP`) | MIT (Cameron Cooke) | 6.4k | 2026-10-22 | MCP-сервер и CLI: сборка, тесты, запуск в симуляторе. Без него агент не может проверить свою работу |
| [efremidze/swift-patterns-skill](https://github.com/efremidze/swift-patterns-skill) | MIT | н/п | 2026-03-16 | `swift-patterns`: состояние, навигация, тесты |
| [steipete/agent-rules](https://github.com/steipete/agent-rules) | MIT (Peter Steinberger) | н/п | 2026-04-27 | Правила `.mdc`: `modern-swift`, `swift-observable`, `swift-testing-playbook`, `swift6-migration` |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | CC0-1.0 | н/п | 2026-05-30 | Сборник правил для Cursor, включая Swift; качество неровное |

**Важно:** все эти агентные инструменты требуют macOS с Xcode. Сборка, симулятор и снапшот-тесты на Linux невозможны.

### 3.4. Рекомендуемый комплект

1. **Процесс:** `obra/superpowers` *или* инженерные навыки `mattpocock/skills` — один как основной. Из второго добрать: `domain-modeling` и `grill-with-docs` (если основной superpowers).
2. **SwiftUI:** `twostraws/SwiftUI-Agent-Skill` (основной) — или `AvdLee/SwiftUI-Agent-Skill`; оба сразу дублируют друг друга.
3. **Данные:** `twostraws/SwiftData-Agent-Skill` (при выборе SwiftData).
4. **Конкурентность и тесты:** `AvdLee/Swift-Concurrency-Agent-Skill` + `twostraws/Swift-Testing-Agent-Skill`.
5. **Сборка и проверка:** `XcodeBuildMCP` — обязательно.
6. **Свой `AGENTS.md`/`CLAUDE.md`** по образцу `twostraws/SwiftAgents`: целевая iOS, запрет на новые зависимости без спроса, правила локализации (все строки через String Catalog, русский — базовый), правила работы с чувствительными данными.
7. Axiom — попробовать позже, если не хватит глубины (HealthKit, StoreKit, публикация).

---

## 4. Лицензионные выводы

### 4.1. Что можно брать как код

| Лицензия | Репозитории | Обязательства |
|---|---|---|
| **MIT** | Pulse, DailyVox, nano-buddha, open-habit, chain, drift, ibreathe, syncups, Spezi*, HealthGPT, TCA и все библиотеки Point-Free (кроме isowords), GRDB, rive-ios, exyte/Chat, supabase-swift, все перечисленные agent skills с LICENSE | Сохранить текст лицензии и строку копирайта в копиях кода. В приложении — экран «Лицензии открытого ПО» |
| **Apache-2.0** | lottie-ios, LiveKit (клиент и сервер), Jitsi, HorizonCalendar, Silent-Bell, swift-testing, firebase-ios-sdk, swift-transformers | То же + сохранить файл NOTICE, если он есть; пометить изменённые файлы. Даёт патентную лицензию |
| **BSD-3-Clause** | ResearchKit, CareKit | Текст лицензии в документации бинарной поставки; нельзя использовать имя Apple для продвижения |
| **BSD-2-Clause** | daily-client-ios | Текст лицензии в поставке |
| **CC0-1.0** | awesome-cursorrules | Нет |

Практика: вести файл `THIRD_PARTY_LICENSES.md` и экран в настройках (в шаблоне Spezi для этого используется пакет swift-package-list). Если копируется не пакет, а фрагмент кода из приложения-образца — в заголовке файла оставить копирайт автора и ссылку на источник.

### 4.2. Что только как идею

| Причина | Репозитории |
|---|---|
| **GPL-3.0** — производная работа обязана быть под GPL; к тому же условия App Store плохо совместимы с GPL | Quirk, FreeCBT, MoodSnap, pilgrim-ios, KHabit, habitica-ios |
| **AGPL-3.0** — то же плюс обязанность открыть код при сетевом использовании | Mirror, Prism, IceCubesApp, Medito |
| **Некоммерческие** | odozi (PolyForm Noncommercial), habit-diary (CC BY-NC 4.0) |
| **Нет лицензии** — все права у автора | imrichardwu/mood, dainfloop/how-we-feel, Rakkai/habbit, jdtzmn/repeat, twostraws/SwiftAgents, anthropics/skills (в корне файла LICENSE нет; лицензии отдельных навыков не проверялись) |
| **Проприетарная при открытом коде** | Stream (video и chat SDK) — только для клиентов Stream; движок Agora — закрытый бинарник |
| **Особая** | isowords — разрешено использовать часть кода в коммерческом проекте, не копирующем игру; целиком — только в учебных целях |

«Как идею» означает: можно изучить, как устроен поток экранов, модель данных, подход — и написать своё с нуля. Нельзя копировать код, тексты, переводы, иллюстрации. Агентам стоит явно запретить открывать GPL/AGPL-репозитории во время написания кода, чтобы не было дословных заимствований.

### 4.3. Риски вне лицензий на код

1. **Содержание практик.** Опросники PHQ-9/GAD-7 — права у Pfizer; другие шкалы (например, опросники Бека) платные. Тексты упражнений из книг охраняются авторским правом. Нужны собственные формулировки, желательно с проверкой у клинического психолога.
2. **Ассеты.** Лицензия библиотеки (Lottie, Rive) не распространяется на файлы анимаций и звуки — у каждого своя.
3. **Санкционная доступность сервисов.** Открытый SDK не гарантирует доступ к облаку вендора (пример — Sentry). Для видеозвонков, бэкенда, аналитики и подписок закладывать варианты с самостоятельным хостингом: LiveKit, Supabase, Jitsi.
4. **Молодые зависимости.** sqlite-data и многие приложения-образцы созданы в 2025–2026 годах, у части 0–15 звёзд. Это образцы для чтения, а не проверенная временем база.
5. **Медицинские заявления.** App Review и законы о медицинских изделиях: не обещать лечение, дать дисклеймер и кризисные контакты.

---

## 5. Итоговые рекомендации

### Топ-5 образцов для чтения

1. [marcusraitner/pulse](https://github.com/marcusraitner/pulse) — MIT; SwiftUI + SwiftData + CloudKit + State of Mind + Foundation Models без сторонних зависимостей.
2. [pointfreeco/syncups](https://github.com/pointfreeco/syncups) — MIT; архитектура, навигация, тестируемость.
3. [StanfordSpezi/SpeziTemplateApplication](https://github.com/StanfordSpezi/SpeziTemplateApplication) — MIT; онбординг, согласие, опросники, расписание.
4. [zamai/open-habit](https://github.com/zamai/open-habit) — MIT; привычки, виджеты, App Intents, экспорт — основа для поведенческой активации.
5. [erosson/freecbt](https://github.com/erosson/freecbt) (+ Quirk) — GPL-3.0; **только как идея** потока КПТ-записи.

Дополнительно: nano-buddha (медитация и дыхание, MIT), drift (графики и анимации, MIT), DailyVox (голосовой дневник, MIT).

### Стартовый набор библиотек

- UI: SwiftUI, Swift Charts, String Catalogs (ru базовый, en позже).
- Архитектура: `@Observable` + swift-dependencies + swift-navigation.
- Хранение: SwiftData (или sqlite-data, если нужен контроль над схемой и шифрованием).
- Здоровье: HealthKit (`HKStateOfMind`, Mindful Minutes) — опционально, по согласию.
- Анимации: нативные SwiftUI; Rive или Lottie — для дыхательного круга и иллюстраций.
- Аудио: AVFoundation.
- Тесты: Swift Testing + swift-snapshot-testing; SwiftLint, SwiftFormat.
- Позже: LiveKit (самостоятельный хостинг) для видео, exyte/Chat + Supabase для чата и бронирования, HorizonCalendar для выбора слотов, SpeziLLM или прямой клиент через свой прокси для ИИ-собеседника.

### Что не удалось проверить

- Звёзды у части репозиториев (ограничение частоты запросов GitHub).
- Точные версии последних релизов библиотек.
- Доступность LiveKit Cloud, Daily, Agora, Stream, RevenueCat, Firebase для российских пользователей и юрлиц.
- Лицензия конкретного образца Apple по State of Mind и условия использования PHQ-9/GAD-7.
- Качество кода приложений-образцов: стек определён по импортам, код построчно не ревьюился.
