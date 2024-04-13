## User

| Поле | Тип | Описание |
| --- | --- |  --- | 
| id | UID Pk | ID пользователя |
| email | string Unique | электронная почта |
| salt | string | соль для хэширования пароля|
| hashedPassword | string | хешированный пароль |
| firstLogin | boolean | флаг первого входа пользователя (true - первый раз)|

## UserProfile 

| Поле | Тип | Описание |
| --- | --- |  --- | 
| id | UID Pk| ID профиля |
| userId | UId Fk | ID пользователя |
| name | string | Имя пользователя |
| lastName | string | Фамилия |
| description | string Null | Описание профиля |
| photo | bytea Null | Фотография профиля|
