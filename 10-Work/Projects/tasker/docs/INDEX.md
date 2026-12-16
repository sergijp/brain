---
title: "Таскер — docs INDEX"
date: 2026-12-14
tags: [tasker, docs, index]
category: docs
project: tasker
status: planned
aliases: ["tasker-docs-index"]
pinecone_indexed: false
---

# Таскер — документація (точка входу)

Сімейний голосовий таскер для двох: задачі, покупки, ідеї, зустрічі. Ввід голосом, текстом, фото через Telegram; списки — Mini App / PWA; Календар Apple.

| Тема | Документ | Статус |
|------|----------|--------|
| ТЗ / архітектура (повне) | [[tasker-tz]] | planned |
| ✅ Чекліст і порядок робіт | [[tasker-checklist]] | planned |
| Екрани (макети з брейншторму) | [[tasker-screens]] | planned |
| Рішення (ADR) | [[2026-12-14-arkhitektura-taskera]] | accepted |

## Швидкі факти
- **Стан:** лише проєктування, коду немає (2026-12-16); наступний крок — етап 0 у [[tasker-checklist]]
- **Користувачі:** власник + дружина, обоє iPhone / Apple; три простори — Моє, Дружини, Спільне
- **Стек:** FastAPI + PostgreSQL + MCP (ядро), n8n AI Agent + OpenRouter, Groq Whisper, Vue 3 PWA / Telegram Mini App
- **Сервер:** Hostinger VPS, Docker
- **Trello-дошки для проєкту немає** — питати власника перед заведенням
