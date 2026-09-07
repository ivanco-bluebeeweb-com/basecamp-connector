# Basecamp Connector — Authentication & Credentials Standard

## 1. Supported Authentication Mechanisms

Basecamp (37signals) использует централизованный сервис авторизации **Launchpad**:

1. **OAuth 2.0 Web Flow**:
   - Authorization URL: `https://launchpad.37signals.com/authorization/new`
   - Token Exchange: `https://launchpad.37signals.com/authorization/token`
   - Scope: `read_write` по умолчанию на выбранные аккаунты пользователя.
   - Verification endpoint: `https://launchpad.37signals.com/authorization.json`
2. **Personal Access Token / Bearer Token**:
   - Токен пользователя передается в заголовке `Authorization: Bearer <access_token>`.
   - Необходим `account_id` (числовой идентификатор аккаунта Basecamp).
3. **Machine-to-Machine / Client Credentials**:
   - Интеграция через зарегистрированное приложение в Launchpad с `client_id` и `client_secret` для фоновых серверных интеграций.

---

## 2. Token Lifecycle & Error Handling

- **Header requirements**:
  - `Authorization: Bearer <token>`
  - `User-Agent: Imperal-Cloud-Basecamp-Connector (support@imperal.io)` (ОБЯЗАТЕЛЕН по спецификации Basecamp API)
- **Token Expiration**:
  - Токены Basecamp OAuth обновляются через `refresh_token` при получении HTTP 401.
  - Коннектор перехватывает 401 и возвращает четкое сообщение с предложением переподключить аккаунт или обновить токен.
- **Storage**:
  - Все токены и credentials сохраняются исключительно в `ctx.secrets` под ключом `basecamp_connections`.
  - Секреты никогда не логируются и маскируются в UI (`_mask()`).
