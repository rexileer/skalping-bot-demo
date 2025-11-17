# Scalping Bot

Полноценный Telegram-бот для скальпинга на споте MEXC: авторизация через API-ключи, торговые сценарии «autobuy», подписки, ежедневная аналитика и расширенное логирование. Репозиторий содержит и Telegram-бот (aiogram 3), и Django-приложение, которое хранит пользователей, сделки и административные данные.

## Возможности
- Telegram-интерфейс с FSM, inline- и reply-клавиатурами, middleware для доступа/авторизации, журналирование каждого апдейта.
- Торговые сценарии: ручные покупки, автоматические покупки по триггерам роста/падения, рестарт задач после сбоя, reconciler статусов ордеров.
- Подписочная модель: доступ к командам только при активной подписке, кастомные paywall-сообщения и напоминания о продлении.
- Интеграция с MEXC: REST-клиент, менеджер нескольких WebSocket-подписок (market + user stream), protobuf-декодеры, детектор направления цены.
- Наблюдаемость: логи в файл, БД и Telegram, ежедневные отчёты о сделках, очистка логов по ретенции, диагностические скрипты для WS.

## Архитектура и сервисы
- **Telegram слой (`bot/`)** — `aiogram` 3 с роутерами и middleware: `AccessMiddleware` проверяет подписку, `AuthMiddleware` валидирует API-ключи, `ErrorReportingMiddleware` шлёт уведомления. `tg_bot.py` запускает диспетчер, планировщик, настройку команд и глобальные фоновые задачи.
- **Интеграция с биржей** — `bot/utils/websocket_manager.py` управляет market/user WebSocket-сессиями, ping/pong, подписками на `bookTicker`, userOrders и снабжает колбэками. `bot/utils/mexc_rest.py` и локальный пакет `mexc-sdk-1.0.0` предоставляют REST-методы (`open_orders`, `query_order`, `ticker_price`).
- **Фоновые процессы** — `bot/daily_stats.py` отправляет сводки и пинит их, `bot/utils/reconciler.py` синхронизирует статусы ордеров, `bot/utils/log_cleaner.py` удаляет устаревшие записи, `bot/utils/autobuy_restart.py` поднимает незавершённые задачи после перезапуска.
- **Django-приложения** — `users`, `subscriptions`, `parameters`, `logs`, `faq`, `editing`. Они предоставляют администраторам панели для управления тарифами, текстами paywall, базовыми параметрами торгов и журналами.
- **Коммуникации** — `logs` приложение пишет события в PostgreSQL, `bot/utils/error_notifier.py` рассылает ошибки в несколько Telegram-чатов с дедупликацией (`NOTIFY_DEDUP_SECONDS`).

## Основные директории

| Путь | Назначение |
| --- | --- |
| `bot/commands` | Хэндлеры команд (`/autobuy`, `/buy`, `/stats`, `/set_keys`, отладочные `/trigger_*`). |
| `bot/utils/ws` | Разделение логики WebSocket: подписки, ping, декодирование protobuf, трекеры цены. |
| `bot/utils` | REST-клиент, менеджер автозадач, reconciler, логирование, notifier, set_commands и прочие утилиты. |
| `core/` | Django-проект, настройки БД, логирования, time-zone и глобальные константы. |
| `users/`, `subscriptions/`, `parameters/` | Модели пользователей, подписок, дефолтных торговых параметров. |
| `logs/` | Модель `BotLog`, сервисы записи async-логов, админка для мониторинга. |
| `editing/`, `faq/` | Админские сущности для редактируемых FAQ и paywall-сообщений с медиа. |
| `scripts/test_user_ws*.py` | CLI-утилиты для диагностики пользовательских потоков MEXC. |

## Технологический стек
- Python 3.11, aiogram 3.19, Django 5.2, PostgreSQL 16+, aiohttp, aiofiles, async/await везде: WebSocket, REST, фоновая логика.
- Protobuf-декодеры для MEXC push-сообщений (`bot/utils/websocket_pb`, `bot/utils/ws/pb_decoder.py`).
- Pydantic 2.x для структуры данных, `dotenv` для конфигурации, `psycopg2-binary` для PostgreSQL.
- Dockerfile + docker-compose (три сервиса: Postgres, Django, Telegram-бот) для воспроизводимых окружений.

## Конфигурация
Создайте `.env` с переменными:

| Переменная | Описание |
| --- | --- |
| `DJANGO_SECRET_KEY` | Секрет Django. |
| `DEBUG` | `True/False`. |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT` | Настройки БД. Используются всеми сервисами compose. |
| `TELEGRAM_TOKEN` | Токен бота. |
| `PAIR` | Пара по умолчанию (например, `BTC/USDT`). Наследуется новыми пользователями. |
| `NOTIFICATION_CHAT_ID` / `NOTIFICATION_CHAT_IDS` / `NOTIFICATION_CHANNEL_ID` | Куда отправлять ошибки. |
| `NOTIFY_DEDUP_SECONDS` | Окно дедупликации телеграм-нотификаций (по умолчанию 20 секунд). |

Пользовательские API-ключи MEXC вводятся командами `/set_keys` и не хранятся в `.env`.

## Запуск

### Docker
```bash
cp .env.example .env  # или создайте файл вручную по таблице
docker-compose up -d --build
```
Compose соберёт образ, применит миграции (при первом запуске выполните их вручную) и поднимет три сервиса: `scalpingdb`, `scalpingweb`, `scalpingbot`.

### Локально (без Docker)
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser  # опционально
python manage.py runserver 0.0.0.0:8000
python bot/tg_bot.py
```
Телеграм-бот и Django-сервер можно запускать в разных терминалах.

## Работа с Telegram-ботом
- `/start`, `/help`, `/ping` — базовые команды, доступные без подписки.
- `/set_keys` — FSM для валидации API-ключей через `mexc_sdk.Spot`.
- `/autobuy`, `/stop`, `/buy`, `/stats`, `/subscription`, `/faq` — функции, требующие активной подписки.
- `/trigger_demo`, `/trigger_debug`, `/websocket_debug` — отладка стримов и ценовых триггеров.
Все команды лежат в `bot/commands`. Reply/inline клавиатуры — в `bot/keyboards`.

## Интеграция с MEXC
- **WebSocket**: единый менеджер держит market WS (подписки на `bookTicker` и агрегированные свечи) и user WS (listenKey на пользователя). Колбэки обновляют `autobuy_states`, мониторят цену и направление (`PriceDirectionTracker`) и реагируют на триггеры.
- **REST**: `MexcRestClient` синхронизирует время, подписывает запросы HMAC, имеет резервные попытки. Используется для первичного получения цены, открытия/закрытия ордеров и reconciler-а.
- **WS Diagnostics**: `bot/utils/websocket_monitor.py` отслеживает дрейф соединений, `scripts/test_user_ws.py` позволяет вручную слушать user stream.

## Данные и модели
- `users.User` — Telegram ID, API-ключи, торговые параметры (profit, loss, pause, buy_amount) и флаг `autobuy`.
- `users.Deal` — сделки пользователя, статусы ордеров, объём/цены, признак автоматической сделки.
- `subscriptions.Subscription` — OneToOne к пользователю с датой истечения.
- `parameters.BaseParameters` — дефолтные значения для новых пользователей.
- `logs.BotLog` — события бота с уровнем и `extra_data`.
- `editing.BotMessageForSubscription`, `faq.FAQ` — тексты, которые правятся через админку и используются AccessMiddleware.

## Наблюдаемость и безопасность
- Все секреты идут через `.env`; репозиторий не содержит реальных ключей.
- Логи попадают в `bot_logs.log`, PostgreSQL (`logs` приложение) и Telegram (через `TelegramErrorHandler`).
- `bot/utils/error_notifier.py` маскирует чувствительные данные и дедуплицирует сообщения, чтобы не спамить админов.
- Очистка логов выполняется каждые 30 минут (`start_log_cleaner`), срок хранения задаётся `LOG_RETENTION_DAYS`.
- В демо-режиме (когда у пользователя нет API-ключей) команды, открывающие ордера, переводятся в dry-run / заглушки.

## Диагностика и тесты
- `scripts/test_user_ws_simple.py` / `scripts/test_user_ws.py` — проверка listenKey и push-событий без запуска всего бота.
- `ws_diagnostics.py` и `debug_websocket.py` — локальные скрипты для стресс-тестов market stream.
- Unit-тесты по Django-приложениям лежат в соответствующих `tests.py`. Перед релизом выполните `python manage.py test`.

## Идеи для развития
- Добавить e2e-тесты для Telegram-команд (бот сейчас проверяется вручную).
- Расширить отчётность (например, выгрузки в Google Sheets или Grafana).
- Вынести конфигурацию пар/таймфреймов в админку.
- Перейти на брокер задач (Celery/RQ) для тяжёлых операций, если нагрузка вырастет.

## Лицензия
MIT
