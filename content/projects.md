---
title: "Проекты"
layout: "single"
---

Здесь собраны мои проекты по Python backend: микросервисы, асинхронные сервисы, работа с базами данных, Docker и CI.

## 1. SagaShop — оркестрированная Saga для оформления заказа

**Стек:** Python 3.11, FastAPI, Pydantic, httpx, SQLite, Docker Compose, pytest, GitHub Actions

Сервис оформления заказа из 4 независимых FastAPI-сервисов (`orders`, `inventory`, `payments`, `shipping`), у каждого своя база SQLite. Оркестратор проводит сагу `резерв товара → авторизация платежа → создание доставки` и при отказе на любом шаге запускает компенсирующие операции в обратном порядке.

- 25 автотестов: юнит-тесты сервисов и сквозные сценарии саги;
- CI на GitHub Actions: pytest + Docker Compose smoke-тест всех 4 сценариев;
- веб-панель наблюдения за заказами и журналом шагов, Swagger UI, презентация проекта.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/saga-shop](https://github.com/sacha45454-png/saga-shop)

## 2. gRPC-микросервисы: Recommendations и Marketplace

**Стек:** Python, gRPC, Protobuf, FastAPI, `grpc.aio`, Docker Compose, pytest, GitHub Actions

Два микросервиса, связанные через gRPC:

- **Recommendations** — gRPC-сервис, возвращает книги по категории;
- **Marketplace** — FastAPI-приложение с REST API, HTML-страницей и Swagger UI, которое обращается к Recommendations через асинхронный клиент `grpc.aio`.

Настроены генерация стабов из `recommendations.proto`, контейнеризация обоих сервисов, модульные и интеграционные тесты, CI на Python 3.10–3.13.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/grpc-microservices](https://github.com/sacha45454-png/grpc-microservices)

## 3. URL Shortener на FastAPI и Redis

**Стек:** Python 3.11, FastAPI, Pydantic, Redis (asyncio), uv, pytest, Docker Compose, GitHub Actions

Асинхронный сервис сокращения ссылок: создание короткой ссылки (`POST /links`), поиск исходного URL (`GET /links/{code}`) и редирект `307` (`GET /{code}`). Соответствия хранятся в Redis под ключом `link:{code}`, запись атомарная (`SET NX`), коллизии кодов разрешаются суффиксами.

- разделение на слои: HTTP-маршруты, репозиторий, Redis-клиент, схемы;
- 8 тестов pytest, CI, воспроизводимое окружение через `uv.lock`.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/redis-url-shortener](https://github.com/sacha45454-png/redis-url-shortener)

## 4. openweather-client — Python-клиент OpenWeather API

**Стек:** Python, requests, dataclasses, pytest, setuptools, GitHub Actions, TestPyPI

Типизированный синхронный клиент и CLI для OpenWeather API (текущая погода и прогноз на 5 дней): модели данных, валидация параметров, собственная иерархия исключений, консольная команда `kozh-weather`.

- 56 тестов, покрытие около 98%, CI для Python 3.9–3.13;
- пакет оформлен по стандартам PyPI (`pyproject.toml`, MIT, CHANGELOG, CONTRIBUTING) и опубликован на TestPyPI.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/openweather-client](https://github.com/sacha45454-png/openweather-client)
- Пакет на TestPyPI: [test.pypi.org/project/kozh-openweather](https://test.pypi.org/project/kozh-openweather/)

## 5. Портфолио на Hugo

**Стек:** Hugo, тема PaperMod, GitHub Actions, GitHub Pages

Статический сайт-портфолио, который автоматически собирается и публикуется на GitHub Pages при каждом push в `main`.

**Ссылки:**

- Репозиторий: [github.com/sacha45454-png/my-portfolio](https://github.com/sacha45454-png/my-portfolio)
- Сайт: [sacha45454-png.github.io/my-portfolio](https://sacha45454-png.github.io/my-portfolio/)

---

© 2026 Александр Кожевников
