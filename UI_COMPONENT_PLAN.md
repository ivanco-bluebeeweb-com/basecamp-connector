# Basecamp Connector — UI Component Plan

## 1. Left Sidebar Architecture (slot="left")
Сайдбар строится строго по `UI_INTERFACE_STANDARD.md`:
- **Без карточек (`ui.Card`) в сайдбаре**: контейнеры только `ui.Stack` с `gap` и `ui.Divider`.
- **Полная ширина**: корневой стек и вложенные формы растянуты через `align="stretch"`.
- **Трёхрежимный вход**:
  1. Кнопка первичного входа `Sign in with Basecamp (OAuth / SSO)` (`variant="primary"`, `icon="login"`).
  2. Разделитель `ui.Divider()`.
  3. Форма подключения по токену / API с четкими `variant="label"` текстами и контекстными `placeholder`.
  4. Разделитель и кнопка справки `_help_modal()`.
  5. Единственная вторичная кнопка `App settings` (`variant="secondary"`, `icon="settings"`) в самом низу панели.

## 2. Settings Screen (panels_settings.py)
- Центрированный экран настроек аккаунта.
- Список подключенных аккаунтов с маскированными токенами.
- Возможность безопасного отключения аккаунта (`disconnect_basecamp`) с предупреждением об удалении сохраненных секретов.
