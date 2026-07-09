# Действия (Actions)

Действия определяют, какие действия выполняются при наступлении событий (отправка уведомлений, выполнение удаленных команд и т.д.).

## Объект действия (Action object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `actionid` | ID | Идентификатор действия |
| `name` | String | Название действия |
| `eventsource` | Integer | Источник события: `0` — триггер, `1` — обнаружение, `2` — авто-регистрация, `3` — внутреннее, `4` — сервис, `5` — HTTP-массив, `6` — отчет |
| `status` | Integer | Статус: `0` — включено, `1` — отключено |
| `acknowledge` | Integer | Подтверждение: `0` — не требуется, `1` — требуется |
| `pause_maintenances` | Integer | Пауза обслуживаний: `0` — нет, `1` — да |
| `correlationid` | ID | Идентификатор корреляции |
| `correlation` | Object | Объект корреляции |
| `filter` | Object | Фильтр условия |
| `operations` | Array | Операции |
| `recovery_operations` | Array | Операции восстановления |
| `update_operations` | Array | Операции обновления |
| `escalations` | Array | Эскалации |
| `tags` | Array | Теги |

## Метод action.get

Получение списка действий или конкретного действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectFilter` | Array | Нет | Выбрать фильтр |
| `selectOperations` | Array | Нет | Выбрать операции |
| `selectRecoveryOperations` | Array | Нет | Выбрать операции восстановления |
| `selectUpdateOperations` | Array | Нет | Выбрать операции обновления |
| `selectEscalations` | Array | Нет | Выбрать эскалации |
| `selectTags` | Array | Нет | Выбрать теги |
| `selectCorrelation` | Array | Нет | Выбрать корреляцию |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `actionids` | Array | Нет | Фильтр по ID действий |
| `editable` | Boolean | Нет | Только редактируемые |
| `eventsource` | Integer | Нет | Фильтр по источнику события |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.get",
  "params": {
    "output": ["actionid", "name", "eventsource", "status"],
    "selectFilter": ["filter_id", "conditions"],
    "selectOperations": ["operationid", "name", "operationtype"],
    "selectEscalations": ["escalationid"],
    "filter": {
      "eventsource": 0
    },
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
      "actionid": "1",
      "name": "Send problem notifications",
      "eventsource": "0",
      "status": "0",
      "filter": {
        "filter_id": "1",
        "conditions": []
      },
      "operations": [
        {
          "operationid": "1",
          "name": "Send message",
          "operationtype": "0"
        }
      ],
      "escalations": []
    }
  ],
  "id": 1
}
```

## Метод action.create

Создание нового действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `name` | String | Да | Название действия |
| `eventsource` | Integer | Да | Источник события |
| `status` | Integer | Нет | Статус: `0` — включено, `1` — отключено |
| `acknowledge` | Integer | Нет | Требуется подтверждение |
| `pause_maintenances` | Integer | Нет | Пауза обслуживаний |
| `filter` | Object | Нет | Фильтр условия |
| `operations` | Array | Нет | Операции |
| `recovery_operations` | Array | Нет | Операции восстановления |
| `update_operations` | Array | Нет | Операции обновления |
| `tags` | Array | Нет | Теги |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.create",
  "params": {
    "name": "Notify on high CPU",
    "eventsource": 0,
    "status": 0,
    "acknowledge": 0,
    "pause_maintenances": 1,
    "filter": {
      "conditions": [
        {
          "conditiontype": 16,
          "value": "5"
        },
        {
          "conditiontype": 2,
          "value": "13"
        }
      ]
    },
    "operations": [
      {
        "operationtype": 0,
        "esc_period": "1m",
        "esc_step_from": 1,
        "esc_step_to": 1,
        "opmessage": {
          "default_msg": 1,
          "mediatypeid": "1",
          "subject": "Problem: {EVENT.NAME}",
          "message": "Problem on {HOST.NAME}"
        },
        "opmessage_grp": [{"usrgrpid": "14"}]
      }
    ],
    "recovery_operations": [
      {
        "operationtype": 0,
        "opmessage": {
          "default_msg": 1,
          "mediatypeid": "1",
          "subject": "Recovery: {EVENT.NAME}",
          "message": "Problem resolved on {HOST.NAME}"
        },
        "opmessage_grp": [{"usrgrpid": "14"}]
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
    "actionids": ["10"]
  },
  "id": 1
}
```

## Метод action.update

Обновление существующего действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `name` | String | Нет | Название |
| `eventsource` | Integer | Нет | Источник события |
| `status` | Integer | Нет | Статус |
| `acknowledge` | Integer | Нет | Подтверждение |
| `pause_maintenances` | Integer | Нет | Пауза обслуживаний |
| `filter` | Object | Нет | Фильтр |
| `operations` | Array | Нет | Операции |
| `recovery_operations` | Array | Нет | Операции восстановления |
| `update_operations` | Array | Нет | Операции обновления |
| `tags` | Array | Нет | Теги |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.update",
  "params": {
    "actionid": "10",
    "name": "Updated notification action",
    "status": 1
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.delete

Удаление одного или нескольких действий.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionids` | Array | Да | Массив идентификаторов действий |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.delete",
  "params": {
    "actionids": ["10", "11"]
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
    "actionids": ["10", "11"]
  },
  "id": 1
}
```

## Метод action.isreadable

Проверка доступности действия для чтения.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.isreadable",
  "params": {
    "actionid": "10"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.iswritable

Проверка доступности действия для записи.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.iswritable",
  "params": {
    "actionid": "10"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.getmessage

Получение сообщения действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `opmessage` | Object | Нет | Параметры сообщения |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.getmessage",
  "params": {
    "actionid": "10",
    "opmessage": {
      "default_msg": 1,
      "mediatypeid": "1"
    }
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.setmessage

Установка сообщения действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `opmessage` | Object | Да | Параметры сообщения |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.setmessage",
  "params": {
    "actionid": "10",
    "opmessage": {
      "default_msg": 1,
      "mediatypeid": "1",
      "subject": "Problem: {EVENT.NAME}",
      "message": "Problem on {HOST.NAME} at {EVENT.DATE} {EVENT.TIME}"
    }
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.getoperations

Получение операций действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `output` | Array | Нет | Поля для возврата |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.getoperations",
  "params": {
    "actionid": "10",
    "output": ["operationid", "name", "operationtype"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.addoperations

Добавление операций к действию.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `operations` | Array | Да | Массив операций |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.addoperations",
  "params": {
    "actionid": "10",
    "operations": [
      {
        "operationtype": 0,
        "esc_period": "5m",
        "esc_step_from": 1,
        "esc_step_to": 3,
        "opmessage": {
          "default_msg": 1,
          "mediatypeid": "1"
        },
        "opmessage_grp": [{"usrgrpid": "14"}]
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.updateoperations

Обновление операций действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `operations` | Array | Да | Массив операций с `operationid` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.updateoperations",
  "params": {
    "operations": [
      {
        "operationid": "1",
        "esc_period": "10m"
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.deleteoperations

Удаление операций действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `operationids` | Array | Да | Массив ID операций |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.deleteoperations",
  "params": {
    "operationids": ["1", "2"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.getrecoveryoperations

Получение операций восстановления действия.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `output` | Array | Нет | Поля для возврата |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.getrecoveryoperations",
  "params": {
    "actionid": "10",
    "output": ["operationid", "operationtype"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.addrecoveryoperations

Добавление операций восстановления.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `operations` | Array | Да | Массив операций восстановления |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.addrecoveryoperations",
  "params": {
    "actionid": "10",
    "operations": [
      {
        "operationtype": 0,
        "opmessage": {
          "default_msg": 1,
          "mediatypeid": "1"
        },
        "opmessage_grp": [{"usrgrpid": "14"}]
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.updaterecoveryoperations

Обновление операций восстановления.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `operations` | Array | Да | Массив операций с `operationid` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.updaterecoveryoperations",
  "params": {
    "operations": [
      {
        "operationid": "5",
        "opmessage": {
          "default_msg": 1,
          "mediatypeid": "1",
          "subject": "Recovery: {EVENT.NAME}"
        }
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.deleterecoveryoperations

Удаление операций восстановления.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `operationids` | Array | Да | Массив ID операций |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.deleterecoveryoperations",
  "params": {
    "operationids": ["5"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.getupdateoperations

Получение операций обновления.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `output` | Array | Нет | Поля для возврата |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.getupdateoperations",
  "params": {
    "actionid": "10",
    "output": ["operationid", "operationtype"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.addupdateoperations

Добавление операций обновления.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `actionid` | ID | Да | Идентификатор действия |
| `operations` | Array | Да | Массив операций обновления |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.addupdateoperations",
  "params": {
    "actionid": "10",
    "operations": [
      {
        "operationtype": 6,
        "opconditions": [
          {"conditiontype": 0, "value": "1"}
        ],
        "operationtype": 0,
        "opmessage": {
          "default_msg": 1,
          "mediatypeid": "1"
        },
        "opmessage_grp": [{"usrgrpid": "14"}]
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.updateupdateoperations

Обновление операций обновления.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `operations` | Array | Да | Массив операций с `operationid` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.updateupdateoperations",
  "params": {
    "operations": [
      {
        "operationid": "10",
        "opmessage": {
          "default_msg": 1,
          "mediatypeid": "1",
          "subject": "Update: {EVENT.NAME}"
        }
      }
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод action.deleteupdateoperations

Удаление операций обновления.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `operationids` | Array | Да | Массив ID операций |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "action.deleteupdateoperations",
  "params": {
    "operationids": ["10"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Действия"*
