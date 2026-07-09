# Триггеры (Triggers)

Триггер определяет условие, при котором генерируется событие (проблема). Триггеры используют выражения для оценки значений элементов данных.

## Объект триггера (Trigger object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `triggerid` | ID | Идентификатор триггера |
| `expression` | String | Выражение триггера |
| `recovery_expression` | String | Выражение восстановления |
| `name` | String | Название триггера |
| `priority` | Integer | Приоритет (серьезность) |
| `status` | Integer | Статус: `0` — включен, `1` — отключен |
| `description` | String | Описание |
| `tags` | Array | Теги |
| `dependencies` | Array | Зависимости |
| `lastchange` | Timestamp | Время последнего изменения |
| `state` | Integer | Состояние: `0` — OK, `1` — проблема |
| `value` | Integer | Текущее значение: `0` — OK, `1` — проблема |
| `type` | Integer | Тип: `0` — обычный, `1` — многостраничный |
| `flags` | Integer | Флаги |
| `uuid` | String | Уникальный идентификатор |

## Приоритеты (Severity)

| Значение | Название | Описание |
|:--- |:--- |:--- |
| `0` | Не классифицирован | Не классифицировано |
| `1` | Информация | Информационное событие |
| `2` | Предупреждение | Предупреждение |
| `3` | Средний | Средний уровень |
| `4` | Высокий | Высокий уровень |
| `5` | Катастрофа | Катастрофа |

## Метод trigger.get

Получение списка триггеров или конкретного триггера.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectFunctions` | Array | Нет | Выбрать функции |
| `selectItems` | Array | Нет | Выбрать связанные элементы |
| `selectHosts` | Array | Нет | Выбрать хосты |
| `selectGroups` | Array | Нет | Выбрать группы хостов |
| `selectTags` | Array | Нет | Выбрать теги |
| `selectDependencies` | Array | Нет | Выбрать зависимости |
| `selectLastEvent` | Array | Нет | Выбрать последнее событие |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `hostids` | Array/String | Нет | Фильтр по ID хостов |
| `groupids` | Array | Нет | Фильтр по ID групп |
| `templateids` | Array | Нет | Фильтр по ID шаблонов |
| `triggerids` | Array | Нет | Фильтр по ID триггеров |
| `itemids` | Array | Нет | Фильтр по ID элементов |
| `status` | Integer | Нет | Фильтр по статусу |
| `priority` | Integer | Нет | Фильтр по приоритету |
| `value` | Integer | Нет | Фильтр по текущему значению |
| `min_severity` | Integer | Нет | Минимальная серьезность |
| `withLastEventUnacknowledged` | Boolean | Нет | С неподтвержденными событиями |
| `withUnsuppressedEvents` | Boolean | Нет | С неподавленными событиями |
| `selectSuppressionData` | Array | Нет | Данные подавления |
| `editable` | Boolean | Нет | Только редактируемые |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.get",
  "params": {
    "output": ["triggerid", "expression", "recovery_expression", "priority", "value", "state", "name"],
    "selectHosts": ["hostid", "host"],
    "selectTags": ["tag", "value"],
    "selectDependencies": ["triggerid", "name"],
    "filter": {
      "value": 1,
      "priority": 5
    },
    "sortfield": "priority",
    "sortorder": "DESC",
    "limit": 10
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
      "triggerid": "16376",
      "expression": "last(/Zabbix server/system.cpu.load[percpu,avg5])>5",
      "recovery_expression": "",
      "priority": "5",
      "value": "1",
      "state": "1",
      "name": "CPU load too high on {HOST.NAME}",
      "hosts": [
        {
          "hostid": "10084",
          "host": "Zabbix server"
        }
      ],
      "tags": [],
      "dependencies": []
    }
  ],
  "id": 1
}
```

## Метод trigger.create

Создание нового триггера.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `description` | String | Да | Название/описание триггера |
| `expression` | String | Да | Выражение триггера |
| `priority` | Integer | Да | Приоритет (0-5) |
| `recovery_expression` | String | Нет | Выражение восстановления |
| `status` | Integer | Нет | Статус: `0` — включен, `1` — отключен |
| `tags` | Array | Нет | Теги |
| `dependencies` | Array | Нет | Зависимости |
| `type` | Integer | Нет | Тип: `0` — обычный, `1` — многостраничный |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.create",
  "params": {
    "description": "High CPU load on {HOST.NAME}",
    "expression": "last(/Zabbix server/system.cpu.load[percpu,avg5])>3",
    "priority": 4,
    "status": 0,
    "tags": [
      {"tag": "scope", "value": "performance"}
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
    "triggerids": ["16380"]
  },
  "id": 1
}
```

## Метод trigger.update

Обновление существующего триггера.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `triggerid` | ID | Да | Идентификатор триггера |
| `description` | String | Нет | Название |
| `expression` | String | Нет | Выражение |
| `recovery_expression` | String | Нет | Выражение восстановления |
| `priority` | Integer | Нет | Приоритет |
| `status` | Integer | Нет | Статус |
| `tags` | Array | Нет | Теги |
| `dependencies` | Array | Нет | Зависимости |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.update",
  "params": {
    "triggerid": "16380",
    "description": "Critical CPU load on {HOST.NAME}",
    "priority": 5,
    "tags": [
      {"tag": "scope", "value": "performance"},
      {"tag": "priority", "value": "critical"}
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод trigger.delete

Удаление одного или нескольких триггеров.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `triggerids` | Array | Да | Массив идентификаторов триггеров |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.delete",
  "params": {
    "triggerids": ["16380", "16381"]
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
    "triggerids": ["16380", "16381"]
  },
  "id": 1
}
```

## Метод trigger.getprototype

Получение прототипов триггеров (для LLD).

### Параметры

Аналогичны `trigger.get`.

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.getprototype",
  "params": {
    "output": ["triggerid", "expression", "priority", "value"],
    "selectHosts": ["host"],
    "hostids": "10084",
    "limit": 10
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод trigger.updateprototype

Обновление прототипа триггера.

### Параметры

Аналогичны `trigger.update`.

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.updateprototype",
  "params": {
    "triggerid": "28100",
    "priority": 4
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод trigger.deleteprototype

Удаление прототипа триггера.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `triggerids` | Array | Да | Массив ID прототипов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.deleteprototype",
  "params": {
    "triggerids": ["28100"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод trigger.dependency.add

Добавление зависимости между триггерами.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `triggerdeps` | Array | Да | Массив `{"triggerid": "id", "dependsOnTriggerid": "id"}` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.dependency.add",
  "params": {
    "triggerdeps": [
      {"triggerid": "16380", "dependsOnTriggerid": "16376"}
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод trigger.dependency.delete

Удаление зависимости между триггерами.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `triggerdeps` | Array | Да | Массив `{"triggerid": "id", "dependsOnTriggerid": "id"}` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.dependency.delete",
  "params": {
    "triggerdeps": [
      {"triggerid": "16380", "dependsOnTriggerid": "16376"}
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод trigger.setdependencies

Установка зависимостей для триггера (заменяет существующие).

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `triggerid` | ID | Да | Идентификатор триггера |
| `dependencies` | Array | Да | Массив ID зависимых триггеров |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "trigger.setdependencies",
  "params": {
    "triggerid": "16380",
    "dependencies": ["16376", "16377"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Триггеры"*