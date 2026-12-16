---
title: "trip-info — Інформація про рейс і Макс/Мін пасажирів — архітектура"
date: 2026-12-16
tags: [3g, architecture, trips, occupancy]
category: docs
project: 3g
status: active
aliases: ["3g-trip-info"]
pinecone_indexed: false
last_verified: 2026-12-16
---

# trip-info — Інформація про рейс і Макс/Мін пасажирів

## Контекст

Диспетчер і адміністратор бачать у списку рейсів, скільки людей їде на кожному відрізку,
і можуть відкрити повну аналітику рейсу без переходу в звіти. Модуль самостійний: не
залежить від `bustrek-system` (там є схожа функція, але код не переносився).

Два споживачі даних:
- **Колонка списку рейсів** (`passengers_load`): max/min пасажирів по сегментах, батчем на сторінку.
- **Модалка рейсу** (`trips.info`): 11 вкладок аналітики, одна точка входу API.

Заповненість рахується як **макс. пасажирів на відрізку ÷ місць**. Це пікове навантаження,
а не середнє. Пасажиро-км прибрано з UI.

## Діаграма / модель

```
Список рейсів (TripsCrudController)
  afterSearchPaginate($list)
    └─ TripsService::getPassengersLoadForTrips(ids)  → 1 батч-запит на сторінку
         └─ PassengersLoadColumn.vue → клік → trips.info?tab=occupancy

Модалка рейсу
  TripInfoOperation  GET /api/system/trips/{id}/trip-info
    └─ TripInfoService::getTripInfo(Trip)   (~33 запити)
         └─ trip-info/TripInfo.vue + 11 вкладок
```

## Ключові контракти

1. **Права:** `trips-info` для модалки (маршрут `can:trips-info`, пункт меню, клікабельність колонки); `trips-passengers-load` для колонки (без права батч-запит пропускається). Права створюються в БД вручну (`Permission`), у коді не через міграції.
2. **Статуси квитків у навантаженні:** `booked`, `prebooked`, `sold` (`Ticket::visibledStatuses`). Soft-deleted виключені.
3. **No-show виключено:** якщо посадочна станція рейсу вже відмічена (checked), квитки з `checked = 0` не рахуються. Логіка та сама, що `TripsService::getBookedPlaces`.
4. **Місця-«екстра»** (додаткові) рахуються як звичайні.
5. **Трансфери** рахуються як є, без склеювання пари.
6. **Обхід глобальних скоупів:** `TicketScope` і `StationAccessScope` обходяться свідомо, бо колонка та модалка мають показувати повну картину рейсу. Не копіювати цей обхід у звичайні сторінки.
7. **MIN** рахується лише по сегментах, де є пасажири (порожній сегмент не дає мінімум 0).
8. **Заповненість, %** = max по сегменту ÷ місць. Значення понад 100% допустимі (додаткові місця), рішення про обмеження відкрите.

## Callsite-и (точки виклику в коді)

| Файл | Метод/Лінія | Призначення |
|------|-------------|-------------|
| `app/Services/TripsService.php` | `getPassengersLoadForTrips()` L372 | Батч max/min по сегментах для списку рейсів |
| `app/Services/TripsService.php` | `getBookedPlaces()` L257 | Еталон правила no-show, з яким узгоджено батч |
| `app/Http/Controllers/Api/Crud/TripsCrudController.php` | `afterSearchPaginate()` L75 | Заповнює атрибут `passengers_load` для сторінки; перевіряє `trips-passengers-load` |
| `app/Crud/Operations/ListOperation.php` | хук `afterSearchPaginate` | Загальний хук після пагінації, опціональний |
| `app/Entities/Tenant/Trip.php` | `getPassengersLoadAttribute()` L1101 | Fallback-аксесор, якщо хук не спрацював |
| `app/Crud/Operations/TripInfoOperation.php` | `setup` / маршрут | Операція `TRIP_INFO`, `frontend-link` = `trips.info`, `can:trips-info` |
| `app/Services/TripInfoService.php` | `getTripInfo()` L44 | Збирає всі блоки; приватні `buildSummary` L119, `buildSalesChannels` L166, `buildTimeline` L234, `buildOccupancy` L263, `buildOdMatrix` L304, `buildSeatFilling` L334, `buildBusLayout` L383, `buildFinance` L428 |
| `resources/js/crud/base/columns/PassengersLoadColumn.vue` | тип `passengers_load` | Колонка; реєстрація в `ColumnsManager.vue` |
| `resources/js/crud/base/operations/trip-info/TripInfo.vue` | корінь модалки | Табуляція 11 вкладок |
| `resources/js/crud/base/operations/trip-info/tripInfoFormat.js` | `tm()` | Підстановка і `:param`, і `{param}` у перекладах |

## Матриці видалень / станів (опційно)

| Подія | Вплив на колонку | Вплив на модалку |
|-------|------------------|------------------|
| Квиток soft-deleted | Не рахується | Не показується |
| Пасажир не сів (no-show, станція відмічена) | Не рахується | Потрапляє у «Втрати» (no-show за каналом) |
| Бронювання прострочене (`booked`/`prebooked`, не оплачене) | Рахується як заброньоване | Потрапляє у «Втрати» (неоплачені prebooked) |
| Скасоване/анульоване | Не рахується | «Втрати»; сума скасованих рахується за повною ціною (див. відкрите) |

## Gotchas / підводні камені

- **Перекладні плейсхолдери:** `TranslationServiceProvider` переписує `:param` на `{param}`, а laravel-vue-i18n підставляє лише `:param`. Усі тексти модалки з параметрами йдуть через `tm()`.
- **`admin` ≠ `superAdmin`:** бекенд-bypass (`Gate::before`) діє лише для ролі `admin`. Фронт бере права з БД, тож нове право не з'явиться в UI, поки не створено в БД, навіть для `admin`.
- **Скоупи:** `TicketScope` і `StationAccessScope` обходяться лише тут (`withoutGlobalScope`). Не переносити цей обхід у звичайні API без перевірки ролей.
- **Порожній сегмент:** без перевірки MIN дав би 0 і спотворив би колонку.
- **Вартість:** модалка ~33 запити на відкриття. Колонка не викликає модалку, тож на списку це 5 запитів на сторінку.
- **Фінанси:** профітабельність бере `TripsReportService::tripReportProfitability`, де повернення зараз завжди 0 (існуючий баг із legacy-таблицею `returned_tickets`). Вкладка Фінанси успадковує це.
- **Тести не запускались:** `tests/Feature/TripsPassengersLoadTest.php` потребує БД `3g_test`.

## Пов'язані

- [[INDEX]]
- [[legacy-controllers]] — `TripsCrudController` і його розбиття
- [[echeck-fiscal]] — вкладка «Контроль»
- [[2026-12-16-trip-info-modal-passengers-load]] — сесія, де створено модуль
- Tier-2 pointer: `~/.claude/projects/-Users-serhiin-Data-Source-3g/memory/architecture_trip_info.md`
- Сесії з тегом `3g` + `trips`: `~/MyVault/10-Work/Projects/3g/sessions/`
