## Общая информация:

### Виды запросов
**Список запросов по умолчанию. Где-то будет меньше, где-то больше.**

```
    GET /users: list all users page by page;
    HEAD /users: show the overview information of user listing;
    POST /users: create a new user;
    GET /users/123: return the details of the user 123;
    HEAD /users/123: show the overview information of user 123;
    PATCH /users/123 and PUT /users/123: update the user 123;
    DELETE /users/123: delete the user 123;
    OPTIONS /users: show the supported verbs regarding endpoint /users;
    OPTIONS /users/123: show the supported verbs regarding endpoint /users/123.
```

В ответе если приходит сущность, она ни во что не вложена. Никаких { data: ..., errors: ...}
Сразу в объекте поля сущности

**Предупреждение:** *при создании и обновлении* сущности по умолчанию модель не перезагружается из базы после вставки, по этому те поля которые генерируются в базе данных - в ответе на создание сущности будут null. Модель перезагрузится из БД в 2х случаях: 1 случай - запрошены дополнительные поля через expand, 2 - передан get параметр reload=1

---
### Пагинация:

**Если в ответ приходит коллекция - то всегда будут заголовки пагинации:**

```
    X-Pagination-Total-Count: 1000
    X-Pagination-Page-Count: 50
    X-Pagination-Current-Page: 1
    X-Pagination-Per-Page: 20
    Link: <http://localhost/users?page=1>; rel=self,
          <http://localhost/users?page=2>; rel=next,
          <http://localhost/users?page=50>; rel=last
```


##### Задать параметры пагинации
**Что бы запросить коллекцию с определенными параметрами пагинации используются get параметры**

`?per-page=20` - кол-во на страницу
`?page=2` - страницы
`?page-from=30` - максимальный номер первичного ключа с которого считать страницы. Этот параметр нужен что бы если между запросами 2 страниц(page) появится новая запись, то что бы не пришел дубликат уже полученной

---
### Аутентификация
**в случае неудачи вернется статус 403 или 401:**

Нужно отправить заголовок
`X-Token: xxxxxxxxxxxxxxxxxxx`

---
### Локализация

Нужно отправить заголовок
```Accept-Language: ru-RU,ru;q=0.8,en-US;q=0.6,en;q=0.4 ```
Можно просто
```Accept-Language: ru```


--------------------
### Получить не все поля, а определенные

get параметр fields. Перечислить через запятую, пример
``` ?fields=id,name,surname ```

--------------------
### Дополнительные поля. 

Это поля которые сами не приходят, и их нельзя получить через get параметр fields. Это может быть связано с тем что получение этих полей накладно по ресурсам

get параметр expand. Перечислить через запятую, пример
``` ?expand=fullpath ```

--------------------
### Общие коды ответов:

```
200: OK. Everything worked as expected.
201: A resource was successfully created in response to a POST request. The Location header contains the URL pointing to the newly created resource.
204: The request was handled successfully and the response contains no body content (like a DELETE request).
304: The resource was not modified. You can use the cached version.
400: Bad request. This could be caused by various actions by the user, such as providing invalid JSON data in the request body, providing invalid action parameters, etc.
401: Authentication failed.
403: The authenticated user is not allowed to access the specified API endpoint.
404: The requested resource does not exist.
405: Method not allowed. Please check the Allow header for the allowed HTTP methods.
415: Unsupported media type. The requested content type or version number is invalid.
422: Data validation failed (in response to a POST request, for example). Please check the response body for detailed error messages.
429: Too many requests. The request was rejected due to rate limiting.
500: Internal server error. This could be caused by internal program errors.
```