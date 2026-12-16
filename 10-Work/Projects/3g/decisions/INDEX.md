---
title: "3g — Architectural Decision Records"
date: 2026-05-08
tags: [3g, adr, index]
category: docs
project: 3g
status: active
aliases: ["3g-adr", "3g-decisions"]
pinecone_indexed: false
---

# 3g — ADR Index

Архітектурні рішення по 3G-SITE. Формат — `YYYY-MM-DD-<short-slug>.md` за шаблоном `~/MyVault/templates/Project-Decision-ADR.md`.

## Активні рішення

| Дата | Slug | Суть |
|------|------|------|
| 2026-05-14 | [[2026-05-14-route-access-global-scope]] | Global scope на Trip для route access control |
| 2026-08-24 | [[2026-08-24-app-api-adapter-guards]] | Захист і сумісність мобільного API — у адаптерах, не в коді сайту |
| 2026-12-16 | [[2026-12-16-baggage-separate-entity]] | Багаж — окрема сутність `baggage`, а не рядок `tickets`; Order як кошик |

## Як заводити ADR

1. Скопіюй `~/MyVault/templates/Project-Decision-ADR.md` сюди як `YYYY-MM-DD-<slug>.md`.
2. Заповни контекст, рішення, альтернативи, наслідки.
3. Додай рядок у цей INDEX.
4. У session-нотатці, де прийнято рішення, постав wiki-link на ADR замість inline-таблиці.

## Пов'язані

- [[../docs/INDEX]]
- [[../project-overview]]
