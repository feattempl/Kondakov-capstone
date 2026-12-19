# RUNBOOK — guestbook

## Запуск

```bash
cp .env.example .env   # заполните POSTGRES_PASSWORD
docker compose up --build
```

## Проверка здоровья

```bash
curl -i http://localhost:8000/health
curl -i http://localhost:8000/ready
```

## Логи

```bash
docker compose logs -f app
docker compose logs -f db
```

## Откат на предыдущую версию

1. Определите предыдущий тег:

```bash
git tag --sort=-v:refname | head -n 5
```

2. Выкатите предыдущий образ:

```bash
docker pull ghcr.io/<owner>/guestbook:v1.0.0
docker run -d -p 8000:8000 --env-file .env ghcr.io/<owner>/guestbook:v1.0.0
```

или в compose укажите image: ghcr.io/<owner>/guestbook:v1.0.0 вместо build: ..

3. Проверьте /health и /messages.

## Миграции

Схема создаётся/обновляется в `lifespan` при старте. Все изменения -- обратно совместимые (`ADD COLUMN ... DEFAULT`, новые поля в ответе). Откат образа не требует отката схемы.

## Инциденты

- Сервис не стартует: `docker compose logs app`, проверьте `DATABASE_URL` и healthcheck `db`.
- Данные пропали: проверьте volume `pgdata` (`docker volume ls`).

