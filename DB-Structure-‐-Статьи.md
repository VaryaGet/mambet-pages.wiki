## Article

| Поле | Тип | Описание |
| --- | --- |  --- | 
| id | UID Pk | ID статьи |
| title | string | название статьи |
| content | string | содержание статьи |
| image| bytea Null | картинка статьи |
| views | int | количество просмотров статьи|
| publishDate | timestamp| дата публикации статьи |
| userId | UID FK | Автор статьи |


## Tag

| Поле | Тип | Описание |
| --- | --- |  --- | 
| id | UID Pk | ID тега |
| tagName | string Unique | название тега |


## Article_x_Tags

| Поле | Тип | Описание |
| --- | --- |  --- | 
| articleId | UID Fk | ID статьи |
| tagId | UID Fk | ID тега |