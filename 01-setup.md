# 01. Установка и первый вход

[← Оглавление](README.md)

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

## 2. Базовые понятия

| Термин | Простыми словами |
|---|---|
| **FlowFile** | Единица данных = **содержимое** (байты) + **атрибуты** (`filename`, `uuid`, `path`, ваши ключи). Содержимое на диске, в памяти только ссылки |
| **Processor** | Кубик, который делает работу: читает, преобразует, пишет, маршрутизирует |
| **Relationship** | Именованный выход: `success`, `failure`, `matched`, `unmatched`… Каждый обязан быть соединён или помечен **auto terminate** |
| **Connection** | Стрелка = **очередь** FlowFile с back pressure |
| **Process Group** | Папка/подграф со своими процессорами и портами Input/Output |
| **Controller Service** | Общий ресурс: пул JDBC, reader/writer форматов, SSL-контекст. Его **Enable**, а не Start |
| **Parameter Context** | Параметры `#{param}` для окружений dev/prod |
| **Provenance** | Журнал истории каждого FlowFile. Главный инструмент отладки |
| **Funnel / Label** | Воронка (объединение стрелок) / стикер-комментарий |

```
[GetFile] --success--> (очередь) --> [UpdateAttribute] --success--> [PutFile]
                                                       └--failure--> [LogAttribute]
```

## 3. Java

- **NiFi 2.x требует Java 21**
- NiFi 1.x — Java 8/11

```bash
java -version
echo $JAVA_HOME
```

При неверной версии правьте `java.home` в `conf/bootstrap.conf`.

## 4. Запуск и остановка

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

Docker с примонтированными папками — см. [Грабли 2](03-troubleshooting.md#грабли-2-недостаточно-прав).

## 5. Адрес UI и учётная запись

| Версия | URL | Авторизация |
|---|---|---|
| 2.x и 1.14+ | `https://localhost:8443/nifi` | HTTPS самоподписанный + single-user |
| 1.13 и старше | `http://localhost:8080/nifi` | без авторизации |

Ругань браузера на сертификат — норма: «Дополнительно → Перейти».

Логин и пароль для 2.x генерируются при первом старте:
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

## 6. Интерфейс

- **Тулбар сверху** — Add Processor, Input/Output Port, Process Group, Funnel, Label
- **Canvas** — полотно, колесо мыши = зум
- **Navigation** слева — дерево групп
- **Operate** — Start/Stop/Configure/Enable/Delete для выделенного
- **Global Menu ☰** — Controller Settings, Parameter Contexts, Bulletins, Data Provenance, Users/Policies
- **Двойной клик по процессору** = Configure: Settings, Scheduling, Properties, Relationships, Comments
- **⚠ на кубике** = невалиден, наведите курсор — NiFi напишет, чего не хватает
- **Красный значок сверху справа** = bulletins, первое место при любой проблеме

> В NiFi **нет кнопки «Сохранить»**: поток автоматически пишется в `conf/flow.json.gz` через несколько секунд после изменения.

## 7. Выделение компонентов

| Способ | Действие |
|---|---|
| **Рамка** | Зажать **Shift** → тянуть левой кнопкой **по пустому месту canvas** → отпустить кнопку, потом Shift |
| **Shift + клик** | Официальный способ, ничем не хуже рамки |
| **Вся группа** | Снять выделение кликом по пустому месту → в **Operate** появятся ▶/■ для всей группы |
| **Контекстное меню** | Правый клик по **пустому месту canvas** → Start / Stop |

Признак успеха: подсветка компонентов и надпись в Operate вида «2 components selected».

> 🔥 **Грабли из практики.** Рамка «не рисуется», потому что без Shift перетаскивание пустого места — это панорамирование, а если начать тянуть с кубика — вы его передвинете. Подробно: [Грабли 1](03-troubleshooting.md#грабли-1-выделение-рамкой).

## 8. Где что лежит

| Путь | Что это |
|---|---|
| `conf/nifi.properties` | главный конфиг |
| `conf/bootstrap.conf` | JVM, JAVA_HOME |
| `conf/flow.json.gz` (2.x) / `flow.xml.gz` (1.x) | **сам поток** |
| `logs/nifi-app.log` | основной лог, сюда пишет LogAttribute |
| `content_repository/`, `flowfile_repository/`, `provenance_repository/` | данные и история |

Полный список, бэкап и обслуживание: [04-reference.md](04-reference.md#5-файлы-и-обслуживание).

---
**Далее:** [02. Потоки данных →](02-flows.md)

[← Оглавление](README.md) · [01. Установка](01-setup.md) · [02. Потоки](02-flows.md) · [03. Troubleshooting](03-troubleshooting.md) · [04. Справочник](04-reference.md) · [05. Рецепты](05-recipes.md)
