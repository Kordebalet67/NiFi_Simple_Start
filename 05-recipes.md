# 05. Рецепты

[← Оглавление](README.md)

## Рецепт 1. JSON с эндпоинта → фильтры → «история» и «работа» → Postgres + папка для бота

### 1. Постановка задачи

- забираем JSON с HTTP-эндпоинта по расписанию;
- применяем заданные фильтры и делим поток на два направления: **история** и **в работу**;
- **история** → таблица `история` в PostgreSQL;
- **работа** → таблица `работа` в той же БД **и** JSON-файл в папку-outbox, откуда его потом заберёт бот;
- ничего не теряем молча: всё, что не подошло ни под один фильтр, уходит в карантин.

### 2. Схема потока

```
[InvokeHTTP]  GET #{api.url}, Always Output Response = true
      │ Response
      ▼
[RouteOnAttribute]  http_ok = ${invokehttp.status.code:equals('200')}
      ├── http_ok ──► [QueryRecord]
      │                  ├── history ─► [PutDatabaseRecord: история]
      │                  ├── work ────► [PutDatabaseRecord: работа]
      │                  │                   └─success─► [UpdateAttribute] ─► [PutFile: bot/outbox]
      │                  ├── skipped ─► [PutFile: skipped] + [LogAttribute]
      │                  ├── failure ─► [LogAttribute error] + [PutFile: errors]
      │                  └── original ─► auto terminate
      └── unmatched ─► [LogAttribute error] + [PutFile: errors/http]
```

**Почему так:**
- `Always Output Response = true` + проверка `invokehttp.status.code` — гарантия, что тело ответа с ошибкой (401/500) не поедет в БД как данные.
- `QueryRecord` — один процессор, несколько именованных SQL-выходов. Фильтры любой сложности без вложенного Expression Language, плюс попутно приводим типы и отбрасываем лишние поля.
- Файл для бота пишется **после** успешной записи в БД (`success` у PutDatabaseRecord), а не параллельно.

### 3. Подготовка

#### 3.1 PostgreSQL

```bash
docker run --name pg-nifi -d -p 5432:5432 \
  -e POSTGRES_USER=nifi \
  -e POSTGRES_PASSWORD=nifi_pass \
  -e POSTGRES_DB=nifi_demo \
  postgres:16
```

`schema.sql`:
```sql
CREATE TABLE IF NOT EXISTS public."история" (
    id          bigint PRIMARY KEY,
    title       text,
    status      text,
    amount      numeric(12,2),
    updated_at  timestamptz,
    manager     text,
    loaded_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE IF NOT EXISTS public."работа" (
    id          bigint PRIMARY KEY,
    title       text,
    status      text,
    amount      numeric(12,2),
    updated_at  timestamptz,
    manager     text,
    loaded_at   timestamptz NOT NULL DEFAULT now(),
    sent_at     timestamptz          -- заполняет бот после отправки
);

CREATE INDEX IF NOT EXISTS idx_rabota_status ON public."работа" (status);
```

```bash
docker exec -i pg-nifi psql -U nifi -d nifi_demo < schema.sql
```

> Кириллические имена таблиц в PostgreSQL требуют двойных кавычек в SQL. В NiFi для этого включаем `Quote Table Identifiers` и `Quote Column Identifiers`.

#### 3.2 JDBC-драйвер

```bash
mkdir -p /opt/nifi/drivers
curl -L -o /opt/nifi/drivers/postgresql-42.7.4.jar \
  https://jdbc.postgresql.org/download/postgresql-42.7.4.jar
# подставьте актуальную версию и убедитесь, что файл читает пользователь NiFi
ls -l /opt/nifi/drivers
```

#### 3.3 Папки

```bash
mkdir -p /tmp/nifi/bot/outbox /tmp/nifi/skipped /tmp/nifi/errors
```

> 🔥 Каталоги должны быть доступны **пользователю, от которого запущен NiFi**, иначе поймаете знакомую ошибку прав. См. [Грабли 2](03-troubleshooting.md#грабли-2-недостаточно-прав).

#### 3.4 Parameter Context

Global Menu ☰ → Parameter Contexts → создать `api-prod`:

| Параметр | Значение | Sensitive |
|---|---|---|
| `api.url` | `http://localhost:8099/data.json` | нет |
| `api.token` | ваш токен | **да** |
| `work.min.amount` | `1000` | нет |
| `bot.outbox` | `/tmp/nifi/bot/outbox` | нет |
| `db.url` | `jdbc:postgresql://localhost:5432/nifi_demo` | нет |
| `db.user` | `nifi` | нет |
| `db.password` | `nifi_pass` | **да** |
| `jdbc.driver.path` | `/opt/nifi/drivers/postgresql-42.7.4.jar` | нет |

Привяжите контекст к процесс-группе рецепта.

#### 3.5 Тестовый эндпоинт, если реального ещё нет

```bash
mkdir -p /tmp/mock-api
cat > /tmp/mock-api/data.json <<'JSON'
[
  {"id":1001,"title":"Замена счётчика","status":"closed","amount":1500.00,"updated_at":"2026-11-02T09:12:00Z","manager":"anna"},
  {"id":1002,"title":"Проверка линии","status":"new","amount":4200.50,"updated_at":"2026-12-13T14:05:30Z","manager":"boris"},
  {"id":1003,"title":"Пломбировка","status":"in_progress","amount":900.00,"updated_at":"2026-12-14T08:00:00Z","manager":"chen"},
  {"id":1004,"title":"Архивная заявка","status":"archived","amount":10.00,"updated_at":"2025-06-01T00:00:00Z","manager":"anna"}
]
JSON
cd /tmp/mock-api && python3 -m http.server 8099
```

Ожидаемый результат: `1001`, `1004` → история; `1002` → работа + файл боту; `1003` → skipped (не прошёл порог суммы).

### 4. Процессоры по шагам

#### 4.1 InvokeHTTP

InvokeHTTP умеет быть источником сам — входная стрелка не нужна.

| Свойство | Значение |
|---|---|
| HTTP Method | `GET` |
| Remote URL | `#{api.url}` |
| **Always Output Response** | `true` |
| Connection Timeout | `10 secs` |
| Read Timeout | `30 secs` |
| динамическое `Authorization` | `Bearer #{api.token}` |
| динамическое `Accept` | `application/json` |
| **Scheduling → Run Schedule** | `60 sec` |

Relationships: `Response` → дальше; `Original`, `Retry`, `No Retry`, `Failure` → auto terminate (ошибки транспорта видны в bulletins, а тела ошибок ловим через проверку статуса ниже).

#### 4.2 RouteOnAttribute — отсекаем не-200

| Свойство | Значение |
|---|---|
| Routing Strategy | `Route to Property name` |
| динамическое `http_ok` | `${invokehttp.status.code:equals('200')}` |

`http_ok` → QueryRecord; `unmatched` → LogAttribute (error) + PutFile в `/tmp/nifi/errors/http`.

#### 4.3 Controller Services

Создайте три сервиса и **обязательно Enable** (иначе процессоры будут невалидны — [Грабли 3](03-troubleshooting.md#грабли-3-очередь-стоит-перед-convertrecord)).

**JsonTreeReader** — имя `JsonTreeReader-Infer`

| Свойство | Значение |
|---|---|
| Schema Access Strategy | `Infer Schema` |
| Timestamp Format | `yyyy-MM-dd'T'HH:mm:ssXXX` |
| Date Format | `yyyy-MM-dd` |

**JsonRecordSetWriter** — имя `JsonWriter-Array`

| Свойство | Значение |
|---|---|
| Schema Write Strategy | `Do Not Write Schema` |
| Output Grouping | `Array` |
| Pretty Print JSON | `false` |
| Suppress Null Values | `Never Suppress` |

**DBCPConnectionPool** — имя `PG-nifi-demo`

| Свойство | Значение |
|---|---|
| Database Connection URL | `#{db.url}` |
| Database Driver Class Name | `org.postgresql.Driver` |
| Database Driver Location(s) | `#{jdbc.driver.path}` |
| Database User | `#{db.user}` |
| Password | `#{db.password}` |
| Max Wait Time | `500 millis` |
| Max Total Connections | `8` |
| Validation query | `SELECT 1` |

> Если NiFi и Postgres оба в Docker, `localhost` в URL не сработает — используйте имя контейнера в общей сети или IP хоста.

#### 4.4 QueryRecord — фильтры и формирование строк

| Свойство | Значение |
|---|---|
| Record Reader | `JsonTreeReader-Infer` |
| Record Writer | `JsonWriter-Array` |
| **Include Zero Record FlowFiles** | `false` |

Динамические свойства (имя свойства = имя relationship = маршрут):

**`history`**
```sql
SELECT CAST(id AS BIGINT)            AS id,
       title,
       status,
       CAST(amount AS DECIMAL(12,2)) AS amount,
       updated_at,
       manager
FROM FLOWFILE
WHERE status IN ('closed','archived')
```

**`work`**
```sql
SELECT CAST(id AS BIGINT)            AS id,
       title,
       status,
       CAST(amount AS DECIMAL(12,2)) AS amount,
       updated_at,
       manager
FROM FLOWFILE
WHERE status IN ('new','in_progress')
  AND CAST(amount AS DECIMAL(12,2)) >= #{work.min.amount}
```

**`skipped`** — карантин, чтобы ничего не исчезло молча
```sql
SELECT * FROM FLOWFILE
WHERE NOT (status IN ('closed','archived'))
  AND NOT (status IN ('new','in_progress')
           AND CAST(amount AS DECIMAL(12,2)) >= #{work.min.amount})
```

Relationships: `history`, `work`, `skipped` → по назначению; `failure` → LogAttribute + errors; `original` → auto terminate.

**Что здесь важно:**
- `FLOWFILE` — фиктивное имя таблицы, так QueryRecord обращается к содержимому.
- `CAST` решает главную боль интеграций: если API отдаёт `"amount": "4200.50"` строкой, без приведения вы получите либо ошибку вставки, либо строковое сравнение вместо числового.
- `SELECT` с явным списком полей заодно **отбрасывает лишние ключи** JSON, которых нет в таблице.
- `Include Zero Record FlowFiles = false` — пустые выборки не создают пустых FlowFile, значит не будет пустых вставок и пустых файлов боту.
- Порог вынесен в параметр `#{work.min.amount}` — меняется без правки потока.
- Если `status` может быть `null`, оберните: `COALESCE(status,'')` — иначе сравнение даст `NULL` и запись не попадёт ни в один маршрут.

#### 4.5 PutDatabaseRecord — история

| Свойство | Значение |
|---|---|
| Record Reader | `JsonTreeReader-Infer` |
| **Database Type** | `PostgreSQL` |
| Statement Type | `UPSERT` |
| Database Connection Pooling Service | `PG-nifi-demo` |
| Schema Name | `public` |
| **Table Name** | `история` |
| Update Keys | `id` |
| Unmatched Field Behavior | `Ignore Unmatched Fields` |
| Unmatched Column Behavior | `Ignore Unmatched Columns` |
| Quote Column Identifiers | `true` |
| Quote Table Identifiers | `true` |
| Rollback On Failure | `true` |

#### 4.6 PutDatabaseRecord — работа

Всё то же самое, кроме:

| Свойство | Значение |
|---|---|
| Table Name | `работа` |

Relationships у обоих:

| Relationship | Куда |
|---|---|
| `success` | история → auto terminate; работа → UpdateAttribute (файл боту) |
| `retry` | петля обратно **в этот же процессор** (penalty 30 сек защищает от hot loop) |
| `failure` | LogAttribute (error) + PutFile в `/tmp/nifi/errors/db` |

> `UPSERT` + `Update Keys = id` для PostgreSQL превращается в `INSERT ... ON CONFLICT (id) DO UPDATE`. Это делает повторную загрузку идемпотентной: тот же `id` не создаст дубль. Нужен PK или unique-индекс на `id` — он у нас есть.

#### 4.7 UpdateAttribute — имя файла для бота

Ставится **после** `success` у PutDatabaseRecord «работа».

| Свойство | Значение |
|---|---|
| Store State | `Do not store state` |
| динамическое `filename` | `work_${now():format('yyyyMMdd-HHmmss')}_${uuid}.json` |
| динамическое `bot.payload.version` | `1` |

#### 4.8 PutFile — outbox для бота

| Свойство | Значение |
|---|---|
| Directory | `#{bot.outbox}/${now():format('yyyy/MM/dd')}` |
| Create Missing Directories | `true` |
| Conflict Resolution Strategy | `ignore` |

`success` → auto terminate; `failure` → LogAttribute + errors.

#### 4.9 Вспомогательные процессоры

- **LogAttribute** (ошибки): Log Level `error`, Log Payload `true`, `success` → auto terminate.
- **PutFile** (ошибки): Directory `/tmp/nifi/errors/${now():format('yyyy/MM/dd')}`, Create Missing Directories `true`, Conflict Resolution `replace`, оба relationship → auto terminate.
- **PutFile** (skipped): Directory `/tmp/nifi/skipped/${now():format('yyyy/MM/dd')}`, те же настройки.

### 5. Ветка «работа»: последовательно или параллельно

| Вариант | Схема | Когда выбирать |
|---|---|---|
| **Последовательный (рекомендуется)** | `QueryRecord --work--> PutDatabaseRecord --success--> UpdateAttribute --> PutFile` | Файл появляется **только если строка легла в БД**. Бот никогда не отправит то, чего нет в таблице |
| **Параллельный fan-out** | `QueryRecord --work-->` две стрелки: в PutDatabaseRecord и в UpdateAttribute | Нужна буквально одновременная доставка. NiFi **клонирует** FlowFile в каждую стрелку, ветки независимы: файл может появиться, даже если вставка в БД упала |

Как сделать fan-out: просто протяните **вторую** стрелку от того же relationship `work` к другому процессору. NiFi создаст копию FlowFile для каждойconnection. Важно: relationship с исходящими стрелками **нельзя** помечать auto terminate.

Для бота почти всегда правильнее последовательный вариант — цена ошибки (сообщение о несуществующей заявке) выше, чем задержка в доли секунды.

### 6. Паттерн outbox для бота

Чтобы бот не прочитал недописанный файл и не отправил дважды:

1. NiFi пишет файл в `#{bot.outbox}/YYYY/MM/DD/`.
2. Бот сканирует каталог, берёт файл и **сразу атомарно переименовывает** его в `.processing` (rename в пределах одной ФС атомарен).
3. После успешной отправки — переносит в `sent/` и проставляет `sent_at` в таблице `работа`.
4. При падении бота файлы `.processing` поднимает по таймауту и обрабатывает заново, дедуплицируя по `id`.

Дополнительно:
- **Back pressure** на стрелке к PutFile: `1000` объектов / `100 MB`. Если бот встал, очередь упрётся в лимит и притормозит upstream, а не забьёт диск.
- **Один файл = одна заявка?** По умолчанию QueryRecord отдаёт массив, то есть один файл на пачку. Если боту нужен файл на запись — добавьте `SplitJson` с JsonPath Expression `$[*]` перед UpdateAttribute и именуйте `work_${id}.json` (после EvaluateJsonPath, доставшего `id` в атрибут).
- **Наоборот, укрупнить пачки** — `MergeContent` перед PutFile (Min/Max Group Size, Correlation Attribute Name).

### 7. Идемпотентность и повторы

| Риск | Защита |
|---|---|
| Повторный опрос API вернёт те же записи | `UPSERT` по `id` в обеих таблицах |
| Бот отправит дважды | дедупликация по `id` + `sent_at` в БД |
| Падение между БД и файлом | строка в БД есть, файла нет → отдельный «догоняющий» поток: `QueryDatabaseTableRecord` по `работа WHERE sent_at IS NULL` → PutFile |
| Транзиентная ошибка БД | relationship `retry` → петля обратно, penalty 30 сек |
| Дубликаты файлов в outbox | `Conflict Resolution Strategy = ignore` + имя с `uuid` |

### 8. Проверка end-to-end

```bash
# 1) эндпоинт жив
curl -s http://localhost:8099/data.json | head -c 200

# 2) запускаем поток (вся группа: правый клик по пустому canvas → Start)

# 3) таблицы
docker exec -i pg-nifi psql -U nifi -d nifi_demo -c \
"SELECT 'история' AS t, count(*) FROM public.\"история\"
 UNION ALL SELECT 'работа', count(*) FROM public.\"работа\";"

# 4) файл боту
find /tmp/nifi/bot/outbox -type f -name '*.json' | head
cat $(find /tmp/nifi/bot/outbox -type f -name '*.json' | head -1) | jq

# 5) карантин
find /tmp/nifi/skipped -type f | head
```

Ожидаемо: история — 2 строки (`1001`, `1004`), работа — 1 строка (`1002`), один JSON-файл с массивом из одной записи, skipped — `1003`.

Повторите запуск через минуту: counts не должны вырасти (UPSERT), а в outbox появится новый файл-дубль по содержимому — это нормально, бот дедуплицирует по `id`. Если дубли не нужны, ставьте перед PutFile `DetectDuplicate` с ключом по составу пачки.

### 9. Что куда девать: сводка по relationship

| Процессор | success / основной | failure | прочее |
|---|---|---|---|
| InvokeHTTP | `Response` → RouteOnAttribute | auto terminate | `Original`, `Retry`, `No Retry` → auto terminate |
| RouteOnAttribute | `http_ok` → QueryRecord | — | `unmatched` → errors |
| QueryRecord | `history`, `work`, `skipped` → по назначению | errors | `original` → auto terminate |
| PutDatabaseRecord (история) | auto terminate | errors | `retry` → петля в себя |
| PutDatabaseRecord (работа) | → UpdateAttribute | errors | `retry` → петля в себя |
| UpdateAttribute | → PutFile | — | — |
| PutFile (outbox) | auto terminate | errors | — |
| LogAttribute | auto terminate | — | — |

### 10. Варианты и расширения

**Фильтры на атрибутах вместо SQL.** Если условие простое и по одной записи: `SplitJson` (`$[*]`) → `EvaluateJsonPath` (Destination `flowfile-attribute`, `status` = `$.status`, `amount` = `$.amount`) → `RouteOnAttribute` c `history` = `${status:matches('^(closed|archived)$')}` и `work` = `${status:matches('^(new|in_progress)$')}`. Порог суммы вторым RouteOnAttribute — так не понадобится вложенный EL. Минус: по одной записи на FlowFile, вставка в БД построчная, медленнее.

**Пагинация API.** Если эндпоинт отдаёт страницы: достаньте курсор через `EvaluateJsonPath`, положите в атрибут, соберите следующий URL в `UpdateAttribute` и замкните петлю на InvokeHTTP с условием выхода через `RouteOnAttribute`. Ограничивайте число итераций, чтобы не получить бесконечный цикл.

**Строгая схема вместо Infer.** Когда API меняет типы, `Infer Schema` начинает «плавать». Заведите `AvroSchemaRegistry` с явной схемой и переключите reader на `Use 'Schema Name' Property` — получите предсказуемость и внятные ошибки вместо тихих приведений.

**Формат файла для бота.** Нужен pretty-print или другой конверт — поставьте `ConvertRecord` с отдельным `JsonRecordSetWriter` (Pretty Print `true`, Output Grouping `One Line Per Object`) между UpdateAttribute и PutFile.

**Разные окружения.** Всё окружение-зависимое уже в Parameter Context: `api.url`, `db.url`, `bot.outbox`, порог фильтра. Перенос dev→prod = смена контекста, а не правка процессоров. См. [04 → Перенос и версионирование](04-reference.md#2-перенос-и-версионирование).

### 11. Чеклист рецепта

- [ ] Все три Controller Service в состоянии **Enabled**
- [ ] `Always Output Response = true` и проверка `invokehttp.status.code` перед разбором JSON
- [ ] `Include Zero Record FlowFiles = false` у QueryRecord
- [ ] Есть маршрут `skipped` — ничего не исчезает молча
- [ ] `UPSERT` + `Update Keys = id`, PK на `id` в обеих таблицах
- [ ] `Quote Table Identifiers = true` для кириллических имён
- [ ] Файл боту пишется **после** `success` записи в БД
- [ ] `retry` замкнут обратно с penalty, `failure` ведёт в errors, а не в auto terminate
- [ ] Back pressure на стрелке к outbox
- [ ] Каталоги принадлежат пользователю NiFi
- [ ] Пароли и токен — sensitive-параметры, не в открытом виде

Не заработало — идите по [03 → Сводная таблица](03-troubleshooting.md#сводная-таблица) и пришлите四项 диагностики из [03 → Что прислать при вопросе](03-troubleshooting.md#что-прислать-при-вопросе).

---
[← Оглавление](README.md) · [01. Установка](01-setup.md) · [02. Потоки](02-flows.md) · [03. Troubleshooting](03-troubleshooting.md) · [04. Справочник](04-reference.md) · [05. Рецепты](05-recipes.md)
