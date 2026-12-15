# 06. Кейс: NVD + Wazuh + DefectDojo — сверка данных

[← Оглавление](README.md)

Цель: собрать три источника в NiFi и увидеть, где данные расходятся.

## 1. Что означает «совпадения»

NVD — справочник по **всем** CVE, а не инвентарь ваших активов. Wazuh и DefectDojo — данные **про ваши** активы. Поэтому сверяем не «всё со всем», а три разных вопроса:

| № | Сравнение | Смысл |
|---|---|---|
| A | `Wazuh ∩ DefectDojo`, `Wazuh − DD`, `DD − Wazuh` | согласованность SIEM и сканера, дырки покрытия |
| B | `(Wazuh ∪ DD) → NVD` | обогащение: CVSS, CWE, KEV; кто не обогащён и почему |
| C | `NVD(суженный) − (Wazuh ∪ DD)` | слепые зоны: критичные CVE ваших продуктов, которых никто не видит |

**Уровни сопоставления:**

1. **CVE-level** — ключ `CVE-YYYY-NNNN`. Работает сразу, без маппинга активов. Это MVP.
2. **CVE + актив** — требует таблицы соответствия `wazuh.agent.id ↔ defectdojo.product_id`. Фаза 2.
3. **CVE + пакет/компонент** — `package.name/version` у Wazuh против `component_name/component_version` у DD. Имена часто не совпадают (имя пакета ОС vs имя библиотеки), нужен словарь.

## 2. Архитектура

```
┌── PG: ingest-nvd ──────┐
│  ExecuteSQLRecord      │   список CVE, которых нет в NVD
│  InvokeHTTP + SplitJson│──┐
│  Jolt → PutDatabaseRec │  │
└────────────────────────┘  │
┌── PG: ingest-wazuh ────┐  ├──► PostgreSQL: *_raw (jsonb)
│  InvokeHTTP _search    │──┤        │
│  SplitJson → Jolt → DB │  │        ▼
└────────────────────────┘  │    VIEW/FUNCTION: нормализация
┌── PG: ingest-dojo ─────┐  │        │
│  InvokeHTTP findings   │──┘        ▼
│  пагинация next        │      MATERIALIZED VIEW: матрица сверки
│  SplitJson → Jolt → DB │           │
└────────────────────────┘           ▼
                              ExecuteSQL: REFRESH MV
                                     │
                                     ▼
                        отчёт / дашборд / outbox для бота (рецепт 05)
```

**Правило:** NiFi = доставка + минимальная обёртка. Разбор вложенного JSON, извлечение CVE, все join'ы — в Postgres. Причины: воспроизводимость, отлаживаемость SQL, отсутствие join-логики в графе, лёгкий пересчёт при смене правил.

## 3. Источники: доступ и особенности

| | NVD | Wazuh | DefectDojo |
|---|---|---|---|
| Endpoint | `https://services.nvd.nist.gov/rest/json/cves/2.0` | `https://<indexer>:9200/wazuh-states-vulnerabilities-*/_search` | `https://<dd>/api/v2/findings/` |
| Аутентификация | заголовок `apiKey: <key>` (значение регистрозависимо) | Basic auth пользователя индексера | `Authorization: Token <api_key>` |
| Альтернатива | — | Manager API `:55000`, JWT через `POST /security/user/authenticate` (Basic → токен, TTL 900 c) | — |
| Ключевые поля | `cve.id`, `cve.vulnStatus`, `cve.metrics.cvssMetricV31[0].cvssData.baseScore`, `cve.weaknesses`, `cve.cisaExploitAdd` | `vulnerability.id`, `vulnerability.severity`, `vulnerability.score.base`, `vulnerability.detected_at`, `vulnerability.under_evaluation`, `package.name`, `package.version`, `agent.id`, `agent.name` | `id`, `title`, `severity`, `active`, `duplicate`, `component_name`, `component_version`, `vulnerability_ids` |
| Пагинация | `startIndex` += `resultsPerPage` (макс 2000) до `totalResults` | `size` ≤ 10000, дальше `search_after` / composite-агрегация | `limit`/`offset`, следовать `next`; в Pro макс 250 |
| Лимиты | 5 запросов / 30 c без ключа, 50 / 30 c с ключом; пауза ~6 c | нагрузка на индексер | большие `limit` → 502,推荐 50–250 |
| Дельта | `lastModStartDate` + `lastModEndDate`, окно ≤ 120 дней | фильтр по `vulnerability.detected_at` | фильтры `active`, `severity`, при наличии — по дате обновления |
| TLS | публичный валидный | часто самоподписанный → нужен truststore | часто самоподписанный |

> Перед тем как писать поток, **посмотрите фактические ответы своей версии**: маппинг индекса Wazuh и один finding из DD. Имена полей меняются между версиями, особенно `cve` → `vulnerability_ids` в DefectDojo.

```bash
# Wazuh: реальные поля вашего индекса
curl -sk -u "$WUSER:$WPASS" \
  "https://indexer:9200/wazuh-states-vulnerabilities-*/_mapping" | jq '.' | head -80

# Wazuh: один документ
curl -sk -u "$WUSER:$WPASS" -H 'Content-Type: application/json' \
  "https://indexer:9200/wazuh-states-vulnerabilities-*/_search?size=1" -d '{"query":{"match_all":{}}}' | jq '.hits.hits[0]._source'

# DefectDojo: один finding, интересующие поля
curl -s -H "Authorization: Token $DD_TOKEN" \
  "https://dd/api/v2/findings/?limit=1" \
  | jq '.results[0] | {id,title,severity,active,duplicate,cve,vulnerability_ids,component_name,component_version}'

# NVD: одна CVE
curl -s -H "apiKey: $NVD_KEY" \
  "https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-44228" | jq '.vulnerabilities[0].cve | {id,vulnStatus,metrics}'
```

## 4. Модель данных

Сырьё кладём как есть в `jsonb`, всё остальное — производные представления.

```sql
CREATE TABLE nvd_raw (
    cve_id      text PRIMARY KEY,
    payload     jsonb NOT NULL,
    fetched_at  timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE wazuh_raw (
    doc_id          text PRIMARY KEY,     -- _id документа индексера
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

-- сужение NVD под ваш парк (для сравнения C)
CREATE TABLE nvd_scope (
    cpe_fragment text PRIMARY KEY,   -- например 'apache:log4j', 'openssl:openssl'
    note         text
);

-- фаза 2: сопоставление активов
CREATE TABLE asset_map (
    wazuh_agent_id  text,
    dojo_product_id bigint,
    hostname        text,
    PRIMARY KEY (wazuh_agent_id, dojo_product_id)
);
```

### Нормализация представлениями

```sql
CREATE OR REPLACE VIEW nvd_cve AS
SELECT cve_id,
       payload->>'vulnStatus'                                          AS vuln_status,
       (payload->>'published')::timestamptz                            AS published,
       (payload->>'lastModified')::timestamptz                         AS last_modified,
       (payload #>> '{metrics,cvssMetricV31,0,cvssData,baseScore}')::numeric   AS cvss31_score,
       payload #>> '{metrics,cvssMetricV31,0,cvssData,baseSeverity}'          AS cvss31_severity,
       (payload #>> '{metrics,cvssMetricV40,0,cvssData,baseScore}')::numeric  AS cvss40_score,
       payload #>> '{weaknesses,0,description,0,value}'                AS cwe,
       NULLIF(payload->>'cisaExploitAdd','')::date                     AS kev_date
FROM nvd_raw;

CREATE OR REPLACE VIEW wazuh_vuln AS
SELECT doc_id,
       upper(btrim(cve_id))                                  AS cve_id,
       agent_id, agent_name, package_name, package_version,
       payload #>> '{vulnerability,severity}'                AS severity,
       (payload #>> '{vulnerability,score,base}')::numeric   AS score_base,
       (payload #>> '{vulnerability,detected_at}')::timestamptz   AS detected_at,
       (payload #>> '{vulnerability,under_evaluation}')::boolean  AS under_evaluation,
       fetched_at
FROM wazuh_raw;

-- DefectDojo: один finding может нести несколько CVE, а формат поля менялся.
-- Разбираем оба варианта: массив объектов, массив строк, legacy-поле cve.
CREATE OR REPLACE VIEW dojo_vuln AS
SELECT f.finding_id,
       upper(btrim(v.id)) AS cve_id,
       f.severity, f.active, f.component_name, f.component_version,
       (f.payload->>'duplicate')::boolean AS duplicate,
       f.fetched_at
FROM dojo_raw f
CROSS JOIN LATERAL (
    SELECT COALESCE(x.value->>'vulnerability_id', x.value #>> '{}') AS id
    FROM jsonb_array_elements(
           CASE WHEN jsonb_typeof(f.payload->'vulnerability_ids') = 'array'
                THEN f.payload->'vulnerability_ids'
                ELSE '[]'::jsonb END
         ) AS x
    UNION ALL
    SELECT NULLIF(f.payload->>'cve','')
) v
WHERE v.id IS NOT NULL AND btrim(v.id) <> '';
```

## 5. Поток NVD

### 5.1 Режим A — адресное обогащение (MVP, рекомендуется)

Не качаем весь NVD. Берём из БД список CVE, которые видели Wazuh/DD, и добираем по ним справку.

```
[ExecuteSQLRecord]  CRON 0 0 */2 * * ?   SQL ниже, writer = JsonWriter-Array
   │ success
   ▼
[SplitJson]  JsonPath = $[*]
   │ split
   ▼
[EvaluateJsonPath]  Destination = flowfile-attribute,  cve_id = $.cve_id
   │ matched
   ▼
[InvokeHTTP]  GET .../cves/2.0?cveId=${cve_id}
   │ Response
   ▼
[RouteOnAttribute]  ok = ${invokehttp.status.code:equals('200')}
   │ ok
   ▼
[SplitJson]  JsonPath = $.vulnerabilities[*]
   │ split
   ▼
[JoltTransformJSON]  spec ниже
   ▼
[PutDatabaseRecord]  nvd_raw, UPSERT, Update Keys = cve_id
```

SQL для `ExecuteSQLRecord`:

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

**InvokeHTTP:**

| Свойство | Значение |
|---|---|
| HTTP Method | `GET` |
| Remote URL | `https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=${cve_id}` |
| Always Output Response | `true` |
| динамическое `apiKey` | `#{nvd.api.key}` |
| **Run Schedule** | `7 sec` (без ключа) / `1 sec` (с ключом) |
| **Concurrent Tasks** | `1` |

> Троттлинг обязателен: 5 запросов / 30 сек без ключа. `Run Schedule = 7 sec` + один поток даёт ~4 запроса / 30 сек — с запасом. С ключом лимит 50 / 30 сек, но NVD всё равно рекомендует паузу ~6 сек между запросами.

**JoltTransformJSON**, Jolt Specification:

```json
[
  {
    "operation": "shift",
    "spec": {
      "cve": {
        "id": "cve_id",
        "@": "payload"
      }
    }
  }
]
```

На выходе `{"cve_id":"CVE-...","payload":{...}}` — ровно две колонки таблицы. `JsonTreeReader` со `Infer Schema`, `PutDatabaseRecord` c `Statement Type = UPSERT`, `Update Keys = cve_id`, `Unmatched Field Behavior = Ignore Unmatched Fields`.

### 5.2 Режим B — дельта-зеркало (когда нужен локальный NVD)

Опрос не чаще раза в 2 часа, окно `lastModStartDate` = время последней полученной CVE, `lastModEndDate` = сейчас, диапазон ≤ 120 дней.

URL:
```
.../cves/2.0?lastModStartDate=${nvd.window.start}&lastModEndDate=${nvd.window.end}&startIndex=${start.index}&resultsPerPage=2000&noRejected
```

Цикл пагинации (вложенный EL поддерживается официально):

| Процессор | Настройка |
|---|---|
| EvaluateJsonPath | `total.results` = `$.totalResults`, `start.index` = `$.startIndex`, `per.page` = `$.resultsPerPage` |
| UpdateAttribute | `next.index` = `${start.index:plus(${per.page})}` |
| RouteOnAttribute | `more` = `${next.index:lt(${total.results})}` |
| UpdateAttribute (на ветке `more`) | `start.index` = `${next.index}` |
| InvokeHTTP | Remote URL c `${start.index}` → обратно в EvaluateJsonPath |

Ветка `unmatched` = последняя страница, цикл завершён. Формат дат — расширенный ISO-8601, `+` в смещении кодируется как `%2B`.

### 5.3 Сужение под ваш парк (для сравнения C)

Полный NVD даст сотни тысяч «nvd_only» — это шум. Варианты сужения:
- `keywordSearch` / `virtualMatchString` по продуктам из `nvd_scope`;
- `kevStartDate`/`kevEndDate` — только CVE из каталога CISA KEV;
- `cvssV3Severity=CRITICAL` + окно публикации;
- пост-фильтр в SQL по вхождению CPE-фрагмента в `payload::text` (грубо, но для MVP работает; полноценно — разбор `configurations.nodes.cpeMatch`).

## 6. Поток Wazuh

### 6.1 MVP: документы из индексера

```
[InvokeHTTP]  POST https://indexer:9200/wazuh-states-vulnerabilities-*/_search
   │ Response  (Run Schedule 1 hour, Concurrent Tasks 1)
   ▼
[SplitJson]  $.hits.hits[*]
   │ split
   ▼
[JoltTransformJSON]  spec ниже
   ▼
[PutDatabaseRecord]  wazuh_raw, UPSERT, Update Keys = doc_id
```

**InvokeHTTP:**

| Свойство | Значение |
|---|---|
| HTTP Method | `POST` |
| Remote URL | `https://#{wazuh.indexer.host}:9200/wazuh-states-vulnerabilities-*/_search` |
| Basic Authentication Username | `#{wazuh.user}` |
| Basic Authentication Password | `#{wazuh.password}` |
| SSL Context Service | `SSL-Wazuh` (см. §10) |
| Send Message Body | `true` |
| динамическое `Content-Type` | `application/json` |
| Request Body | через `ReplaceText` / `GenerateFlowFile` с Custom Text (ниже) |

Тело запроса (MVP, до 10000 документов):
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

**Jolt spec:**
```json
[
  {
    "operation": "shift",
    "spec": {
      "_id": "doc_id",
      "_source": {
        "@": "payload",
        "vulnerability": { "id": "cve_id" },
        "agent":   { "id": "agent_id", "name": "agent_name" },
        "package": { "name": "package_name", "version": "package_version" }
      }
    }
  }
]
```

### 6.2 Если документов больше 10000

Один `_search` отдаёт максимум `size`, потолок — 10000. Варианты:
- **`search_after`**: сохраните `sort` последнего хита, подставьте в следующий запрос, крутите цикл как в §5.2;
- **composite-агрегация** — если для сверки нужен только список CVE и счётчики, это на порядок дешевле:

```json
{
  "size": 0,
  "aggs": {
    "cves": {
      "composite": {
        "size": 1000,
        "sources": [ { "cve": { "terms": { "field": "vulnerability.id" } } } ]
      },
      "aggs": {
        "agents":    { "cardinality": { "field": "agent.id" } },
        "max_score": { "max": { "field": "vulnerability.score.base" } }
      }
    }
  }
}
```
Ответ: `aggregations.cves.buckets[]` c `key.cve`, `doc_count`, `agents.value`; следующая страница — по `after_key`.

### 6.3 Вариант без индексера: Manager API

Если доступ только к `:55000`:
1. `InvokeHTTP` `POST /security/user/authenticate` с Basic auth → JWT (живёт 900 секунд).
2. `EvaluateJsonPath` → `wazuh.token` = `$.data.token`.
3. `InvokeHTTP` нужного эндпоинта с динамическим заголовком `Authorization: Bearer ${wazuh.token}`.

Токен получайте в каждом цикле — не храните его между запусками.

## 7. Поток DefectDojo

```
[InvokeHTTP]  GET /api/v2/findings/?active=true&limit=100
   │ Response
   ▼
[EvaluateJsonPath]  next_url = $.next
   ├──► [SplitJson] $.results[*] → [Jolt] → [PutDatabaseRecord dojo_raw]
   └──► [RouteOnAttribute]  has_next = ${next_url:isEmpty():not()}
              │ has_next
              ▼
        [InvokeHTTP]  Remote URL = ${next_url}  ──► обратно в EvaluateJsonPath
```

Fan-out от EvaluateJsonPath: одна копия идёт в обработку, вторая — в пагинацию. Relationship с исходящими стрелками не терминируем.

**Первый InvokeHTTP:**

| Свойство | Значение |
|---|---|
| Remote URL | `https://#{dd.host}/api/v2/findings/?active=true&limit=100` |
| динамическое `Authorization` | `Token #{dd.api.token}` |
| SSL Context Service | `SSL-Dojo` |
| Run Schedule | `1 hour` |

> `severity` регистрозависима: `Critical`, `High`, `Medium`, `Low`, `Info`. В Pro максимальный размер страницы 250; большие `limit` дают 502. Ставьте 50–250 и небольшую паузу между страницами.

**Jolt spec:**
```json
[
  {
    "operation": "shift",
    "spec": {
      "id": "finding_id",
      "@": "payload",
      "severity": "severity",
      "active": "active",
      "component_name": "component_name",
      "component_version": "component_version"
    }
  }
]
```

CVE извлекается уже в SQL (`dojo_vuln`), поэтому изменение формата `cve` → `vulnerability_ids` между версиями не ломает поток.

## 8. Витрины сверки

```sql
CREATE MATERIALIZED VIEW mv_cve_matrix AS
WITH n AS (
    SELECT cve_id, cvss31_score, cvss31_severity, vuln_status, kev_date
    FROM nvd_cve
), w AS (
    SELECT cve_id,
           count(DISTINCT agent_id) AS w_agents,
           max(score_base)          AS w_score,
           bool_or(under_evaluation) AS w_under_eval
    FROM wazuh_vuln
    WHERE cve_id ~ '^CVE-[0-9]{4}-[0-9]{4,}$'
    GROUP BY 1
), d AS (
    SELECT cve_id,
           count(DISTINCT finding_id) AS d_findings,
           bool_or(active)            AS d_active
    FROM dojo_vuln
    WHERE cve_id ~ '^CVE-[0-9]{4}-[0-9]{4,}$'
      AND COALESCE(duplicate,false) = false
    GROUP BY 1
)
SELECT COALESCE(n.cve_id, w.cve_id, d.cve_id) AS cve_id,
       (n.cve_id IS NOT NULL) AS in_nvd,
       (w.cve_id IS NOT NULL) AS in_wazuh,
       (d.cve_id IS NOT NULL) AS in_dojo,
       w.w_agents, w.w_score, w.w_under_eval,
       d.d_findings, d.d_active,
       n.cvss31_score, n.cvss31_severity, n.vuln_status, n.kev_date,
       CASE
         WHEN w.cve_id IS NOT NULL AND d.cve_id IS NOT NULL THEN 'both'
         WHEN w.cve_id IS NOT NULL                          THEN 'wazuh_only'
         WHEN d.cve_id IS NOT NULL                          THEN 'dojo_only'
         ELSE 'nvd_only'
       END AS verdict
FROM n
FULL OUTER JOIN w ON w.cve_id = n.cve_id
FULL OUTER JOIN d ON d.cve_id = COALESCE(n.cve_id, w.cve_id);

CREATE UNIQUE INDEX ON mv_cve_matrix (cve_id);
```

Обновление — отдельным процессором `ExecuteSQL` после загрузок:
```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_cve_matrix;
```

### Полезные выборки

```sql
-- A. Сводка согласованности SIEM и сканера
SELECT verdict, count(*) FROM mv_cve_matrix
WHERE verdict <> 'nvd_only' GROUP BY 1 ORDER BY 2 DESC;

-- B. Не обогащено NVD: почему
SELECT m.cve_id, m.verdict, m.w_under_eval, n.vuln_status
FROM mv_cve_matrix m
LEFT JOIN nvd_cve n USING (cve_id)
WHERE m.in_nvd = false AND (m.in_wazuh OR m.in_dojo);

-- Конфликты оценок: наш скор против NVD
SELECT m.cve_id, m.w_score, m.cvss31_score, m.cvss31_severity,
       abs(COALESCE(m.w_score,0) - COALESCE(m.cvss31_score,0)) AS delta
FROM mv_cve_matrix m
WHERE m.w_score IS NOT NULL AND m.cvss31_score IS NOT NULL
  AND abs(m.w_score - m.cvss31_score) >= 2
ORDER BY delta DESC;

-- C. Слепые зоны: эксплуатируемые CVE ваших продуктов, которых никто не видит
SELECT m.cve_id, m.cvss31_score, m.kev_date
FROM mv_cve_matrix m
JOIN nvd_raw r USING (cve_id)
WHERE m.kev_date IS NOT NULL
  AND NOT m.in_wazuh AND NOT m.in_dojo
  AND EXISTS (SELECT 1 FROM nvd_scope s WHERE r.payload::text ILIKE '%'||s.cpe_fragment||'%')
ORDER BY m.kev_date DESC;

-- CVE, которые видит только сканер (SIEM слеп) — топ по критичности
SELECT cve_id, d_findings, cvss31_score FROM mv_cve_matrix
WHERE verdict = 'dojo_only' ORDER BY cvss31_score DESC NULLS LAST LIMIT 50;
```

## 9. Обогащение прямо в потоке — когда уместно

Если нужно не отчётное, а «на лету» решение (например, слать боту только CVE с CVSS ≥ 9):

- `LookupAttribute` + `DatabaseRecordLookupService`: Lookup Key Column = `cve_id`, Table Name = `nvd_cve`, Lookup Value Columns = `cvss31_score,kev_date`, Cache Size = 10000. Динамическое свойство `nvd.cvss` = `${cve_id}`.
- Дальше `RouteOnAttribute`: `${nvd.cvss:toNumber():ge(9)}`.

Ограничения: это построчный запрос в БД (кэш спасает не всегда), и он не заменяет множественную сверку. Для аналитики — только SQL-витрины.

## 10. TLS и секреты

Wazuh indexer и DefectDojo обычно с самоподписанным сертификатом. `InvokeHTTP` не умеет «просто игнорировать» — нужен truststore.

```bash
keytool -importcert -alias wazuh-ca -file wazuh-root-ca.pem \
  -keystore /opt/nifi/conf/truststore.p12 -storetype PKCS12 \
  -storepass changeit -noprompt
```

Controller Service `StandardSSLContextService`:

| Свойство | Значение |
|---|---|
| Truststore Filename | `/opt/nifi/conf/truststore.p12` |
| Truststore Password | `#{truststore.password}` |
| Truststore Type | `PKCS12` |

Все креды — sensitive-параметры Parameter Context: `nvd.api.key`, `wazuh.user`, `wazuh.password`, `dd.api.token`, `db.password`, `truststore.password`.

## 11. Расписание и идемпотентность

| Поток | Расписание | Идемпотентность |
|---|---|---|
| Wazuh | 1 час | UPSERT по `doc_id` |
| DefectDojo | 1 час | UPSERT по `finding_id` |
| NVD режим A | CRON `0 0 */2 * * ?`, LIMIT 500 за цикл | UPSERT по `cve_id`, повтор не чаще 7 дней |
| NVD режим B | не чаще раза в 2 часа | UPSERT по `cve_id` |
| REFRESH MV | после загрузок или раз в час | CONCURRENTLY |

**Важно про stateful-индекс Wazuh:** исправленные уязвимости из него исчезают. Чтобы отличать «исправлено» от «не выгрузилось», ведите снимки: колонка `fetched_at` + отдельная таблица истории с `first_seen`/`last_seen`. Строка, пропавшая из свежего снимка при успешной загрузке, — кандидат на «закрыто».

## 12. Подводные камни

| Ловушка | Что делать |
|---|---|
| Полный NVD даёт сотни тысяч `nvd_only` | сужать `nvd_scope`, KEV, severity; иначе метрика бессмысленна |
| Не только CVE: GHSA, OSV, вендорские ID | нормализовать `upper(btrim())`, отсеивать не-CVE регуляркой, хранить `id_type` |
| У CVE нет CVSS/CPE в NVD | смотреть `vulnStatus` (Awaiting Analysis) и `vulnerability.under_evaluation` у Wazuh — это не ошибка сверки |
| Rejected CVE | параметр `noRejected` |
| Разные шкалы severity | NVD CVSS ≠ severity Wazuh ≠ severity DD; сравнивать численно и явно показывать delta |
| Дубли в DefectDojo | фильтровать `duplicate=false`, иначе двойной счёт |
| Закрытые findings | `active=false` — это «история», не текущее состояние |
| Несколько CVE на один finding | `dojo_vuln` разворачивает массив; `vulnerability_ids` в старых версиях бывает пустой строкой — в SQL есть guard на `jsonb_typeof` |
| Потолок 10000 в индексере | `search_after` или composite-агрегация |
| 502 при большом `limit` в DD | 50–250 на страницу, паузы |
| 403/429 от NVD | пауза ≥ 6 сек, `Concurrent Tasks = 1`, значение `apiKey` регистрозависимо |
| Даты NVD без смещения | это UTC; приводить явно |
| Активы не сопоставлены | MVP только CVE-level; для «CVE на конкретном хосте» нужна `asset_map` |

## 13. MVP по шагам

1. Postgres + DDL из §4, представления `nvd_cve`, `wazuh_vuln`, `dojo_vuln`.
2. Проверить реальные ответы всех трёх источников командами из §3.
3. Поднять `ingest-wazuh` (один `_search`, `size=10000`) → убедиться, что `wazuh_raw` наполняется.
4. Поднять `ingest-dojo` с пагинацией → `dojo_raw`.
5. Поднять `ingest-nvd` режим A → `nvd_raw`.
6. `mv_cve_matrix` + выборки §8. Первые цифры: сколько CVE в обоих, только в SIEM, только в сканере; сколько не обогащено.
7. Дальше: `asset_map` → сверка на уровне актива; сужение NVD → слепые зоны; выгрузка отчёта в outbox для бота ([рецепт 05](05-recipes.md)).

## 14. Что нужно уточнить перед сборкой

- Версии Wazuh и DefectDojo (от них зависят имена полей и наличие эндпоинтов).
- Доступ: есть ли indexer `:9200` или только Manager API `:55000`.
- Масштаб: сколько агентов, пакетов, findings — от этого зависит пагинация.
- Нужен ли уровень «CVE на конкретном хосте» или пока достаточно уровня CVE.
- Куда отдавать результат: SQL-дашборд, периодический отчёт, бот.

---
[← Оглавление](README.md) · [01. Установка](01-setup.md) · [02. Потоки](02-flows.md) · [03. Troubleshooting](03-troubleshooting.md) · [04. Справочник](04-reference.md) · [05. Рецепты](05-recipes.md) · [06. Кейс сверки](06-vuln-correlation.md)
