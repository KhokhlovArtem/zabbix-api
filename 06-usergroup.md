# Группы пользователей (User Groups)

Группы пользователей используются для управления правами доступа к хостам и функциональным ролям.

## Объект группы пользователей (User Group object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `usrgrpid` | ID | Идентификатор группы |
| `name` | String | Название группы |
| `description` | String | Описание |
| `users_status` | Integer | Статус пользователей: `0` — активны, `1` — отключены |
| `debug_mode` | Integer | Режим отладки: `0` — выключен, `1` — включен |
| `users` | Array | Пользователи группы |
| `rights` | Array | Права на хосты |
| `tag_filters` | Array | Фильтры тегов |
| `ldap_configurations` | Array | LDAP конфигурации |

## Метод usergroup.get

Получение списка групп пользователей или конкретной группы.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectUsers` | Array | Нет | Выбрать пользователей |
| `selectRights` | Array | Нет | Выбрать права |
| `selectTagFilters` | Array | Нет | Выбрать фильтры тегов |
| `selectLdapConfigurations` | Array | Нет | Выбрать LDAP конфигурации |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `usrgrpids` | Array | Нет | Фильтр по ID групп |
| `editable` | Boolean | Нет | Только редактируемые |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "usergroup.get",
  "params": {
    "output": ["usrgrpid", "name", "description", "users_status", "debug_mode"],
    "selectUsers": ["userid", "username"],
    "selectRights": ["id", "permission"],
    "sortfield": "name",
    "sortorder": "ASC"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

### Пример ответа

```json
{
  "jsonrpc": "2.0",
  "result": [
    {
      "usrgrpid": "7",
      "name": "Zabbix administrators",
      "description": "System group for Zabbix administrators",
      "users_status": "0",
      "debug_mode": "0",
      "users": [
        {"userid": "1", "username": "Admin"}
      ],
      "rights": []
    }
  ],
  "id": 1
}
```

## Метод usergroup.create

Создание новой группы пользователей.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `name` | String | Да | Название группы |
| `description` | String | Нет | Описание |
| `users_status` | Integer | Нет | Статус: `0` — активны, `1` — отключены |
| `debug_mode` | Integer | Нет | Режим отладки |
| `users` | Array | Нет | Пользователи `{"userid": "id"}` |
| `rights` | Array | Нет | Права на хосты |
| `tag_filters` | Array | Нет | Фильтры тегов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "usergroup.create",
  "params": {
    "name": "Linux admins",
    "description": "Administrators for Linux servers",
    "users_status": 0,
    "debug_mode": 0,
    "rights": [
      {
        "id": "4",
        "permission": "2"
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

### Пример ответа

```json
{
  "jsonrpc": "2.0",
  "result": {
    "usrgrpids": ["14"]
  },
  "id": 1
}
```

## Метод usergroup.update

Обновление существующей группы пользователей.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `usrgrpid` | ID | Да | Идентификатор группы |
| `name` | String | Нет | Название |
| `description` | String | Нет | Описание |
| `users_status` | Integer | Нет | Статус |
| `debug_mode` | Integer | Нет | Режим отладки |
| `users` | Array | Нет | Пользователи |
| `rights` | Array | Нет | Права |
| `tag_filters` | Array | Нет | Фильтры тегов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "usergroup.update",
  "params": {
    "usrgrpid": "14",
    "name": "Linux administrators",
    "description": "Updated description"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод usergroup.delete

Удаление одной или нескольких групп пользователей.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `usrgrpids` | Array | Да | Массив идентификаторов групп |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "usergroup.delete",
  "params": {
    "usrgrpids": ["14", "15"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

### Пример ответа

```json
{
  "jsonrpc": "2.0",
  "result": {
    "usrgrpids": ["14", "15"]
  },
  "id": 1
}
```

## Метод usergroup.isreadable

Проверка доступности группы для чтения.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `usrgrpid` | ID | Да | Идентификатор группы |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "usergroup.isreadable",
  "params": {
    "usrgrpid": "14"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод usergroup.iswritable

Проверка доступности группы для записи.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `usrgrpid` | ID | Да | Идентификатор группы |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "usergroup.iswritable",
  "params": {
    "usrgrpid": "14"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Группы пользователей"*
