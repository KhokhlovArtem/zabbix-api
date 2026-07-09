# Элементы данных (Items)

Элемент данных определяет, какие метрики собираются с хоста, как часто и каким способом.

## Объект элемента данных (Item object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `itemid` | ID | Идентификатор элемента |
| `hostid` | ID | Идентификатор хоста |
| `name` | String | Название элемента |
| `key_` | String | Ключ элемента (惟一ный идентификатор внутри хоста) |
| `type` | Integer | Тип элемента |
| `value_type` | Integer | Тип значения |
| `delay` | String | Интервал сбора данных (update interval) |
| `history` | String | Период хранения истории |
| `trends` | String | Период хранения трендов |
| `status` | Integer | Статус: `0` — включен, `1` — отключен |
| `units` | String | Единицы измерения |
| `formula` | String | Формула для вычисляемых элементов |
| `params` | String | Параметры (зависят от типа) |
| `ipmi_sensor` | String | IPMI сенсор |
| `snmp_oid` | String | OID для SNMP |
| `tags` | Array | Теги |
| `trapper_hosts` | String | Хосты для trapper |
| `authtype` | Integer | Тип аутентификации (SSH, Telnet) |
| `username` | String | Имя пользователя |
| `password` | String | Пароль |
| `publickey` | String | Публичный ключ |
| `privatekey` | String | Приватный ключ |
| `params` | String | Дополнительные параметры |
| `description` | String | Описание |
| `lifetime` | String | Период жизни |
| `logtimefmt` | String | Формат времени для логов |
| `valuemapid` | ID | Идентификатор маппинга значений |
| `preprocessing` | Array | Правила предобработки |
| `items` | Array | Дочерние элементы (для зависимых элементов) |

## Типы элементов

| Значение | Тип | Описание |
|:--- |:--- |:--- |
| `0` | Zabbix agent | Пассивные проверки агента |
| `1` | SNMP agent | SNMP проверки |
| `2` | Zabbix trapper | Trapper (отправка данных клиентом) |
| `3` | Событие IPMI | IPMI |
| `4` | Zabbix internal | Внутренние проверки |
| `5` | Зависимый элемент | Зависит от другого элемента |
| `6` | HTTP agent | HTTP проверки |
| `7` | Событие SNMP trap | SNMP trap |
| `8` | Зตรว | Zabbix aggregate |
| `9` | HTTP agent | HTTP agent (повторный) |
| `10` | Script | Скрипт |
| `11` | Доступ | Доступ ( telnet, SSH) |
| `12` | Зตรว | Зตรว (повторный) |
| `13` | External check | Внешняя проверка |
| `14` | Database monitor | Мониторинг БД |
| `15` | Calculated | Вычисляемый элемент |
| `16` | JMX agent | JMX |
| `17` | SNMP trap | SNMP trap (повторный) |
| `18` | Dependent item | Зависимый элемент (повторный) |

## Типы значений

| Значение | Тип | Описание |
|:--- |:--- |:--- |
| `0` | Numeric float | Число с плавающей точкой |
| `1` | Character | Строка |
| `2` | Log | Лог |
| `3` | Numeric unsigned | Беззнаковое целое |
| `4` | Text | Текст |

## Метод item.get

Получение списка элементов данных или конкретного элемента.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectTags` | Array | Нет | Выбрать теги |
| `selectTriggers` | Array | Нет | Выбрать связанные триггеры |
| `selectHosts` | Array | Нет | Выбрать хосты |
| `selectDiscoveryRule` | Array | Нет | Выбрать правило обнаружения |
| `selectPreprocessing` | Array | Нет | Выбрать правила предобработки |
| `selectLastEvent` | Array | Нет | Выбрать последнее событие |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `hostids` | Array/String | Нет | Фильтр по ID хостов |
| `itemids` | Array | Нет | Фильтр по ID элементов |
| `masterItemid` | ID | Нет | Фильтр по ID родительского элемента |
| `status` | Integer | Нет | Фильтр по статусу |
| `monitored` | Boolean | Нет | Только мониторимые элементы |
| `with_triggers` | Boolean | Нет | Только элементы с триггерами |
| `editable` | Boolean | Нет | Только редактируемые элементы |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.get",
  "params": {
    "output": ["itemid", "name", "key_", "type", "value_type", "delay", "status", "lastvalue"],
    "selectHosts": ["hostid", "host"],
    "selectTags": ["tag", "value"],
    "filter": {
      "status": 0
    },
    "hostids": "10084",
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
      "itemid": "23298",
      "name": "CPU load",
      "key_": "system.cpu.load",
      "type": "0",
      "value_type": "0",
      "delay": "30s",
      "status": "0",
      "lastvalue": "0.15",
      "hosts": [
        {
          "hostid": "10084",
          "host": "Zabbix server"
        }
      ],
      "tags": []
    }
  ],
  "id": 1
}
```

## Метод item.create

Создание нового элемента данных.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `name` | String | Да | Название элемента |
| `key_` | String | Да | Ключ элемента |
| `hostid` | ID | Да | Идентификатор хоста |
| `type` | Integer | Да | Тип элемента |
| `value_type` | Integer | Да | Тип значения |
| `delay` | String | Нет | Интервал сбора |
| `history` | String | Нет | Период хранения истории |
| `trends` | String | Нет | Период хранения трендов |
| `status` | Integer | Нет | Статус: `0` — включен, `1` — отключен |
| `units` | String | Нет | Единицы измерения |
| `description` | String | Нет | Описание |
| `tags` | Array | Нет | Теги `[{"tag": "key", "value": "val"}]` |
| `preprocessing` | Array | Нет | Правила предобработки |
| `valuemapid` | ID | Нет | Маппинг значений |
| `params` | String | Нет | Дополнительные параметры |
| `ipmi_sensor` | String | Нет | IPMI сенсор |
| `snmp_oid` | String | Нет | SNMP OID |
| `trapper_hosts` | String | Нет | Хосты для trapper |
| `authtype` | Integer | Нет | Тип аутентификации |
| `username` | String | Нет | Имя пользователя |
| `password` | String | Нет | Пароль |
| `publickey` | String | Нет | Публичный ключ |
| `privatekey` | String | Нет | Приватный ключ |
| `logtimefmt` | String | Нет | Формат времени |
| `lifetime` | String | Нет | Период жизни |
| `rule_conditions` | Array | Нет | Условия правила (для calculated) |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.create",
  "params": {
    "name": "CPU load (5min avg)",
    "key_": "system.cpu.load[avg5]",
    "hostid": "10084",
    "type": 0,
    "value_type": 0,
    "delay": "30s",
    "history": "7d",
    "trends": "365d",
    "units": "",
    "description": "Средняя нагрузка CPU за 5 минут",
    "tags": [
      {"tag": "component", "value": "cpu"}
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
    "itemids": ["23500"]
  },
  "id": 1
}
```

## Метод item.update

Обновление существующего элемента данных.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `itemid` | ID | Да | Идентификатор элемента |
| `name` | String | Нет | Название |
| `key_` | String | Нет | Ключ |
| `delay` | String | Нет | Интервал сбора |
| `history` | String | Нет | Период хранения |
| `trends` | String | Нет | Период трендов |
| `status` | Integer | Нет | Статус |
| `units` | String | Нет | Единицы измерения |
| `description` | String | Нет | Описание |
| `tags` | Array | Нет | Теги |
| `preprocessing` | Array | Нет | Правила предобработки |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.update",
  "params": {
    "itemid": "23500",
    "name": "CPU load (10min avg)",
    "delay": "60s",
    "history": "30d",
    "tags": [
      {"tag": "component", "value": "cpu"},
      {"tag": "priority", "value": "high"}
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод item.delete

Удаление одного или нескольких элементов данных.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `itemids` | Array | Да | Массив идентификаторов элементов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.delete",
  "params": {
    "itemids": ["23500", "23501"]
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
    "itemids": ["23500", "23501"]
  },
  "id": 1
}
```

## Метод item.getprototype

Получение прототипов элементов данных (для LLD).

### Параметры

Аналогичны `item.get` с дополнительными полями прототипов.

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.getprototype",
  "params": {
    "output": ["itemid", "name", "key_", "type"],
    "selectDiscoveryRule": ["itemid", "name"],
    "hostids": "10084",
    "limit": 10
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод item.updateprototype

Обновление прототипа элемента данных.

### Параметры

Аналогичны `item.update` с добавлением полей прототипа.

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.updateprototype",
  "params": {
    "itemid": "28001",
    "name": "CPU core {$CORENUM} load",
    "delay": "30s"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод item.deleteprototype

Удаление прототипа элемента данных.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `itemids` | Array | Да | Массив ID прототипов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.deleteprototype",
  "params": {
    "itemids": ["28001"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод item.updatedependencies

Обновление зависимых элементов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `itemids` | Array | Да | Массив ID элементов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.updatedependencies",
  "params": {
    "itemids": ["23500", "23501"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод item.get_prototypes_by_host

Получение прототипов элементов для указанного хоста.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hostid` | ID | Да | Идентификатор хоста |
| `output` | Array | Нет | Поля для возврата |
| `selectDiscoveryRule` | Array | Нет | Правило обнаружения |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "item.get_prototypes_by_host",
  "params": {
    "hostid": "10084",
    "output": ["itemid", "name", "key_"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Элементы данных"*
