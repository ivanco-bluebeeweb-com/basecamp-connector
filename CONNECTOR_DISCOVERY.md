# Basecamp Connector — Discovery & Feature Matrix

## 1. Classification of Capabilities

| Capability | Inbound (Imperal -> Basecamp) | Outbound (Basecamp -> Imperal) | Coverage |
| :--- | :---: | :---: | :---: |
| Projects & Workspaces | Write (Create, Update, Archive, Trash) | Read (List, Get) | Both |
| To-do Sets & To-do Lists | Write (Create, Update, Reposition) | Read (List, Get) | Both |
| To-do Items | Write (Create, Update, Complete, Uncomplete) | Read (List, Get) | Both |
| Message Boards & Messages | Write (Post Message, Update) | Read (List, Get) | Both |
| Campfires (Chat) | Write (Post Chat Line) | Read (List Lines) | Both |
| Webhook Subscriptions | Write (Create, Delete) | Receive (Events) | Both |
| People & Users | - | Read (List, Get Profile) | Read-only |
| Health & Stale Audit | Analytical (Inspect Overdue/Stale items) | - | Internal |

---

## 2. Feature Tiers

### Tier 1 — Core Essentials
- `connect_basecamp`: Подключение по Account ID и OAuth / Bearer Token с валидацией через Launchpad API.
- `list_projects`: Получение списка активных/архивированных проектов.
- `get_project`: Детальная информация о проекте (включая ссылки на док-сеты, списки задач и чаты).
- `create_project`: Создание нового проекта с именем и описанием.
- `list_todos`: Просмотр задач в проекте/списке.
- `create_todo`: Создание новой задачи с дедлайном и исполнителем.
- `complete_todo`: Закрытие задачи (маркировка выполненной).
- `uncomplete_todo`: Повторное открытие задачи.

### Tier 2 — Extended Ecosystem Coverage
- `list_todolists`: Списки задач внутри проекта.
- `create_todolist`: Создание нового списка задач в To-do Set.
- `list_messages`: Список сообщений на доске проекта.
- `post_message`: Публикация нового сообщения/анонса.
- `list_campfires`: Просмотр доступных комнат чата (Campfires).
- `post_campfire_line`: Отправка сообщения в Campfire.
- `list_webhooks`: Просмотр активных подписок на вебхуки.
- `create_webhook`: Подписка вебхука на события проекта.
- `list_people`: Просмотр команды и участников проекта.

### Tier 3 — Value-Add Autonomous Tools
- `audit_basecamp_health`: Комплексный аудит аккаунта — количество активных проектов, просроченные задачи, проекты без активности за 30 дней.
