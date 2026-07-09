# Хосты (Hosts)

Хост — это объект мониторинга в Zabbix: сервер, сетевое устройство, приложение или любой другой ресурс, который нужно мониторить.

## Объект хоста (Host object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `hostid` | ID | Идентификатор хоста |
| `proxy_hostid` | ID | Идентификатор прокси-сервера |
| `host` | String | Техническое имя хоста (惟一ный идентификатор) |
| `name` | String | Отображаемое имя хоста |
| `description` | String | Описание хоста |
| `status` | Integer | Статус мониторинга: `0` — включено, `1` — отключено |
| `maintenance_status` | Integer | Статус обслуживания: `0` — нет, `1` — в обслуживании |
| `maintenance_from` | Timestamp | Начало периода обслуживания |
| `maintenance_to` | Timestamp | Окончание периода обслуживания |
| `maintenance_type` | Integer | Тип обслуживания: `0` — с узлами, `1` — без узлов |
| `maintenance_id` | ID | Идентификатор периода обслуживания |
| `flags` | Integer | Флаги: `0` — обычный, `4` — созданный автоматически |
| `templateid` | ID | Идентификатор родительского шаблона |
| `wizard_mode` | Integer | Режим мастера: `0` — выключен, `1` — включен |
| `tls_connect` | Integer | Тип соединения: `1` — PSK, `2` — сертификат, `4` — не требовать |
| `tls_accept` | Integer | Тип принимаемого соединения |
| `tls_issuer` | String | Издатель сертификата |
| `tls_subject` | String | Субъект сертификата |
| `tls_psk_identity` | String | Идентификатор PSK |
| `tls_psk` | String | PSK ключ |
| `proxy_address` | String | Адрес прокси |
| `auto_compress` | Integer | Автоматическое сжатие: `0` — выключено, `1` — включено |
| `custom_interfaces` | Integer | Пользовательские интерфейсы: `0` — выключено, `1` — включено |
| `uuid` | String | Уникальный идентификатор хоста |

## Метод host.get

Получение списка хостов или конкретного хоста.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата. По умолчанию: `["hostid", "host", "name", "status"]` |
| `selectInterfaces` | Array | Нет | Выбрать интерфейсы хоста |
| `selectGroups` | Array | Нет | Выбрать группы хостов |
| `selectTemplates` | Array | Нет | Выбрать шаблоны |
| `selectItems` | Array | Нет | Выбрать элементы данных |
| `selectTriggers` | Array | Нет | Выбрать триггеры |
| `selectGraphs` | Array | Нет | Выбрать графики |
| `selectDiscoveryRules` | Array | Нет | Выбрать правила обнаружения |
| `selectLLDProxies` | Array | Нет | Выбрать прокси для LLD |
| `selectMacros` | Array | Нет | Выбрать макросы |
| `selectTags` | Array | Нет | Выбрать теги |
| `selectInventories` | Array | Нет | Выбрать инвентаризацию |
| `selectDashboards` | Array | Нет | Выбрать дашборды |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `searchWildcardsEnabled` | Boolean | Нет | Включить поиск с подстановочными знаками |
| `start` | Integer | Нет | Начальная позиция (смещение) |
| `limit` | Integer | Нет | Ограничение количества результатов |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки: `ASC` или `DESC` |
| `groupids` | Array | Нет | Фильтр по ID групп хостов |
| `templateids` | Array | Нет | Фильтр по ID шаблонов |
| `hostids` | Array/String | Нет | Фильтр по ID хостов |
| `proxyids` | Array | Нет | Фильтр по ID прокси |
| `status` | Integer | Нет | Фильтр по статусу: `0` — включено, `1` — отключено |
| `monitored_hosts` | Boolean | Нет | Только мониторимые хосты |
| `templated_hosts` | Boolean | Нет | Только шаблонные хосты |
| `with_monitored_items` | Boolean | Нет | Только хосты с мониторимыми элементами |
| `with_items` | Boolean | Нет | Только хосты с элементами |
| `with_triggers` | Boolean | Нет | Только хосты с триггерами |
| `with_graphs` | Boolean | Нет | Только хосты с графиками |
| `with_monitored_triggers` | Boolean | Нет | Только хосты с мониторимыми триггерами |
| `with_problem_discovery_triggers` | Boolean | Нет | Только хосты с проблемными триггерами обнаружения |
| `with_last_event_unacknowledged` | Boolean | Нет | Только хосты с неподтвержденными событиями |
| `proxy_hosts` | Boolean | Нет | Только хосты-прокси |
| `editable` | Boolean | Нет | Только редактируемые хосты |
| `selectDiscoveryRules` | Array | Нет | Выбрать правила обнаружения |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.get",
  "params": {
    "output": ["hostid", "host", "name", "status"],
    "selectInterfaces": ["ip", "port", "type", "main"],
    "selectGroups": ["groupid", "name"],
    "filter": {
      "status": 0
    },
    "sortfield": "host",
    "sortorder": "ASC",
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
      "hostid": "10084",
      "host": "Zabbix server",
      "name": "Zabbix server",
      "status": "0",
      "interfaces": [
        {
          "ip": "127.0.0.1",
          "port": "10050",
          "type": "1",
          "main": "1"
        }
      ],
      "groups": [
        {
          "groupid": "13",
          "name": "Linux servers"
        }
      ]
    }
  ],
  "id": 1
}
```

## Метод host.create

Создание нового хоста.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `host` | String | Да | Техническое имя хоста |
| `groups` | Array | Да | Массив объектов `{"groupid": "id"}` |
| `interfaces` | Array | Да | Массив интерфейсов хоста |
| `name` | String | Нет | Отображаемое имя |
| `description` | String | Нет | Описание |
| `status` | Integer | Нет | Статус: `0` — включено (по умолчанию), `1` — отключено |
| `proxy_hostid` | ID | Нет | Идентификатор прокси |
| `templateid` | ID | Нет | Родительский шаблон |
| `tags` | Array | Нет | Массив тегов `[{"tag": "key", "value": "val"}]` |
| `macros` | Array | Нет | Массив макросов |
| `tls_connect` | Integer | Нет | Тип соединения |
| `tls_accept` | Integer | Нет | Тип принимаемого соединения |
| `tls_issuer` | String | Нет | Издатель сертификата |
| `tls_subject` | String | Нет | Субъект сертификата |
| `tls_psk_identity` | String | Нет | Идентификатор PSK |
| `tls_psk` | String | Нет | PSK ключ |
| `inventory_mode` | Integer | Нет | Режим инвентаризации: `0` — отключена, `1` — включена, `2` — автоматическая |
| `inventory` | Object | Нет | Значения инвентаризации |

### Интерфейсы хоста

| Поле | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `type` | Integer | Да | Тип интерфейса: `1` — Agent, `2` — SNMP, `3` — IPMI, `4` — JMX |
| `main` | Integer | Да | Основной интерфейс: `0` — нет, `1` — да |
| `useip` | Integer | Да | Использовать IP: `0` — DNS, `1` — IP |
| `ip` | String | Да | IP-адрес |
| `dns` | String | Да | DNS-имя |
| `port` | String | Да | Порт |
| `bulk` | Integer | Нет | Массовый запрос SNMP: `0` — нет, `1` — да |
| `available` | Integer | Нет | Доступность: `0` — неизвестно, `1` — доступен, `2` — недоступен |
| `errors_from` | Timestamp | Нет | Время начала ошибок |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.create",
  "params": {
    "host": "New Linux Host",
    "name": "Production Server 01",
    "groups": [{"groupid": "13"}],
    "interfaces": [{
      "type": 1,
      "main": 1,
      "useip": 1,
      "ip": "192.168.1.100",
      "dns": "",
      "port": "10050",
      "bulk": 1
    }],
    "templates": [{"templateid": "10001"}],
    "tags": [{"tag": "environment", "value": "production"}],
    "macros": [{"macro": "{$SNMP_COMMUNITY}", "value": "public"}]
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
    "hostids": ["10010"]
  },
  "id": 1
}
```

## Метод host.update

Обновление существующего хоста.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hostid` | ID | Да | Идентификатор хоста |
| `host` | String | Нет | Техническое имя |
| `name` | String | Нет | Отображаемое имя |
| `description` | String | Нет | Описание |
| `status` | Integer | Нет | Статус |
| `proxy_hostid` | ID | Нет | Идентификатор прокси |
| `groups` | Array | Нет | Массив групп |
| `templates` | Array | Нет | Массив шаблонов |
| `tags` | Array | Нет | Массив тегов |
| `macros` | Array | Нет | Массив макросов |
| `interfaces` | Array | Нет | Массив интерфейсов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.update",
  "params": {
    "hostid": "10010",
    "name": "Updated Server Name",
    "status": 1,
    "tags": [
      {"tag": "environment", "value": "staging"},
      {"tag": "team", "value": "ops"}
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
    "hostids": ["10010"]
  },
  "id": 1
}
```

## Метод host.delete

Удаление одного или нескольких хостов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hostids` | Array | Да | Массив идентификаторов хостов для удаления |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.delete",
  "params": {
    "hostids": ["10010", "10011"]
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
    "hostids": ["10010", "10011"]
  },
  "id": 1
}
```

## Метод host.massadd

Массовое добавление связанных объектов к хостам.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hosts` | Array | Да | Массив `{"hostid": "id"}` |
| `interfaces` | Array | Нет | Массив интерфейсов для добавления |
| `groups` | Array | Нет | Массив групп для добавления |
| `templates` | Array | Нет | Массив шаблонов для добавления |
| `macros` | Array | Нет | Массив макросов для добавления |
| `tags` | Array | Нет | Массив тегов для добавления |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.massadd",
  "params": {
    "hosts": [{"hostid": "10010"}, {"hostid": "10011"}],
    "templates": [{"templateid": "10001"}],
    "groups": [{"groupid": "14"}]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод host.massremove

Массовое удаление связанных объектов у хостов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hosts` | Array | Да | Массив `{"hostid": "id"}` |
| `interfaces` | Array | Нет | Массив ID интерфейсов для удаления |
| `groups` | Array | Нет | Массив ID групп для удаления |
| `templates` | Array | Нет | Массив ID шаблонов для удаления |
| `macros` | Array | Нет | Массив макросов для удаления |
| `tags` | Array | Нет | Массив тегов для удаления |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.massremove",
  "params": {
    "hosts": [{"hostid": "10010"}],
    "templates": [{"templateid": "10001"}]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод host.massupdate

Массовое обновление свойств хостов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hosts` | Array | Да | Массив `{"hostid": "id"}` |
| `status` | Integer | Нет | Новый статус |
| `proxy_hostid` | ID | Нет | Новый прокси |
| `inventory_mode` | Integer | Нет | Режим инвентаризации |
| `interfaces` | Array | Нет | Новые интерфейсы |
| `tags` | Array | Нет | Новые теги |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.massupdate",
  "params": {
    "hosts": [
      {"hostid": "10010"},
      {"hostid": "10011"}
    ],
    "status": 1,
    "proxy_hostid": "10006"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод host.isreadable

Проверка доступности хоста для чтения текущим пользователем.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hostid` | ID | Да | Идентификатор хоста |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.isreadable",
  "params": {
    "hostid": "10084"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

### Пример ответа

```json
{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}
```

## Метод host.iswritable

Проверка доступности хоста для записи текущим пользователем.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `hostid` | ID | Да | Идентификатор хоста |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "host.iswritable",
  "params": {
    "hostid": "10084"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

### Пример ответа

```json
{
  "jsonrpc": "2.0",
  "result": true,
  "id": 1
}
```

---

*Конец раздела "Хосты"*
