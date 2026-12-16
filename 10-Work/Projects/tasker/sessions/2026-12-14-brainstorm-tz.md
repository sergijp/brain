---
title: "Проект: tasker — брейншторм і ТЗ сімейного голосового таскера"
date: 2026-12-14
tags: [tasker, work, session]
category: session
project: tasker
status: completed
aliases: []
pinecone_indexed: false
---

# Проект: tasker — брейншторм і ТЗ

## Мета сесії

Продумати власний таскер з голосовим вводом через Telegram, доступом з усіх пристроїв і спільною роботою з дружиною; зафіксувати детальне ТЗ. Коду не писали.

## Виконано

| # | Задача | Результат |
|---|--------|-----------|
| 1 | Брейншторм бази (свій бекенд / Kanboard / Todoist) | обрано власне ядро |
| 2 | Вимоги: доступ, дружина, покупки за місцями, календар | три простори, покупки з галочками в реальному часі |
| 3 | Вибір календарної схеми | лише Apple: webcal → CalDAV |
| 4 | Роль n8n, OpenRouter, агента | n8n — клей, агент через MCP, замінний |
| 5 | Telegram чи PWA | Telegram + один вебзастосунок (Mini App / PWA) |
| 6 | Чеки, вкладення, ідеї, зустрічі | додано як типи записів і функції |
| 7 | Візуальні макети екранів | показано в чаті (чат, покупки, задачі, чек, ідея, зустріч) |
| 8 | Детальне ТЗ | [[tasker-tz]] |
| 9 | Порядок робіт по етапах (15.12) | [[tasker-checklist]] |
| 10 | Запис макетів екранів у vault (16.12) | [[tasker-screens]] |
| 11 | Продовження з іншого пристрою (16.12) | для сесії ввімкнено Remote Control; запасний шлях — нова сесія + «подивись по пам'яті проєкт tasker» |

## Важливі рішення (ADR)

Усі рішення — в [[2026-12-14-arkhitektura-taskera]] (9 рішень).

## Проблеми й як вирішили

- Блокерів не було. Відкриті питання — розділ 15 у [[tasker-tz]].

## Артефакти

- `10-Work/Projects/tasker/docs/tasker-tz.md` — ТЗ
- `10-Work/Projects/tasker/docs/tasker-checklist.md` — чекліст по етапах
- `10-Work/Projects/tasker/docs/tasker-screens.md` — екрани
- `10-Work/Projects/tasker/docs/INDEX.md`
- `10-Work/Projects/tasker/decisions/2026-12-14-arkhitektura-taskera.md`
- `10-Work/Projects/tasker/decisions/INDEX.md`
- Pointer: `~/.claude/projects/-Users-serhiin/memory/architecture_tasker.md`

## Що далі

- Етап 0 у [[tasker-checklist]]: закрити відкриті питання (назва, звернення, домен, n8n), створити бота й групу, отримати ключі.
- Тоді — етап 1: ядро і бот.

## Пов'язані нотатки

- [[tasker-checklist]]
- [[tasker-screens]]

- [[tasker-tz]]
- [[2026-12-14-arkhitektura-taskera]]
- [[maria-tz]] — той самий VPS, n8n і підхід з агентом
