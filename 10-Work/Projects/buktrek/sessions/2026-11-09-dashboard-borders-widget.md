---
title: "Проект: buktrek — віджет дашборду «Перетин кордонів»"
date: 2026-11-09
tags: [buktrek, work, session, dashboard]
category: session
project: buktrek
status: completed
aliases: []
pinecone_indexed: false
---

# Віджет дашборду «Перетин кордонів»

## Мета сесії
Отримати за вибраний місяць кількість авто (заявок), що перетнули конкретний кордон, з розрізом по перевізнику або замовнику.

## Виконано
- Розібрано джерело даних: кордон заявки = `applications.point_id` → `points` (заповнено ~90–100% заявок за останні місяці). `border_crossing_points` — це довідник міст/локацій, попри назву; рядок `applications.border_crossing_point` — legacy.
- Обговорено варіанти (доробити «Напрямки» vs окремий віджет) → обрано **окремий віджет суто по кордонах**.
- Бекенд: `GET /api/system/dashboard/borders` → `DashboardController::borders` → `DashboardService::getBorders` + `BordersRequest`. Drill-down: `point_id` у `TicketsRequest`/`getTickets`.
- Фронт: `resources/js/components/dashboard/timeline/BordersStats.vue` у `TimelineView` (після «Напрямків»), `api-bridge` (`getBorders`, `getBorderTickets`), переклади `borders_*` у `lang/uk|en/dashboard.php`.
- Перевірка: tinker за 2026-10 — 146+63+1+2 = 212 заявок, drill-down збігається по кожному кордону і з фільтром замовника; HTTP 200, кривий period → 422; Pint ок; `npm run build` ок.

- Дефолтний замовник: `customers.default` (міграція, модель, toggle + чекбокс у довіднику замовників, роут `customers/{id}/toggle-default`); віджет відкривається з КОКА-КОЛА + Буковина Трек. Локально прапорці виставлено, на проді — виставити в довідниках після міграції.

- Вибір місяця: самописний `<select>` (лише рік назад) замінено на календар `vue-datepicker-next` `type="month"` у стилі GanttView — будь-який рік, локаль uk, майбутнє до поточний+1.

- Ущільнення табу Timeline: спільна панель фільтрів (місяць / перевізник / замовник, дефолти для всіх віджетів), статуси заявок і водіїв — одна картка з перемикачем, бублик-дубль прибрано, Напрямки/Кордони/Coca-Cola — картка з вкладками. Перевірено в браузері: цифри узгоджені між віджетами й drill-down.

## Важливі рішення
| Рішення | Чому |
|---|---|
| Окремий віджет, а не режим у «Напрямках» | Користувачу потрібен підсумок по кордону без розбиття на напрямки |
| Місяць по `loading_date` | Фактичної дати перетину в БД немає; так само рахує весь дашборд |
| Основне число — заявки (рейси), поруч — унікальні тягачі | Один тягач може пройти кордон кілька разів за місяць |
| «Без кордону» як окрема картка `point_id=0` | Сума карток = загальна кількість заявок |
| Дефолтний замовник окремим прапорцем `customers.default`, як у перевізників | Налаштовується з UI без коду; діє лише у віджеті «Кордони», щоб не змінювати решту дашборду |
| Календар `vue-datepicker-next` замість select | Стандарт проєкту (Gantt), дозволяє вибрати будь-який рік |
| Усе групування в межах Timeline, без нового табу | Вимога користувача; спершу помилково почав окремий таб «Аналітика» — зупинено |
| Дефолт Кока-Коли для всіх віджетів Timeline | Рішення користувача |
| Бублик прибрано | Той самий запит, що й «Статуси водіїв» |
| `active=1` у getBorders | Збіг із `baseQuery()`, через який іде drill-down |

## Проблеми й як вирішили
- **Назва кордону приходила як масив** — alias `point_name` перехоплював `Application::getPointNameAttribute`. Перейменовано в `border_name` (та сама пастка, що з `carrier_name` у directions).
- **Селекти перевізника й замовника виглядали однаковими** — без підписів, а дефолтний перевізник «UAB GLOBAL OCEAN LINK LITHUANIA» майже тезка замовника. Додано підписи з іконками «Перевізник»/«Замовник».
- **Після зміни місяця селект перевізника скидався на «Всі»**, а дані лишались по дефолтному — `carrier_id` з query повертався рядком `"135"`, фронт порівнював строго. `getBorders` кастує в int, фронт — `Number()`.
- **Дефолти не застосовувались на фронті** — `DashboardController::filters` віддає тільки перелічені ключі; додано `carriers/defaultCarrierId/defaultCustomerId`.
- **7 падінь `RoutesStatusesTest`** — існували й до змін (перевірено через `git stash`); заведено окрему картку в Trello Backlog.

## Артефакти
- `app/Services/Dashboard/DashboardService.php` — `getBorders`, `point_id` у `getTickets`
- `app/Http/Requests/Dashboard/BordersRequest.php` (новий), `TicketsRequest.php`
- `app/Http/Controllers/Api/Dashboard/DashboardController.php`, `routes/api.php`
- `resources/js/components/dashboard/timeline/BordersStats.vue` (новий), `TimelineView.vue`, `api-bridge.js`
- Не закомічено. Перевірено в браузері: 10.2026 без фільтра 212 (146/63/1/2), клік → 146 заявок.
- Побічно: у DirectionsStats селект перевізника показує «0» — картка в Trello Backlog.

## Пов'язані нотатки
- [[dashboard-api]] — контракт №11 Borders
- [[2026-06-22-dashboard-kpi-directions-currency-drilldown]]
