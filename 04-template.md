# Шаблоны (Templates)

Шаблон — это набор элементов данных, триггеров, графиков и правил обнаружения, который можно применять к множеству хостов.

## Объект шаблона (Template object)

| Поле | Тип | Описание |
|:--- |:--- |:--- |
| `templateid` | ID | Идентификатор шаблона |
| `host` | String | Техническое имя шаблона |
| `name` | String | Отображаемое имя |
| `description` | String | Описание |
| `groups` | Array | Группы шаблонов |
| `macros` | Array | Макросы |
| `tags` | Array | Теги |
| `template_groups` | Array | Группы шаблонов |
| `parent_templateids` | Array | Родительские шаблоны |
| `templateids` | Array | Дочерние шаблоны |
| `items` | Array | Элементы данных |
| `triggers` | Array | Триггеры |
| `graphs` | Array | Графики |
| `discovery_rules` | Array | Правила обнаружения |
| `hosts` | Array | Привязанные хосты |
| `uuid` | String | Уникальный идентификатор |

## Метод template.get

Получение списка шаблонов или конкретного шаблона.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `output` | Array | Нет | Поля для возврата |
| `selectGroups` | Array | Нет | Выбрать группы шаблонов |
| `selectHosts` | Array | Нет | Выбрать привязанные хосты |
| `selectItems` | Array | Нет | Выбрать элементы данных |
| `selectTriggers` | Array | Нет | Выбрать триггеры |
| `selectGraphs` | Array | Нет | Выбрать графики |
| `selectDiscoveryRules` | Array | Нет | Выбрать правила обнаружения |
| `selectMacros` | Array | Нет | Выбрать макросы |
| `selectTags` | Array | Нет | Выбрать теги |
| `selectParentTemplates` | Array | Нет | Выбрать родительские шаблоны |
| `filter` | Object | Нет | Условия фильтрации |
| `search` | Object | Нет | Поиск по подстроке |
| `start` | Integer | Нет | Начальная позиция |
| `limit` | Integer | Нет | Ограничение количества |
| `sortfield` | Array/String | Нет | Поле сортировки |
| `sortorder` | Array/String | Нет | Порядок сортировки |
| `templateids` | Array | Нет | Фильтр по ID шаблонов |
| `groupids` | Array | Нет | Фильтр по ID групп |
| `editable` | Boolean | Нет | Только редактируемые |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.get",
  "params": {
    "output": ["templateid", "host", "name", "description"],
    "selectGroups": ["groupid", "name"],
    "selectItems": ["itemid", "name", "key_"],
    "selectTriggers": ["triggerid", "priority", "description"],
    "sortfield": "name",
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
      "templateid": "10001",
      "host": "Template OS Linux",
      "name": "Template OS Linux",
      "description": "Standard monitoring template for Linux systems",
      "groups": [
        {"groupid": "1", "name": "Templates"}
      ],
      "items": [
        {"itemid": "23298", "name": "CPU load", "key_": "system.cpu.load"}
      ],
      "triggers": [
        {"triggerid": "16376", "priority": "3", "description": "CPU load too high on {HOST.NAME}"}
      ]
    }
  ],
  "id": 1
}
```

## Метод template.create

Создание нового шаблона.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `host` | String | Да | Техническое имя шаблона |
| `groups` | Array | Да | Массив `{"groupid": "id"}` |
| `name` | String | Нет | Отображаемое имя |
| `description` | String | Нет | Описание |
| `macros` | Array | Нет | Макросы |
| `tags` | Array | Нет | Теги |
| `template_groups` | Array | Нет | Группы шаблонов |
| `parent_templateids` | Array | Нет | Родительские шаблоны |
| `items` | Array | Нет | Элементы данных |
| `triggers` | Array | Нет | Триггеры |
| `graphs` | Array | Нет | Графики |
| `discovery_rules` | Array | Нет | Правила обнаружения |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.create",
  "params": {
    "host": "Template Custom App",
    "name": "Custom Application Monitoring",
    "description": "Template for monitoring custom applications",
    "groups": [{"groupid": "1"}],
    "tags": [{"tag": "application", "value": "custom"}],
    "macros": [{"macro": "{$APP_PORT}", "value": "8080"}]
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
    "templateids": ["10050"]
  },
  "id": 1
}
```

## Метод template.update

Обновление существующего шаблона.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templateid` | ID | Да | Идентификатор шаблона |
| `host` | String | Нет | Техническое имя |
| `name` | String | Нет | Отображаемое имя |
| `description` | String | Нет | Описание |
| `groups` | Array | Нет | Группы шаблонов |
| `macros` | Array | Нет | Макросы |
| `tags` | Array | Нет | Теги |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.update",
  "params": {
    "templateid": "10050",
    "name": "Updated Custom App Template",
    "description": "Updated description for the template"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод template.delete

Удаление одного или нескольких шаблонов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templateids` | Array | Да | Массив идентификаторов шаблонов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.delete",
  "params": {
    "templateids": ["10050", "10051"]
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
    "templateids": ["10050", "10051"]
  },
  "id": 1
}
```

## Метод template.massadd

Массовое добавление элементов к шаблону.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templates` | Array | Да | Массив шаблонов `{"templateid": "id"}` |
| `items` | Array | Нет | Массив элементов для добавления |
| `triggers` | Array | Нет | Массив триггеров для добавления |
| `graphs` | Array | Нет | Массив графиков для добавления |
| `discovery_rules` | Array | Нет | Массив правил обнаружения для добавления |
| `macros` | Array | Нет | Массив макросов для добавления |
| `groups` | Array | Нет | Массив групп для добавления |
| `tags` | Array | Нет | Массив тегов для добавления |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.massadd",
  "params": {
    "templates": [{"templateid": "10050"}],
    "items": [
      {"name": "New item", "key_": "custom.item1", "type": 0, "value_type": 0}
    ],
    "triggers": [
      {"description": "New trigger", "expression": "last(/Template Custom App/custom.item1)>0", "priority": 3}
    ]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод template.massremove

Массовое удаление элементов из шаблона.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templates` | Array | Да | Массив шаблонов |
| `items` | Array | Нет | Массив элементов для удаления |
| `triggers` | Array | Нет | Массив триггеров для удаления |
| `graphs` | Array | Нет | Массив графиков для удаления |
| `discovery_rules` | Array | Нет | Массив правил обнаружения для удаления |
| `macros` | Array | Нет | Массив макросов для удаления |
| `groups` | Array | Нет | Массив групп для удаления |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.massremove",
  "params": {
    "templates": [{"templateid": "10050"}],
    "items": ["23500", "23501"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод template.link

Привязка шаблона к хостам.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templateids` | Array | Да | Массив ID шаблонов |
| `hostids` | Array | Да | Массив ID хостов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.link",
  "params": {
    "templateids": ["10001"],
    "hostids": ["10084", "10085"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод template.unlink

Отвязка шаблона от хостов.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templateids` | Array | Да | Массив ID шаблонов |
| `hostids` | Array | Да | Массив ID хостов |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.unlink",
  "params": {
    "templateids": ["10001"],
    "hostids": ["10084"]
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод template.isreadable

Проверка доступности шаблона для чтения.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templateid` | ID | Да | Идентификатор шаблона |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.isreadable",
  "params": {
    "templateid": "10001"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

## Метод template.iswritable

Проверка доступности шаблона для записи.

### Параметры

| Параметр | Тип | Обязательность | Описание |
|:--- |:--- |:---: |:--- |
| `templateid` | ID | Да | Идентификатор шаблона |

### Пример запроса

```json
{
  "jsonrpc": "2.0",
  "method": "template.iswritable",
  "params": {
    "templateid": "10001"
  },
  "auth": "ваш_токен",
  "id": 1
}
```

---

*Конец раздела "Шаблоны"*
