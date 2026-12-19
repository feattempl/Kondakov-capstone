# 📒 guestbook

Небольшая гостевая книга на FastAPI + PostgreSQL: можно оставить сообщение и посмотреть все оставленные. Проект доведён до продакшн-состояния: зависимости зафиксированы через `uv`, есть `Dockerfile`, `compose.yaml`, конфигурация вынесена в `pydantic-settings`, секреты -- в `.env`.

## Что умеет

- `GET /` — приветствие (`GREETING`)
- `GET /health` — проверка «жив ли сервис»
- `GET /messages` — список сообщений (новые сверху)
- `POST /messages` — добавить сообщение: `{"author": "...", "text": "..."}`

## Запуск

1. Создайте `.env` на основе шаблона:

```bash
cp .env.example .env
```

2. Заполните в `.env` реальный пароль:

3. Поднимите стек одной командой:

```bash
docker compose up --build
```

Приложение доступно на http://localhost:8000. Сервис db наружу не проброшен.

## Конфигурация

Настройки собраны в `config.py` на pydantic-settings и читаются из `.env`:

- GREETING -- приветствие на /

- DATABASE_URL -- строка подключения к PostgreSQL

`.env` в `.gitignore` и в репозиторий не попадает; в репозитории лежит `.env.example` с плейсхолдерами.

## Структура

```text
guestbook-workshop/
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── main.py
├── config.py
├── compose.yaml
├── Dockerfile
├── .dockerignore
├── .env.example
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
├── RUNBOOK.md
├── CHANGELOG.md
└── README.md
```

## Приёмочный тест

1. cp .env.example .env и впишите POSTGRES_PASSWORD=change_me

2. docker compose up --build -- поднимаются app и db; db проходит healthcheck, app стартует после него

3. Добавьте

```bash
curl -X POST http://localhost:8000/messages \
  -H "Content-Type: application/json" \
  -d '{"author":"test","text":"hello"}'
```

4. Проверьте

```bash
curl http://localhost:8000/messages
```

5. docker compose down → docker compose up → снова curl http://localhost:8000/messages -- сообщение на месте (данные хранятся в volume pgdata)

6. git grep -i supersecret -- ничего не находит.

## CI/CD

- GitHub Actions: `.github/workflows/ci-cd.yml`
- На push/PR: `ruff` + `pytest` (с Postgres как service)
- На push в `main`: публикация образа `ghcr.io/<owner>/guestbook:latest` (только после зелёного `check`)
- На тег `vX.Y.Z`: публикация образа `ghcr.io/<owner>/guestbook:vX.Y.Z`

## Релизы и откат

Релиз -- тег по semver: `git tag v1.0.0 && git push origin v1.0.0`.
Откат -- выкат предыдущего тега (см. `RUNBOOK.md`).

## Миграции

Изменения схемы обратно совместимы: `ADD COLUMN ... DEFAULT`, новые поля в ответе. Подробнее -- в `RUNBOOK.md`.

## Инженерные решения

**Миграция обратно совместима.** Колонка `created_at` добавляется через
`ALTER TABLE messages ADD COLUMN IF NOT EXISTS created_at TIMESTAMPTZ DEFAULT NOW()`.
Старые строки получают значение по умолчанию, старый код продолжает работать.
Новое поле в JSON-ответе аддитивно: клиенты, читающие `author` и `text`, не ломаются.

**Откат по тегу.** Каждый релиз -- тег `vX.Y.Z`; workflow `release` собирает образ
`ghcr.io/<owner>/guestbook:vX.Y.Z`. Откат -- выкат предыдущего тега (см. `RUNBOOK.md`).