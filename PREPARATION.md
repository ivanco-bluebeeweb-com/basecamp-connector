# Basecamp Connector — Preparation & Architecture

**Service**: Basecamp (37signals)  
**Target API**: Basecamp 3/4/5 REST API (Flat Routes & Buckets Architecture)  
**Base URL**: `https://3.basecampapi.com/{account_id}/`  
**Auth Endpoint**: `https://launchpad.37signals.com/authorization.json` & `/authorization/token`  
**API Documentation**: `https://github.com/basecamp/bc3-api`

---

## 1. Executive Summary & Market Position
Basecamp (от 37signals) — одна из самых известных в мире платформ для управления проектами и асинхронного взаимодействия распределенных команд. В отличие от тяжелых трекеров с микроменеджментом (Jira, Monday), Basecamp делает фокус на спокойную работу без лишних встреч и уведомлений.
Коннектор Imperal Cloud предоставляет:
- Авторизацию через Launchpad OAuth 2.0 или прямой Personal Access Token;
- Полное управление проектами (создание, чтение, обновление, архивация, корзина);
- Иерархию задач: Проект -> To-do Set -> To-do List -> To-do Item;
- Управление статусом задач (отметить выполненной, открыть заново);
- Доску объявлений (Message Board) и отправку сообщений;
- Campfire чат-линии;
- Регистрацию вебхуков для отслеживания изменений в реальном времени;
- Value-add аудит здоровья проектов и зависших задач.

---

## 2. Ключевые архитектурные особенности API
1. **Flat Routes**: Для чтения, обновления и удаления задач и списков не требуется знать ID родительского проекта или списка. API поддерживает прямые эндпоинты вида `/todos/{id}.json` и `/todolists/{id}.json`.
2. **User-Agent Header**: Обязателен заголовок `User-Agent` формата `AppName (Contact-Info)`. При отсутствии отдается `400 Bad Request`.
3. **JSON Suffix**: Все вызовы обязаны завершаться расширением `.json` (например `/projects.json`).
4. **Пагинация**: Basecamp использует Link Headers с `rel="next"`.
