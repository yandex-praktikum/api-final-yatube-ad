# API для Yatube

REST API для социальной платформы Yatube.  
Проект предоставляет интерфейс для работы с публикациями, комментариями, сообществами и подписками пользователей.

## Что умеет API

- публикации: создание, просмотр, редактирование и удаление;
- комментарии к публикациям: полный CRUD;
- сообщества: просмотр списка и отдельного сообщества;
- подписки: просмотр своих подписок, подписка на авторов;
- аутентификация по JWT-токенам.

Доступ реализован по ролям:
- неаутентифицированные пользователи могут читать контент;
- изменение и удаление доступно только автору объекта;
- эндпоинт подписок `/api/v1/follow/` доступен только авторизованным пользователям.

## Технологии

- Python
- Django
- Django REST Framework
- Simple JWT
- SQLite

## Локальный запуск

1. Клонируйте репозиторий и перейдите в папку проекта:

```bash
git clone <url_репозитория>
cd api-final-yatube-ad
```

2. Создайте и активируйте виртуальное окружение:

```bash
python -m venv .venv
source .venv/Scripts/activate
```

3. Установите зависимости:

```bash
pip install -r requirements.txt
```

4. Примените миграции:

```bash
cd yatube_api
python manage.py migrate
```

5. Запустите сервер:

```bash
python manage.py runserver
```

Документация Redoc будет доступна по адресу:  
`http://127.0.0.1:8000/redoc/`

## Примеры запросов

Получить JWT-токен:

```http
POST /api/v1/jwt/create/
Content-Type: application/json

{
  "username": "TestUser",
  "password": "1234567"
}
```

Создать публикацию:

```http
POST /api/v1/posts/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "text": "Мой новый пост",
  "group": 1
}
```

Подписаться на автора:

```http
POST /api/v1/follow/
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "following": "another_username"
}
```
