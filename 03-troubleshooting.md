# 03. Troubleshooting и грабли из практики

[← Оглавление](README.md)

Подробный разбор проблем, встретившихся при первом прохождении методички.

## Грабли 1. Выделение рамкой

**Симптом:** тяну мышью по canvas, чтобы выделить несколько процессоров, — рамка не появляется, полотно уезжает.

**Причина:** без **Shift** перетаскивание пустого места — это **панорамирование**. А если начать тянуть с кубика — вы его передвинете; со стрелки или Label — потянете их.

**Решение:**

| Способ | Действие |
|---|---|
| Рамка | Зажать **Shift** → тянуть левой кнопкой **по пустому месту canvas** → отпустить кнопку, потом Shift |
| Shift + клик | Официальный способ, ничем не хуже рамки |
| Вся группа | Клик по пустому месту (снять выделение) → в **Operate** кнопки ▶/■ для всей группы |
| Контекстное меню | Правый клик по **пустому месту canvas** → Start / Stop |

Признак успеха: подсветка компонентов и надпись в Operate вида «2 components selected».

См. также: [01 → Выделение компонентов](01-setup.md#7-выделение-компонентов).

## Грабли 2. Недостаточно прав

**Симптом:** `/tmp/nifi/in does not have sufficient permissions`, процессор GetFile невалиден или сыплет ошибки.

**Причина.** NiFi требует:
- `r` на каталог `in` — видеть файлы;
- `w` + `x` на каталог `in` — **удалять исходники**, т.к. `Keep Source File = false`;
- `x` на все родительские каталоги.

Ключевой момент Linux: **удаление файла определяется правами на каталог, а не на файл.**
И почти всегда **NiFi работает не от вашего пользователя** (сервисный `nifi`, пользователь в Docker), а папку создали вы. Права `755` дают остальным только чтение.

### Диагностика

```bash
# от кого работает NiFi
ps -eo user,pid,args | grep -i [n]ifi | head -5

# кто вы и какие права
id
ls -ld /tmp /tmp/nifi /tmp/nifi/in /tmp/nifi/out

# права по всей цепочке пути
namei -l /tmp/nifi/in
```

Прямая проверка «а Niфи сможет?» (подставьте USER из первой команды):
```bash
sudo -u nifi ls /tmp/nifi/in
sudo -u nifi touch /tmp/nifi/in/probe.txt
sudo -u nifi rm /tmp/nifi/in/probe.txt
```
`Permission denied` на любой строке — причина подтверждена.

### Вариант A. Отдать каталоги пользователю NiFi (правильный)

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

### Вариант B. Быстрый, только для локальных экспериментов

```bash
sudo chmod -R 777 /tmp/nifi
```

> ⚠️ **Не ставьте `1777`** (sticky bit, как у `/tmp`) на каталог `in`: со sticky bit удалить файл может только его владелец, и NiFi не сможет удалять **ваши** файлы — ошибка вернётся.

### Вариант C. Без sudo, папки в домашнем каталоге

Подходит, если NiFi запущен от вашего пользователя:
```bash
mkdir -p ~/nifi-demo/in ~/nifi-demo/out
echo $HOME
```
В свойствах указывайте **полный путь**, `~` NiFi не понимает: `/home/ВАШ_ЮЗЕР/nifi-demo/in`.

### Особые случаи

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

**Windows:** `/tmp/nifi/in` не существует как папка Windows, используйте `C:/nifi/in`. Папка, созданная в WSL, — это другая файловая система.

### После починки

1. Stop процессоров
2. ⚠ исчезнет сам за несколько секунд; если нет — двойной клик → OK (принудительная перевалидация)
3. **Проверьте PutFile** — у него та же проблема с `out`
4. Start и повторите тест

**Обходной путь:** `Keep Source File = true` (нужно только чтение), но появятся дубликаты. Для постоянного чтения из чужого каталога правильный паттерн — `ListFile` + `FetchFile`.

См. также: [02 → Поток 1](02-flows.md#1-поток-1-файлы-из-папки-в-папку).

## Грабли 3. Очередь стоит перед ConvertRecord

**Симптом:** файл забирается GetFile и висит в очереди перед ConvertRecord, ничего не происходит.

Очередь **перед** процессором стоит = процессор его **не берёт**. Причина видна по иконке кубика:

| Что на ConvertRecord | Значит | Лечение |
|---|---|---|
| ⚠ жёлтый треугольник | Невалиден, не запустится | Проверки 1 и 2 |
| ■ серый/квадрат | Не запущен | Правый клик → Start |
| ▶ зелёный + красные bulletins | Ошибка выполнения, откат сессии | Проверка 3 |
| ▶ зелёный, ошибок нет, висит цифра active threads | Зависший поток | Проверка 4 |

### Проверка 1. Controller Services включены? Это ~90% случаев

Сервисы создаются в состоянии **Disabled**. Процессор со ссылкой на выключенный сервис **невалиден и не стартует**.

1. Правый клик по пустому canvas → **Configure** → вкладка **Controller Services**
   (или Global Menu ☰ → Controller Settings → Controller Services)
2. State у `CSVReader` и `JsonRecordSetWriter` должен быть **Enabled**, не `Disabled`
3. Выделите обе строки → **⚡ Enable** → **Service only** → Enable
4. Через пару секунд ⚠ исчезнет сам. Запустите ConvertRecord

Если Enable недоступен или падает — у сервиса не заполнено обязательное свойство. Частая ловушка: Schema Access Strategy = `Use 'Schema Name' Property` требует Schema Registry, которого нет. Ставьте `Use String Fields From Header`.

### Проверка 2. Все relationship пристроены

`success` → PutFile; `failure` → LogAttribute или auto terminate. Иначе процессор невалиден.
**Наведите курсор на ⚠** — там прямой текст причины:
```
'CSVReader' is invalid because Controller Service is disabled
'Relationship failure' is invalid because it is not connected ...
```

### Проверка 3. Читаем ошибку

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

### Проверка 4. Ошибок нет вообще

- **Run Schedule** не остался ли `60 sec` или CRON → поставьте `0 sec`
- стрелка точно идёт в ConvertRecord, relationship `success`
- висит active thread → правый клик → **Terminate**, затем Stop → Start
- красная стрелка = back pressure

### Изоляция: тест без файлов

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

Заработало → виноват исходный файл или GetFile. Не заработало → виноваты сервисы или ConvertRecord.

### Подводные камни CSV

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

См. также: [02 → Поток 3](02-flows.md#5-поток-3-csv-в-json).

## Грабли 4. Расширение csv вместо json

**Симптом:** конвертация прошла, внутри JSON, но файл называется `people.csv`.

**Причина.** У `PutFile` **нет свойства «имя файла»** — он берёт имя из атрибута **`filename`**, который проставил `GetFile`. `ConvertRecord` меняет только содержимое. `mime.type` при этом уже правильный: `application/json`.

**Решение — UpdateAttribute между ConvertRecord и PutFile:**

1. Stop ConvertRecord и PutFile, при необходимости Empty queue
2. Удалите стрелку между ними (правый клик → Delete)
3. Add Processor → `UpdateAttribute`:

| Свойство | Значение |
|---|---|
| Store State | `Do not store state` |
| динамическое `filename` | `${filename:substringBeforeLast('.')}.json` |

4. Соберите цепочку `ConvertRecord --success--> UpdateAttribute --success--> PutFile`
5. Start и проверка:

```bash
echo -e "id,name,city,amount\n1,Anna,Moscow,1500" > /tmp/nifi/in/people.csv
sleep 5
ls -l /tmp/nifi/out/json
```

`substringBeforeLast('.')` отрезает последнее расширение; если расширения нет — вернёт имя целиком (`report` → `report.json`).

**Две частые ошибки:**
1. Переименовывать через `ReplaceText` — он меняет **содержимое**, имя — это всегда атрибут `filename`
2. Ставить UpdateAttribute **до** конвертации: работать будет, но после — правильнее: при `failure` файл сохранит исходное имя и его проще найти и переиграть

Варианты именования и раскладка по папкам: [02 → Имена и пути выходных файлов](02-flows.md#6-имена-и-пути-выходных-файлов).

## Сводная таблица

| Симптом | Причина | Лечение |
|---|---|---|
| Рамка выделения не рисуется | тянете без Shift или начали с кубика | [Грабли 1](#грабли-1-выделение-рамкой) |
| `does not have sufficient permissions` | нет `w` на каталоге, NiFi под другим пользователем | [Грабли 2](#грабли-2-недостаточно-прав) |
| `Directory does not exist` | папки нет там, где работает NiFi (Docker/WSL) | создать внутри контейнера / volume |
| Файл висит перед ConvertRecord | сервисы Disabled, невалидный процессор, penalty-цикл | [Грабли 3](#грабли-3-очередь-стоит-перед-convertrecord) |
| Выход `.csv` вместо `.json` | атрибут `filename` от GetFile | [Грабли 4](#грабли-4-расширение-csv-вместо-json) |
| UI не открывается | не стартовал / порт занят | `bin/nifi.sh status`, `logs/nifi-app.log`, `ss -lntp \| grep 8443` |
| `UnsupportedClassVersionError` | не та Java | Java 21 для 2.x |
| Забыт пароль | — | `bin/nifi.sh set-single-user-credentials admin НовыйПароль123` |
| ⚠ на процессоре | свойство / сервис / relationship | навести курсор, прочитать текст |
| Запущено, но ничего не происходит | нет данных, большой Run Schedule, Minimum File Age, back pressure | проверить по очереди |
| Очередь красная, всё стоит | downstream встал или не успевает | Bulletins, Concurrent Tasks |
| PutFile → failure | файл существует, нет прав или каталога | Conflict Resolution, Create Missing Directories |
| Данные пропали | auto terminate на `failure` | Provenance → `DROP` → **Replay** |
| Дубликаты | at-least-once + retry | DetectDuplicate, идемпотентная запись |
| Диск кончился | content/provenance repository | retention, разные диски |
| InvokeHTTP 403/429 | нет User-Agent или токена, частый опрос | заголовки, Run Schedule 60 sec |
| Всё тормозит | heap, диск, Run Schedule 0 у всего | System Diagnostics |
| Изменения не сохраняются | нет прав на `conf/`, диск полон | `nifi-app.log` |

## Шпаргалка команд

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

# результат
ls -l /tmp/nifi/out
```

## Что прислать при вопросе

Чтобы причина определилась однозначно, нужны четыре вещи:

1. **Текст tooltip** при наведении на ⚠ у процессора (или сказать, что значка нет и кубик зелёный)
2. **State сервисов** CSVReader / JsonRecordSetWriter: Enabled или Disabled
3. Последние строки лога:
```bash
tail -100 logs/nifi-app.log | grep -iE "error|exception|record" | tail -20
```
4. Содержимое файла в видимом виде:
```bash
head -3 /tmp/nifi/in/people.csv | cat -A
```

Быстрая альтернатива через API: [04 → REST API](04-reference.md#4-rest-api).

---
[← Оглавление](README.md) · [01. Установка](01-setup.md) · [02. Потоки](02-flows.md) · [03. Troubleshooting](03-troubleshooting.md) · [04. Справочник](04-reference.md) · [05. Рецепты](05-recipes.md)
