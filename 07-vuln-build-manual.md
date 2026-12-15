# 07. Сборочный мануал: NVD + Wazuh + DefectDojo

[← Оглавление](README.md) · [Концепция и SQL-витрины → 06](06-vuln-correlation.md)

Поэлементная инструкция. Каждый элемент = один процессор или сервис. Собирайте строго по порядку, проверяйте блок перед переходом к следующему.

## Как читать карточку

| Поле | Смысл |
|---|---|
| **Добавить** | тулбар → Add Processor → поиск по имени типа → Add → переименовать (Settings → Name) |
| **Properties** | вкладка Properties; «dyn» = динамическое свойство, кнопка **+** |
| **Scheduling** | вкладка Scheduling; не указано — оставить по умолчанию |
| **Relationships** | куда ведём каждый выход; `AT` = auto terminate (Settings в 1.x / Relationships в 2.x) |

Правила, общие для всех элементов:
- ни один `failure` не терминируется молча — все идут в блок E;
- `retry` у PutDatabaseRecord замыкается обратно в себя;
- Controller Services создаём **в корневой группе рецепта**, чтобы дочерние группы их видели;
- после создания сервисов — обязательный **Enable**.

## Порядок сборки

- [ ] Блок 0: параметры, БД, драйвер, truststore, Controller Services
- [ ] Блок E: шаблон обработчика ошибок
- [ ] Блок W: ingest-wazuh (9 элементов)
- [ ] Блок D: ingest-dojo (13 элементов)
- [ ] Блок N: ingest-nvd (13 элементов)
- [ ] Блок M: сверка (3 элемента)

---

# Блок 0. Подготовка

## 0.1 Parameter Context

Global Menu ☰ → Parameter Contexts → **+** → имя `vuln-intel`.

| Параметр | Пример значения | Sensitive |
|---|---|---|
| `db.url` | `jdbc:postgresql://localhost:5432/vuln?stringtype=unspecified` | нет |
| `db.user` | `nifi` | нет |
| `db.password` | `nifi_pass` | **да** |
| `jdbc.driver.path` | `/opt/nifi/drivers/postgresql-42.7.4.jar` | нет |
| `wazuh.indexer` | `https://indexer.local:9200` | нет |
| `wazuh.user` | `admin` | нет |
| `wazuh.password` | `***` | **да** |
| `dd.base` | `https://defectdojo.local` | нет |
| `dd.api.token` | `***` | **да** |
| `nvd.api.key` | `***` (пусто, если ключа нет) | **да** |
| `truststore.path` | `/opt/nifi/conf/truststore.p12` | нет |
| `truststore.password` | `***` | **да** |
| `errors.dir` | `/tmp/nifi/errors` | нет |

> `stringtype=unspecified` в `db.url` — **обязателен**. Все значения из `AttributesToJSON` приходят строками; этот параметр позволяет PostgreSQL самому привести их к `bigint`, `boolean`, `jsonb`. Без него получите `column ... is of type jsonb but expression is of type character varying`.

Привяжите контекст к корневой группе рецепта: правый клик по группе → Configure → General → Parameter Context.

## 0.2 База данных

```sql
CREATE TABLE nvd_raw (
    cve_id     text PRIMARY KEY,
    payload    jsonb NOT NULL,
    fetched_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE wazuh_raw (
    doc_id          text PRIMARY KEY,
    cve_id          text,
    agent_id        text,
    agent_name      text,
    package_name    text,
    package_version text,
    payload         jsonb NOT NULL,
    fetched_at      timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE dojo_raw (
    finding_id        bigint PRIMARY KEY,
    severity          text,
    active            boolean,
    component_name    text,
    component_version text,
    payload           jsonb NOT NULL,
    fetched_at        timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE nvd_scope (cpe_fragment text PRIMARY KEY, note text);
```

Представления `nvd_cve`, `wazuh_vuln`, `dojo_vuln` и витрина `mv_cve_matrix` — из [06, §4 и §8](06-vuln-correlation.md#4-модель-данных). Создайте их **до** сборки блока N: его первый процессор читает `wazuh_vuln` и `dojo_vuln`.

## 0.3 Драйвер и truststore

```bash
mkdir -p /opt/nifi/drivers /tmp/nifi/errors
curl -L -o /opt/nifi/drivers/postgresql-42.7.4.jar \
  https://jdbc.postgresql.org/download/postgresql-42.7.4.jar

keytool -importcert -alias internal-ca -file root-ca.pem \
  -keystore /opt/nifi/conf/truststore.p12 -storetype PKCS12 \
  -storepass changeit -noprompt

ls -l /opt/nifi/drivers /opt/nifi/conf/truststore.p12
```

Файлы должен читать пользователь, от которого запущен NiFi — см. [Грабли 2](03-troubleshooting.md#грабли-2-недостаточно-прав).

## 0.4 CS-1. JsonTreeReader

Controller Settings → Controller Services → **+** → `JsonTreeReader` → имя **`JsonReader-Infer`**.

| Свойство | Значение |
|---|---|
| Schema Access Strategy | `Infer Schema` |
| Date Format | `yyyy-MM-dd` |
| Timestamp Format | `yyyy-MM-dd'T'HH:mm:ssXXX` |
| Starting Field Strategy | `Root` |

## 0.5 CS-2. JsonRecordSetWriter

`JsonRecordSetWriter` → имя **`JsonWriter-Array`**.

| Свойство | Значение |
|---|---|
| Schema Write Strategy | `Do Not Write Schema` |
| Output Grouping | `Array` |
| Pretty Print JSON | `false` |
| Suppress Null Values | `Never Suppress` |

## 0.6 CS-3. DBCPConnectionPool

`DBCPConnectionPool` → имя **`PG-vuln`**.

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

## 0.7 CS-4. StandardSSLContextService

`StandardSSLContextService` → имя **`SSL-Internal`**.

| Свойство | Значение |
|---|---|
| Truststore Filename | `#{truststore.path}` |
| Truststore Password | `#{truststore.password}` |
| Truststore Type | `PKCS12` |
| Keystore Filename | пусто |
| TLS Protocol | `TLS` |

## 0.8 Enable

Выделите все четыре сервиса → **⚡ Enable** → `Service only`. State у каждого должен стать `Enabled`.

**Проверка блока 0:** `psql "$DB_URL" -c '\dt'` показывает таблицы; в NiFi нет ни одного ⚠ на сервисах.

---

# Блок E. Шаблон обработчика ошибок

Создаётся **внутри каждой** группы (W, D, N) с подстановками из таблицы ниже. Два элемента.

## E-1. LogAttribute

| Поле | Значение |
|---|---|
| Добавить | `LogAttribute`, имя `E: log error` |
| Properties → Log Level | `error` |
| Properties → Attributes to Log | пусто (все) |
| Properties → Log Payload | `true` |
| Relationships | `success` → AT |

## E-2. PutFile

| Поле | Значение |
|---|---|
| Добавить | `PutFile`, имя `E: dump error` |
| Properties → Directory | `#{errors.dir}/<ГРУППА>/${now():format('yyyy/MM/dd')}` |
| Properties → Create Missing Directories | `true` |
| Properties → Conflict Resolution Strategy | `replace` |
| Relationships | `success` → AT, `failure` → AT |

Соединение **E-1 → E-2** (relationship `success` у LogAttribute ведёт и в AT, и в PutFile — выберите что-то одно; рекомендуется: `success` → E-2, а AT снять).

Подстановки:

| Группа | `<ГРУППА>` в Directory | Имя элемента E-1 |
|---|---|---|
| W | `wazuh` | `EW: log error` |
| D | `dojo` | `ED: log error` |
| N | `nvd` | `EN: log error` |

Все `failure` группы заводим в **E-1**, у E-1 `success` → **E-2**.

---

# Блок W. ingest-wazuh

Process Group **`ingest-wazuh`**. Внутри — элементы W-1…W-7 и блок E.

## W-1. GenerateFlowFile — тело запроса

| Поле | Значение |
|---|---|
| Добавить | `GenerateFlowFile`, имя `W1: query body` |
| Properties → Custom Text | JSON ниже |
| Properties → Batch Size | `1` |
| Properties → Unique FlowFiles | `false` |
| Properties → Character Set | `UTF-8` |
| **Scheduling → Run Schedule** | `1 hour` |
| Relationships | `success` → W-2 |

```json
{
  "size": 10000,
  "sort": [
    { "vulnerability.detected_at": "asc" },
    { "agent.id": "asc" },
    { "vulnerability.id": "asc" }
  ],
  "query": { "match_all": {} }
}
```

> Если документов больше 10000 — сначала сузьте `query` (по агенту или severity), затем переходите на `search_after`. Потолок одного `_search` — 10000.

## W-2. InvokeHTTP — запрос к индексеру

| Поле | Значение |
|---|---|
| Добавить | `InvokeHTTP`, имя `W2: POST _search` |
| Properties → HTTP Method | `POST` |
| Properties → Remote URL | `#{wazuh.indexer}/wazuh-states-vulnerabilities-*/_search` |
| Properties → Basic Authentication Username | `#{wazuh.user}` |
| Properties → Basic Authentication Password | `#{wazuh.password}` |
| Properties → SSL Context Service | `SSL-Internal` |
| Properties → Send Message Body | `true` |
| Properties → Always Output Response | `true` |
| Properties → Connection Timeout | `10 secs` |
| Properties → Read Timeout | `60 secs` |
| Properties → dyn `Content-Type` | `application/json` |
| Scheduling → Concurrent Tasks | `1` |
| Scheduling → Run Schedule | `0 sec` (запускается по приходу FlowFile от W-1) |
| Relationships | `Response` → W-3; `Original`, `Retry`, `No Retry` → AT; **`Failure` → EW-1** |

> `Failure` не терминируем: при обрыве соединения ответа не будет вообще, и без этой ветки потеря сигнала останется только в bulletins.

## W-3. RouteOnAttribute — проверка статуса

| Поле | Значение |
|---|---|
| Добавить | `RouteOnAttribute`, имя `W3: http 200?` |
| Properties → Routing Strategy | `Route to Property name` |
| Properties → dyn `ok` | `${invokehttp.status.code:equals('200')}` |
| Relationships | `ok` → W-4; `unmatched` → EW-1 |

## W-4. SplitJson — по документу

| Поле | Значение |
|---|---|
| Добавить | `SplitJson`, имя `W4: split hits` |
| Properties → JsonPath Expression | `$.hits.hits[*]` |
| Properties → Null Value Representation | `empty string` |
| Relationships | `split` → W-5; `original` → AT; `failure` → EW-1 |

## W-5. EvaluateJsonPath — поля в атрибуты

| Поле | Значение |
|---|---|
| Добавить | `EvaluateJsonPath`, имя `W5: extract` |
| Properties → Destination | `flowfile-attribute` |
| Properties → Return Type | `auto-detect` |
| Properties → Path Not Found Behavior | `ignore` |
| dyn `doc_id` | `$._id` |
| dyn `cve_id` | `$._source.vulnerability.id` |
| dyn `agent_id` | `$._source.agent.id` |
| dyn `agent_name` | `$._source.agent.name` |
| dyn `package_name` | `$._source.package.name` |
| dyn `package_version` | `$._source.package.version` |
| dyn `payload` | `$._source` |
| Relationships | `matched` → W-6; `unmatched` → EW-1; `failure` → EW-1 |

> `payload` = `$._source` кладёт **весь документ** в атрибут строкой. Это допустимо, потому что W-4 уже разделил ответ: один FlowFile = один документ (1–2 КБ). Никогда не делайте так на неразделённой странице — десятки мегабайт в атрибутах уйдут в heap.

## W-6. AttributesToJSON — сборка записи

| Поле | Значение |
|---|---|
| Добавить | `AttributesToJSON`, имя `W6: to record` |
| Properties → Attributes List | `doc_id,cve_id,agent_id,agent_name,package_name,package_version,payload` |
| Properties → Destination | `flowfile-content` |
| Properties → Include Core Attributes | `false` |
| Properties → Null Value | `false` |
| Relationships | `success` → W-7; `failure` → EW-1 |

## W-7. PutDatabaseRecord — запись в wazuh_raw

| Поле | Значение |
|---|---|
| Добавить | `PutDatabaseRecord`, имя `W7: upsert wazuh_raw` |
| Properties → Record Reader | `JsonReader-Infer` |
| Properties → Database Type | `PostgreSQL` |
| Properties → Statement Type | `UPSERT` |
| Properties → Database Connection Pooling Service | `PG-vuln` |
| Properties → Table Name | `wazuh_raw` |
| Properties → Update Keys | `doc_id` |
| Properties → Unmatched Field Behavior | `Ignore Unmatched Fields` |
| Properties → Unmatched Column Behavior | `Ignore Unmatched Columns` |
| Properties → Quote Column Identifiers | `true` |
| Properties → Quote Table Identifiers | `true` |
| Properties → Rollback On Failure | `true` |
| Relationships | `success` → AT; `retry` → **обратно в W-7**; `failure` → EW-1 |

Settings → Penalty Duration `30 sec` (защита петли `retry` от hot loop).

## Соединения блока W

| Откуда | Куда | Relationship | Back pressure |
|---|---|---|---|
| W-1 | W-2 | success | 100 / 10 MB |
| W-2 | W-3 | Response | 1000 / 100 MB |
| W-3 | W-4 | ok | 1000 / 100 MB |
| W-4 | W-5 | split | 10000 / 1 GB |
| W-5 | W-6 | matched | 10000 / 1 GB |
| W-6 | W-7 | success | 10000 / 1 GB |
| W-7 | W-7 | retry | 1000 / 100 MB |
| * | EW-1 | failure / unmatched | 1000 / 100 MB |

## Проверка блока W

Запустите группу, подождите один цикл (или Start/Stop W-1 для разового срабатывания).

```sql
SELECT count(*), count(DISTINCT cve_id) AS cves, count(DISTINCT agent_id) AS agents
FROM wazuh_raw;

SELECT doc_id, cve_id, agent_name, package_name, package_version
FROM wazuh_raw LIMIT 5;
```

Если 0 строк — смотрите `errors/wazuh/...` и bulletins; типовые причины: 401 (не тот пользователь индексера), TLS (`SSL-Internal` не задан или не тот CA), пустой индекс (Vulnerability Detection выключен).

---

# Блок D. ingest-dojo

Process Group **`ingest-dojo`**. Элементы D-1…D-11 и блок E.

## D-1. GenerateFlowFile — триггер

| Поле | Значение |
|---|---|
| Добавить | `GenerateFlowFile`, имя `D1: trigger` |
| Properties → Custom Text | `{}` |
| Properties → Batch Size | `1` |
| **Scheduling → Run Schedule** | `1 hour` |
| Relationships | `success` → D-2 |

## D-2. UpdateAttribute — начальный URL и счётчик

| Поле | Значение |
|---|---|
| Добавить | `UpdateAttribute`, имя `D2: first url` |
| Properties → Store State | `Do not store state` |
| dyn `req.url` | `#{dd.base}/api/v2/findings/?active=true&limit=100` |
| dyn `page` | `0` |
| Relationships | `success` → D-3 |

> `page` = `0` обязателен: без него условие D-10 на первой странице будет сравнивать пустую строку.

## D-3. InvokeHTTP — GET findings

| Поле | Значение |
|---|---|
| Добавить | `InvokeHTTP`, имя `D3: GET findings` |
| Properties → HTTP Method | `GET` |
| Properties → Remote URL | `${req.url}` |
| Properties → SSL Context Service | `SSL-Internal` |
| Properties → Always Output Response | `true` |
| Properties → Read Timeout | `60 secs` |
| Properties → dyn `Authorization` | `Token #{dd.api.token}` |
| Properties → dyn `Accept` | `application/json` |
| Scheduling → Concurrent Tasks | `1` |
| Relationships | `Response` → D-4; `Original`, `Retry`, `No Retry` → AT; `Failure` → ED-1 |

## D-4. RouteOnAttribute — статус

| Поле | Значение |
|---|---|
| Добавить | `RouteOnAttribute`, имя `D4: http 200?` |
| Properties → Routing Strategy | `Route to Property name` |
| dyn `ok` | `${invokehttp.status.code:equals('200')}` |
| Relationships | `ok` → D-5; `unmatched` → ED-1 |

## D-5. EvaluateJsonPath — курсор пагинации

| Поле | Значение |
|---|---|
| Добавить | `EvaluateJsonPath`, имя `D5: next cursor` |
| Properties → Destination | `flowfile-attribute` |
| Properties → Path Not Found Behavior | `ignore` |
| dyn `next_url` | `$.next` |
| dyn `total_count` | `$.count` |
| Relationships | `matched` → **D-6 и D-10** (две стрелки, fan-out); `unmatched` → ED-1; `failure` → ED-1 |

> Fan-out: NiFi клонирует FlowFile в каждую стрелку. Одна копия идёт в обработку записей, вторая — в проверку следующей страницы.

## D-6. SplitJson — по finding

| Поле | Значение |
|---|---|
| Добавить | `SplitJson`, имя `D6: split findings` |
| Properties → JsonPath Expression | `$.results[*]` |
| Relationships | `split` → D-7; `original` → AT; `failure` → ED-1 |

## D-7. EvaluateJsonPath — поля finding

| Поле | Значение |
|---|---|
| Добавить | `EvaluateJsonPath`, имя `D7: extract` |
| Properties → Destination | `flowfile-attribute` |
| Properties → Path Not Found Behavior | `ignore` |
| dyn `finding_id` | `$.id` |
| dyn `severity` | `$.severity` |
| dyn `active` | `$.active` |
| dyn `component_name` | `$.component_name` |
| dyn `component_version` | `$.component_version` |
| dyn `payload` | `$` |
| Relationships | `matched` → D-8; `unmatched` → ED-1; `failure` → ED-1 |

> CVE намеренно **не** извлекаем здесь: поле менялось между версиями (`cve` → `vulnerability_ids`, иногда пустая строка вместо массива). Разбор — в представлении `dojo_vuln`, поток от версии не зависит.

## D-8. AttributesToJSON

| Поле | Значение |
|---|---|
| Добавить | `AttributesToJSON`, имя `D8: to record` |
| Properties → Attributes List | `finding_id,severity,active,component_name,component_version,payload` |
| Properties → Destination | `flowfile-content` |
| Properties → Include Core Attributes | `false` |
| Properties → Null Value | `false` |
| Relationships | `success` → D-9; `failure` → ED-1 |

## D-9. PutDatabaseRecord — dojo_raw

| Поле | Значение |
|---|---|
| Добавить | `PutDatabaseRecord`, имя `D9: upsert dojo_raw` |
| Properties → Record Reader | `JsonReader-Infer` |
| Properties → Database Type | `PostgreSQL` |
| Properties → Statement Type | `UPSERT` |
| Properties → Database Connection Pooling Service | `PG-vuln` |
| Properties → Table Name | `dojo_raw` |
| Properties → Update Keys | `finding_id` |
| Properties → Unmatched Field Behavior | `Ignore Unmatched Fields` |
| Properties → Unmatched Column Behavior | `Ignore Unmatched Columns` |
| Properties → Quote Column Identifiers | `true` |
| Properties → Quote Table Identifiers | `true` |
| Properties → Rollback On Failure | `true` |
| Relationships | `success` → AT; `retry` → обратно в D-9; `failure` → ED-1 |

## D-10. RouteOnAttribute — есть ли следующая страница

| Поле | Значение |
|---|---|
| Добавить | `RouteOnAttribute`, имя `D10: has next?` |
| Properties → Routing Strategy | `Route to Property name` |
| dyn `more` | `${next_url:isEmpty():not():and(${page:toNumber():lt(500)})}` |
| Relationships | `more` → D-11; `unmatched` → AT |

> Вторая часть условия — предохранитель: не больше 500 страниц за цикл. Вложенные выражения как аргументы функций поддерживаются официально.

## D-11. UpdateAttribute — переход к следующей странице

| Поле | Значение |
|---|---|
| Добавить | `UpdateAttribute`, имя `D11: next url` |
| dyn `req.url` | `${next_url}` |
| dyn `page` | `${page:toNumber():plus(1)}` |
| Relationships | `success` → **D-3** (замыкание цикла) |

## Соединения блока D

| Откуда | Куда | Relationship | Back pressure |
|---|---|---|---|
| D-1 | D-2 | success | 10 / 1 MB |
| D-2 | D-3 | success | 10 / 1 MB |
| D-3 | D-4 | Response | 100 / 100 MB |
| D-4 | D-5 | ok | 100 / 100 MB |
| D-5 | D-6 | matched | 100 / 100 MB |
| D-5 | D-10 | matched | 100 / 10 MB |
| D-6 | D-7 | split | 10000 / 1 GB |
| D-7 | D-8 | matched | 10000 / 1 GB |
| D-8 | D-9 | success | 10000 / 1 GB |
| D-10 | D-11 | more | 100 / 10 MB |
| D-11 | D-3 | success | **100 / 10 MB** |
| * | ED-1 | failure / unmatched | 1000 / 100 MB |

## Проверка блока D

```sql
SELECT count(*) AS findings, count(*) FILTER (WHERE active) AS active FROM dojo_raw;
SELECT count(*) AS cve_links, count(DISTINCT cve_id) AS cves FROM dojo_vuln;
```

Если `dojo_raw` наполняется, а `dojo_vuln` пуст — у findings нет CVE (типично для SAST). Это нормально: такие finding'и участвуют только в сверке по компоненту, не по CVE.

---

# Блок N. ingest-nvd

Process Group **`ingest-nvd`**. Элементы N-1…N-11 и блок E. Режим A — адресное обогащение.

## N-1. ExecuteSQLRecord — список CVE к обогащению

| Поле | Значение |
|---|---|
| Добавить | `ExecuteSQLRecord`, имя `N1: select missing CVE` |
| Properties → Database Connection Pooling Service | `PG-vuln` |
| Properties → SQL select query | SQL ниже |
| Properties → Record Writer | `JsonWriter-Array` |
| Properties → Fetch Size | `1000` |
| Properties → Max Rows Per Flow File | `0` (все строки в одном) |
| **Scheduling → Scheduling Strategy** | `CRON driven` |
| **Scheduling → Run Schedule** | `0 0 */2 * * ?` (раз в 2 часа) |
| Relationships | `success` → N-2; `failure` → EN-1 |

```sql
SELECT u.cve_id
FROM (
    SELECT cve_id FROM wazuh_vuln
    UNION
    SELECT cve_id FROM dojo_vuln
) u
WHERE u.cve_id ~ '^CVE-[0-9]{4}-[0-9]{4,}$'
  AND NOT EXISTS (
      SELECT 1 FROM nvd_raw r
      WHERE r.cve_id = u.cve_id
        AND r.fetched_at > now() - interval '7 days'
  )
ORDER BY u.cve_id
LIMIT 500
```

## N-2. SplitJson — по одной CVE

| Поле | Значение |
|---|---|
| Добавить | `SplitJson`, имя `N2: split cve list` |
| Properties → JsonPath Expression | `$[*]` |
| Relationships | `split` → N-3; `original` → AT; `failure` → EN-1 |

## N-3. EvaluateJsonPath — cve_id в атрибут

| Поле | Значение |
|---|---|
| Добавить | `EvaluateJsonPath`, имя `N3: cve id` |
| Properties → Destination | `flowfile-attribute` |
| Properties → Path Not Found Behavior | `ignore` |
| dyn `cve_id` | `$.cve_id` |
| Relationships | `matched` → N-4; `unmatched` → EN-1; `failure` → EN-1 |

## N-4. InvokeHTTP — запрос к NVD

| Поле | Значение |
|---|---|
| Добавить | `InvokeHTTP`, имя `N4: GET cveId` |
| Properties → HTTP Method | `GET` |
| Properties → Remote URL | `https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=${cve_id}` |
| Properties → Always Output Response | `true` |
| Properties → Connection Timeout | `10 secs` |
| Properties → Read Timeout | `60 secs` |
| Properties → dyn `apiKey` | `#{nvd.api.key}` |
| **Scheduling → Concurrent Tasks** | `1` |
| **Scheduling → Run Schedule** | `7 sec` без ключа / `1 sec` с ключом |
| Relationships | `Response` → N-5; `Original`, `Retry`, `No Retry` → AT; `Failure` → EN-1 |

> Троттлинг обязателен: без ключа 5 запросов / 30 сек. `7 sec` + один поток ≈ 4 запроса / 30 сек. 500 CVE за цикл ≈ 58 минут — укладывается в двухчасовое расписание N-1.

## N-5. RouteOnAttribute — статус

| Поле | Значение |
|---|---|
| Добавить | `RouteOnAttribute`, имя `N5: http 200?` |
| Properties → Routing Strategy | `Route to Property name` |
| dyn `ok` | `${invokehttp.status.code:equals('200')}` |
| Relationships | `ok` → N-6; `unmatched` → EN-1 |

## N-6. EvaluateJsonPath — сколько нашлось

| Поле | Значение |
|---|---|
| Добавить | `EvaluateJsonPath`, имя `N6: totalResults` |
| Properties → Destination | `flowfile-attribute` |
| Properties → Path Not Found Behavior | `ignore` |
| dyn `total.results` | `$.totalResults` |
| Relationships | `matched` → N-7; `unmatched` → EN-1; `failure` → EN-1 |

## N-7. RouteOnAttribute — есть ли данные

| Поле | Значение |
|---|---|
| Добавить | `RouteOnAttribute`, имя `N7: found?` |
| Properties → Routing Strategy | `Route to Property name` |
| dyn `found` | `${total.results:gt(0)}` |
| Relationships | `found` → N-8; `unmatched` → EN-1 |

> Ветка `unmatched` — «CVE нет в NVD». Это не сбой: запись ещё не опубликована или отклонена. Такие CVE автоматически видны в витрине как `in_nvd = false`, отдельно хранить их не нужно.

## N-8. SplitJson — по записи CVE

| Поле | Значение |
|---|---|
| Добавить | `SplitJson`, имя `N8: split vulnerabilities` |
| Properties → JsonPath Expression | `$.vulnerabilities[*]` |
| Relationships | `split` → N-9; `original` → AT; `failure` → EN-1 |

## N-9. EvaluateJsonPath — id и payload

| Поле | Значение |
|---|---|
| Добавить | `EvaluateJsonPath`, имя `N9: extract` |
| Properties → Destination | `flowfile-attribute` |
| Properties → Path Not Found Behavior | `ignore` |
| dyn `cve_id` | `$.cve.id` |
| dyn `payload` | `$.cve` |
| Relationships | `matched` → N-10; `unmatched` → EN-1; `failure` → EN-1 |

> `cve_id` перезаписывается значением из ответа NVD, а не из нашего списка — так в БД попадёт канонический идентификатор.

## N-10. AttributesToJSON

| Поле | Значение |
|---|---|
| Добавить | `AttributesToJSON`, имя `N10: to record` |
| Properties → Attributes List | `cve_id,payload` |
| Properties → Destination | `flowfile-content` |
| Properties → Include Core Attributes | `false` |
| Properties → Null Value | `false` |
| Relationships | `success` → N-11; `failure` → EN-1 |

## N-11. PutDatabaseRecord — nvd_raw

| Поле | Значение |
|---|---|
| Добавить | `PutDatabaseRecord`, имя `N11: upsert nvd_raw` |
| Properties → Record Reader | `JsonReader-Infer` |
| Properties → Database Type | `PostgreSQL` |
| Properties → Statement Type | `UPSERT` |
| Properties → Database Connection Pooling Service | `PG-vuln` |
| Properties → Table Name | `nvd_raw` |
| Properties → Update Keys | `cve_id` |
| Properties → Unmatched Field Behavior | `Ignore Unmatched Fields` |
| Properties → Unmatched Column Behavior | `Ignore Unmatched Columns` |
| Properties → Quote Column Identifiers | `true` |
| Properties → Quote Table Identifiers | `true` |
| Properties → Rollback On Failure | `true` |
| Relationships | `success` → AT; `retry` → обратно в N-11; `failure` → EN-1 |

## Соединения блока N

| Откуда | Куда | Relationship | Back pressure |
|---|---|---|---|
| N-1 | N-2 | success | 10 / 10 MB |
| N-2 | N-3 | split | 1000 / 10 MB |
| N-3 | N-4 | matched | **500 / 10 MB** |
| N-4 | N-5 | Response | 100 / 100 MB |
| N-5 | N-6 | ok | 100 / 100 MB |
| N-6 | N-7 | matched | 100 / 100 MB |
| N-7 | N-8 | found | 100 / 100 MB |
| N-8 | N-9 | split | 1000 / 100 MB |
| N-9 | N-10 | matched | 1000 / 100 MB |
| N-10 | N-11 | success | 1000 / 100 MB |
| * | EN-1 | failure / unmatched | 1000 / 100 MB |

Очередь N-3 → N-4 — намеренно узкая: это буфер троттлинга, он держит нагрузку в очереди, а не в heap.

## Проверка блока N

```sql
SELECT count(*) FROM nvd_raw;
SELECT cve_id, vuln_status, cvss31_score, kev_date FROM nvd_cve LIMIT 10;
```

Первый цикл имеет смысл запускать вручную: Start N-1, дождаться одного срабатывания, Stop N-1, остальные оставить запущенными.

---

# Блок M. Сверка

Process Group **`match`**. Элементы M-1…M-3.

## M-1. GenerateFlowFile — триггер

| Поле | Значение |
|---|---|
| Добавить | `GenerateFlowFile`, имя `M1: trigger` |
| Properties → Custom Text | `refresh` |
| **Scheduling → Run Schedule** | `1 hour` |
| Relationships | `success` → M-2 |

## M-2. ExecuteSQL — обновление витрины

| Поле | Значение |
|---|---|
| Добавить | `ExecuteSQL`, имя `M2: refresh matrix` |
| Properties → Database Connection Pooling Service | `PG-vuln` |
| Properties → SQL select query | `REFRESH MATERIALIZED VIEW mv_cve_matrix;` |
| Scheduling → Concurrent Tasks | `1` |
| Relationships | `success` → AT; `failure` → EM-1 (блок E) |

> Именно **без `CONCURRENTLY`**: этот вариант нельзя выполнять внутри транзакции, а пул соединений может держать транзакцию открытой. Для объёмов MVP обычная блокировка витрины на доли секунды не мешает. Если позже понадобится `CONCURRENTLY` — убедитесь, что соединение в autocommit, и что есть уникальный индекс по `cve_id`.

## M-3. ExecuteSQLRecord — выгрузка отчёта (опционально)

| Поле | Значение |
|---|---|
| Добавить | `ExecuteSQLRecord`, имя `M3: export verdicts` |
| Properties → Database Connection Pooling Service | `PG-vuln` |
| Properties → SQL select query | SQL ниже |
| Properties → Record Writer | `JsonWriter-Array` |
| Relationships | `success` → UpdateAttribute → PutFile в outbox (см. [05, §4.7–4.8](05-recipes.md)); `failure` → EM-1 |

```sql
SELECT cve_id, verdict, w_agents, d_findings, cvss31_score, kev_date
FROM mv_cve_matrix
WHERE verdict <> 'nvd_only'
ORDER BY cvss31_score DESC NULLS LAST
LIMIT 200
```

## Проверка блока M

```sql
SELECT verdict, count(*) FROM mv_cve_matrix GROUP BY 1 ORDER BY 2 DESC;
```

Ожидаемая картина на старте: `both` — некоторое число, `wazuh_only` и `dojo_only` — десятки/сотни, `nvd_only` — 0 (потому что NVD качаем адресно). Если `nvd_only` огромный — вы переключились на режим B без сужения, см. [06, §5.3](06-vuln-correlation.md).

---

# Финальный чеклист

- [ ] Все 4 Controller Service в состоянии `Enabled`
- [ ] Ни на одном процессоре нет ⚠
- [ ] `db.url` содержит `?stringtype=unspecified`
- [ ] У всех трёх PutDatabaseRecord: `UPSERT`, заданы `Update Keys`, `retry` замкнут в себя, Penalty Duration 30 sec
- [ ] Ни один `failure` не в auto terminate — все ведут в блок E
- [ ] У InvokeHTTP ветка `Failure` ведёт в блок E, а не в AT
- [ ] N-4: Concurrent Tasks = 1 и Run Schedule ≥ 7 sec (без ключа)
- [ ] D-2 задаёт `page = 0`; D-10 содержит ограничение на 500 страниц
- [ ] Очередь N-3 → N-4 имеет узкий back pressure
- [ ] Каталоги `errors` принадлежат пользователю NiFi
- [ ] Все креды — sensitive-параметры

# Диагностика по блокам

| Симптом | Где смотреть |
|---|---|
| `wazuh_raw` пуст | `errors/wazuh/`, статус в атрибуте `invokehttp.status.code`: 401 → креды, TLS-ошибка → `SSL-Internal` |
| `dojo_raw` пуст | `errors/dojo/`, 403 → токен; 502 → уменьшите `limit` до 50 |
| `dojo_vuln` пуст при непустом `dojo_raw` | у findings нет CVE — норма для SAST |
| `nvd_raw` пуст | `errors/nvd/`; 403/429 → увеличьте Run Schedule; `totalResults=0` → CVE ещё нет в NVD |
| Ошибка `column ... is of type jsonb but expression is of type character varying` | забыт `?stringtype=unspecified` в `db.url` |
| Всё встало, очередь N-3 → N-4 красная | это нормальный троттлинг, не сбой |
| Процессор ⚠ после создания сервисов | сервисы не Enabled — [Грабли 3](03-troubleshooting.md#грабли-3-очередь-стоит-перед-convertrecord) |

---
[← Оглавление](README.md) · [01. Установка](01-setup.md) · [02. Потоки](02-flows.md) · [03. Troubleshooting](03-troubleshooting.md) · [04. Справочник](04-reference.md) · [05. Рецепты](05-recipes.md) · [06. Кейс сверки](06-vuln-correlation.md) · [07. Сборочный мануал](07-vuln-build-manual.md)
