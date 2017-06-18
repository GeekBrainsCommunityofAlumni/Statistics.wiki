
## Оглавление:
1. [Описание](#Описание)
2. [Методы API](#Методы-api)
    * [Работа со справочниками](#Работа-со-справочниками)
        * [Person](#person)
        * [Site](#site)
        * [Keyword](#keyword)
    * [Получение статистики](#Получение-статистики)

### Описание
Веб-сервис транслирует запросы от Мобильного и Десктопного интерфейсов пользователя в SQL запросы к базе данных. Результат, полученный от запроса, передает обратно Мобильному и Десктопному интерфейсу.
Сервис включает в себя запросы для работы со справочниками Person, Site и Keyword и запросы для получения статистики.


### Методы API
#### Работа со справочниками
##### Person
|Тип запроса/ссылка|Описание|
|---|---|
|[[GET /person|show-persons]]| Выдает список всех пользователей|
|[[GET /person/{id}|show-person]]| Выдает пользователя с заданным id|
|[[POST /person|add-person]]| Добавляет пользователя|
|[[PUT /person|update-person]]| Изменяет имя пользователя|
|[[DELETE /person/{id}|delete-person]]| Удаляет пользователя|

##### Site
|Тип запроса/ссылка|Описание|
|---|---|
|[[GET /site|show-sites]]| Выдает список всех сайтов|
|[[GET /site/{id}|show-site]]| Выдает список сайтов с заданным id|
|[[POST /site|add-site]]| Добавляет сайт|
|[[PUT /site|update-site]]| Изменяет адрес сайта|
|[[DELETE /site/{id}|delete-site]]| Удаляет сайт|

##### Keyword
|Тип запроса/ссылка|Описание|
|---|---|
|[[GET /keyword/{person_id}/|show-keywords]]| Выдает список всех ключевых слов для пользователя с заданным person_id|
|[[GET /keyword/{id}|show-keyword]]| Выдает ключевое слова с заданным id|
|[[POST /keyword/{person_id}|add-keyword]]| Добавляет ключевое слово для пользователя с заданным person_id|
|[[PUT /keyword|update-keyword]]| Изменяет ключевое слово|
|[[DELETE /keyword/{id}|delete-keyword]]| Удаляет ключевое слово|

#### Получение статистики ЕЩЕ НЕ РЕАЛИЗОВАНО!
|Тип запроса/ссылка|Описание|
|---|---|
|[[GET /stat/{site_id}}|show-all-site-stat]]|Возвращает для сайта site_id количество упоминаний Rank по всем личностям  за все даты|
|[[GET /stat/{site_id}/{person_id}|show-person-rank]]|Возвращает для сайта site_id и личности person_id количество упоминаний Rank|
|[[GET /stat/{site_id}/{person_id}/{date_from}/{date_to}|show-new-pages]]|Возвращает для сайта site_id, личности person_id, даты с date_from и даты по date_to количество новых страниц|
|[[GET /stat/{site_id}/{person_id}/{date}|show-new-pages-one-date]]|Возвращает для сайта site_id, личности person_id и даты date количество новых страниц|
|[[GET /stat/{site_id}/{person_id}/{date_from}/{date_to}|show-all-dates]]|Возвращает для сайта site_id, личности person_id, даты с date_from и даты по date_to список дат, для которых количество упоминаний Rank не равно 0|
