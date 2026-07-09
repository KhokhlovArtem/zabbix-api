# Пользователи (Users)

Пользователи — это.accounts для доступа к веб-интерфейсу и API Zabbix.

## Объект пользователя (User object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `userid` | ID | Идентификатор пользователя |
| `username` | String | Имя пользователя (логин) |
| `name` | String | Имя |
| `surname` | String | Фамилия |
| `url` | String | URL по умолчанию |
| `autologin` | Integer | Автоматический вход: `0` — нет, `1` — да |
| `autologout` | String | Время автоматического выхода |
| `lang` | String | Язык интерфейса |
| `refresh` | String | Интервал обновления |
| `type` | Integer | Тип пользователя: `1` — пользователь, `2` — администратор, `3` — суперадминистратор |
| `theme` | String | Тема оформления |
| `attempt_failed` | Integer | Количество неудачных попыток входа |
| `attempt_ip` | String | IP последней попытки входа |
| `attempt_clock` | Timestamp | Время последней попытки входа |
| `deletemark` | Integer | Помечен на удаление: `0` — нет, `1` — да |
| `timezone` | String | Часовой пояс |
| `role` | Object | Роль пользователя |
| `users_groups` | Array | Группы пользователей |
| `medias` | Array | Каналы уведомлений |
| `media` | Array | Устаревший канал уведомлений |
| `passwd` | String | Пароль (только для создания/обновления) |
| `lang` | String | Язык |
| `refresh` | String | Интервал автоматического обновления страницы |
| `url` | String | Страница по умолчанию при входе |
| `user_medias` | Array | Каналы уведомлений |

## Метод user.get

Получение списка пользователей или конкретного пользователя.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectMedias` | Array | Нет | Выбрать каналы уведомлений |
| `selectMedia` | Array | Нет | Устаревший: выбрать каналы |
| `selectUserGroups` | Array | Нет | Выбрать группы пользователей |
| `selectRole` | Array | Нет | Выбрать роль |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `userids` | Array | Нет | Фильтр по ID пользователей |
| `usrgrpids` | Array | Нет | Фильтр по ID групп пользователей |
| `type` | Integer | Нет | Фильтр по типу пользователя |
| `editable` | Boolean | Нет | Только редактируемые |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.get",
  "params": {
    "output": ["userid", "username", "name", "surname", "type", "lang", "theme"],
    "selectUserGroups": ["usrgrpid", "name"],
    "selectMedias": ["mediatypeid", "sendto", "active"],
    "sortfield": "username",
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
      "userid": "1",
      "username": "Admin",
      "name": "Zabbix",
      "surname": "Administrator",
      "type": "3",
      "lang": "en_US",
      "theme": "default",
      "user_groups": [
        {"usrgrpid": "7", "name": "Zabbix administrators"}
      ],
      "medias": []
    }
  ],
  "id": 1
}
```

## Метод user.create

Создание нового пользователя.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `username` | String | Да | Имя пользователя (логин) |
| `passwd` | String | Да | Пароль |
| `alias` | String | Да | Устаревший: алиас пользователя |
| `name` | String | Нет | Имя |
| `surname` | String | Нет | Фамилия |
| `type` | Integer | Нет | Тип: `1` — пользователь, `2` — администратор, `3` — суперадминистратор |
| `lang` | String | Нет | Язык (по умолчанию: `en_US`) |
| `theme` | String | Нет | Тема (по умолчанию: `default`) |
| `timezone` | String | Нет | Часовой пояс |
| `autologin` | Integer | Нет | Автоматический вход |
| `autologout` | String | Нет | Автоматический выход |
| `refresh` | String | Нет | Интервал обновления |
| `url` | String | Нет | URL по умолчанию |
| `user_groups` | Array | Нет | Группы пользователей `[{"usrgrpid": "id"}]` |
| `role` | Object | Нет | Роль `{"roleid": "id"}` |
| `medias` | Array | Нет | Каналы уведомлений |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.create",
  "params": {
    "username": "j.doe",
    "passwd": "secret123",
    "name": "John",
    "surname": "Doe",
    "type": 1,
    "lang": "en_US",
    "theme": "dark",
    "user_groups": [{"usrgrpid": "13"}],
    "role": {"roleid": "1"},
    "medias": [
      {
        "mediatypeid": "1",
        "sendto": "john.doe@example.com",
        "active": 0,
        "period": "1-7,00:00-24:00",
        "severity": 63,
        "problems": 0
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
    "userids": ["4"]
  },
  "id": 1
}
```

## Метод user.update

Обновление существующего пользователя.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `userid` | ID | Да | Идентификатор пользователя |
| `username` | String | Нет | Имя пользователя |
| `passwd` | String | Нет | Пароль |
| `name` | String | Нет | Имя |
| `surname` | String | Нет | Фамилия |
| `type` | Integer | Нет | Тип пользователя |
| `lang` | String | Нет | Язык |
| `theme` | String | Нет | Тема |
| `timezone` | String | Нет | Часовой пояс |
| `autologin` | Integer | Нет | Автоматический вход |
| `autologout` | String | Нет | Автоматический выход |
| `refresh` | String | Нет | Интервал обновления |
| `url` | String | Нет | URL по умолчанию |
| `user_groups` | Array | Нет | Группы пользователей |
| `role` | Object | Нет | Роль |
| `medias` | Array | Нет | Каналы уведомлений |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.update",
  "params": {
    "userid": "4",
    "name": "Jonathan",
    "theme": "dark",
    "timezone": "Europe/Amsterdam",
    "medias": [
      {
        "mediatypeid": "1",
        "sendto": "j.doe@example.com",
        "active": 0,
        "period": "1-7,00:00-24:00",
        "severity": 63,
        "problems": 0
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод user.delete

Удаление одного или нескольких пользователей.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `userids` | Array | Да | Массив идентификаторов пользователей |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.delete",
  "params": {
    "userids": ["4", "5"]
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
    "userids": ["4", "5"]
  },
  "id": 1
}
```

## Метод user.login

Авторизация пользователя и получение API токена.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `username` | String | Да | Имя пользователя |
| `password` | String | Да | Пароль |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.login",
  "params": {
    "username": "Admin",
    "password": "zabbix"
  },
  "id": 1
}
```

### Пример ответа

```json
{
  "jsonrpc": "2.0",
  "result": "0424bd59b80bf136950f7fd029687827",
  "id": 1
}
```

## Метод user.logout

Завершение сессии пользователя.

### Параметры

Параметры не требуются (токен передается в поле `auth`).

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.logout",
  "params": [],
  "auth": "ваш_токен",
  "id": 2
}
```

### Пример ответа

```json
{
  "jsonrpc": "2.0",
  "result": true,
  "id": 2
}
```

## Метод user.profiler.update

Обновление настроек профиля текущего пользователя.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `userid` | ID | Да | Идентификатор пользователя |
| `name` | String | Нет | Имя |
| `surname` | String | Нет | Фамилия |
| `url` | String | Нет | URL по умолчанию |
| `autologin` | Integer | Нет | Автоматический вход |
| `autologout` | String | Нет | Автоматический выход |
| `lang` | String | Нет | Язык |
| `refresh` | String | Нет | Интервал обновления |
| `theme` | String | Нет | Тема |
| `timezone` | String | Нет | Часовой пояс |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.profiler.update",
  "params": {
    "userid": "1",
    "theme": "dark",
    "timezone": "Europe/Moscow"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод user.addmedia

Добавление каналов уведомлений пользователю.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `userid` | ID | Да | Идентификатор пользователя |
| `medias` | Array | Да | Массив каналов уведомлений |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.addmedia",
  "params": {
    "userid": "4",
    "medias": [
      {
        "mediatypeid": "1",
        "sendto": "new.email@example.com",
        "active": 0,
        "period": "1-7,00:00-24:00",
        "severity": 63,
        "problems": 0
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод user.deletemedia

Удаление каналов уведомлений пользователя.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `mediaids` | Array | Да | Массив ID каналов уведомлений |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.deletemedia",
  "params": {
    "mediaids": ["100", "101"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод user.updatemedia

Обновление каналов уведомлений пользователя.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `medias` | Array | Да | Массив каналов с `mediaid` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.updatemedia",
  "params": {
    "medias": [
      {
        "mediaid": "100",
        "sendto": "updated.email@example.com",
        "active": 1
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод user.isreadable

Проверка доступности пользователя для чтения.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `userid` | ID | Да | Идентификатор пользователя |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.isreadable",
  "params": {
    "userid": "4"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод user.iswritable

Проверка доступности пользователя для записи.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `userid` | ID | Да | Идентификатор пользователя |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "user.iswritable",
  "params": {
    "userid": "4"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Пользователи"*
