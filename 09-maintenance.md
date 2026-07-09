# Обслуживание (Maintenance)

Периоды обслуживания используются для подавления уведомлений во время плановых работ.

## Объект обслуживания (Maintenance object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `maintenanceid` | ID | Идентификатор обслуживания |
| `name` | String | Название периода обслуживания |
| `description` | String | Описание |
| `active_since` | Timestamp | Время начала |
| `active_till` | Timestamp | Время окончания |
| `maintenance_type` | Integer | Тип: `0` — с узлами, `1` — без узлов |
| `status` | Integer | Статус: `0` — неактивно, `1` — активно |
| `tags` | Array | Фильтры тегов |
| `groups` | Array | Группы хостов |
| `host_recur` | Array | Повторяющиеся хосты |
| `hosts` | Array | Хосты |
| `timeperiods` | Array | Периоды времени |

## Метод maintenance.get

Получение списка периодов обслуживания или конкретного периода.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectGroups` | Array | Нет | Выбрать группы хостов |
| `selectHosts` | Array | Нет | Выбрать хосты |
| `selectTimeperiods` | Array | Нет | Выбрать периоды времени |
| `selectTags` | Array | Нет | Выбрать фильтры тегов |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `maintenanceids` | Array | Нет | Фильтр по ID обслуживаний |
| `active` | Boolean | Нет | Только активные |
| `with_hosts` | Boolean | Нет | С хостами |
| `with_groups` | Boolean | Нет | С группами |
| `with_timeperiods` | Boolean | Нет | С периодами времени |
| `editable` | Boolean | Нет | Только редактируемые |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "maintenance.get",
  "params": {
    "output": ["maintenanceid", "name", "active_since", "active_till", "status", "maintenance_type"],
    "selectGroups": ["groupid", "name"],
    "selectHosts": ["hostid", "host"],
    "selectTimeperiods": ["timeperiodid", "start", "period", "time"],
    "filter": {
      "status": 1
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
      "maintenanceid": "1",
      "name": "Scheduled maintenance",
      "active_since": "1494326400",
      "active_till": "1494412800",
      "status": "1",
      "maintenance_type": "0",
      "groups": [
        {"groupid": "13", "name": "Linux servers"}
      ],
      "hosts": [
        {"hostid": "10084", "host": "Zabbix server"}
      ],
      "timeperiods": [
        {
          "timeperiodid": "1",
          "start": "1494326400",
          "period": "86400",
          "time": "00:00-01:00"
        }
      ]
    }
  ],
  "id": 1
}
```

## Метод maintenance.create

Создание нового периода обслуживания.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `name` | String | Да | Название |
| `active_since` | Timestamp | Да | Время начала |
| `active_till` | Timestamp | Да | Время окончания |
| `description` | String | Нет | Описание |
| `maintenance_type` | Integer | Нет | Тип: `0` — с узлами, `1` — без узлов |
| `groups` | Array | Нет | Группы хостов `{"groupid": "id"}` |
| `hosts` | Array | Нет | Хосты `{"hostid": "id"}` |
| `timeperiods` | Array | Нет | Периоды времени |
| `tags` | Array | Нет | Фильтры тегов |

### Периоды времени (timeperiods)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `start` | Timestamp | Время начала (для одноразового) |
| `period` | Integer | Период в секундах (для ежедневного/еженедельного) |
| `time` | String | Время (для ежедневного/еженедельного) |
| `start_date` | Timestamp | Дата начала (для ежемесячного) |
| `every` | Integer | Интервал (для ежемесячного) |
| `dayofweek` | Integer | День недели (для еженедельного) |
| `month` | Integer | Месяц (для ежемесячного) |
| `day` | Integer | День (для ежемесячного) |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "maintenance.create",
  "params": {
    "name": "Weekly maintenance",
    "description": "Scheduled weekly maintenance window",
    "active_since": "1494326400",
    "active_till": "1494412800",
    "maintenance_type": 0,
    "groups": [{"groupid": "13"}],
    "hosts": [{"hostid": "10084"}],
    "timeperiods": [
      {
        "start": 0,
        "period": 86400,
        "time": "02:00-04:00"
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
    "maintenanceids": ["2"]
  },
  "id": 1
}
```

## Метод maintenance.update

Обновление существующего периода обслуживания.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `maintenanceid` | ID | Да | Идентификатор обслуживания |
| `name` | String | Нет | Название |
| `active_since` | Timestamp | Нет | Время начала |
| `active_till` | Timestamp | Нет | Время окончания |
| `description` | String | Нет | Описание |
| `maintenance_type` | Integer | Нет | Тип |
| `groups` | Array | Нет | Группы хостов |
| `hosts` | Array | Нет | Хосты |
| `timeperiods` | Array | Нет | Периоды времени |
| `tags` | Array | Нет | Фильтры тегов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "maintenance.update",
  "params": {
    "maintenanceid": "2",
    "name": "Updated maintenance window",
    "active_till": "1494499200"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод maintenance.delete

Удаление одного или нескольких периодов обслуживания.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `maintenanceids` | Array | Да | Массив идентификаторов обслуживаний |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "maintenance.delete",
  "params": {
    "maintenanceids": ["2", "3"]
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
    "maintenanceids": ["2", "3"]
  },
  "id": 1
}
```

## Метод maintenance.getobjects

Получение объектов (хостов/групп), находящихся в обслуживании.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `hosts` | Array | Нет | Фильтр по хостам |
| `groups` | Array | Нет | Фильтр по группам |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "maintenance.getobjects",
  "params": {
    "output": ["maintenanceid", "name"],
    "hosts": [{"hostid": "10084"}]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод maintenance.isreadable

Проверка доступности обслуживания для чтения.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `maintenanceid` | ID | Да | Идентификатор обслуживания |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "maintenance.isreadable",
  "params": {
    "maintenanceid": "1"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод maintenance.iswritable

Проверка доступности обслуживания для записи.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `maintenanceid` | ID | Да | Идентификатор обслуживания |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "maintenance.iswritable",
  "params": {
    "maintenanceid": "1"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Обслуживание"*
