[← Тестирование](Тестирование)

Прогон от 04.11.2026. [Тест-кейсы API](Тест-кейсы-API-настроек-проекта)

| ID | Название | Ожидаемый результат | Фактический результат |
| --- | --- | --- | --- |
| TC-SET-01 | Успешное получение настроек | 200 OK, JSON с настройками. | Подтверждено в `ProjectSettingsControllerTests`. |
| TC-SET-02 | Проверка структуры ответа | Наличие полей rules, exclude, llm. | Структура подтверждена в автотестах (проверяются поля rules, exclude, default_exclude, llm, fail_on). |
| TC-SET-03 | Запрос без авторизации | 401 Unauthorized, auth_required. | Проверка через Swagger UI и curl вернула 401 `auth_required`. |
| TC-SET-04 | Невалидный формат ID | 422 `validation_error`, код поля `invalid_type`. | MockMvc вернул 422 с `invalid_type` в деталях ошибки. |
| TC-SET-05 | Несуществующий проект | 404 Not Found, not_found. | Проверено в автотестах. Сервер возвращает 404. |
| TC-SET-06 | Чужой проект | 404 Not Found. | Общий ответ 404 проверен в контроллерном тесте. На стенде проверку с двумя сессиями не завершили. |

Контроллерный набор: 10 тестов, 0 ошибок, `BUILD SUCCESS`. Ручные авторизованные запросы на локальном HTTP не завершены из-за cookie с `Secure`.

## Скриншоты

**Контроллерные тесты**

![Maven: 10 тестов, BUILD SUCCESS](https://raw.githubusercontent.com/wiki/Alexge554/tpivt7_26.tp_ivt_team7_2026/images/testing/project-settings-maven.png)

**Запрос без сессии**

![Swagger UI: 401 auth_required](https://raw.githubusercontent.com/wiki/Alexge554/tpivt7_26.tp_ivt_team7_2026/images/testing/project-settings-401.png)
