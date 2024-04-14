## Описание полей

| Поле| Тип | Описание |
| --- | --- | --- |
| id | UID | Id статьи |
| title | string | Название статьи |
| content | string | Содержание статьи |
| image | string | Картинка статьи Base64String (nullable) |
| tags | string[] | Список тегов статьи (всегда минимум один) |
| views | int | Количество просмотров статьи |
| publishDate | String | Дата публикации статьи UTCDateTime |
| author.Id | UID | Id автора статьи |
| author.name | string | Имя автора |
| author.lastName | string | Фамилия автора |
| author.photo | string | Фотография автора Base64String (nullable)|
| pagesCount | int | Общее количество страниц |
| page | int | Запрашиваемая страница |
| size | int | Количество статей на странице |

## HTTP запросы
Получение статей пользователя
```http
GET /api/v1/profiles/{profileId}/articles?page=&size=
200 OK
{
  "pagesCount": 10,
  "articles": [
    {
      "id": "string",
      "title": "string",
      "content": "string",
      "image": "string",
      "tags": [
        "string"
      ],
      "views": 0,
      "publishDate": "2023-04-14T08:30:00Z",
      "author": {
        "id": "string",
        "name": "string",
        "lastName": "string",
        "photo": "string"
      }
    }
  ]
}
404 Not Found (no such article)
```


Получение данных о статье
```http
GET /api/v1/articles/{id} 
200 OK 
{
  "title": "string",
  "content": "string",
  "image": "string",
  "tags": [
    "string"
  ],
  "views": 0,
  "publishDate": "2023-04-14T08:30:00Z",
  "author": {
    "id": "string",
    "name": "string",
    "lastName": "string",
    "photo": "string"
  }
}
404 Not Found (no such article)
```
Получение списка статей
```http
GET /api/v1/articles?page=&size=
200 OK
{
  "pagesCount": 10,
  "articles": [
    {
      "id": "string",
      "title": "string",
      "content": "string",
      "image": "string",
      "tags": [
        "string"
      ],
      "views": 0,
      "publishDate": "2023-04-14T08:30:00Z",
      "author": {
        "id": "string",
        "name": "string",
        "lastName": "string",
        "photo": "string"
      }
    }
  ]
}
```
Создание новой статьи
```http
POST /api/v1/articles
{
  "title": "string",
  "content": "string",
  "image": "string",
  "tags": [
    "string"
  ]
}
201 Created at GET /api/v1/articles/{id} 
400 Bad Request (empty/null fields)
401 Unauthorized
```
Редактирование статьи
```http
PUT /api/v1/articles/{id}
{
  "title": "string",
  "content": "string",
  "image": "string",
  "tags": [
    "string"
  ]
}
200 OK 
{
  "title": "string",
  "content": "string",
  "image": "string",
  "tags": [
    "string"
  ],
  "views": 0,
  "publishDate": "2023-04-14T08:30:00Z",
  "author": {
    "id": "string",
    "name": "string",
    "lastName": "string",
    "photo": "string"
  }
}
400 Bad Request (empty/null fields)
401 Unauthorized
403 Forbidden
```
