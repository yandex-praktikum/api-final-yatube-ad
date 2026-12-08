# API для Yatube

REST API социальной сети Yatube: публикации, комментарии, сообщества и
подписки на авторов. Проект реализован на Django REST Framework, авторизация —
по JWT-токенам. Интерактивная документация в формате Redoc доступна по адресу
`/redoc/`.

## Возможности

- публикации: просмотр, создание, редактирование и удаление автором;
- комментарии к публикациям: просмотр, создание, редактирование и удаление
  автором;
- сообщества: просмотр списка и отдельного сообщества;
- подписки: список своих подписок с поиском и оформление новой подписки;
- JWT-аутентификация: получение, обновление и проверка токена;
- анонимным пользователям доступно только чтение (кроме `/follow/`);
- изменять и удалять контент может только его автор.

## Технологии

- Python 3.9
- Django 3.2
- Django REST Framework 3.12
- djangorestframework-simplejwt
- SQLite

## Установка

```bash
# клонируйте репозиторий и перейдите в него
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

cd yatube_api
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Документация API: <http://127.0.0.1:8000/redoc/>.

## Аутентификация

Получение пары токенов:

```http
POST /api/v1/jwt/create/
Content-Type: application/json

{
    "username": "anton",
    "password": "chekhov12345"
}
```

```json
{
    "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
    "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

Далее `access`-токен передаётся в заголовке:

```
Authorization: Bearer <access-токен>
```

Обновление и проверка токена:

- `POST /api/v1/jwt/refresh/` — тело `{"refresh": "..."}`;
- `POST /api/v1/jwt/verify/` — тело `{"token": "..."}`.

## Эндпоинты

| Метод | URL | Описание |
|-------|-----|----------|
| GET, POST | `/api/v1/posts/` | Список публикаций / создание публикации |
| GET, PUT, PATCH, DELETE | `/api/v1/posts/{id}/` | Публикация по id |
| GET, POST | `/api/v1/posts/{post_id}/comments/` | Комментарии / новый комментарий |
| GET, PUT, PATCH, DELETE | `/api/v1/posts/{post_id}/comments/{id}/` | Комментарий по id |
| GET | `/api/v1/groups/` | Список сообществ |
| GET | `/api/v1/groups/{id}/` | Сообщество по id |
| GET, POST | `/api/v1/follow/` | Мои подписки / подписаться |
| POST | `/api/v1/jwt/create/` | Получить JWT-токен |
| POST | `/api/v1/jwt/refresh/` | Обновить JWT-токен |
| POST | `/api/v1/jwt/verify/` | Проверить JWT-токен |

Список публикаций поддерживает пагинацию через query-параметры `limit` и
`offset`. Список подписок поддерживает поиск по username автора через
параметр `search`.

## Примеры запросов

Создание публикации:

```http
POST /api/v1/posts/
Authorization: Bearer <access-токен>
Content-Type: application/json

{
    "text": "Вечером собрались в редакции «Русской мысли».",
    "group": 1
}
```

```json
{
    "id": 14,
    "text": "Вечером собрались в редакции «Русской мысли».",
    "author": "anton",
    "image": null,
    "group": 1,
    "pub_date": "2021-06-01T08:47:11.084589Z"
}
```

Новый комментарий к публикации `14`:

```http
POST /api/v1/posts/14/comments/
Authorization: Bearer <access-токен>
Content-Type: application/json

{"text": "тест тест"}
```

```json
{
    "id": 4,
    "author": "anton",
    "post": 14,
    "text": "тест тест",
    "created": "2021-06-01T10:14:51.388932Z"
}
```

Подписка на пользователя:

```http
POST /api/v1/follow/
Authorization: Bearer <access-токен>
Content-Type: application/json

{"following": "leo_tolstoy"}
```

```json
{
    "user": "anton",
    "following": "leo_tolstoy"
}
```

Подписки текущего пользователя с поиском:

```http
GET /api/v1/follow/?search=leo
Authorization: Bearer <access-токен>
```

```json
[
    {
        "user": "anton",
        "following": "leo_tolstoy"
    }
]
```

## Права доступа

- неаутентифицированный пользователь может читать публикации, комментарии и
  сообщества;
- `/api/v1/follow/` доступен только аутентифицированным пользователям
  (иначе `401 Unauthorized`);
- создавать публикации и комментарии можно только с токеном;
- изменять и удалять публикацию или комментарий может только его автор,
  иначе — `403 Forbidden`;
- подписаться на самого себя или оформить повторную подписку нельзя —
  вернётся `400 Bad Request`.

## Тесты

```bash
# из корня репозитория, в активированном виртуальном окружении
pytest
```
