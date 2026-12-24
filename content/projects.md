---
title: "Проекты"
layout: "single"
---

Здесь собраны мои проекты по Python backend: микросервисы, асинхронные сервисы, работа с PostgreSQL и Redis, Docker и CI.

## 1. Currency Tracker API — курсы валют ЦБ РФ

**Стек:** Python 3.11–3.13, FastAPI, PostgreSQL 16, SQLAlchemy 2.0 (async, asyncpg), Alembic, PyJWT, Argon2, httpx, Docker Compose, pytest, ruff, GitHub Actions

Асинхронный REST API для отслеживания курсов валют ЦБ РФ. Пользователь регистрируется, входит по JWT, синхронизирует актуальные курсы из XML-ленты Центробанка и подписывается на нужные валюты.

- регистрация и вход через OAuth2 Password Flow, хеширование паролей Argon2, защита эндпоинтов JWT;
- схема БД `users`, `currencies`, `subscriptions` и миграции Alembic с каскадным удалением;
- парсинг XML ЦБ РФ с валютой-номиналом: для `UZS` (10 000) возвращается курс за одну единицу;
- обработка ошибок внешнего API (`502`), валидация через Pydantic v2;
- 50 тестов (pytest + pytest-asyncio), CI на Python 3.11, 3.12 и 3.13 с PostgreSQL 16, `alembic check` и Docker Compose smoke-тестом.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/currency-tracker-api](https://github.com/sacha45454-png/currency-tracker-api)

## 2. SagaShop — оркестрированная Saga для оформления заказа

**Стек:** Python 3.11, FastAPI, Pydantic, httpx, SQLite, Docker Compose, pytest, GitHub Actions

Сервис оформления заказа из 4 независимых FastAPI-сервисов (`orders`, `inventory`, `payments`, `shipping`), у каждого своя база SQLite. Оркестратор проводит сагу `резерв товара → авторизация платежа → создание доставки` и при отказе на любом шаге запускает компенсирующие операции в обратном порядке.

- 25 автотестов: юнит-тесты сервисов и сквозные сценарии саги;
- CI на GitHub Actions: pytest + Docker Compose smoke-тест всех 4 сценариев;
- веб-панель наблюдения за заказами и журналом шагов, Swagger UI, презентация проекта.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/saga-shop](https://github.com/sacha45454-png/saga-shop)

## 3. gRPC-микросервисы: Recommendations и Marketplace

**Стек:** Python, gRPC, Protobuf, FastAPI, `grpc.aio`, Docker Compose, pytest, GitHub Actions

Два микросервиса, связанные через gRPC:

- **Recommendations** — gRPC-сервис, возвращает книги по категории;
- **Marketplace** — FastAPI-приложение с REST API, HTML-страницей и Swagger UI, которое обращается к Recommendations через асинхронный клиент `grpc.aio`.

Настроены генерация стабов из `recommendations.proto`, контейнеризация обоих сервисов, модульные и интеграционные тесты, CI на Python 3.10–3.13.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/grpc-microservices](https://github.com/sacha45454-png/grpc-microservices)

## 4. URL Shortener на FastAPI и Redis

**Стек:** Python 3.11, FastAPI, Pydantic, Redis (asyncio), uv, pytest, Docker Compose, GitHub Actions

Асинхронный сервис сокращения ссылок: создание короткой ссылки (`POST /links`), поиск исходного URL (`GET /links/{code}`) и редирект `307` (`GET /{code}`). Соответствия хранятся в Redis под ключом `link:{code}`, запись атомарная (`SET NX`), коллизии кодов разрешаются суффиксами.

- разделение на слои: HTTP-маршруты, репозиторий, Redis-клиент, схемы;
- 8 тестов pytest, CI, воспроизводимое окружение через `uv.lock`.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/redis-url-shortener](https://github.com/sacha45454-png/redis-url-shortener)

## 5. openweather-client — Python-клиент OpenWeather API

**Стек:** Python, requests, dataclasses, pytest, setuptools, GitHub Actions, TestPyPI

Типизированный синхронный клиент и CLI для OpenWeather API (текущая погода и прогноз на 5 дней): модели данных, валидация параметров, собственная иерархия исключений, консольная команда `kozh-weather`.

- 56 тестов, покрытие около 98%, CI для Python 3.9–3.13;
- пакет оформлен по стандартам PyPI (`pyproject.toml`, MIT, CHANGELOG, CONTRIBUTING) и опубликован на TestPyPI.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/openweather-client](https://github.com/sacha45454-png/openweather-client)
- Пакет на TestPyPI: [test.pypi.org/project/kozh-openweather](https://test.pypi.org/project/kozh-openweather/)

## 6. Портфолио на Hugo

**Стек:** Hugo, тема PaperMod, GitHub Actions, GitHub Pages

Статический сайт-портфолио, который автоматически собирается и публикуется на GitHub Pages при каждом push в `main`.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/my-portfolio](https://github.com/sacha45454-png/my-portfolio)
- Сайт: [sacha45454-png.github.io/my-portfolio](https://sacha45454-png.github.io/my-portfolio/)

---

© 2026 Александр Кожевников
