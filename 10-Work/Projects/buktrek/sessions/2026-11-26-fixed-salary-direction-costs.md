---
title: "Проект: buktrek — Фіксована ЗП у вартостях напрямків і заявках"
date: 2026-11-26
tags: [buktrek, work, session]
category: session
project: buktrek
status: completed
aliases: []
pinecone_indexed: false
---

# Фіксована ЗП (`fixed_salary`)

## Мета сесії
Додати поле «Фіксована ЗП» у довідник «Вартості напрямків» (`direction_costs`) і в заявки; автопідстановка з довідника при виборі напрямку (звідки/куди + необов'язковий кордон); віддавати поле в Data API (Swop `getBids`).

## Виконано
- Міграція `2026_11_26_000000`: `direction_costs.fixed_salary decimal(10,2) NULL`; `applications.fixed_salary` + `fixed_salary_currency_id` (FK currencies, nullOnDelete).
- Міграція `2026_11_26_000001`: права `applications-fixed-salary-{read,edit}`, `applications-fixed-salary-currency-{read,edit}`, `applications-listen-fixed-salary-event` (через `forceCreate`).
- Довідник: модель, Request, колонка + поле в `DirectionCostCrudController`.
- Заявка: `$fillable`/casts/activity log, relation `fixedSalaryCurrencyRelation()` + accessor `fixed_salary_currency` (той самий патерн, що в комісії); колонка `fixed_salary_currency` (amount_currency) у списку, поля `fixed_salary` + `fixed_salary_currency_id` у формі; збереження зі списку — `updateCommissionFields()` ключ `fixed_salary_currency: {amount, value}`.
- `lookupDirectionCost`: повертає `fixed_salary`, `fixed_salary_currency_id`, `fixed_salary_currency` (валюта = `direction_costs.currency_id`), toast під окремим правом.
- **Кордон більше не обов'язковий** для підстановки (cost / commission / fixed_salary однаково): спершу точний збіг по `point_id`, інакше — запис із `point_id IS NULL`, інакше нічого.
- Data API: `BidResource` + `fixed_salary`, `fixed_salary_currency` (код), eager-load relation у `Swop\ApplicationController::getBids`.
- Фронт: блоки в `FieldsApplicationManager.vue` і `ApplicationsColumnTable.vue`. `npm run build` ок.

## Важливі рішення (ADR)
| Рішення | Чому |
|---|---|
| У заявці окрема `fixed_salary_currency_id`, у довіднику — спільна `currency_id` | Користувач: валюта та сама, що в записі довідника; у заявці валюту треба зберегти незалежно від amount/commission |
| Fallback на запис без кордону | Рішення користувача: кордон вибрано, але точного запису немає → брати запис без кордону |
| Пошук без кордону для всіх трьох сум | Щоб логіка підстановки не розходилась |
| `can()` для `edit` нової колонки | `hasPermissionTo()` кидає виняток на неіснуючому праві і не проходить Gate::before |

## Проблеми й як вирішили
- `php artisan tinker file.php` висить в очікуванні stdin → запускати `tinker < file.php`; `use`-рядки в tinker конфліктують з аліасами — писати FQCN.
- Якщо знайдений запис довідника має `fixed_salary = NULL`, підстановка обнуляє ЗП у заявці (так само поводиться комісія) — свідомо залишено.

## Артефакти
- Перевірка (tinker, транзакція з rollback): exact → 700; без кордону → 500; інший кордон → fallback 500; збереження `123.45 USD`; BidResource віддає поле.
- Міграції прогнані на локальній БД.
- **Браузерний тест (buktrek.loc):** довідник — поле/колонка, збереження 800.00; форма нової заявки — без кордону підтягнуло 450 EUR (запис point_id NULL), з кордоном Порубне — 800 EUR, toast з ЗП; форма редагування — 650 UAH збережено; інлайн у списку — сума і валюта зберігаються; Data API `POST /api/swop/get-bids` віддає `fixed_salary`/`fixed_salary_currency`. Тестові дані прибрано. Не перевірено: lookup зі зміни міст у рядку списку (бекенд той самий).
- Дрібне, не наше: toast підстановки на новій заявці пише «Заявка undefined» (немає id).
- Trello MCP не автентифікований у сесії — картки не заведено.

## Пов'язані нотатки
- [[2026-09-15-direction-costs-crud]]
- [[2026-09-15-application-commission-fields]]
