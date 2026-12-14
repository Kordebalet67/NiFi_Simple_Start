# 02. Потоки данных

[← Оглавление](README.md) · [← 01. Установка](01-setup.md)

## 1. Поток 1. Файлы из папки в папку

Классика `GetFile → PutFile`.

### Шаг 1. Папки

```bash
mkdir -p /tmp/nifi/in /tmp/nifi/out
```
Windows: `C:/nifi/in`, `C:/nifi/out` (слэши прямые).

### Шаг 2. GetFile

Add Processor → `GetFile` → Properties:

| Свойство | Значение |
|---|---|
| Input Directory | `/tmp/nifi/in` |
| Keep Source File | `false` |
| Recursive Subdirectories | `false` |
| Polling Interval | `0 sec` |
| Batch Size | `10` |
| Ignore Hidden Files | `true` |
| **Minimum File Age** | `5 sec` |

`Minimum File Age` защищает от чтения недописанного файла.

### Шаг 3. PutFile

| Свойство | Значение |
|---|---|
| Directory | `/tmp/nifi/out` |
| Conflict Resolution Strategy | `replace` |
| Create Missing Directories | `true` |

### Шаг 4. Соединение

Потяните стрелку от `GetFile` на `PutFile` → отметьте relationship **success** → Add.

### Шаг 5. Автозавершение выходов

У PutFile есть `success` и `failure`. Для учебного потока: Settings (в 2.x — Relationships) → **auto terminate** для обоих.

> В реальных потоках `failure` **никогда** не терминируйте молча — см. [§7](#7-обработка-ошибок).

### Шаг 6. Запуск и проверка

Выделите оба процессора ([как](01-setup.md#7-выделение-компонентов)) → ▶ в Operate.

```bash
echo "hello nifi" > /tmp/nifi/in/test.txt
sleep 5
ls -l /tmp/nifi/out    # test.txt здесь
ls -l /tmp/nifi/in     # пусто
```

> 🔥 **Грабли из практики.** На этом шаге легко поймать `/tmp/nifi/in does not have sufficient permissions`: NiFi работает под другим пользователем, а удаление файла требует прав на **каталог**. Полный разбор и три варианта починки: [Грабли 2](03-troubleshooting.md#грабли-2-недостаточно-прав).

## 2. Очереди и Provenance

### Очереди

- Правый клик по стрелке → **List queue** — атрибуты и содержимое застрявших FlowFile
- **Empty queue** — очистить (процессоры остановлены)
- **Configure** на стрелке:

| Параметр | Разумное значение |
|---|---|
| Back Pressure Object Threshold | `10000` |
| Back Pressure Data Size Threshold | `1 GB` |
| FlowFile Expiration | `0 sec` или `1 hour` для скоропортящихся данных |
| Prioritizers | `FirstInFirstOutPrioritizer`, `NewestFlowFileFirstPrioritizer` |

При достижении порога стрелка краснеет и **upstream-процессор перестаёт запускаться** — встроенная защита диска.

### Provenance

Правый клик по процессору → **View data provenance** (или Global Menu → Data Provenance).

- События: `CREATE`, `RECEIVE`, `CONTENT_MODIFIED`, `ATTRIBUTES_MODIFIED`, `ROUTE`, `FORK`, `JOIN`, `SEND`, `DROP`
- **Details** — атрибуты до/после, **Content** — просмотр и скачивание, **Replay** — заново отправить FlowFile в тот же процессор
- Retention настраивается в `nifi.properties`, секция `nifi.provenance.repository.*`

### Bulletins

Красный значок сверху справа → Global Menu → **Bulletins**. Первое место, куда смотреть при любой проблеме.

## 3. Expression Language

Подстановки `${...}` в свойствах. **Работает с атрибутами, не с содержимым FlowFile.** Для содержимого — `EvaluateJsonPath`, `ExtractText`, `ReplaceText`, скрипты.
Поддержка EL указана в описании свойства (иконка ⓘ → Expression Language Scope).

| Задача | Выражение |
|---|---|
| Имя файла | `${filename}` |
| Уникальный ID | `${uuid}` |
| Дата сейчас | `${now():format('yyyy-MM-dd HH:mm:ss')}` |
| Партиции по дате | `/data/${now():format('yyyy/MM/dd')}` |
| Имя без расширения | `${filename:substringBeforeLast('.')}` |
| Расширение | `${filename:substringAfterLast('.')}` |
| Пробелы в `_` | `${filename:replace(' ', '_')}` |
| Верхний регистр | `${city:toUpper()}` |
| Значение по умолчанию | `${my_attr:replaceEmpty('unknown')}` |
| Условие | `${fileSize:gt(1048576):ifElse('big','small')}` |
| Сравнение | `${status:equals('OK')}` |
| Арифметика | `${repos:toNumber():plus(1)}` |
| Экранировать для JSON | `${text:escapeJson()}` |
| URL-encode | `${query:urlEncode()}` |
| Base64 | `${payload:base64Encode()}` |
| Обрезать пробелы | `${name:trim()}` |
| Параметр (не EL) | `#{api.token}` |
| Буквальный `${...}` | `$${...}` |

**Где применять:** `UpdateAttribute` (динамическое свойство = имя атрибута), `RouteOnAttribute` (динамическое свойство = булево условие, его имя становится relationship).

## 4. Поток 2. HTTP и JSON

```
[InvokeHTTP] --Response--> [EvaluateJsonPath] --matched--> [RouteOnAttribute]
                                                             ├--many_repos--> [UpdateAttribute] --> [PutFile]
                                                             └--unmatched----> [LogAttribute]
```

### InvokeHTTP

| Свойство | Значение |
|---|---|
| HTTP Method | `GET` |
| Remote URL | `https://api.github.com/users/Kordebalet67` |
| Always Output Response | `false` |
| Connection Timeout | `10 secs` |
| Read Timeout | `30 secs` |
| динамическое `User-Agent` | `nifi-demo` |
| **Scheduling → Run Schedule** | `60 sec` |

Динамические свойства уходят как HTTP-заголовки. GitHub требует `User-Agent`, без токена лимит около 60 запросов в час.
Relationships `Original`, `Retry`, `No Retry`, `Failure` → auto terminate; `Response` → дальше.

> В 1.x был `GetHTTP`, в 2.x удалён — используйте `InvokeHTTP`.

### EvaluateJsonPath

| Свойство | Значение |
|---|---|
| Destination | `flowfile-attribute` |
| Path Not Found Behavior | `ignore` |
| динамическое `login` | `$.login` |
| динамическое `repos` | `$.public_repos` |
| динамическое `followers` | `$.followers` |

`matched` → дальше; `failure`, `unmatched` → LogAttribute.

### RouteOnAttribute

| Свойство | Значение |
|---|---|
| Routing Strategy | `Route to Property name` |
| динамическое `many_repos` | `${repos:gt(5)}` |

### UpdateAttribute

| Динамическое свойство | Значение |
|---|---|
| `filename` | `${login}_${now():format('yyyyMMdd-HHmmss')}.json` |
| `source` | `github-api` |

### PutFile и LogAttribute

PutFile: Directory `/tmp/nifi/out/github`, Create Missing Directories `true`, Conflict Resolution `replace`.
LogAttribute: Log Level `info`, Attributes to Log пусто, Log Payload `true`. Результат в `logs/nifi-app.log`.

## 5. Поток 3. CSV в JSON

```
[GetFile] --> [ConvertRecord] --> [UpdateAttribute] --> [PutFile]
                            └--failure--> [LogAttribute]
```

### Данные

`/tmp/nifi/in/people.csv`
```csv
id,name,city,amount
1,Anna,Moscow,1500
2,Boris,Kazan,2300
3,Chen,Sochi,700
```

### ConvertRecord

1. Properties → **Record Reader** → Create new service… → `CSVReader`
2. **Record Writer** → Create new service… → `JsonRecordSetWriter`

**CSVReader**

| Свойство | Значение |
|---|---|
| Schema Access Strategy | `Use String Fields From Header` |
| CSV Format | `Default` |
| Treat First Line as Header | `true` |
| Character Set | `UTF-8` |

**JsonRecordSetWriter**

| Свойство | Значение |
|---|---|
| Schema Write Strategy | `Do Not Write Schema` |
| Output Grouping | `Array` |
| Pretty Print JSON | `true` |
| Suppress Null Values | `Never Suppress` |

3. **Включите сервисы:** Configure → Controller Services → выделить оба → **⚡ Enable** → Service only
4. Start

Результат:
```json
[ {
  "id" : "1",
  "name" : "Anna",
  "city" : "Moscow",
  "amount" : "1500"
} ]
```

Все поля строки, потому что схема взята из заголовка. Нужны типы — `InferAvroSchema` или явная Avro-схема в `AvroSchemaRegistry`.

> 🔥 **Грабли из практики.** Пропущенный шаг 3 — самая частая причина «файл забрался и висит перед ConvertRecord»: сервисы создаются в состоянии `Disabled`, процессор с ними невалиден и не стартует. Подробно: [Грабли 3](03-troubleshooting.md#грабли-3-очередь-стоит-перед-convertrecord).

## 6. Имена и пути выходных файлов

`PutFile` **не имеет свойства «имя файла»** — он берёт имя из атрибута **`filename`**, который проставил `GetFile`. `ConvertRecord` меняет только содержимое, поэтому на выходе получается `people.csv` с JSON внутри (`mime.type` при этом уже `application/json`).

**Решение — UpdateAttribute между ConvertRecord и PutFile:**

| Свойство | Значение |
|---|---|
| Store State | `Do not store state` |
| динамическое `filename` | `${filename:substringBeforeLast('.')}.json` |

Динамическое свойство добавляется кнопкой **+** на вкладке Properties. Цепочка: `ConvertRecord --success--> UpdateAttribute --success--> PutFile`.

```bash
echo -e "id,name,city,amount\n1,Anna,Moscow,1500" > /tmp/nifi/in/people.csv
sleep 5
ls -l /tmp/nifi/out/json
```

Смотрите событие `ATTRIBUTES_MODIFIED` в Provenance — там видно `filename` до и после.

### Варианты именования

| Нужно | Значение `filename` |
|---|---|
| Сменить расширение | `${filename:substringBeforeLast('.')}.json` |
| С отметкой времени | `${filename:substringBeforeLast('.')}_${now():format('yyyyMMdd-HHmmss')}.json` |
| Без коллизий | `${filename:substringBeforeLast('.')}_${uuid}.json` |
| Фиксированное | `result.json` |
| По данным | `${city:toLower()}_${now():format('yyyyMMdd')}.json` |
| Пробелы в `_` | `${filename:substringBeforeLast('.'):replace(' ', '_')}.json` |

### Сохранить исходное имя

В том же UpdateAttribute:

| Свойство | Значение |
|---|---|
| `original.filename` | `${filename}` |
| `filename` | `${filename:substringBeforeLast('.')}.json` |

Все выражения считаются **по исходному набору атрибутов** и применяются разом, порядок не важен. Обратная сторона: сослаться на атрибут, задаваемый в этом же процессоре, нельзя — нужен второй UpdateAttribute.

### Раскладка по папкам прямо в PutFile

| Свойство | Значение |
|---|---|
| Directory | `/tmp/nifi/out/json/${now():format('yyyy/MM/dd')}` |
| Create Missing Directories | `true` |
| Conflict Resolution Strategy | `replace` |

Получится `.../json/2026/12/14/people.json`.

> 🔥 **Грабли из практики.** Не пытайтесь переименовать через `ReplaceText` — он меняет содержимое. И ставьте UpdateAttribute **после** конвертации: при `failure` файл сохранит исходное имя. Подробно: [Грабли 4](03-troubleshooting.md#грабли-4-расширение-csv-вместо-json).

## 7. Обработка ошибок

- **Никогда не терминируйте `failure` молча.** Все `failure` → funnel → `LogAttribute` (error) + `PutFile` в `/data/errors/${now():format('yyyy-MM-dd')}`
- **Retry**: вкладка Relationships → Retry с числом попыток. Петля без задержки = hot loop, обязателен penalty
- **Yield Duration** `1 sec`, **Penalty Duration** `30 sec` в Settings процессора
- **Идемпотентность**: NiFi гарантирует at-least-once, дубликаты возможны. `DetectDuplicate`, `Conflict Resolution = ignore`, upsert вместо insert
- Транзакция на уровне сессии атомарна, но внешний HTTP-запрос при откате может повториться
- Много мелких файлов → `MergeContent` перед записью в HDFS/S3/DWH

**Проверка обработчика ошибок** (детерминированный тест): в PutFile поставьте `Directory = /tmp/nifi/no-such-dir`, `Create Missing Directories = false`, бросьте файл → увидите ERROR в логе и bulletin. Верните настройки и нажмите **Replay** в Provenance.

## 8. Структура потока

1. **Process Group на задачу/систему** (`ingest-github`, `load-dwh`)
2. **Input/Output Port** — интерфейсы группы, снаружи она выглядит одним кубиком
3. **Parameter Contexts** — `dev`/`prod`, в свойствах `#{api.url}`. **В 2.x Variables удалены**
4. **Label** — описание потока, владелец, куда идут ошибки
5. **Funnel** — объединение стрелок, удобно для всех `failure`
6. **Осмысленные имена** процессоров: `read: incoming files`, `route: big files`
7. Схема не влезает на экран — выносите части в подгруппы

---
**Далее:** [03. Troubleshooting →](03-troubleshooting.md) · [04. Справочник →](04-reference.md)

[← Оглавление](README.md) · [01. Установка](01-setup.md) · [02. Потоки](02-flows.md) · [03. Troubleshooting](03-troubleshooting.md) · [04. Справочник](04-reference.md) · [05. Рецепты](05-recipes.md)
