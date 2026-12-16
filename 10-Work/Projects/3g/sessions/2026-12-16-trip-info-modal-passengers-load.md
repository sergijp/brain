---
title: "Проект: 3g — модалка «Інформація про рейс» і колонка Макс/Мін пасажирів"
date: 2026-12-16
tags: [3g, work, session]
category: session
project: 3g
status: completed
aliases: ["3g-trip-info-session"]
pinecone_indexed: false
---

## Мета сесії

Дослідити `trip-info-preview` у сусідньому проекті `bustrek-system` і зробити
аналогічну функцію для 3g. Рішення користувача: **не переносити код**, а зробити
власну реалізацію під логіку 3g. Додатково: колонка в списку рейсів з максимальною
та мінімальною кількістю пасажирів на відрізку, із підказкою при наведенні, яка
називає станції.

## Виконано

| Задача | Результат |
|--------|-----------|
| Колонка «Макс / Мін пасажирів» у списку рейсів | ✅ `TripsService::getPassengersLoadForTrips()` — один батч-запит по `ticket_stat_view` на всю сторінку (5 запитів на сторінку незалежно від кількості рядків). Перевірено: 0 розбіжностей на 150 рейсах. Клік відкриває модалку на вкладці «Завантаженість» |
| Модалка «Інформація про рейс» (пункт меню дій рейсу) | ✅ 11 вкладок: Загальне, Канали продажу, Станції, Завантаженість, Матриця A-B, Заповнення місць, Схема автобуса, Фінанси, Втрати, Порівняння, Контроль. Бекенд `TripInfoService` (~860 рядків, ~33 запити), фронт — `trip-info/` |
| Права доступу `trips-info`, `trips-passengers-load` | ✅ Код перевіряє права (маршрут, пункт меню, клікабельність колонки, батч-запит пропускається без права). Переклади в `lang/*/permissions.php`. Самі права створюються вручну в адмінці |

Тести `tests/Feature/TripsPassengersLoadTest.php` (14 тестів, `DatabaseTransactions`) написані, але **не запускались**. Див. «Відкрито».

## Важливі рішення (ADR)

| Рішення | Чому | Альтернативи |
|---------|------|--------------|
| Власна реалізація, а не порт `trip-info-preview` з bustrek-system | Логіка продажів, станцій і прав у 3g відрізняється; порт ніс би чужі припущення | Скопіювати й адаптувати код з bustrek |
| «Заповненість, %» = макс. пасажирів на відрізку ÷ кількість місць | Рішення користувача. Показує пікове навантаження, а не середнє | Пасажиро-км (прибрано: незрозуміла інтерпретація і ненадійні дані) |
| Модалка відкривається як route-based з меню дій, а не окремою кнопкою | Не засмічувати рядок таблиці; узгоджено з Скасувати/Відомість | Окрема кнопка в рядку |
| Імена пасажирів видно кожному, хто має `trips-info` | Погоджено з користувачем: диспетчеру потрібна ідентифікація на місці | Маскування імен |
| Вкладка «Порівняння» показує лише значення (без текстових дельт) | Тижневі таблиці (4 тижні + той самий день тижня) читаються без пояснень; поточний рейс підсвічений | Текстові висновки «на X% вище» |

## Проблеми й як вирішили

| Проблема | Рішення |
|----------|---------|
| Модалка відкривалась як правий drawer, а не по центру | Зайвий другий `Emitter.emit('update-modal-position')` без payload скидав позицію. Прибрано |
| Стилі, згенеровані агентом, не відповідали адмінці | Переписано на існуючі класи проєкту та змінні (`trip-info-modal.scss`) |
| Плейсхолдери `{diff}` не підставлялись у тексті | `TranslationServiceProvider::convert()` переписує `:param` → `{param}`, а laravel-vue-i18n підставляє лише `:param`. Хелпер `tm()` у `tripInfoFormat.js` підставляє обидва варіанти |
| Агент випадково обрізав `lang/*/crud.php` | Відновлено повторним застосуванням правок; перевірено, що diff відносно HEAD містить лише додавання |
| Права `trips-info` / `trips-passengers-load` не видно в UI навіть для `admin` | Бекенд-bypass `Gate::before` працює лише для ролі `admin`; `superAdmin` bypass не має; фронт `hasPermission` бере список із БД (admin і superAdmin отримують `Permission::all()`). Права мають існувати в БД, інакше пункт не з'явиться |
| Тестер відмовився запускати тести на основній БД `3g` | Потрібна окрема `3g_test`. Тести не запущено (блокер, відкрито) |

## Артефакти

- Коміти гілки `driver`: `369be9e4` (функціонал), `6f27e18b` (переклади прав), `5133ec39` (підключення прав). Робоче дерево чисте.
- Бекенд: `app/Services/TripInfoService.php` (новий), `app/Services/TripsService.php` (`getPassengersLoadForTrips`), `app/Crud/Operations/TripInfoOperation.php` (новий), `app/Crud/Operations/ListOperation.php` (хук `afterSearchPaginate`), `app/Http/Controllers/Api/Crud/TripsCrudController.php` (`afterSearchPaginate`, перевірка права), `app/Entities/Tenant/Trip.php` (`getPassengersLoadAttribute`, fallback)
- Фронт: `resources/js/crud/base/columns/PassengersLoadColumn.vue` (новий, тип `passengers_load`, реєстрація в `ColumnsManager.vue`), `resources/js/crud/base/operations/trip-info/` (TripInfo.vue + 14 компонентів/утиліт), `resources/js/crud/config/index.js`, `resources/js/crud/config/operations.js`, `resources/js/router/crud-routes.js` (маршрут `trips.info`), `resources/js/api-bridge.js`
- Стилі: `resources/sass/trip-info-modal.scss` (новий), `resources/sass/app.scss`
- Переклади: `lang/uk/crud.php`, `lang/en/crud.php` (ключ `crud.trip_info_modal`), `lang/uk/permissions.php`, `lang/en/permissions.php`
- Тести: `tests/Feature/TripsPassengersLoadTest.php` (14 тестів, не запущено)
- Команди: `npm run build` (для нових стилів і компонентів), `./vendor/bin/pint` (точково на змінені файли)

## Відкрито

- Створити права `trips-passengers-load` і `trips-info` в адмінці (у БД) і призначити ролям `superAdmin`, `staff`, `carrier` за потреби.
- Запустити `TripsPassengersLoadTest` на окремій БД `3g_test` (або запустити користувачем).
- Вирішити, чи обмежувати «Заповненість» 100%. Зараз рейс 9039 показує 102.1% через додаткові місця.
- Вкладка «Втрати» рахує скасовані бронювання за повною ціною. Приклад: 102 400 на рейсі 10498, переважно прострочені бронювання.
- Рейс 10498 має фіскалізацію 0%. Звірити з ECHECK.
- Звіт профітабельності (`TripsReportService::tripReportProfitability`): повернення завжди 0. Існуючий баг: join іде в порожню legacy-таблицю `returned_tickets` замість `ticket_retuned`. Не виправлено, цю сесію не чіпали.

## Пов'язані нотатки
- [[trip-info]] — архітектурний документ модуля
- [[legacy-controllers]] — `TripsCrudController` (розбиття, ріст файлу)
- [[echeck-fiscal]] — фіскалізація, вкладка «Контроль»
- [[2026-07-06-echeck-module]] — модуль ECHECK
- [[2026-07-29-echeck-third-party-payment]] — `third_party_sale` (виключено з звітів водія)
- [[2026-05-14-route-access-control]] — `StationAccessScope`, який обходить батч-запит
