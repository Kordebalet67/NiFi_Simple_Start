# 04. Справочник

[← Оглавление](README.md)

## 1. Расписания и производительность

| Параметр | Смысл | Рекомендация |
|---|---|---|
| Scheduling Strategy | Timer driven / CRON driven | Event driven — legacy, не использовать |
| Run Schedule | `0 sec` = без пауз | опросники и API: `10 sec`, `60 sec` |
| Concurrent Tasks | параллелизм | I/O-bound 2–4, CPU-bound ≤ числа ядер |
| Run Duration | 0 ms … 2 sec | больше — throughput, меньше — latency |
| Execution | All Nodes / Primary Node | GetFile, ListS3 — Primary Node или List+Fetch |

CRON (Quartz): `0 * * * * ?` каждую минуту; `0 0 3 * * ?` ежедневно в 03:00.

`conf/bootstrap.conf`
```properties
java.arg.2=-Xms2g
java.arg.3=-Xmx2g
```
Содержимое не в heap, гигантский heap не нужен: 2–4 ГБ достаточно, Xms = Xmx.

`conf/nifi.properties`
```properties
nifi.queue.backpressure.count=10000
nifi.queue.backpressure.size=1 GB
```

- Репозитории на **разные диски**, лучше SSD
- Не гоняйте файлы > 1 ГБ через процессоры, грузящие содержимое в память
- Паттерн **List → Fetch** (`ListFile`+`FetchFile`, `ListS3`+`FetchS3Object`) вместо «прочитать всё одним процессором»
- Следите за **System Diagnostics** в Global Menu

## 2. Перенос и версионирование

- **2.x: XML-шаблоны удалены.** Правый клик по группе → **Download flow definition** (JSON); на другом NiFi → правый клик по canvas → **Upload flow definition**
- **1.x**: Create Template → Download XML → Upload Template
- **NiFi Registry**: правый клик по группе → Version → Start version control. Diff, откат, перенос dev→prod
- Не переносится само: пароли (sensitive), локальные пути, привязки окружения — выносите в Parameter Contexts

## 3. Безопасность

- Single-user — только локально, не публикуйте 8443 в интернет
- Доступ с другой машины для разработки — SSH-туннель:
```bash
ssh -L 8443:localhost:8443 user@nifi-host
```
- Для команды: `authorizers.xml` + `login-identity-providers.xml` (LDAP/OIDC), политики на группы, свой TLS-сертификат, `nifi.web.https.host=0.0.0.0`
- Пароли помечайте sensitive — NiFi шифрует их ключом из `nifi.properties`. Не коммитьте в git

## 4. REST API

```bash
# токен
TOKEN=$(curl -sk -X POST https://localhost:8443/nifi-api/access/token \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'username=admin&password=SuperSecret12345')

# о системе
curl -sk -H "Authorization: Bearer $TOKEN" https://localhost:8443/nifi-api/flow/about | jq

# id корневой группы
ROOT=$(curl -sk -H "Authorization: Bearer $TOKEN" \
  https://localhost:8443/nifi-api/process-groups/root | jq -r '.id')

# старт всей группы (STOPPED — остановка)
curl -sk -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d "{\"id\":\"$ROOT\",\"state\":\"RUNNING\"}" \
  https://localhost:8443/nifi-api/flow/process-groups/$ROOT

# диагностика
curl -sk -H "Authorization: Bearer $TOKEN" \
  https://localhost:8443/nifi-api/system-diagnostics | jq '.systemDiagnostics.aggregateSnapshot'
```

Быстрая проверка состояния при отладке:
```bash
curl -sk -H "Authorization: Bearer $TOKEN" \
  https://localhost:8443/nifi-api/flow/process-groups/$ROOT \
  | jq '.processorGroupFlow.flow.processors[] | {name:.component.name, state:.component.state, errors:.component.validationErrors}'

curl -sk -H "Authorization: Bearer $TOKEN" \
  https://localhost:8443/nifi-api/flow/process-groups/$ROOT/controller-services \
  | jq '.controllerServices[] | {name:.component.name, state:.component.state}'
```

`-k` — игнор самоподписанного сертификата, только для dev.

## 5. Файлы и обслуживание

| Путь | Что это |
|---|---|
| `conf/nifi.properties` | главный конфиг |
| `conf/bootstrap.conf` | JVM, JAVA_HOME |
| `conf/flow.json.gz` (2.x) / `flow.xml.gz` (1.x) | **сам поток** |
| `conf/authorizers.xml`, `login-identity-providers.xml` | доступы |
| `conf/logback.xml` | логирование |
| `logs/nifi-app.log` | основной лог, сюда пишет LogAttribute |
| `logs/nifi-user.log` | действия пользователей |
| `logs/nifi-bootstrap.log` | старт и падение JVM |
| `content_repository/`, `flowfile_repository/`, `provenance_repository/` | данные и история |

**Бэкап:** остановить NiFi → скопировать `conf/` целиком, особенно `flow.json.gz` **и** `nifi.properties` (в нём ключ шифрования sensitive-свойств) → запустить.

**Чистка диска:**
```properties
nifi.content.repository.archive.max.retention.period=12 hours
nifi.content.repository.archive.max.usage.percentage=50
nifi.provenance.repository.max.storage.time=7 days
nifi.provenance.repository.max.storage.size=10 GB
```

## 6. Чеклист перед продом

- [ ] LDAP/OIDC вместо single-user, валидный TLS
- [ ] Все `failure` и `retry` маршрутизированы, ничего не терминируется молча
- [ ] Back pressure на всех соединениях, FlowFile Expiration где нужно
- [ ] Пути, URL, креды в Parameter Contexts, окружения разделены
- [ ] Version control (Registry), `conf/` в бэкапе
- [ ] Heap зафиксирован, репозитории на отдельных дисках, retention настроен
- [ ] Мониторинг: bulletins, System Diagnostics, Reporting Task, алерты на очереди
- [ ] Осмысленные имена процессоров и Labels

**Топ-ошибки новичков:** auto terminate на failure; Run Schedule 0 у API; попытка читать содержимое через EL; забытый Enable у Controller Service; всё на одном canvas; огромный `-Xmx`; retry-петля без penalty; очереди как хранилище.

## 7. Полезные процессоры

| Категория | Процессоры |
|---|---|
| Файлы | `GetFile`, `PutFile`, `ListFile`, `FetchFile`, `GetSFTP`, `PutSFTP` |
| HTTP | `InvokeHTTP`, `ListenHTTP`, `HandleHttpRequest`/`HandleHttpResponse` |
| JSON/XML/текст | `EvaluateJsonPath`, `SplitJson`, `JoltTransformJSON`, `ReplaceText`, `ExtractText`, `EvaluateXPath` |
| Record | `ConvertRecord`, `QueryRecord`, `SplitRecord`, `MergeRecord`, `LookupRecord` |
| БД | `QueryDatabaseTableRecord`, `ExecuteSQLRecord`, `PutDatabaseRecord`, `PutSQL`, `GenerateTableFetch` |
| Kafka/MQTT | `PublishKafka`, `ConsumeKafka`, `PublishMQTT`, `ConsumeMQTT` |
| Облака | `ListS3`, `FetchS3Object`, `PutS3Object` |
| Оркестрация | `UpdateAttribute`, `RouteOnAttribute`, `MergeContent`, `DetectDuplicate`, `RetryFlowFile`, `Wait`/`Notify` |
| Скрипты | `ExecuteStreamCommand`, `ExecuteScript`, `ExecuteGroovyScript` |

Названия между 1.x и 2.x менялись — ориентируйтесь на поиск в Add Processor и описание.

## 8. Что учить дальше

EL → Controller Services и Record → Process Groups и Parameter Contexts → обработка ошибок → List/Fetch → Registry → кластер (ZooKeeper, site-to-site) → кастомные процессоры (Java или Python 3 в 2.x).

Практические задачи по возрастанию сложности:
1. CSV → JSON → папка с партициями по дате — [02](02-flows.md#5-поток-3-csv-в-json)
2. API по расписанию → маршрутизация → файл — [02](02-flows.md#4-поток-2-http-и-json)
3. Файл → PostgreSQL через `DBCPConnectionPool` + `PutDatabaseRecord`
4. Много мелких файлов → `MergeContent` → одна запись в DWH
5. Версионирование потока в NiFi Registry и перенос dev→prod

---
[← Оглавление](README.md) · [01. Установка](01-setup.md) · [02. Потоки](02-flows.md) · [03. Troubleshooting](03-troubleshooting.md) · [04. Справочник](04-reference.md) · [05. Рецепты](05-recipes.md)
