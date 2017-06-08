## Описание api сервиса
### Оглавление
1. [Методы API]



### Методы API
#### Persons
|GET /person| Выдает список всех пользователей|
|---|---|
|GET /person/{id}| Выдает пользователя с заданным id|
|POST{"name": "{personName}"} /person| Добавляет пользователя|
|PUT{"name": "{personName}"} /person/{id}| Изменяет имя пользователя|
|DELETE /person/{id}| Удаляет пользователя|
