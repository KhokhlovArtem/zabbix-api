# Прокси (Proxies)

Прокси-серверы используются для сбора данных мониторинга в распределенных сетях и передачи их на центральный сервер Zabbix.

## Объект прокси (Proxy object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `proxyid` | ID | Идентификатор прокси |
| `host` | String | Техническое имя прокси |
| `name` | String | Отображаемое имя |
| `status` | Integer | Статус: `0` — активен, `1` — неактивен |
| `description` | String | Описание |
| `tls_connect` | Integer | Тип соединения с сервером |
| `tls_accept` | Integer | Тип принимаемого соединения |
| `tls_issuer` | String | Издатель сертификата |
| `tls_subject` | String | Субъект сертификата |
| `tls_psk_identity` | String | Идентификатор PSK |
| `tls_psk` | String | PSK ключ |
| `tls_psk_identity` | String | Идентификатор PSK |
| `tls_psk` | String | PSK ключ |
| `allowed_hosts` | Array | Разрешенные хосты |
| `address` | String | Адрес прокси |
| `port` | String | Порт |
| `auto_compress` | Integer | Автоматическое сжатие: `0` — выключено, `1` — включено |
| `local_data` | String | Локальные данные |
| `proxy_local_data` | String | Локальные данные прокси |
| `local_time` | Timestamp | Локальное время |
| `local_correct_time` | Timestamp | Корректное локальное время |
| `proxy_groupid` | ID | Группа прокси |
| `timeout` | String | Тайм-аут |
| `lastaccess` | Timestamp | Последний доступ |

## Метод proxy.get

Получение списка прокси или конкретного прокси.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectHosts` | Array | Нет | Выбрать хосты |
| `selectInterface` | Array | Нет | Выбрать интерфейс |
| `selectProxyGroups` | Array | Нет | Выбрать группы прокси |
| `selectOperations` | Array | Нет | Выбрать операции |
| `selectItems` | Array | Нет | Выбрать элементы |
| `selectTriggers` | Array | Нет | Выбрать триггеры |
| `selectDiscoveryRules` | Array | Нет | Выбрать правила обнаружения |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `proxyids` | Array | Нет | Фильтр по ID прокси |
| `editable` | Boolean | Нет | Только редактируемые |
| `with_monitored_items` | Boolean | Нет | С мониторимыми элементами |
| `with_items` | Boolean | Нет | С элементами |
| `with_triggers` | Boolean | Нет | С триггерами |
| `with_monitored_triggers` | Boolean | Нет | С мониторимыми триггерами |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.get",
  "params": {
    "output": ["proxyid", "host", "name", "status", "address", "port"],
    "selectHosts": ["hostid", "host"],
    "selectInterface": ["ip", "port"],
    "filter": {
      "status": 0
    },
    "sortfield": "host",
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
      "proxyid": "10006",
      "host": "Proxy01",
      "name": "Primary Proxy",
      "status": "0",
      "address": "192.168.1.200",
      "port": "10051",
      "hosts": [
        {"hostid": "10085", "host": "Server01"}
      ],
      "interface": {"ip": "192.168.1.200", "port": "10051"}
    }
  ],
  "id": 1
}
```

## Метод proxy.create

Создание нового прокси.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `host` | String | Да | Техническое имя прокси |
| `name` | String | Нет | Отображаемое имя |
| `status` | Integer | Нет | Статус: `0` — активен, `1` — неактивен |
| `description` | String | Нет | Описание |
| `tls_connect` | Integer | Нет | Тип соединения |
| `tls_accept` | Integer | Нет | Тип принимаемого соединения |
| `tls_issuer` | String | Нет | Издатель сертификата |
| `tls_subject` | String | Нет | Субъект сертификата |
| `tls_psk_identity` | String | Нет | Идентификатор PSK |
| `tls_psk` | String | Нет | PSK ключ |
| `allowed_hosts` | Array | Нет | Разрешенные хосты |
| `address` | String | Да | Адрес прокси |
| `port` | String | Да | Порт |
| `auto_compress` | Integer | Нет | Автоматическое сжатие |
| `proxy_groupid` | ID | Нет | Группа прокси |
| `timeout` | String | Нет | Тайм-аут |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.create",
  "params": {
    "host": "NewProxy",
    "name": "New Remote Proxy",
    "status": 0,
    "address": "10.0.0.100",
    "port": "10051",
    "auto_compress": 1,
    "tls_connect": 2,
    "tls_accept": 2,
    "tls_psk_identity": "proxy-identity",
    "tls_psk": "1234567890abcdef1234567890abcdef"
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
    "proxyids": ["10007"]
  },
  "id": 1
}
```

## Метод proxy.update

Обновление существующего прокси.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `proxyid` | ID | Да | Идентификатор прокси |
| `host` | String | Нет | Техническое имя |
| `name` | String | Нет | Отображаемое имя |
| `status` | Integer | Нет | Статус |
| `description` | String | Нет | Описание |
| `address` | String | Нет | Адрес |
| `port` | String | Нет | Порт |
| `tls_connect` | Integer | Нет | Тип соединения |
| `tls_accept` | Integer | Нет | Тип принимаемого соединения |
| `tls_issuer` | String | Нет | Издатель сертификата |
| `tls_subject` | String | Нет | Субъект сертификата |
| `tls_psk_identity` | String | Нет | Идентификатор PSK |
| `tls_psk` | String | Нет | PSK ключ |
| `allowed_hosts` | Array | Нет | Разрешенные хосты |
| `auto_compress` | Integer | Нет | Автоматическое сжатие |
| `proxy_groupid` | ID | Нет | Группа прокси |
| `timeout` | String | Нет | Тайм-аут |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.update",
  "params": {
    "proxyid": "10007",
    "name": "Updated Proxy",
    "address": "10.0.0.101",
    "auto_compress": 0
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод proxy.delete

Удаление одного или нескольких прокси.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `proxyids` | Array | Да | Массив идентификаторов прокси |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.delete",
  "params": {
    "proxyids": ["10007", "10008"]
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
    "proxyids": ["10007", "10008"]
  },
  "id": 1
}
```

## Метод proxy.massadd

Массовое добавление хостов к прокси.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `proxyids` | Array | Да | Массив ID прокси |
| `hosts` | Array | Да | Массив хостов `{"hostid": "id"}` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.massadd",
  "params": {
    "proxyids": ["10006"],
    "hosts": [
      {"hostid": "10085"},
      {"hostid": "10086"}
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод proxy.massremove

Массовое удаление хостов из прокси.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `proxyids` | Array | Да | Массив ID прокси |
| `hosts` | Array | Да | Массив хостов `{"hostid": "id"}` |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.massremove",
  "params": {
    "proxyids": ["10006"],
    "hosts": [{"hostid": "10085"}]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод proxy.isreadable

Проверка доступности прокси для чтения.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `proxyid` | ID | Да | Идентификатор прокси |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.isreadable",
  "params": {
    "proxyid": "10006"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод proxy.iswritable

Проверка доступности прокси для записи.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `proxyid` | ID | Да | Идентификатор прокси |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "proxy.iswritable",
  "params": {
    "proxyid": "10006"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Прокси"*
