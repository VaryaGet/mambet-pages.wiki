## Описание полей
| Поле| Тип | Описание |
| --- | --- | --- |
| id | UID | Id пользователя в системе |
| name | string | Имя пользователя |
| lastName | string | Фамилия пользователя |
| description | string | Описание профиля (nullable) |
| photo | string | Фотография профиля Base64String (nullable)|
| email | string | Емайл пользователя |
| password |string| Пароль|
| oldPassword | string | Старый пароль пользователя |
| newPassword | string | Новый пароль пользователя |
| firstLogin | boolean | Первый ли это вход пользователя |

## Профиль пользователя

Получение данных о профиле
```http
GET /api/v1/profiles/{id} 
200 OK 
{
    "name": "string",
    "lastName": "string",
    "description": "string",
    "photo": "string",
    "email": "string"
}
404 Not Found (no such user)
```
Изменение данных профиля
```http
PUT /api/v1/profiles/{id}
{
    "name": "string",
    "lastName": "string",
    "description": "string",
    "photo": "string"
}
200 OK 
{
    "name": "string",
    "lastName": "string",
    "description": "string",
    "photo": "string",
    "email": "string"
}
404 Not Found (no such user)
401 Unauthorized
```

Создание нового профиля
```http
POST /api/v1/profiles
{
    "email": "string",
    "name": "string",
    "lastName": "string"
}
201 Created
400 Bad Request (empty/null registration fields)
409 Conflict (user with such email already exists)
```

Изменение пароля
```http
PATCH /api/v1/profiles/{id}
{
    "oldPassword": "string",
    "newPassword": "string"
}
200 OK
400 Bad Request (empty/null registration fields)
409 Conflict (old password same as new)
```

Вход
```http
POST /api/v1/profiles/sessions
{
    "email": "string",
    "password": "string"
}
200 OK
{
    "firstLogin": false
}
401 Unauthorized
```
Выход
```http
DELETE /api/v1/profiles/sessions
200 OK
```
