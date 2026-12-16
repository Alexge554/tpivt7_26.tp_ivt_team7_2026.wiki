Статус: Черновик · Ответственные: Урюпин Николай, Селиверстов Дмитрий · Обновлено: 07.11.2026

Сервер авторевьюера отдаёт REST API на JSON по адресу /api/v1. Эта страница — договорённость фронтенда и бэкенда до реализации. После реализации источником истины становится схема OpenAPI, которую бэкенд на Spring Boot генерирует автоматически через springdoc-openapi (/swagger-ui.html и /v3/api-docs); расхождения с этой страницей исправляются здесь.

> **MVP:** анализ выполняет только статические правила (22), LLM не вызывается. Код выбирается так: проект (привязан к репозиторию) → Pull Request из списка. Отчёт — только JSON. Методы и поля, которые появятся после MVP, оставлены в описании и помечены «после MVP».

## Общие правила

| Параметр | Значение |
|---|---|
| Базовый адрес      | https://\[адрес стенда\]/api/v1                                                                                                                                             |
| Формат             | JSON в UTF-8                                                                                                                                                                |
| Идентификаторы     | UUID v4                                                                                                                                                                     |
| Дата и время       | ISO 8601 в UTC: 2026-10-05T14:30:00Z                                                                                                                                        |
| Доступ             | Только после входа через GitHub: сессионная cookie. Без неё все методы, кроме вебхука GitHub и /health, возвращают 401; права по ролям — на странице «Роли и права доступа» |
| Постраничный вывод | Параметры page (с 1) и page_size (по умолчанию 50, не больше 100); ответ {"items": \[...\], "total": 120, "page": 1, "page_size": 50}                                       |
| Версия             | В пути (/v1). Несовместимые изменения — только в /v2                                                                                                                        |

## Ошибки

Любая ошибка возвращается в одном формате:

{"error": {"code": "pr_too_large","message": "В Pull Request больше 3000 файлов.","details": { "limit_files": 3000, "actual_files": 3412 }}}

| HTTP | code | Когда |
|---|---|---|
| 400      | bad_request            | Некорректный запрос: тело не JSON, нет обязательных полей                                             |
| 401      | auth_required          | Действие требует входа, а сессии нет                                                                  |
| 401      | invalid_signature      | Неверная подпись вебхука GitHub                                                                       |
| 403      | forbidden              | Изменяющее действие с чужим анализом или замечанием: отмена, отметка                                  |
| 404      | not_found              | Объект не найден, удалён по сроку хранения или это чужой проект                                       |
| 404      | pull_request_not_found | Pull Request не найден (закрыт, удалён) или у пользователя нет доступа к репозиторию                  |
| 409      | conflict               | Действие невозможно в текущем состоянии (отмена завершённого анализа) или название проекта уже занято |
| 409      | app_not_installed      | GitHub App авторевьюера не установлен в репозиторий (при создании проекта или отключён позже)         |
| 413      | pr_too_large           | В Pull Request больше 3 000 файлов                                                                    |
| 422      | validation_error       | Поля запроса не прошли проверку; в details — список полей                                             |
| 422      | no_supported_files     | В Pull Request нет файлов Java или TypeScript для проверки (после пропусков)                          |
| 500      | internal_error         | Внутренняя ошибка сервера                                                                             |
| 502      | github_unavailable     | GitHub не отвечает или вернул ошибку                                                                  |

## Список методов

| Метод | Путь | Назначение | Приоритет |
|---|---|---|---|
| GET       | /me                                         | Текущий пользователь или признак гостя                                      | Must          |
| GET       | /config                                     | Настройки сервера для интерфейса: лимиты проверки Pull Request, признак LLM | Must          |
| GET       | /github/repositories                        | Репозитории пользователя с подключённым GitHub App (форма «Новый проект»)   | Must          |
| GET       | /projects                                   | Список своих проектов (блок «Проект» и меню «Проекты»)                      | Must          |
| POST      | /projects                                   | Создать проект, привязанный к репозиторию                                   | Must          |
| GET       | /projects/{id}                              | Проект                                                                      | Must          |
| PATCH     | /projects/{id}                              | Переименовать проект                                                        | Should        |
| GET       | /projects/{id}/pull-requests                | Открытые и черновые PR репозитория проекта                                  | Must          |
| GET       | /projects/{id}/pull-requests/{number}/files | Карточка и список файлов PR до запуска (блок «Файлы Pull Request»)          | Must          |
| GET       | /projects/{id}/analyses                     | История анализов проекта                                                    | Could         |
| POST      | /analyses                                   | Запустить анализ                                                            | Must          |
| GET       | /analyses/{id}                              | Статус, прогресс и сводка                                                   | Must          |
| POST      | /analyses/{id}/cancel                       | Отменить анализ                                                             | Must          |
| GET       | /analyses/{id}/findings                     | Замечания с фильтрами                                                       | Must          |
| GET       | /analyses/{id}/report.json                  | Отчёт целиком в JSON                                                        | Must          |
| GET       | /findings/{id}                              | Одно замечание с фрагментом кода (боковая панель)                           | Must          |
| POST      | /findings/{id}/feedback                     | Отметка «ложное срабатывание» или «исправлено»                              | Should        |
| DELETE    | /findings/{id}/feedback                     | Снять отметку                                                               | Should        |
| GET       | /rules                                      | Каталог правил                                                              | Must          |
| GET       | /rules/{rule_id}                            | Правило с описанием и примерами                                             | Should        |
| POST      | /github/webhook                             | Приём событий GitHub                                                        | Must          |
| GET       | /health (без /api/v1)                       | Проверка работоспособности: БД, очередь, сервис типов                       | Must          |
| GET       | /analyses/{id}/report.sarif                 | Отчёт в SARIF 2.1.0                                                         | После MVP     |
| PUT       | /projects/{id}/settings                     | Сохранить профиль настроек проверки проекта                                 | После MVP     |
| GET       | /projects/{id}/settings.yml                 | Профиль в виде файла .reviewer.yml                                          | После MVP     |
| POST      | /findings/{id}/fix                          | Запросить проверенное исправление (LLM)                                     | После MVP     |

GET /me — 200 {"user": null} для гостя (интерфейс переходит на экран входа) или 200 {"user": {"id": "…", "login": "…"}} для вошедшего; ошибкой не считается.

GET /config — {"llm": {"enabled": false}, "limits": {"files": 3000, "file_mb": 1, "preview_files": 50}}. В MVP llm.enabled всегда false: интерфейс показывает проверки с LLM неактивными. После MVP добавятся llm.available и llm.provider_kind.

GET /rules — правила каталога; у каждого check_type: static (решение принимает код, 22 правила) или llm (нужна языковая модель: SEC-003, REL-002). В MVP выполняются только static.

## Проекты и Pull Request

GET /github/repositories — репозитории, к которым у пользователя есть доступ на GitHub и к которым подключён GitHub App: {"items": \[{"full_name": "acme/shop-backend", "private": true}\], "install_url": "https://github.com/apps/\<app\>/installations/new"}. install_url — ссылка «Подключить ещё».

GET /projects — проекты текущего пользователя, недавно использованные сверху: {"items": \[{"id": "…", "name": "shop-backend", "repo_full_name": "acme/shop-backend", "last_analysis_at": "2026-10-05T14:31:00Z", "last_analysis_id": "…"}\], "total": 3}; параметр q — поиск по названию.

`last_analysis_id` — ID последнего по времени запуска анализа текущего пользователя в этом проекте, срок хранения которого ещё не истёк. Если доступных анализов нет, поле равно `null`. Меню «Проекты» использует этот ID в ссылке на анализ или отчёт.

POST /projects — тело {"name": "shop-backend", "repo_full_name": "acme/shop-backend"}. Ответ 201 с проектом. Ошибки: 422 validation_error (пустое или длиннее 100 символов название), 409 conflict (название уже есть у пользователя), 409 app_not_installed (репозиторий недоступен или без GitHub App). Репозиторий проекта потом не меняется.

GET /projects/{id}/pull-requests — открытые и черновые PR репозитория проекта, updated_at по убыванию, не больше 100; параметр q — поиск по номеру и названию:

{"items": \[{"number": 128, "title": "Оплата заказа картой", "state": "open", "head_ref": "feature/card-payment", "base_ref": "main", "author": "ivanov", "updated_at": "2026-10-22T08:40:00Z"}\], "total": 3}

state: open или draft. Ошибки: 409 app_not_installed (App отключили от репозитория), 502 github_unavailable. Пустой список — не ошибка.

GET /projects/{id}/pull-requests/{number}/files — вызывается главным экраном после выбора PR. Ответ 200:

{"repo": "acme/shop-backend","number": 128,"title": "Оплата заказа картой","state": "open","head_ref": "feature/card-payment","base_ref": "main","head_sha": "3f9c2a1e0b7d4c6a8e5f1b2d3c4a5e6f7a8b9c0d","author": "ivanov","updated_at": "2026-10-22T08:40:00Z","totals": {"changed": 8, "to_check": 4, "skipped": {"not_java_ts": 1, "too_large": 1, "removed": 1, "service": 1}},"files": \[{"path": "src/main/java/shop/order/OrderService.java", "change": "modified", "additions": 42, "deletions": 7, "size_bytes": 18210, "platform": "java", "skip_reason": null},{"path": "web/src/api/generated-api.ts", "change": "modified", "additions": 2103, "deletions": 0, "size_bytes": 1468006, "platform": null, "skip_reason": "file_too_large"}\]}

change: added, modified, removed, renamed. skip_reason: not_java_ts, file_too_large, removed, service_file, declaration_file, no_changes, excluded (служебные каталоги node_modules, dist, build, target, .git, \*.min.js — пропускаются всегда); null — файл будет проверен. Возвращаются все файлы PR; интерфейс показывает первые limits.preview_files (50). Ошибки: 404 pull_request_not_found, 409 app_not_installed, 413 pr_too_large, 502 github_unavailable; отсутствие проверяемых файлов здесь не ошибка — ответ 200 с to_check: 0. Подробные правила — на странице «11. Новая проверка: требования».

## Запуск анализа — POST /analyses

Запрос — application/json:

| Поле | Тип | Обязательное | По умолчанию | Ограничения и ошибки |
|---|---|---|---|---|
| project_id                    | string (UUID v4)                             | да                       | —                | Проект текущего пользователя; из него берётся репозиторий. Не UUID — 422 validation_error; чужой или несуществующий проект — 404 not_found                                                              |
| pull_request_number           | integer                                      | да                       | —                | Целое \> 0, открытый или черновой PR репозитория проекта. Не целое или ≤ 0 — 422; PR нет или он закрыт — 404 pull_request_not_found                                                                     |
| settings                      | object                                       | нет                      | {}               | Настройки этого запуска. В MVP допустим только ключ rules; другие ключи (exclude, llm и т. п.) — 422. {} или отсутствие поля — все 22 статических правила включены                                      |
| settings.rules                | object: ключ — ID правила, значение — object | нет                      | {}               | Ключ вида SEC-001 (шаблон ^(SEC\|REL\|PERF\|MNT)-\d{3}\$) и должен быть в GET /rules. Неизвестный ID — 422. Правила с check_type = llm (SEC-003, REL-002) в MVP игнорируются и всё равно не выполняются |
| settings.rules.\<ID\>.enabled | boolean                                      | да, если правило указано | —                | true — выполнять, false — не выполнять. Не boolean — 422. Правила, которых нет в rules, считаются включёнными. Осталось 0 включённых статических правил — 422                                           |

**Что отправляет фронтенд.** В settings.rules передаются **только выключенные** статические правила с enabled: false; все включены — settings можно не передавать. Сервер принимает и явное enabled: true — это то же, что отсутствие правила в объекте. Поравнение с экраном: снятый флажок правила в блоке «Что проверять» → "\<ID\>": {"enabled": false}; «Выключить все» в группе → такая запись для каждого правила группы. Сервер сохраняет полученный объект как есть в analyses.settings (снимок запуска).

{ "project_id": "c1d2e3f4-0000-4000-8000-000000000001", "pull_request_number": 128, "settings": { "rules": { "SEC-005": { "enabled": false } } } }

Ответ 202 Accepted:

{"id": "7b0c3c2e-5a8f-4d1e-9a51-1f2e3d4c5b6a","status": "queued","created_at": "2026-10-05T14:30:00Z","pull_request": { "url": "https://github.com/acme/shop-backend/pull/128", "number": 128, "head_sha": "9f3c2a1" }}

Сервер заново получает PR (актуальный head) и проверяет лимиты. Ошибки запуска: 404 not_found (чужой или несуществующий проект); 404 pull_request_not_found; 409 app_not_installed; 413 pr_too_large; 422 no_supported_files; 422 validation_error (выключены все правила, несуществующий ID правила); 502 github_unavailable. Загрузка файлов и ZIP-архивов не поддерживается: код берётся только из GitHub.

Ответ 422 на неверные поля — в details.fields список полей с путём, кодом и текстом для пользователя; фронтенд показывает message под соответствующим блоком:

{"error": {"code": "validation_error","message": "Поля запроса не прошли проверку.","details": {"fields": \[{ "path": "settings.rules", "code": "no_rules_enabled", "message": "Включите хотя бы одно правило" },{ "path": "settings.rules.SEC-099", "code": "unknown_rule", "message": "Неизвестное правило SEC-099" }\]}}}

| details.fields\[\].code | Когда |
|---|---|
| required                    | Нет обязательного поля (project_id, pull_request_number, enabled у указанного правила) |
| invalid_type                | Неверный тип или формат: не UUID, не целое число, не boolean, не объект                |
| out_of_range                | pull_request_number ≤ 0                                                                |
| unknown_field               | В settings есть ключ, кроме rules (в MVP)                                              |
| unknown_rule                | Такого ID нет в GET /rules                                                             |
| no_rules_enabled            | После применения settings.rules не осталось включённых статических правил              |

## Откуда фронтенд берёт список правил — GET /rules

Блок «Что проверять» строится по ответу GET /rules (без постраничного вывода, все 24 правила): {"items": \[...\], "total": 24}.

| Поле | Тип | Значение |
|---|---|---|
| id                 | string         | ID правила, например SEC-002                                                                           |
| title              | string         | Название                                                                                               |
| category           | string         | Security, Reliability, Performance, Maintainability — группа в блоке                                   |
| check_type         | string         | static — строка с флажком и меткой «Код»; llm — неактивная строка «LLM · После MVP»                    |
| platforms          | string\[\]     | java, ts_backend, react, angular                                                                       |
| default_severity   | string         | CRITICAL, HIGH, MEDIUM, LOW, INFO                                                                      |
| severity_note      | string \| null | Короткое уточнение серьёзности для каталога: «до CRITICAL», «MEDIUM для токенов»; null — уточнения нет |
| enabled_by_default | boolean        | Состояние флажка при открытии экрана; в MVP у всех статических true                                    |

{"id": "SEC-003", "title": "Отсутствие авторизации для изменяющей операции", "category": "Security", "check_type": "llm", "platforms": \["java", "ts_backend"\], "default_severity": "HIGH", "severity_note": null, "enabled_by_default": true}

Тот же ответ строит каталог правил /rules: поиск и фильтры работают на фронтенде (страница «12. Правила»). Порядок items — по категориям (Security, Reliability, Performance, Maintainability), внутри — по номеру ID.

## Правило целиком — GET /rules/{rule_id}

Страница правила /rules/:ruleId. ID нечувствителен к регистру. Все поля из GET /rules плюс:

| Поле | Тип | Значение |
|---|---|---|
| cwe              | string\[\]     | \["CWE-89"\]; пустой массив — пункт CWE не показывается                                                  |
| description      | string\[\]     | «Что проверяем», по абзацам                                                                              |
| examples         | object\[\]     | platform_label («Java (JDBC)»), language (java, typescript, tsx), bad, good (код), note (string \| null) |
| rationale        | string\[\]     | «Зачем нужна эта проверка», по абзацам                                                                   |
| triggers         | string\[\]     | «Условия срабатывания»                                                                                   |
| exceptions       | string\[\]     | «Когда не срабатывает»                                                                                   |
| llm_role         | string \| null | «Роль LLM»; null — блок не показывается                                                                  |
| recommendation   | string         | «Рекомендация» (тот же текст, что «Как исправить» в карточке замечания)                                  |
| prev_id, next_id | string \| null | Соседние правила в порядке каталога; null у первого / последнего                                         |

Тексты — простой текст, идентификаторы кода в обратных кавычках, HTML не допускается. Неизвестный ID — **404**:

{"error": {"code": "rule_not_found", "message": "Правило SEC-099 не найдено"}}

Пример ответа (сокращён):

{"id": "SEC-002", "title": "Конкатенация данных в SQL-запросе", "category": "Security", "check_type": "static","platforms": \["java", "ts_backend"\], "default_severity": "HIGH", "severity_note": "до CRITICAL", "cwe": \["CWE-89"\],"description": \["SQL-строка собирается через конкатенацию…"\],"examples": \[{"platform_label": "Java (JDBC)", "language": "java", "bad": "String sql = \\SELECT …\\ + email …", "good": "PreparedStatement ps = …", "note": null}\],"rationale": \["Подставленное значение становится частью SQL-команды…"\],"triggers": \["Найден вызов, выполняющий SQL…"\], "exceptions": \["Все части строки — константы…"\],"llm_role": "В MVP правило выполняется без LLM…", "recommendation": "Использовать параметризованные запросы…","prev_id": "SEC-001", "next_id": "SEC-003"}

## Статус анализа — GET /analyses/{id}

Фронтенд опрашивает метод раз в 3 секунды, пока статус queued или running.

{"id": "7b0c3c2e-5a8f-4d1e-9a51-1f2e3d4c5b6a","project_id": "c1d2e3f4-0000-4000-8000-000000000001","source": "web","status": "completed","check_types": \["static"\],"progress": { "stage": "report", "files_total": 120, "files_done": 120 },"started_at": "2026-10-05T14:30:02Z","finished_at": "2026-10-05T14:31:40Z","summary": {"files_analyzed": 118,"files_skipped": \[{ "file": "web/src/big.generated.ts", "reason": "file_too_large" },{ "file": "core/Broken.java", "reason": "parse_error" }\],"findings_total": 6,"by_severity": { "CRITICAL": 1, "HIGH": 2, "MEDIUM": 2, "LOW": 1, "INFO": 0 },"by_category": { "Security": 3, "Reliability": 1, "Performance": 1, "Maintainability": 1 },"rules_disabled": \["SEC-005"\],"rules_not_run_llm": \["SEC-003", "REL-002"\],"duration_sec": 98}}

| status | Значение |
|---|---|
| queued     | В очереди                                                                                                    |
| running    | Выполняется; progress.stage — ingest, parse, rules или report (после MVP добавится llm между rules и report) |
| completed  | Завершён, summary заполнено                                                                                  |
| failed     | Ошибка; в ответе поле error в общем формате                                                                  |
| cancelled  | Отменён пользователем                                                                                        |

rules_disabled — правила, выключенные пользователем; rules_not_run_llm — правила с LLM, которые в MVP не выполняются. В отчёте они показываются в строке «Не проверялись». После MVP в summary добавятся llm_available, llm_requests, llm_cache_hits.

**Шапка отчёта.** Чтобы фронтенд не делал лишних запросов, в ответе GET /analyses/{id} есть также project — {"id": "…", "name": "shop-backend", "repo_full_name": "acme/shop-backend"} — и pull_request — {"number": 128, "title": "Оплата заказа картой", "url": "https://github.com/acme/shop-backend/pull/128", "head_sha": "9f3c2a1"}, а также is_owner (boolean: показывать ли кнопки «Ложное срабатывание» / «Исправлено»). Из этих полей строится подзаголовок отчёта и экрана «Анализ». Анализ, удалённый по сроку хранения, или чужой — 404 not_found.

## Замечания — GET /analyses/{id}/findings

Параметры запроса: severity (можно несколько), category, rule_id, file (поиск по части пути), include_suppressed (по умолчанию false), sort (severity — по умолчанию, или file), page, page_size. Замечания с confidence ниже порога не возвращаются. Фильтр verified — после MVP.

Элемент списка — замечание в формате спецификации (раздел 4) плюс служебные поля API id и feedback:

{"id": "f0e1d2c3-1111-4222-8333-444455556666","rule_id": "SEC-002","check_type": "static","category": "Security","severity": "CRITICAL","confidence": 1.0,"verified": null,"file": "src/main/java/app/UserRepository.java","line_start": 42,"line_end": 42,"snippet": "statement.executeQuery(\\SELECT \* FROM users WHERE id = \\ + id)","message": "Значение из запроса вставляется в SQL напрямую: возможна SQL-инъекция.","recommendation": "Использовать PreparedStatement с параметром ?.","suggested_fix": null,"suppressed": false,"feedback": null}

В MVP verified всегда null (LLM не проверяла), suggested_fix — null.

GET /findings/{id} возвращает то же замечание и поле code — фрагмент файла: строки замечания и по 5 строк контекста сверху и снизу ({"start_line": 37, "lines": \["..."\]}). Код доступен 7 дней; позже code равен null. Метод вызывает боковая панель карточки замечания (/analyses/:id?finding=:findingId).

**Отчёт целиком — GET /analyses/{id}/report.json.** Кнопка «Скачать JSON». Ответ — файл (Content-Disposition: attachment; filename="report-\<проект\>-pr\<номер\>-\<дата\>.json"): {"analysis": \<как GET /analyses/{id}\>, "findings": \[\<все замечания в формате выше, без постраничного вывода и без поля code\>\]}. Фильтры экрана на выгрузку не влияют; замечания с suppressed: true включаются. Анализ не в статусе completed — 409 conflict.

**Соответствие экранам.** Экран «Анализ» — GET /analyses/{id} раз в 3 с; отчёт (макет 03): сводка и строка «Не проверялись» — summary, таблица и фильтры — GET /analyses/{id}/findings; карточка замечания (макет 04) — GET /findings/{id}; оценка — POST / DELETE /findings/{id}/feedback.

## Обратная связь — POST /findings/{id}/feedback

{ "type": "false_positive", "comment": "Тестовый ключ, не секрет" }

type — false_positive или fixed; comment необязателен, до 500 символов. Ответ 201 с сохранённой отметкой. Повторная отметка заменяет предыдущую.



**Профиль проекта — PUT /projects/{id}/settings.** Формат совпадает с файлом .reviewer.yml, только в JSON (спецификация, раздел 4.2):

{"rules": {"SEC-005": { "enabled": false },"MNT-001": { "thresholds": { "low": 10, "medium": 15 } }},"exclude": \["legacy/\*\*", "\*\*/\*.generated.ts"\],"llm": { "enabled": true, "min_confidence": 0.6, "max_requests": 200 },"fail_on": "high"}

**SARIF — GET /analyses/{id}/report.sarif.** Отчёт в SARIF 2.1.0 (уже формирует CLI).

## Качество правил

`GET /api/v1/quality/access` требует входа и возвращает `{"allowed": true}`, если GitHub-логин пользователя есть в `QUALITY_TEAM_LOGINS` (настройка `autoreview.quality.team-logins`). Если логина нет в списке, метод возвращает `{"allowed": false}`, а остальные методы `/api/v1/quality/**` отвечают `404`. При пустом списке доступ закрыт для всех.

Участникам команды доступны статистика правил и её динамика, очередь отметок и изменение решений по ним, проверка порога уверенности LLM и экспорт CSV. Изменение и сброс решения требуют CSRF-токен. См. [контракт методов](https://github.com/Alexge554/tpivt7_26.tp_ivt_team7_2026/blob/master/core/docs/api.md#качество-правил) и [матрицу прав](Роль-и-права-доступа).

## Вебхук GitHub — POST /github/webhook

| Заголовок | Использование |
|---|---|
| X-GitHub-Event      | Обрабатывается только pull_request с действиями opened, synchronize, reopened |
| X-GitHub-Delivery   | Идентификатор доставки; повторная доставка не запускает анализ снова          |
| X-Hub-Signature-256 | Подпись тела; неверная — 401                                                  |

Ответы: 202 — анализ поставлен в очередь; 200 — событие проигнорировано (другое событие или повтор); 401 — неверная подпись.

## Справочники

| Поле | Допустимые значения |
|---|---|
| severity             | CRITICAL, HIGH, MEDIUM, LOW, INFO                           |
| category             | Security, Reliability, Performance, Maintainability         |
| check_type           | static, llm                                                 |
| source               | web, cli, github                                            |
| feedback.type        | false_positive, fixed                                       |
| files_skipped.reason | file_too_large, parse_error, unsupported_encoding, excluded |

## Командная строка (CLI)

CLI работает без сервера и читает настройки из .reviewer.yml. В MVP выполняет только статические правила; флаг --no-llm действует по умолчанию.

reviewer scan \<путь\> \[--config .reviewer.yml\] \[--format text\|json\|sarif\]\[--output \<файл\>\] \[--fail-on critical\|high\|medium\|low\]\[--diff \<ветка\>\]reviewer eval \<набор данных\> --modes static\[,llm,hybrid\] \[--output eval.md\]reviewer rules \[--platform java\|ts-backend\|react\|angular\] \[--type static\|llm\]

Коды возврата: 0 — нет замечаний не ниже порога --fail-on; 1 — есть; 2 — ошибка запуска.

## Открытые вопросы

- Ограничение частоты запросов (rate limit) для POST /analyses: нужно ли в MVP.

- Прогресс: достаточно ли опроса раз в 3 секунды или нужен поток событий (SSE).

- Решено: вход через GitHub обязателен, гость видит только экран входа (страница «Роли и права доступа»).

- Решено: PR выбирается из списка PR проекта, а не по ссылке; GET /pull-requests/preview?url= заменён на GET /projects/{id}/pull-requests/{number}/files.
