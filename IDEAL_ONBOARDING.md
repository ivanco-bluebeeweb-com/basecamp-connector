# Basecamp Connector — Ideal Onboarding Flow

## 1. User Journey
1. **Открытие коннектора**: Пользователь переходит в панель Basecamp Connector на Imperal Cloud.
2. **Выбор способа входа**:
   - Вариант А: Быстрый вход через браузер **Sign in with Basecamp (OAuth / SSO)**.
   - Вариант Б: Прямой ввод **Account ID** и **Personal Bearer Token** (для разработчиков и команд).
   - Вариант В: **Client Credentials** (Client ID / Client Secret) для автоматических серверных фоновых задач.
3. **Проверка подключения**: Коннектор делает тестовый запрос к `https://launchpad.37signals.com/authorization.json` и проверяет доступ к указанному `account_id`.
4. **Успешный онбординг**: Сохранение зашифрованных учетных данных в `ctx.secrets`, отображение аккаунта в левом сайдбаре и моментальный доступ к управлению проектами, задачами и сообщениями.

---

## 2. Help Modal Guidance
В модальном окне `_help_modal()` ("How do I set this up?") пользователь видит четкую 3-шаговую инструкцию:
1. Войдите в свой аккаунт Basecamp и найдите ваш числовой `account_id` в URL браузера (`basecamp.com/9999999/...`).
2. Сгенерируйте токен доступа в Launchpad Integrations (`launchpad.37signals.com/integrations`).
3. Введите Account ID и токен в форму слева и нажмите Connect Basecamp.
