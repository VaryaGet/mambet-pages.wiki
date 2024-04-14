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

## HTTP запросы

Получение данных о статье
```http
GET /api/v1/articles/{id} 
200 OK 
{
  "title": "string",
  "content": "string",
  "photo": "string",
  "tags": [
    "string"
  ],
  "views": 0,
  "publishDate": "2021-01-30T08:30:00Z",
  "author": {
    "id": "string",
    "name": "string",
    "lastName": "string",
    "photo": "string"
  }
}
```
