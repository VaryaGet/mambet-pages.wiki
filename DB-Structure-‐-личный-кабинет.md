## User

| Поле | Тип |
| --- | --- | 
| id | UID Pk | 
| email | string Unique | 
| salt | string | 
| hashedPassword | string |
| firstLogin | boolean | 

## UserProfile 

| Поле | Тип |
| --- | --- | 
| id | UID Pk| 
| userId | UId Fk|
| name | string | 
| lastName | string | 
| description | string Null | 
| photo | string Null | 
