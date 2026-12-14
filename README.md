# Apache NiFi с нуля — практическая методичка

Пошаговое руководство для тех, кто **только установил NiFi и никогда с ним не работал**.
Все значения свойств и команды готовы к копированию. Отмечены различия версий **1.x** и **2.x**.
Блоки `🔥 Грабли из практики` — реальные проблемы, на которые наступили при первом прохождении, с точными решениями.

**Окружение, на котором проверено:** Linux, NiFi 2.x, single-user, `https://localhost:8443/nifi`.

---

## Содержание

1. [Что такое NiFi](#1-что-такое-nifi)
2. [Базовые понятия](#2-базовые-понятия)
3. [Запуск и вход в UI](#3-запуск-и-вход-в-ui)
4. [Интерфейс и выделение компонентов](#4-интерфейс-и-выделение-компонентов)
5. [Поток 1. Файлы из папки в папку](#5-поток-1-файлы-из-папки-в-папку)
6. [Очереди и Provenance](#6-очереди-и-provenance)
7. [Expression Language](#7-expression-language)
8. [Поток 2. HTTP и JSON](#8-поток-2-http-и-json)
9. [Поток 3. CSV в JSON](#9-поток-3-csv-в-json)
10. [Имена и пути выходных файлов](#10-имена-и-пути-выходных-файлов)
11. [Обработка ошибок](#11-обработка-ошибок)
12. [Структура потока](#12-структура-потока)
13. [Расписания и производительность](#13-расписания-и-производительность)
14. [Перенос и версионирование](#14-перенос-и-версионирование)
15. [Безопасность](#15-безопасность)
16. [REST API](#16-rest-api)
17. [Файлы, бэкап, обслуживание](#17-файлы-бэкап-обслуживание)
18. [Troubleshooting и грабли из практики](#18-troubleshooting-и-грабли-из-практики)
19. [Чеклист перед продом](#19-чеклист-перед-продом)
20. [Полезные процессоры](#20-полезные-процессоры)
21. [Приложение A. Журнал граблей](#приложение-a-журнал-граблей)
22. [Приложение B. Шпаргалка команд](#приложение-b-шпаргалка-команд)

---

## 1. Что такое NiFi

**NiFi — визуальный конвейер доставки данных.** Вы мышкой собираете граф из процессоров, соединяете стрелками, и данные текут непрерывно: прочитали файл → преобразовали → отправили в API/БД/Kafka.

**Хорош для:**
- забора файлов, HTTP/API, БД и доставки в другое место;
- маршрутизации, обогащения, конвертации форматов (CSV ↔ JSON ↔ Avro);
- потоковой передачи с буферизацией, повторами и гарантией доставки;
- наблюдаемости: видно каждое событие с данными, можно проиграть заново.

**Не подходит для:**
- тяжёлой аналитики, join больших наборов, оконных агрегаций (это Flink/Spark/SQL);
- сложной бизнес-логики на сотни строк (вынесите в сервис/скрипт);
- хранения данных — NiFi транспорт, а не хранилище.

---

## 2. Базовые понятия

| Термин | Простыми словами |
|---|---|
| **FlowFile** | Единица данных = **содержимое** (байты) + **атрибуты** (`filename`, `uuid`, `path`, ваши ключи). Содержимое на диске, в памяти только ссылки. |
| **Processor** | Кубик, который делает работу: читает, преобразует, пишет, маршрутизирует. |
| **Relationship** | Именованный выход процессора: `success`, `failure`, `matched`, `unmatched`… Каждый обязан быть соединён или помечен **auto terminate**. |
| **Connection** | Стрелка = **очередь** FlowFile с back pressure. |
| **Process Group** | Папка/подграф со своими процессорами и портами Input/Output. |
| **Controller Service** | Общий ресурс: пул JDBC, reader/writer форматов, SSL-контекст. Его **Enable**, а не Start. |
| **Parameter Context** | Параметры `#{param}` для окружений dev/prod. |
| **Provenance** | Журнал истории каждого FlowFile. Главный инструмент отладки. |
| **Funnel / Label** | Воронка (объединение стрелок) / стикер-комментарий. |

```
[GetFile] --success--> (очередь) --> [UpdateAttribute] --success--> [PutFile]
                                                       └--failure--> [LogAttribute]
```

---

## 3. Запуск и вход в UI

### 3.1 Java

- **NiFi 2.x требует Java 21**
- NiFi 1.x — Java 8/11

```bash
java -version
echo $JAVA_HOME
```

При неверной версии правьте `java.home` в `conf/bootstrap.conf`.

### 3.2 Команды

**Linux/macOS**
```bash
cd /opt/nifi        # ваш каталог установки
bin/nifi.sh start   # запуск в фоне
bin/nifi.sh status  # статус
bin/nifi.sh stop    # остановка
bin/nifi.sh run     # запуск в консоли, Ctrl+C остановка
```

**Windows**
```bat
bin\run-nifi.bat
bin\status-nifi.bat
```

**Docker**
```bash
docker run --name nifi -d \
  -p 8443:8443 \
  -e SINGLE_USER_CREDENTIALS_USERNAME=admin \
  -e SINGLE_USER_CREDENTIALS_PASSWORD=SuperSecret12345 \
  apache/nifi:latest
```

### 3.3 Адрес и учётка

| Версия | URL | Авторизация |
|---|---|---|
| 2.x и 1.14+ | `https://localhost:8443/nifi` | HTTPS самоподписанный + single-user |
| 1.13 и старше | `http://localhost:8080/nifi` | без авторизации |

Ругань браузера на сертификат — норма, нажмите «Дополнительно → Перейти».

Логин/пароль для 2.x генерируются при первом старте:
```bash
grep -i "Generated" logs/nifi-app.log
```

Задать свои (NiFi остановлен, пароль минимум 12 символов):
```bash
bin/nifi.sh stop
bin/nifi.sh set-single-user-credentials admin SuperSecret12345
bin/nifi.sh start
```

Если UI не открывается — `logs/nifi-app.log`, ищите строку `NiFi has started. The UI is available at the following URLs`.

---

## 4. Интерфейс и выделение компонентов

- **Тулбар сверху** — Add Processor, Input/Output Port, Process Group, Funnel, Label.
- **Canvas** — полотно. Колесо = зум.
- **Navigation** слева — дерево групп.
- **Operate** — Start/Stop/Configure/Enable/Delete для выделенного.
- **Global Menu ☰** — Controller Settings, Parameter Contexts, Bulletins, Data Provenance, Users/Policies.
- **Двойной клик по процессору** = Configure: Settings, Scheduling, Properties, Relationships, Comments.
- **⚠ на кубике** = невалиден. Наведите курсор — NiFi напишет, чего не хватает.

### 🔥 Грабли из практики №1. Как выделять несколько процессоров рамкой

| Способ | Действие |
|---|---|
| **Рамка** | Зажать **Shift** → тянуть левой кнопкой **по пустому месту canvas** → отпустить кнопку, потом Shift |
| **Shift + клик** | Официальный способ, ничем не хуже рамки |
| **Вся группа** | Снять выделение кликом по пустому месту → в панели **Operate** появятся ▶/■ **для всей группы** |
| **Контекстное меню** | Правый клик по **пустому месту canvas** → **Start** / **Stop** |

**Почему рамка «не рисуется»:**
- без **Shift** перетаскивание пустого места — это **панорамирование полотна**, а не выделение;
- если начать тянуть **с кубика** — вы просто передвинете кубик;
- если начать **со стрелки или Label** — выделится/потянется они.

Признак успеха: подсветка компонентов и надпись в Operate вида «2 components selected».

---

## 5. Поток 1. Файлы из папки в папку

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

> В реальных потоках `failure` **никогда** не терминируйте молча — см. [§11](#11-обработка-ошибок).

### Шаг 6. Запуск и проверка

Выделите оба процессора ([как](#-грабли-из-практики-1-как-выделять-несколько-процессоров-рамкой)) → ▶ в Operate.

```bash
echo "hello nifi" > /tmp/nifi/in/test.txt
sleep 5
ls -l /tmp/nifi/out    # test.txt здесь
ls -l /tmp/nifi/in     # пусто
```

### 🔥 Грабли из практики №2. Ошибка `/tmp/nifi/in does not have sufficient permissions`

**Причина.** NiFi требует:
- `r` на каталог `in` — видеть файлы;
- `w` + `x` на каталог `in` — **удалять исходники**, т.к. `Keep Source File = false`;
- `x` на все родительские каталоги.

Ключевой момент Linux: **удаление файла определяется правами на каталог, а не на файл.**
И почти всегда **NiFi работает не от вашего пользователя** (сервисный `nifi`, пользователь в Docker), а папку создали вы. Права `755` дают остальным только чтение.

#### Диагностика

```bash
# от кого работает NiFi
ps -eo user,pid,args | grep -i [n]ifi | head -5

# кто вы и какие права
id
ls -ld /tmp /tmp/nifi /tmp/nifi/in /tmp/nifi/out

# права по всей цепочке пути
namei -l /tmp/nifi/in
```

Прямая проверка «а NiFi сможет?» (подставьте USER из первой команды):
```bash
sudo -u nifi ls /tmp/nifi/in
sudo -u nifi touch /tmp/nifi/in/probe.txt
sudo -u nifi rm /tmp/nifi/in/probe.txt
```
`Permission denied` на любой строке — причина подтверждена.

#### Вариант A. Отдать каталоги пользователю NiFi (правильный)

```bash
sudo mkdir -p /tmp/nifi/in /tmp/nifi/out
sudo chown -R nifi:nifi /tmp/nifi     # nifi -> USER из ps
sudo chmod -R 755 /tmp/nifi
```

Чтобы и вы могли класть файлы:
```bash
sudo chown -R nifi:nifi /tmp/nifi
sudo chmod -R 775 /tmp/nifi
sudo usermod -aG nifi $USER
newgrp nifi        # или перелогиниться
```

#### Вариант B. Быстрый, только для локальных экспериментов

```bash
sudo chmod -R 777 /tmp/nifi
```

> ⚠️ **Не ставьте `1777`** (sticky bit, как у `/tmp`) на каталог `in`: со sticky bit удалить файл может только его владелец, и NiFi не сможет удалять **ваши** файлы — ошибка вернётся.

#### Вариант C. Без sudo, папки в домашнем каталоге

Подходит, если NiFi запущен от вашего пользователя:
```bash
mkdir -p ~/nifi-demo/in ~/nifi-demo/out
echo $HOME
```
В свойствах указывайте **полный путь**, `~` NiFi не понимает: `/home/ВАШ_ЮЗЕР/nifi-demo/in`.

#### Особые случаи

**Docker** — папка на хосте контейнеру не видна:
```bash
docker exec -it nifi id
docker exec -it nifi mkdir -p /tmp/nifi/in /tmp/nifi/out
```
Правильнее — volume:
```bash
mkdir -p ~/nifi-data/in ~/nifi-data/out
sudo chown -R 1000:1000 ~/nifi-data

docker run --name nifi -d -p 8443:8443 \
  -e SINGLE_USER_CREDENTIALS_USERNAME=admin \
  -e SINGLE_USER_CREDENTIALS_PASSWORD=SuperSecret12345 \
  -v ~/nifi-data/in:/data/in \
  -v ~/nifi-data/out:/data/out \
  apache/nifi:latest
```
В свойствах: `/data/in`, `/data/out`.

**RHEL/CentOS/Fedora, права выглядят нормально:** вероятно SELinux.
```bash
getenforce
sudo tail -20 /var/log/audit/audit.log | grep -i denied
```
Для учебы проще вариант C.

**Windows:** `/tmp/nifi/in` не существует как папка Windows. Используйте `C:/nifi/in`. Папка, созданная в WSL, — это другая файловая система.

#### После починки

1. Stop процессоров.
2. ⚠ исчезнет сам за несколько секунд; если нет — двойной клик → OK (принудительная перевалидация).
3. **Проверьте PutFile** — у него та же проблема с `out`.
4. Start и повторите тест.

**Обходной путь:** `Keep Source File = true` (нужно только чтение), но появятся дубликаты. Для постоянного чтения из чужого каталога правильный паттерн — `ListFile` + `FetchFile`.

---

## 6. Очереди и Provenance

### Очереди

- Правый клик по стрелке → **List queue** — атрибуты и содержимое застрявших FlowFile.
- **Empty queue** — очистить (процессоры остановлены).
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

- События: `CREATE`, `RECEIVE`, `CONTENT_MODIFIED`, `ATTRIBUTES_MODIFIED`, `ROUTE`, `FORK`, `JOIN`, `SEND`, `DROP`.
- **Details** — атрибуты до/после, **Content** — просмотр/скачивание, **Replay** — заново отправить FlowFile в тот же процессор.
- Retention настраивается в `nifi.properties`, секция `nifi.provenance.repository.*`.

### Bulletins

Красный значок сверху справа → Global Menu → **Bulletins**. Первое место, куда смотреть при любой проблеме.

> В NiFi **нет кнопки «Сохранить»**: поток автоматически пишется в `conf/flow.json.gz` через несколько секунд после изменения.

---

## 7. Expression Language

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

---

## 8. Поток 2. HTTP и JSON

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

### PutFile

Directory `/tmp/nifi/out/github`, Create Missing Directories `true`, Conflict Resolution `replace`.

### LogAttribute

Log Level `info`, Attributes to Log пусто, Log Payload `true`. Результат в `logs/nifi-app.log`.

---

## 9. Поток 3. CSV в JSON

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

3. **Включите сервисы (Enable)** — обязательный шаг, см. грабли ниже.
4. Start.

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

### 🔥 Грабли из практики №3. Файл забирается и висит в очереди перед ConvertRecord

Очередь **перед** процессором стоит = процессор его **не берёт**. Причина видна по иконке кубика:

| Что на ConvertRecord | Значит | Лечение |
|---|---|---|
| ⚠ жёлтый треугольник | Невалиден, не запустится | Проверки 1 и 2 |
| ■ серый/квадрат | Не запущен | Правый клик → Start |
| ▶ зелёный + красные bulletins | Ошибка выполнения, откат сессии | Проверка 3 |
| ▶ зелёный, ошибок нет, висит цифра active threads | Зависший поток | Проверка 4 |

#### Проверка 1. Controller Services включены? Это ~90% случаев

Сервисы создаются в состоянии **Disabled**. Процессор со ссылкой на выключенный сервис **невалиден и не стартует**.

1. Правый клик по пустому canvas → **Configure** → вкладка **Controller Services**
   (или Global Menu ☰ → Controller Settings → Controller Services).
2. State у `CSVReader` и `JsonRecordSetWriter` должен быть **Enabled**, не `Disabled`.
3. Выделите обе строки → **⚡ Enable** → **Service only** → Enable.
4. Через пару секунд ⚠ исчезнет сам. Запустите ConvertRecord.

Если Enable недоступен или падает — у сервиса не заполнено обязательное свойство. Частая ловушка: Schema Access Strategy = `Use 'Schema Name' Property` требует Schema Registry, которого нет. Ставьте `Use String Fields From Header`.

#### Проверка 2. Все relationship пристроены

`success` → PutFile; `failure` → LogAttribute или auto terminate. Иначе процессор невалиден.
**Наведите курсор на ⚠** — там прямой текст причины, например:
```
'CSVReader' is invalid because Controller Service is disabled
'Relationship failure' is invalid because it is not connected ...
```

#### Проверка 3. Читаем ошибку

```bash
tail -200 logs/nifi-app.log | grep -iE "convertrecord|csvreader|record|exception|error" | tail -40
```

| Ошибка | Причина | Лечение |
|---|---|---|
| `Controller Service ... is not enabled` | сервис выключен | Проверка 1 |
| `Unable to obtain schema` | неверная Schema Access Strategy | `Use String Fields From Header` |
| `Malformed CSV record` | разделитель/кавычки | таблица CSV ниже |
| `NullPointerException` у `RecordReaderFactory` | Record Reader пустой | задать сервис |
| `Failed to write ... JsonRecordSetWriter` | writer требует схему | `Do Not Write Schema` |

**Это не зависание, а цикл повторов.** При исключении NiFi откатывает сессию: FlowFile возвращается в очередь и получает **penalty 30 сек**, потом попытка снова. Признак — bulletins каждые ~30 сек и растущий `Queued Duration`.

Расшить очередь:
1. Stop ConvertRecord
2. Правый клик по стрелке → **Empty queue**
3. Починить конфиг, положить файл заново

#### Проверка 4. Ошибок нет вообще

- **Run Schedule** не остался ли `60 sec` или CRON → поставьте `0 sec`
- стрелка точно идёт в ConvertRecord, relationship `success`
- висит active thread → правый клик → **Terminate**, затем Stop → Start
- красная стрелка = back pressure

#### Изоляция: тест без файлов

```
[GenerateFlowFile] --> [ConvertRecord] --> [LogAttribute]
```

GenerateFlowFile:

| Свойство | Значение |
|---|---|
| Custom Text | `id,name,city,amount`<br>`1,Anna,Moscow,1500` |
| Batch Size | `1` |
| Unique FlowFiles | `false` |
| Run Schedule | `30 sec` |

LogAttribute: Log Level `info`, **Log Payload `true`**, auto terminate `success`.

Заработало → виноват исходный файл или GetFile. Не заработало → виноваты сервисы/ConvertRecord.

#### Подводные камни CSV

```bash
head -3 /tmp/nifi/in/people.csv | cat -A
```

| Видно | Проблема | Решение |
|---|---|---|
| `id;name;city` | Excel RU сохраняет через `;` | CSV Format = `Custom`, Value Separator = `;` |
| `M-oM-;M-?id,...` | UTF-8 BOM, колонка станет `\uFEFFid` | `sed -i '1s/^\xEF\xBB\xBF//' file.csv` |
| `^I` между полями | это TSV | CSV Format = `TDF` |
| строки `^M$` | CRLF | обычно ок, иначе CSV Format = `Excel` |
| файл 0 байт | 0 записей | не ошибка |

---

## 10. Имена и пути выходных файлов

### 🔥 Грабли из практики №4. Выходной файл называется `.csv`, хотя внутри JSON

**Причина.** У `PutFile` **нет свойства «имя файла»** — он берёт имя из атрибута **`filename`**, который проставил `GetFile`. `ConvertRecord` меняет только содержимое. (`mime.type` при этом уже правильный: `application/json`.)

**Решение — UpdateAttribute между ConvertRecord и PutFile.**

1. Stop ConvertRecord и PutFile, при необходимости Empty queue.
2. Удалите стрелку между ними (правый клик → Delete).
3. Add Processor → `UpdateAttribute`:

| Свойство | Значение |
|---|---|
| Store State | `Do not store state` |
| динамическое `filename` | `${filename:substringBeforeLast('.')}.json` |

Динамическое свойство добавляется кнопкой **+** на вкладке Properties.

4. Соберите цепочку: `ConvertRecord --success--> UpdateAttribute --success--> PutFile`.
5. Start и проверка:

```bash
echo -e "id,name,city,amount\n1,Anna,Moscow,1500" > /tmp/nifi/in/people.csv
sleep 5
ls -l /tmp/nifi/out/json
```

`substringBeforeLast('.')` отрезает последнее расширение; если расширения нет — вернёт имя целиком (`report` → `report.json`).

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

### Две частые ошибки

1. Переименовывать через `ReplaceText` — он меняет **содержимое**, имя — это всегда атрибут `filename`.
2. Ставить UpdateAttribute **до** конвертации: работать будет, но после — правильнее: при `failure` файл сохранит исходное имя и его проще найти и переиграть.

---

## 11. Обработка ошибок

- **Никогда не терминируйте `failure` молча.** Все `failure` → funnel → `LogAttribute` (error) + `PutFile` в `/data/errors/${now():format('yyyy-MM-dd')}`.
- **Retry**: вкладка Relationships → Retry с числом попыток. Петля без задержки = hot loop, обязателен penalty.
- **Yield Duration** `1 sec`, **Penalty Duration** `30 sec` в Settings процессора.
- **Идемпотентность**: NiFi гарантирует at-least-once, дубликаты возможны. `DetectDuplicate`, `Conflict Resolution = ignore`, upsert вместо insert.
- Транзакция на уровне сессии атомарна, но внешний HTTP-запрос при откате может повториться.
- Много мелких файлов → `MergeContent` перед записью в HDFS/S3/DWH.

**Проверка обработчика ошибок** (детерминированный тест): в PutFile поставьте `Directory = /tmp/nifi/no-such-dir`, `Create Missing Directories = false`, бросьте файл → увидите ERROR в логе и bulletin. Верните настройки и нажмите **Replay** в Provenance.

---

## 12. Структура потока

1. **Process Group на задачу/систему** (`ingest-github`, `load-dwh`).
2. **Input/Output Port** — интерфейсы группы, снаружи она выглядит одним кубиком.
3. **Parameter Contexts** — `dev`/`prod`, в свойствах `#{api.url}`. **В 2.x Variables удалены.**
4. **Label** — описание потока, владелец, куда идут ошибки.
5. **Funnel** — объединение стрелок, удобно для всех `failure`.
6. **Осмысленные имена** процессоров: `read: incoming files`, `route: big files`.
7. Схема не влезает на экран — выносите части в подгруппы.

---

## 13. Расписания и производительность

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

- Репозитории на **разные диски**, лучше SSD.
- Не гоняйте файлы > 1 ГБ через процессоры, грузящие содержимое в память.
- Паттерн **List → Fetch** (`ListFile`+`FetchFile`, `ListS3`+`FetchS3Object`) вместо «прочитать всё одним процессором».
- Следите за **System Diagnostics** в Global Menu.

---

## 14. Перенос и версионирование

- **2.x: XML-шаблоны удалены.** Правый клик по группе → **Download flow definition** (JSON); на другом NiFi → правый клик по canvas → **Upload flow definition**.
- **1.x**: Create Template → Download XML → Upload Template.
- **NiFi Registry**: правый клик по группе → Version → Start version control. Diff, откат, перенос dev→prod.
- Не переносится само: пароли (sensitive), локальные пути, привязки окружения — выносите в Parameter Contexts.

---

## 15. Безопасность

- Single-user — только локально, не публикуйте 8443 в интернет.
- Доступ с другой машины для разработки — SSH-туннель:
```bash
ssh -L 8443:localhost:8443 user@nifi-host
```
- Для команды: `authorizers.xml` + `login-identity-providers.xml` (LDAP/OIDC), политики на группы, свой TLS-сертификат, `nifi.web.https.host=0.0.0.0`.
- Пароли помечайте sensitive — NiFi шифрует их ключом из `nifi.properties`. Не коммитьте в git.

---

## 16. REST API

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

# старт/стоп всей группы
curl -sk -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d "{\"id\":\"$ROOT\",\"state\":\"RUNNING\"}" \
  https://localhost:8443/nifi-api/flow/process-groups/$ROOT

# диагностика
curl -sk -H "Authorization: Bearer $TOKEN" \
  https://localhost:8443/nifi-api/system-diagnostics | jq '.systemDiagnostics.aggregateSnapshot'
```

Быстрая проверка состояния процессоров и сервисов при отладке:
```bash
curl -sk -H "Authorization: Bearer $TOKEN" \
  https://localhost:8443/nifi-api/flow/process-groups/$ROOT \
  | jq '.processorGroupFlow.flow.processors[] | {name:.component.name, state:.component.state, errors:.component.validationErrors}'

curl -sk -H "Authorization: Bearer $TOKEN" \
  https://localhost:8443/nifi-api/flow/process-groups/$ROOT/controller-services \
  | jq '.controllerServices[] | {name:.component.name, state:.component.state}'
```

`-k` — игнор самоподписанного сертификата, только для dev.

---

## 17. Файлы, бэкап, обслуживание

| Путь | Что это |
|---|---|
| `conf/nifi.properties` | главный конфиг |
| `conf/bootstrap.conf` | JVM, JAVA_HOME |
| `conf/flow.json.gz` (2.x) / `flow.xml.gz` (1.x) | **сам поток** |
| `conf/authorizers.xml`, `login-identity-providers.xml` | доступы |
| `conf/logback.xml` | логирование |
| `logs/nifi-app.log` | основной лог, сюда пишет LogAttribute |
| `logs/nifi-user.log` | действия пользователей |
| `logs/nifi-bootstrap.log` | старт/падение JVM |
| `content_repository/`, `flowfile_repository/`, `provenance_repository/` | данные и история |

**Бэкап:** остановить NiFi → скопировать `conf/` целиком, особенно `flow.json.gz` **и** `nifi.properties` (в нём ключ шифрования sensitive-свойств) → запустить.

**Чистка диска:**
```properties
nifi.content.repository.archive.max.retention.period=12 hours
nifi.content.repository.archive.max.usage.percentage=50
nifi.provenance.repository.max.storage.time=7 days
nifi.provenance.repository.max.storage.size=10 GB
```

---

## 18. Troubleshooting и грабли из практики

| Симптом | Причина | Лечение |
|---|---|---|
| Рамка выделения не рисуется | тянете без Shift или начали с кубика | [§4](#-грабли-из-практики-1-как-выделять-несколько-процессоров-рамкой) |
| `does not have sufficient permissions` | нет `w` на каталоге, NiFi под другим пользователем | [§5](#-грабли-из-практики-2-ошибка-tmpnifiin-does-not-have-sufficient-permissions) |
| `Directory does not exist` | папки нет там, где работает NiFi (Docker/WSL) | создать внутри контейнера / volume |
| Файл висит перед ConvertRecord | сервисы Disabled, невалидный процессор, penalty-цикл | [§9](#-грабли-из-практики-3-файл-забирается-и-висит-в-очереди-перед-convertrecord) |
| Выход `.csv` вместо `.json` | атрибут `filename` от GetFile | [§10](#-грабли-из-практики-4-выходной-файл-называется-csv-хотя-внутри-json) |
| UI не открывается | не стартовал / порт занят | `bin/nifi.sh status`, `logs/nifi-app.log`, `ss -lntp \| grep 8443` |
| `UnsupportedClassVersionError` | не та Java | Java 21 для 2.x |
| Забыт пароль | — | `bin/nifi.sh set-single-user-credentials admin НовыйПароль123` |
| ⚠ на процессоре | свойство / сервис / relationship | навести курсор, прочитать текст |
| Запущено, но ничего не происходит | нет данных, большой Run Schedule, Minimum File Age, back pressure | по очереди проверить |
| Очередь красная, всё стоит | downstream встал или не успевает | Bulletins, Concurrent Tasks |
| PutFile → failure | файл существует, нет прав/каталога | Conflict Resolution, Create Missing Directories |
| Данные пропали | auto terminate на `failure` | Provenance → `DROP` → **Replay** |
| Дубликаты | at-least-once + retry | DetectDuplicate, идемпотентная запись |
| Диск кончился | content/provenance repository | retention, разные диски |
| InvokeHTTP 403/429 | нет User-Agent/токена, частый опрос | заголовки, Run Schedule 60 sec |
| Всё тормозит | heap, диск, Run Schedule 0 у всего | System Diagnostics |
| Изменения не сохраняются | нет прав на `conf/`, диск полон | `nifi-app.log` |

---

## 19. Чеклист перед продом

- [ ] LDAP/OIDC вместо single-user, валидный TLS
- [ ] Все `failure`/`retry` маршрутизированы, ничего не терминируется молча
- [ ] Back pressure на всех соединениях, FlowFile Expiration где нужно
- [ ] Пути, URL, креды в Parameter Contexts, окружения разделены
- [ ] Version control (Registry), `conf/` в бэкапе
- [ ] Heap зафиксирован, репозитории на отдельных дисках, retention настроен
- [ ] Мониторинг: bulletins, System Diagnostics, Reporting Task, алерты на очереди
- [ ] Осмысленные имена процессоров и Labels

**Топ-ошибки новичков:** auto terminate на failure; Run Schedule 0 у API; попытка читать содержимое через EL; забытый Enable у Controller Service; всё на одном canvas; огромный `-Xmx`; retry-петля без penalty; очереди как хранилище.

---

## 20. Полезные процессоры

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

**Порядок освоения:** EL → Controller Services и Record → Process Groups и Parameter Contexts → обработка ошибок → List/Fetch → Registry → кластер → кастомные процессоры.

---

## Приложение A. Журнал граблей

| № | Симптом | Корневая причина | Решение | Раздел |
|---|---|---|---|---|
| 1 | Не получается выделить процессоры рамкой | без Shift перетаскивание = панорамирование | Shift + drag по пустому месту, либо Shift+клик, либо ▶ для всей группы в Operate | §4 |
| 2 | `/tmp/nifi/in does not have sufficient permissions` | NiFi под другим пользователем; удаление требует `w` на **каталог** | `chown` пользователю NiFi, либо 775+общая группа, либо папки в `$HOME`; не ставить sticky bit | §5 |
| 3 | FlowFile висит в очереди перед ConvertRecord | Controller Services остались `Disabled` → процессор невалиден | Configure → Controller Services → ⚡ Enable (Service only) | §9 |
| 4 | Выходной файл `.csv` с JSON внутри | `PutFile` берёт имя из атрибута `filename`, ConvertRecord его не меняет | `UpdateAttribute`: `filename` = `${filename:substringBeforeLast('.')}.json` | §10 |

---

## Приложение B. Шпаргалка команд

```bash
# жизненный цикл
bin/nifi.sh start | status | stop | run
bin/nifi.sh set-single-user-credentials admin SuperSecret12345

# логи
tail -f logs/nifi-app.log
grep -i "Generated" logs/nifi-app.log
tail -200 logs/nifi-app.log | grep -iE "error|exception|record" | tail -40

# права
ps -eo user,pid,args | grep -i [n]ifi | head -5
namei -l /tmp/nifi/in
sudo -u nifi touch /tmp/nifi/in/probe.txt && sudo -u nifi rm /tmp/nifi/in/probe.txt
sudo chown -R nifi:nifi /tmp/nifi && sudo chmod -R 775 /tmp/nifi

# тестовые данные
echo "hello nifi" > /tmp/nifi/in/test.txt
printf 'id,name,city,amount\n1,Anna,Moscow,1500\n' > /tmp/nifi/in/people.csv
head -3 /tmp/nifi/in/people.csv | cat -A
sed -i '1s/^\xEF\xBB\xBF//' /tmp/nifi/in/people.csv   # убрать BOM

# проверка результата
ls -l /tmp/nifi/out
```
