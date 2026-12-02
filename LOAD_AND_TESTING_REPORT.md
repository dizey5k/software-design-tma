# Отчёт по расчёту нагрузки, unit-, интеграционному и нагрузочному тестированию

**Проект:** TMA Task Manager — система управления задачами в формате Telegram Mini App + Telegram Bot + FastAPI + PostgreSQL + Google Gemini API + Google Calendar API.

---

## 1. Расчёт нагрузки (Capacity Planning)

### 1.1. Исходные допущения

Расчёт выполнен для базового масштаба системы **10 000 уникальных активных пользователей в сутки (DAU)**, а также для сценария масштабирования **x10 (100 000 DAU)**.

* **DAU (база):** $10\,000$ пользователей/сутки.
* **Активность пользователя:** в среднем $3$ сессии в день по $10$ HTTP-запросов ($6$ просмотров списка задач, $2$ health/check-обращения при инициализации, $2$ операции изменения/создания/удаления задач) $= 30$ запросов/пользователь/сутки.
* **Суточный объём запросов:**
  $$10\,000 \times 30 = 300\,000 \text{ запросов/сутки}$$
* **Средний RPS:**
  $$\text{RPS}_{\text{avg}} = \frac{300\,000}{86\,400} \approx 3.47 \text{ req/s}$$
* **Коэффициент неравномерности трафика (пиковые утренние/вечерние часы):** $K_{\text{peak}} = 3$.
* **Пиковый RPS:**
  $$\text{RPS}_{\text{peak}} = 3.47 \times 3 \approx 10.42 \text{ req/s}$$

### 1.2. Соотношение Read / Write нагрузки

Профиль таск-менеджера имеет выраженный перекос в сторону чтения (**80% Read / 20% Write**):

| Тип нагрузки | Доля | Эндпоинты | Запросов / сутки (10k DAU) | Avg RPS | Peak RPS ($K=3$) |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **Read (список задач)** | 60% | `GET /api/tasks/` | $180\,000$ | $2.08$ | $6.25$ |
| **Read (мониторинг/проверка)** | 20% | `GET /api/health` | $60\,000$ | $0.69$ | $2.08$ |
| **Write (создание/AI-парсинг)** | 10% | `POST /api/tasks/`, `POST /api/tasks/parse` | $30\,000$ | $0.35$ | $1.04$ |
| **Write (обновление/удаление)** | 10% | `PATCH /api/tasks/{id}`, `DELETE /api/tasks/{id}` | $30\,000$ | $0.35$ | $1.04$ |
| **Итого Read / Write** | **80% / 20%** | — | **$240\,000$ / $60\,000$** | **$2.78$ / $0.69$** | **$8.33$ / $2.08$** |

> Из $30\,000$ POST-запросов часть приходится на повторы/ошибки валидации/тестовые запросы; в среднем на 1 активного пользователя приходится $\approx 1.5$ реально создаваемой новой задачи в сутки ($15\,000$ новых строк в таблице `tasks` в сутки).

### 1.3. Расчёт объёмов сетевого трафика

Оценка размеров сообщений выполнена по реальным Pydantic-схемам (`TaskResponse`, `TaskCreateRequest`, `TaskParseRequest` в [task.py](file:///d:/university/fifth%20semester/tma-project/backend/app/schemas/task.py)):

* `GET /api/tasks/`:
  * Входящий запрос (HTTP-заголовки + `Authorization: tma <initData>`): $\approx 0.6\text{ КБ}$.
  * Исходящий ответ (список из $\sim 10$ активных задач по $\sim 400\text{ Б}$ + заголовки): $\approx 4.3\text{ КБ}$.
* `GET /api/health`:
  * Входящий: $\approx 0.2\text{ КБ}$, исходящий: $\approx 0.3\text{ КБ}$.
* Write-запросы (`POST`, `PATCH`, `DELETE`):
  * Входящий (`TaskCreateRequest` / `TaskUpdateRequest` + заголовок `Authorization`): $\approx 0.8\text{ КБ}$.
  * Исходящий (`TaskResponse` / статус удаления + заголовки): $\approx 0.7\text{ КБ}$.

**Суточный и канальный трафик (при 10 000 DAU):**

* **Входящий (Ingress):**
  $$180\,000 \times 0.6\text{ КБ} + 60\,000 \times 0.2\text{ КБ} + 60\,000 \times 0.8\text{ КБ} = 168\,000\text{ КБ} \approx 164.1\text{ МБ/сутки}$$
  Средняя скорость: $\approx 0.015\text{ Мбит/с}$, пиковая: $\approx 0.046\text{ Мбит/с}$.
* **Исходящий (Egress):**
  $$180\,000 \times 4.3\text{ КБ} + 60\,000 \times 0.3\text{ КБ} + 60\,000 \times 0.7\text{ КБ} = 834\,000\text{ КБ} \approx 814.5\text{ МБ/сутки}$$
  Средняя скорость: $\approx 0.075\text{ Мбит/с}$, пиковая: $\approx 0.226\text{ Мбит/с}$.
* **Суммарно (10 000 DAU):** $\approx 0.96\text{ ГБ/сутки}$ ($\approx 29\text{ ГБ/мес}$), пиковая полоса $< 0.3\text{ Мбит/с}$.
* **При масштабировании x10 (100 000 DAU):** $\approx 9.6\text{ ГБ/сутки}$ ($\approx 287\text{ ГБ/мес}$), пиковая полоса $\approx 2.7\text{ Мбит/с}$ (стандартного канала $100\text{ Мбит/с}$ достаточно с более чем 30-кратным запасом).

### 1.4. Расчёт дисковой системы (PostgreSQL, хранение $> 5$ лет)

Размеры строк рассчитаны по ORM-моделям `User` и `Task` ([models.py](file:///d:/university/fifth%20semester/tma-project/backend/app/models/models.py)) с учётом заголовка кортежа PostgreSQL ($24\text{ Б}$):

* **Таблица `users`:** `id` (UUID, 16 Б) + `telegram_id` (BigInt, 8 Б) + `username` ($\sim 30\text{ Б}$) + `created_at` (8 Б) + OAuth-токены Google ($\sim 220\text{ Б}$) + служебный заголовок ($24\text{ Б}$) $\approx 350\text{ Б/запись}$.
  * Накопленная аудитория за 5 лет ($50\,000$ пользователей при 10k DAU): $50\,000 \times 350\text{ Б} \approx 16.7\text{ МБ}$.
* **Таблица `tasks`:** `id` (16 Б) + `user_id` (16 Б) + `calendar_event_id` ($\sim 32\text{ Б}$) + `title` ($\sim 80\text{ Б}$) + `description` ($\sim 200\text{ Б}$) + `deadline`/`created_at`/`completed_at` (24 Б) + `priority`/`category`/`status` ($\sim 25\text{ Б}$) + `source_msg_id`/`source_chat_id` (16 Б) + `reminder_sent` (1 Б) + заголовок ($24\text{ Б}$), с запасом под длинные описания — **$\approx 650\text{ Б/запись}$**.
  * При $15\,000$ новых задач/сутки за **1 год** (365 дн.): $5\,475\,000 \times 650\text{ Б} \approx 3.31\text{ ГБ}$.
  * За **5 лет** (1825 дн.): $27\,375\,000 \times 650\text{ Б} \approx 16.57\text{ ГБ}$.
* **Индексы и служебные данные PostgreSQL (B-Tree индексы, WAL, MVCC):** $+40\%$.

| Метрика хранения | 10 000 DAU (1 год) | 10 000 DAU (5 лет) | 100 000 DAU (5 лет) |
| :--- | :---: | :---: | :---: |
| Сырые данные (`users` + `tasks`) | $3.33\text{ ГБ}$ | $16.59\text{ ГБ}$ | $165.87\text{ ГБ}$ |
| Индексы и overhead PostgreSQL ($+40\%$) | $1.33\text{ ГБ}$ | $6.64\text{ ГБ}$ | $66.35\text{ ГБ}$ |
| **Итого чистый объём БД** | **$4.66\text{ ГБ}$** | **$23.23\text{ ГБ}$** | **$232.22\text{ ГБ}$** |
| **Рекомендуемый диск (с запасом под бэкапы и WAL)** | **$20\text{ ГБ SSD}$** | **$60\text{ ГБ SSD}$** | **$500\text{ ГБ NVMe SSD}$** |

### 1.5. Отказоустойчивость и стратегия масштабирования до 100 000 DAU

* **Отказоустойчивость внешних интеграций (уже реализовано и перспективно):**
  * **Google Calendar API:** операции синхронизации в [tasks.py](file:///d:/university/fifth%20semester/tma-project/backend/app/api/tasks.py) изолированы в блоках `try/except` — при сбое или таймауте Google API задача гарантированно сохраняется в PostgreSQL (Graceful Degradation).
  * **Google Gemini API:** при ошибках/превышении квот сохраняется возможность ручного создания задач через `POST /api/tasks/`; для защиты от rate-limit при росте нагрузки добавляется кэширование частых NLP-запросов в Redis, Circuit Breaker и детерминированный fallback-парсер дат/ключевых слов.
* **План масштабирования при росте нагрузки x10 (до $\sim 104$ peak RPS):**
  1. **Stateless-реплики FastAPI:** запуск $3\text{–}4$ инстансов API за балансировщиком Nginx; вынос Telegram-бота (`dp.start_polling`) и планировщика `APScheduler` в отдельный background-воркер во избежание дублирования напоминаний.
  2. **Индексы и Read-реплика БД:** композитный индекс `tasks(user_id, status, category)` и частичный индекс `tasks(deadline) WHERE reminder_sent = false`, пулер соединений `PgBouncer` и вынос 80% Read-запросов на read-реплику PostgreSQL.
  3. **Кэширование в Redis:** кэш списка активных задач пользователя с инвалидацией при `POST`/`PATCH`/`DELETE` и кэширование ответов Gemini API.
  4. **Партиционирование:** секционирование таблицы `tasks` по `created_at` (по годам) при приближении к 5-летнему горизонту на 100 000 DAU.

---

## 2. Unit-тестирование

Модульные тесты сосредоточены в [test_unit.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_unit.py) и проверяют бизнес-логику без обращения к внешним API и живой БД (используются `unittest.mock`, генератор HMAC-подписей `make_telegram_init_data` и лёгкая in-memory сессия из [conftest.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/conftest.py)):

* **Криптографическая аутентификация Telegram (`validate_telegram_data`):**
  * проверка валидной подписи `HMAC-SHA256` (`initData`);
  * отклонение подделанных данных (`HTTP 401`);
  * отклонение запроса без поля `hash` (`HTTP 401`);
  * реакция на отсутствие `TELEGRAM_BOT_TOKEN` в конфигурации (`HTTP 500`).
* **Промпт-инжиниринг и AI-парсер (`get_task_parsing_prompt`, `AIService.parse_task_text`):**
  * наличие часового пояса `+03:00`, контекста чата и всех категорий (`WORK`, `PROF`, `STUDY`, `PERSONAL`);
  * успешный разбор JSON от замоканного `genai.Client` и подстановка контекста `"Общий чат"` по умолчанию;
  * выброс `AIUnavailableError` при пустом ответе и при невалидном JSON от модели (с учётом логики circuit breaker).
* **Сервис задач (`task_service.py`):**
  * нормализация наивного ISO-дедлайна в UTC и значения по умолчанию (`MEDIUM`, `WORK`, `TODO`, fallback `title`);
  * безопасная обработка некорректной строки дедлайна (`deadline=None`);
  * переходы статусов `TODO -> DONE` (заполнение `completed_at`) и `DONE -> TODO` (сброс `completed_at = None`), а также `HTTP 404` при обращении к несуществующей задаче;
  * удаление задачи и `HTTP 404` при повторном удалении.
* **Сервис Google Calendar (`calendar_service.py`):**
  * возврат `None` при отсутствии OAuth-токенов у пользователя;
  * формирование события с префиксом `📌` и длительностью ровно $30$ минут;
  * пропуск обновления (`noop`) при отсутствии токенов или `event_id`.

---

## 3. Интеграционное и контрактное тестирование

Сквозные (E2E) и контрактные тесты реализованы в [test_integration.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_integration.py) и [test_api.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_api.py) через `fastapi.testclient.TestClient` с подменой зависимостей `get_async_session` и `get_gemini_client`:

1. **Проверка доступности (`GET /api/health`):** код `200`, статус `healthy` для `backend` и `database`.
2. **Контроль доступа (`GET /api/tasks/`):** отказ без заголовка `Authorization` (`401`/`403`) и с невалидной Telegram-подписью (`401`).
3. **Валидация контракта (`POST /api/tasks/parse`):** возврат `422 Unprocessable Entity` при неполном теле запроса.
4. **Сквозной пользовательский сценарий (E2E Task Lifecycle):**
   * создание задачи вручную (`POST /api/tasks/`);
   * создание задачи через AI-парсер (`POST /api/tasks/parse`);
   * получение списка задач (`GET /api/tasks/`), проверка заголовка `Cache-Control: no-store` и фильтрации `?category=STUDY&status=TODO`;
   * изменение статуса `TODO -> DONE -> TODO` (`PATCH /api/tasks/{id}`) с проверкой `completed_at`;
   * удаление задачи (`DELETE /api/tasks/{id}`) и проверка `404` при повторном удалении.
5. **Деградация при сбое внешней зависимости (`test_calendar_failure_graceful_degradation`):** имитация исключения в `create_calendar_event` — задача успешно создаётся в БД (`HTTP 200`).

### Результаты прогона `pytest`

Команда запуска из директории `backend`:

```bash
.\venv\Scripts\pytest.exe -v
```

Фактический результат: **`33 passed, 1 skipped`** (включая тесты из [test_unit.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_unit.py), [test_integration.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_integration.py), [test_api.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_api.py), [test_ai_service.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_ai_service.py), [test_analytics.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_analytics.py) и [test_shared_tasks.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_shared_tasks.py); живой тест [test_ai_parser.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/test_ai_parser.py) к внешнему Gemini API пропускается по умолчанию и активируется переменной `RUN_LIVE_GEMINI=1`).

---

## 4. Нагрузочное тестирование

Для воспроизводимого нагрузочного тестирования создан асинхронный скрипт [load_test.py](file:///d:/university/fifth%20semester/tma-project/backend/tests/load_test.py) на базе `asyncio` и `httpx`. Скрипт поддерживает как встроенный прогон (In-Process ASGI через `httpx.ASGITransport`), так и тестирование запущенного HTTP-сервера через флаг `--url http://localhost:8000`.

### 4.1. Профиль и параметры запуска

* **Профиль нагрузки (80% Read / 20% Write):**
  * `60%` — `GET /api/tasks/` (240 запросов);
  * `20%` — `GET /api/health` (80 запросов);
  * `10%` — `POST /api/tasks/` (40 запросов);
  * `10%` — `PATCH /api/tasks/{id}` (40 запросов).
* **Параметры прогона:** `20` параллельных виртуальных пользователей, `400` запросов (эквивалентно ~2× пиковой нагрузке для 10 000 DAU и ~20% пиковой нагрузки для 100 000 DAU по пропускной способности).
* **Целевой SLA:** `p95 < 200 ms`, доля ошибок `0%`.

Команда запуска:

```bash
.\venv\Scripts\python.exe tests\load_test.py --users 20 --requests 400
```

### 4.2. Зафиксированные метрики

| Показатель | Измеренное значение |
| :--- | :--- |
| Режим тестирования | In-Process ASGI (`httpx.ASGITransport` + `InMemoryAsyncSession`) |
| Параллельных пользователей | $20$ |
| Всего запросов | $400$ (`200 OK`: $400$) |
| Время выполнения | $0.651\text{ с}$ |
| **Пропускная способность (RPS)** | **$614.65\text{ req/s}$** |
| Доля ошибок (Error Rate) | **$0.00\%$** ($0/400$) |
| Задержка `min` | $0.43\text{ ms}$ |
| Задержка `avg` | $1.62\text{ ms}$ |
| Задержка `p50` | $1.77\text{ ms}$ |
| **Задержка `p95`** | **$2.40\text{ ms}$** (SLA: $< 200\text{ ms}$) |
| Задержка `p99` | $2.59\text{ ms}$ |
| Задержка `max` | $5.37\text{ ms}$ |
| **Статус SLA** | **PASS** |

> **Примечание:** так как замер проводился в режиме In-Process ASGI с in-memory сессией БД, измеренная задержка отражает накладные расходы FastAPI, Pydantic-валидации и криптографической проверки Telegram `initData` (HMAC-SHA256). В продакшн-контуре с PostgreSQL и локальной сетью добавится сетевой/дисковый round-trip БД ($\sim 2\text{–}15\text{ ms}$ на запрос), что оставляет запас более чем в $10$ раз до границы SLA ($200\text{ ms}$). Для замера живого стенда Docker Compose используется команда:
> `.\venv\Scripts\python.exe tests\load_test.py --users 20 --requests 400 --url http://localhost:8000`
