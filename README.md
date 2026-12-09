# MessageManagementService

Сервис сообщений, подписок и ленты. Java 21, Spring Boot 3.5, PostgreSQL.

## запуск

```bash
docker compose up -d
./gradlew bootRun
```

Порт 9001, база `messages`, схема `messages_db`, PostgreSQL на порту 5433. Для создания подписок нужен UserManagementService на порту 9000.

## авторизация

Spring Security OAuth2 Resource Server проверяет JWT, выданный Users. `JWT_SECRET` и `JWT_ISSUER` должны совпадать в обоих сервисах.

Роли: `subscriber < producer < administrator`. Чтение сообщения и списка автора доступно без входа. Создание — для `producer` и выше; изменение и удаление — для автора сообщения или администратора. Подписки и лента — для `subscriber` и выше.

Ответы: `code`, `error`, `message`, `data`; HTTP-статус соответствует результату запроса.

## ручки

| метод | путь | что делает |
|---|---|---|
| POST | /api/v1/messages | создать сообщение |
| GET | /api/v1/messages/{id} | сообщение по id |
| GET | /api/v1/messages?author_id=&limit=&before_ts=&before_id= | сообщения автора |
| PATCH | /api/v1/messages/{id} | изменить сообщение |
| DELETE | /api/v1/messages/{id} | удалить сообщение |
| GET | /api/v1/messages/feed?limit=&before_ts=&before_id= | лента подписок |
| POST | /api/v1/subscriptions | подписаться на producer |
| DELETE | /api/v1/subscriptions/{producer_id} | отписаться |
| GET | /api/v1/subscriptions/my | мои подписки |
| GET | /api/v1/subscriptions/{producer_id}/check | проверка подписки |
| GET | /api/v1/subscribers/{producer_id}/followers?after_id=&limit= | подписчики автора |
| GET | /api/v1/subscribers/{user_id}/stats | статистика подписок |
