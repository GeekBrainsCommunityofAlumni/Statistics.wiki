## Описание api сервиса
### Оглавление
1. [Методы API]



### Методы API
#### Persons
|Тип запроса/ссылка|Описание|
|---|---|
|[[GET /person|show-persons]]| Выдает список всех пользователей|
|[[GET /person/{id}|show-person]]| Выдает пользователя с заданным id|
|POST{"name": "{personName}"} /person| Добавляет пользователя|
|PUT{"name": "{personName}"} /person/{id}| Изменяет имя пользователя|
|DELETE /person/{id}| Удаляет пользователя|
