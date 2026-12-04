Статус: Черновик · Ответственный: Ксенофонтов Владимир (DevOps Lead) · Обновлено: 12.10.2026

## <span class="mark">Исследование: Организация CI/CD пайплайна</span>

## <span class="mark">Введение и цели исследования</span>

<span class="mark">Цель документа — зафиксировать архитектурный выбор инструментов и процесса непрерывной интеграции и доставки (CI/CD) для микросервисного приложения автоматического ревью кода (Backend + Frontend + ML-сервис инференса CodeLlama + База данных/Очереди).</span>

<span class="mark">Документ отвечает на требования:</span>

- <span class="mark">**Product Owner (US1):** прозрачность затрат, сроков и обоснованности выбора.</span>

- <span class="mark">**DevOps (US2):** готовый план внедрения для перехода к настройке пайплайнов без повторного анализа.</span>

- <span class="mark">**Backend / Frontend разработчиков (US3):** понятный состав проверок и артефактов при пушах и PR.</span>

- <span class="mark">**QA / Тестировщиков (US4):** чёткое место и правила запуска автотестов.</span>

## <span class="mark">Требования к CI/CD</span>

## <span class="mark">Компоненты системы</span>

<span class="mark">**Backend (API + GitHub App Webhooks + Task Queue Worker)**:</span>

- <span class="mark">Стек:</span> Java 21 (Spring Boot), сборщик Maven.

- <span class="mark">Задачи CI/CD:</span> компиляция кода, линтинг (Checkstyle), модульные и интеграционные тесты (JUnit), сборка JAR-артефакта, сборка Docker-образа, деплой.

<span class="mark">**Frontend (SPA / Dashboard отчётов)**:</span>

- <span class="mark">Стек:</span> HTML, CSS, JavaScript (Vanilla JS).

- <span class="mark">Задачи CI/CD:</span> упаковка статических файлов в легковесный Docker/Nginx-образ.

<span class="mark">**ML Service (Inference Worker / CodeLlama)**:</span>

- <span class="mark">Стек:</span> Python (модуль инференса нейросети).

- <span class="mark">Задачи CI/CD: линтинг промпт-пайплайна, smoke-тесты инференса, сборка GPU/CPU Docker-образа, деплой воркера.</span>

<span class="mark">**Инфраструктурные сервисы**:</span>

- <span class="mark">PostgreSQL (метаданные, отчёты, история ревью), Redis/RabbitMQ (очередь задач анализа).</span>

## <span class="mark">Окружения (Environments)</span>

- <span class="mark">**Local (Dev-машина):** запуск через docker-compose.yml (все сервисы, заглушка/локальный запуск ML-модели).</span>

## <span class="mark">Development / Staging:</span>

- <span class="mark">Разворачивается на выделенном сервере/кластере.</span>

- <span class="mark">Назначение: сквозная интеграция, проверка вебхуков от тестового GitHub App, нагрузочное тестирование очереди, верификация качества промптов тестировщиками и аналитиками.</span>

## <span class="mark">Production:</span>

- <span class="mark">Стабильный релизный контур.</span>

- <span class="mark">Разворачивается только из защищённой ветки main/master или по релизному Git-тегу.</span>

## <span class="mark">Сравнительный анализ инструментов CI/CD</span>

<span class="mark">Было рассмотрено 3 профильных инструмента: **GitHub Actions**, **GitLab CI/CD**, **Jenkins**.</span>

| <span class="mark">Критерий сравнения PNG</span> | <span class="mark">GitHub Actions</span> | Встроенный CI/CD Сферы (GitLab CI) | <span class="mark">Jenkins</span> |
|---|---|---|---|
| **<span class="mark">Сложность настройки</span>**       | **Средняя**. Потребовалось бы зеркалирование кода из Сферы в GitHub.                                                                                                   | **Низкая**. Декларативные YAML-файлы (.gitlab-ci.yml), не требует поднятия отдельного сервера.                    | **Высокая**. Необходим выделенный инстанс, сложная настройка пайплайнов и плагинов.                            |
| **<span class="mark">Интеграция с репозиторием</span>** | **Слабая (3/10)**. Внешний инструмент.                                                                                                                                 | **Нативная (10/10)**. Бесшовная работа внутри контура «Сфера.Код», доступ к Merge Requests и статусам без мостов. | **Средняя (6/10)**. Требует ручной настройки вебхуков.                                                         |
| **<span class="mark">Поддержка Docker/Java</span>**     | <span class="mark">**Отличная**. Нативная поддержка Docker-контейнеров внутри шагов, Docker-in-Docker, поддержка GitHub Container Registry (GHCR) в одном окне.</span> | **Отличная**. Зрелый Docker-in-Docker (dind), встроенное кэширование Maven и встроенный Container Registry.       | <span class="mark">**Хорошая**, но требует ручной конфигурации docker-сокета или dind-агентов на хосте.</span> |

## <span class="mark">Обоснование выбора и рекомендации (US1, US2)</span>

## <span class="mark">Рекомендация:</span> Встроенные CI/CD инструменты «Сфера.Код» (на базе GitLab CI)

## Обоснование

- **Единая экосистема:** Так как код хранится в Сфере, использование встроенного CI/CD — это архитектурный стандарт. Нам не нужно настраивать доступы и вебхуки к сторонним системам.

- **Оптимизация для Java:** Платформа поддерживает кэширование зависимостей Maven (.m2), что значительно ускоряет сборку бэкенда.

- **Бесшовный Docker Registry:** Собранные образы сервисов будут пушиться напрямую во внутренний реестр контейнеров Сферы.

## <span class="mark">Предлагаемый CI/CD пайплайн</span>

Пайплайн будет описан в файле конфигурации Сферы и разделится на два ключевых воркфлоу.

## Workflow 1: Merge Request Verification (PR Pipeline)

- **Триггер:** Открытие или обновление Merge Request в ветку master.

**Цель:** Быстрая обратная связь разработчику.

## Этапы

1.  **Компиляция Java:** mvn clean compile.

2.  **Unit & Integration Tests:** mvn test (запуск изолированных JUnit-тестов).

3.  **Build Check (Dry-run):** Проверка успешной сборки JAR-файла (mvn package) и Docker-образов без отправки в реестр.

## Workflow 2: Merge to Master / Staging Deployment

- **Триггер:** Слияние кода в главную ветку master.

## Этапы

1.  **Build & Push:** Сборка Docker-образов (Java Backend, Nginx Frontend, Worker) и пуш во внутренний Container Registry Сферы.

2.  **Deploy to Staging:** Автоматический деплой на тестовый сервер (через SSH + docker compose pull && docker compose up -d).

## Место запуска автотестов QA в пайплайне

1.  **Внутри MR (Pre-merge):** Автоматический запуск юнит и базовых интеграционных тестов API на этапе CI до слияния.

2.  **После деплоя на Staging (Post-deploy):** Сквозные интеграционные E2E-тесты. Эмуляция постановки задачи в очередь и проверка публикации отчёта.

## <span class="mark">Оценка затрат и сроков внедрения (US1, US2)</span>

## <span class="mark">Трудозатраты и сроки</span>

- **Этап 1: Базовый CI (PR-чекинг для Java и UI) — 4–6 часов:** Написание CI-файла. Настройка кэширования Maven, запуск JUnit-тестов.

- **Этап 2: Сборка и Docker Registry — 4 часа:** Авторизация в реестре Сферы, сборка образов (Maven Builder + JRE для бэкенда, Nginx для фронтенда).

- **Этап 3: Деплой на Staging — 6–8 часов:** Скрипт деплоя на тестовый сервер, интеграция E2E тестов.

**Итоговое время внедрения:2–3 рабочих дня**.

## <span class="mark">Финансовые затраты</span>

- **Инструмент CI/CD и Registry:0 руб.** (используется базовая инфраструктура Сферы, предоставленная команде).

- **Инфраструктура:** Используется текущий целевой сервер для Staging-контура.
