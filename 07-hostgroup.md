# Группы хостов (Host Groups)

Группы хостов используются для организации хостов и управления правами доступа к ним.

## Объект группы хостов (Host Group object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `groupid` | ID | Идентификатор группы |
| `name` | String | Название группы |
| `internal` | Integer | Внутренняя группа: `0` — нет, `1` — да |
| `flags` | Integer | Флаги: `0` — обычная, `4` — созданная автоматически |
| `uuid` | String | Уникальный идентификатор |
| `hosts` | Array | Хосты группы |

## Метод hostgroup.get

Получение списка групп хостов или конкретной группы.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectHosts` | Array | Нет | Выбрать хосты |
| `selectDiscoveryRule` | Array | Нет | Выбрать правила обнаружения |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `groupids` | Array | Нет | Фильтр по ID групп |
| `editable` | Boolean | Нет | Только редактируемые |
| `real_hosts` | Boolean | Нет | Только группы с реальными хостами |
| `with_hosts` | Boolean | Нет | Только группы с хостами |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.get",
  "params": {
    "output": ["groupid", "name", "internal"],
    "selectHosts": ["hostid", "host", "name"],
    "filter": {
      "internal": 0
    },
    "sortfield": "name",
    "sortorder": "ASC",
    "limit": 20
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
      "groupid": "13",
      "name": "Linux servers",
      "internal": "0",
      "hosts": [
        {
          "hostid": "10084",
          "host": "Zabbix server",
          "name": "Zabbix server"
        }
      ]
    },
    {
      "groupid": "14",
      "name": "Windows servers",
      "internal": "0",
      "hosts": []
    }
  ],
  "id": 1
}
```

## Метод hostgroup.create

Создание новой группы хостов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `name` | String | Да | Название группы |
| `hosts` | Array | Нет | Хосты `{"hostid": "id"}` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.create",
  "params": {
    "name": "Production Servers",
    "hosts": [
      {"hostid": "10084"},
      {"hostid": "10085"}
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
    "groupids": ["16"]
  },
  "id": 1
}
```

## Метод hostgroup.update

Обновление существующей группы хостов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `groupid` | ID | Да | Идентификатор группы |
| `name` | String | Нет | Название |
| `hosts` | Array | Нет | Хосты |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.update",
  "params": {
    "groupid": "16",
    "name": "Production Servers (Updated)"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод hostgroup.delete

Удаление одной или нескольких групп хостов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `groupids` | Array | Да | Массив идентификаторов групп |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.delete",
  "params": {
    "groupids": ["16", "17"]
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
    "groupids": ["16", "17"]
  },
  "id": 1
}
```

## Метод hostgroup.massadd

Массовое добавление хостов к группам.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `groups` | Array | Да | Массив групп `{"groupid": "id"}` |
| `hosts` | Array | Да | Массив хостов `{"hostid": "id"}` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.massadd",
  "params": {
    "groups": [{"groupid": "13"}, {"groupid": "14"}],
    "hosts": [{"hostid": "10084"}]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод hostgroup.massremove

Массовое удаление хостов из групп.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `groups` | Array | Да | Массив групп |
| `hosts` | Array | Да | Массив хостов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.massremove",
  "params": {
    "groups": [{"groupid": "13"}],
    "hosts": [{"hostid": "10084"}]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод hostgroup.isreadable

Проверка доступности группы для чтения.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `groupid` | ID | Да | Идентификатор группы |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.isreadable",
  "params": {
    "groupid": "13"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод hostgroup.iswritable

Проверка доступности группы для записи.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `groupid` | ID | Да | Идентификатор группы |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "hostgroup.iswritable",
  "params": {
    "groupid": "13"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Группы хостов"*
