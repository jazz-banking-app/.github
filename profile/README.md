# Banking App

Банковское приложение.

> **Статус реализации**: на данный момент реализованы только **авторизация** и **создание карт**.

## Компоненты

| Сервис                                                                                                 | Описание                                                         |
| ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| [`banking-app-auth-api`](https://github.com/jazz-banking-app/banking-app-auth-api/blob/main/README.md) | Сервис аутентификации и авторизации (Go, JWT, PostgreSQL, Redis) |
| [`banking-app-card-api`](https://github.com/jazz-banking-app/banking-app-card-api/blob/main/README.md) | Сервис управления банковскими картами (Go, PostgreSQL)           |
| [`banking-app-frontend`](https://github.com/jazz-banking-app/banking-app-frontend/blob/main/README.md) | Frontend на Next.js 16 (TypeScript, FSD)                         |
| [`banking-app-infra`](https://github.com/jazz-banking-app/banking-app-infra/blob/main/README.md)       | Инфраструктура: Docker Compose, миграции, запуск всех сервисов   |

## Быстрый старт

```bash
cd banking-app-infra

# Настройка окружения
cp .env.example .env

# Запуск всех сервисов (PostgreSQL, Redis, Auth API, Card API, Frontend)
docker compose up -d

# Создание баз данных
docker exec banking-postgres psql -U postgres -c "CREATE DATABASE auth_db;" || true
docker exec banking-postgres psql -U postgres -c "CREATE DATABASE card_db;" || true
```

Миграции применятся автоматически при запуске сервисов.

## Доступ к приложению

| Сервис             | URL                            |
| ------------------ | ------------------------------ |
| Frontend           | http://localhost:3000          |
| Auth API (Swagger) | http://localhost:8081/swagger/ |
| Card API           | http://localhost:8082          |

## Технологии

**Backend:**

- Go 1.24
- chi router
- PostgreSQL 16
- Redis 7
- JWT
- Argon2

**Frontend:**

- Next.js 16 (App Router)
- TypeScript 5
- React 19
- TanStack Query
- React Hook Form + Zod
- Vitest

## Документация

- [Auth API](https://github.com/jazz-banking-app/banking-app-auth-api/blob/main/README.md)
- [Card API](https://github.com/jazz-banking-app/banking-app-card-api/blob/main/README.md)
- [Frontend](https://github.com/jazz-banking-app/banking-app-frontend/blob/main/README.md)
- [Инфраструктура](https://github.com/jazz-banking-app/banking-app-infra/blob/main/README.md)
