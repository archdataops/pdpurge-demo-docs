# PDPurge — памятка: как поднять стенд самостоятельно

Состояние на 05.12.2026. Ubuntu / Python 3.12 / Docker / n8n / PostgreSQL 16 / DeepSeek / ClickHouse / DataLens.

## 0. Что уже работает

- PostgreSQL: 995 тикетов, 1 075 результатов классификации (несколько прогонов), 46 категорий на момент проверки.
- V2.6: повторная выгрузка run_id=16 прошла по ветке Nothing to insert. Вставка новых ID именно в V2.6 ещё не проверена.
- CSV: 995 строк, 7 полей; независим от Яндекса и LLM.
- Knowledge Drafts: два Markdown-черновика из агрегатов PostgreSQL, не подтверждённые инструкции.
- BERTopic: 978 документов, 44 темы, 142 выброса (14,5%); сохранены каталог, привязки и модель.
- Taxonomy Enrichment: 44 предложения, CSV, без записи в taxonomy.
- Дампы скачаны на локальный ПК. Полное восстановление из них не тестировалось.

GUI, автоматическое изменение taxonomy и независимая оценка качества — вне релиза. Confidence не равна accuracy. Демо работает только с синтетическими данными.

## 1. Если стенд уже есть: открыть n8n и DBeaver

В **локальном** терминале (приглашение `$`, не `root@nsk-...#`):

```bash
ssh -o PubkeyAuthentication=no -o ExitOnForwardFailure=yes -o ServerAliveInterval=15 -o ServerAliveCountMax=4 -L 127.0.0.1:5678:127.0.0.1:5678 -L 127.0.0.1:15434:127.0.0.1:5434 pdpurge
```

Ввести пароль VPS. Оставить терминал открытым. Если alias не настроен, заменить `pdpurge` на `root@<IP VPS>` (без угловых скобок). При исправном SSH-ключе убрать `-o PubkeyAuthentication=no`.

- n8n: http://127.0.0.1:5678/home/workflows
- DBeaver: PostgreSQL, host `127.0.0.1`, port `15434`, DB `n8n-ticketanalytics`, user `n8n_user`, пароль PostgreSQL (не пароль VPS).
- DataLens: публичная ссылка из панели Share; демо: https://datalens.ru/3jvcpxewigagm-pdpurge-support-intelligence (доступность сегодня не проверялась).

Если туннель оборвался — повторить команду из локального терминала. При занятом порте проверить `ss -ltnp | grep -E ':5678|:15434'`, не убивать неизвестные процессы.

## 2. Если снова всё отвалилось

Сначала проверить баланс Timeweb и состояние VPS. Затем на VPS:

```bash
docker ps -a
df -h
free -h
docker exec docker-postgres-1 pg_isready -U n8n_user -d n8n-ticketanalytics
curl -fsS --max-time 10 http://127.0.0.1:5678/healthz
```

Если контейнер остановлен, сначала посмотреть `docker logs --tail 60 ИМЯ_КОНТЕЙНЕРА`. При обычной остановке запустить существующий контейнер, сначала PostgreSQL, затем n8n. Не использовать `down -v`, удаление volumes или переустановку ОС. При ошибке ClickHouse отдельно проверить баланс Yandex Cloud, кластер, TLS, IP VPS в security group. PostgreSQL остаётся источником результатов.

Проверка данных через DBeaver:

```sql
SELECT run_id, count(*) AS rows, count(DISTINCT ticket_id) AS unique_tickets
FROM public.ticket_classifications GROUP BY run_id ORDER BY run_id;
SELECT count(*) FROM public.taxonomy;
```

## 3. Развёртывание с нуля (шаблон; на чистом VPS не тестировалось)

Нужны Docker Engine с Compose v2, Ubuntu VPS, доступ к GitHub или архив репозитория, DeepSeek API key, отдельный Yandex Cloud проект для BI. Пароли создать самостоятельно. Не открывать 5432 и 5678 на весь интернет. Не выполнять этот раздел на работающем VPS вместо восстановления.

На **новом** VPS разместить проект в `/opt/pdpurge-demo` (clone или scp из своего ПК). В корне создать `.env` из `docker/.env.example`; задать `PG_USER=n8n_user`, `PG_PASSWORD` и при наличии `N8N_IMAGE` с проверенным тегом. Пароль не публиковать. `docker/docker-compose.demo.yml` — отдельный шаблон, не замена живой конфигурации. Он требует `sql/00_schema.sql` и `sql/setup_batch.sql` из исходной репы. SQL и seed восстановлены по исходным артефактам; применять на пустой БД, не на существующей.

```bash
cd /opt/pdpurge-demo
chmod 600 .env
docker compose --env-file .env -f docker/docker-compose.demo.yml config --quiet
docker compose --env-file .env -f docker/docker-compose.demo.yml up -d
docker compose --env-file .env -f docker/docker-compose.demo.yml ps
```

`latest` — только резервный дефолт шаблона, для воспроизводимости перед запуском указать проверенный тег n8n из действующего VPS (`docker exec docker-n8n-1 n8n --version`). Уточнить фактические имена контейнеров. Compose при первом запуске пустого тома инициализирует таблицы. Открыть туннель по разделу 1 и создать владельца n8n. Не пытаться импортировать credentials из публичного JSON.

## 4. Настроить n8n

В n8n создать credentials:

| Имя | Тип | Настройка |
|---|---|---|
| Postgres account | PostgreSQL | host `postgres`, port `5432`, DB `n8n-ticketanalytics`, PG_USER, PG_PASSWORD |
| DeepSeek PDPurge | Header Auth | Authorization: Bearer <свой ключ> |
| PDPurge ClickHouse | Basic Auth | ETL-логин и пароль ClickHouse |

Импорт каждого JSON: New workflow → меню ⋯ → Import from File. Выбрать credentials во **всех** соответствующих узлах (в шаблонах привязки удалены). В HTTP-узлах ClickHouse заменить `REPLACE_WITH_CLICKHOUSE_FQDN`. Не публиковать старый Taxonomy Enrichment, который пишет в справочник, или одновременно старые и новые webhook с одинаковым путём.

| Файл из `n8n/` | Запуск |
|---|---|
| `pdpurge_Ticket_Upload.json` | Publish только на закрытом стенде; `/webhook/ticket-upload` для 05 |
| `pdpurge_Ticket_Classification_V2.6.json` | тестовый form trigger или форма опубликованного workflow; выбрать batch_id |
| `pdpurge_ClickHouse_Recovery_ETL_V1.json` | Manual Trigger; отдельное восстановление витрины (новый шаблон ещё не испытан) |
| `pdpurge_CSV_Export_V1.json` | Manual Trigger, Select run → нужный run_id; Build CSV → Binary → Download |
| `pdpurge_Knowledge_Drafts_V1.json` | Manual Trigger, Select run → run_id; последний узел → Binary → два файла |
| `pdpurge_Taxonomy_Enrichment_Dry_Run_V1.1.json` | Test URL → Listen for test event; 04 отправляет JSON; последний узел → Binary → CSV |

В формах и webhook отсутствует полноценная внешняя авторизация: доступ только через закрытый SSH-туннель. В новых прогонах сначала посмотреть ID в БД; `16` — пример исторического прогона, не универсальное значение. `batch_id` — ID партии, `run_id` — ID классификации, локальный run BERTopic — отдельный идентификатор.

## 5. Локальные блокноты

На ПК из корня репозитория. Не устанавливать ML-пакеты в base Anaconda: это уже вызвало конфликт NumPy/SciPy. Ниже отдельное окружение Python 3.12; точный набор всех транзитивных версий не зафиксирован, установка на чистой машине требует проверки.

```bash
conda create -n pdpurge-demo python=3.12 pip -y
conda activate pdpurge-demo
python -m pip install -r requirements-demo.txt
python -m pip check
python -m ipykernel install --user --name pdpurge-demo --display-name 'Python (PDPurge)'
export PDPURGE_ROOT="$PWD"
export PDPURGE_DATA_ROOT="$HOME/Work/PDPurge_demo_data_folder"
mkdir -p "$PDPURGE_DATA_ROOT/input"
cp synthetic/crm_export/crm_export_2026-01.csv "$PDPURGE_DATA_ROOT/input/"
jupyter lab
```

Выбрать ядро Python (PDPurge). В 00 проверить путь CSV, маппинг и `sample_n` (20 для smoke-test; None для всего файла). Запускать 00 → 01 → 02 → 03, проверяя выходы каждого шага. В 02 убедиться, что передаются только passed; автоматический контроль не доказывает отсутствие ПДн. Блокнот 03 создаёт `processed/<local_run>/cleaned.csv`. Для небольшого демо можно загрузить этот CSV прямо в CSV-форму V2.6; для загрузки партиями использовать 05 и опубликованный Ticket Upload, затем форму выбора партии V2.6. Проверить batch_meta и не пересылать куски вслепую: счётчики загрузки не идемпотентны.

BERTopic отдельно:

```bash
python -m pip install -r requirements-bertopic.txt
python -m pip check
```

Перезапустить ядро. Проверить импорты numpy, pandas, scipy, sklearn, bertopic. 04 читает `cleaned.csv`, параметры 10/10. Выполнить до сохранения результатов, включая превью. При первом запуске скачивается multilingual MiniLM. `Error displaying widget` не означает падение, если итоговая статистика выведена. При ошибке загрузки проверить интернет и filelock, не обновлять все пакеты подряд. Модель сохранена без embedding model; при загрузке нужно передать исходную модель эмбеддингов. Для review открыть тестовый вебхук n8n, в последней ячейке выставить SEND_REVIEW=True, LIMIT=5, затем 44. Только ключевые слова и размеры; CSV не меняет taxonomy. После теста вернуть SEND_REVIEW=False.

## 6. ClickHouse / DataLens

Создать Managed ClickHouse, базу `pdpurge_analytics` с Replicated engine, применить `sql/clickhouse/create_ticket_analytics.sql`. Создать отдельные ETL credentials (SELECT/INSERT нужной таблицы) и BI credentials (SELECT, readonly=2, DDL запрещён). Проверить права реально, не использовать администратора. Разрешить внешний TCP 8443 только с публичного IP VPS. В DataLens подключаться внутри организации.

Если n8n не доверяет CA, получить официальный корневой сертификат Yandex Cloud, подключить его к n8n как постоянный read-only mount и настроить `NODE_EXTRA_CA_CERTS` (пересоздание контейнера только после резервной копии, с теми же томами). На старом стенде сертификат был скопирован в контейнер; это не сохраняется при его пересоздании. Не отключать TLS verification.

Сначала загрузить небольшой новый прогон и проверить ETL/число уникальных ID. Повторная выгрузка должна пропускать уже существующие ID; параллельные вставки и обновление ранее загруженных строк не поддерживаются. Для восстановления аналитики использовать PostgreSQL → ETL или независимый CSV. Импортировать `bi/datalens/support_intelligence.template.json` в DataLens, перенастроить connection на свой кластер и BI-пользователя; повторить проверку графиков, фильтров. Шаблон с заменёнными реквизитами повторно не импортировался. Публиковать только синтетическую витрину, запретить экспорт и проверить ссылку инкогнито.

## 7. Бэкап (на работающем VPS)

На сервере:

```bash
umask 077
mkdir -p /root/backups
chmod 700 /root/backups
stamp=$(date +%Y%m%d-%H%M%S)
docker exec docker-postgres-1 pg_dump -U n8n_user -d n8n-ticketanalytics -Fc > /root/backups/pdpurge-$stamp.dump && docker exec -i docker-postgres-1 pg_restore -l < /root/backups/pdpurge-$stamp.dump >/dev/null
ls -lh /root/backups/
```

Конфигурация: сохранить `.env`, compose, конфигурацию `/home/node/.n8n/config` и источник `N8N_ENCRYPTION_KEY` (если задан через env), отдельно — постоянный том n8n при согласованной остановке и сертификаты. Секреты не выводить в чат. Скачивать SCP из локального терминала; архивы хранить с ограниченными правами, желательно зашифрованными. Уже скачанные файлы: `~/PDPurge_backups/pdpurge_backup.dump` и `pdpurge_config.tar.gz`. Не добавлять их в Git. При восстановлении сначала новый изолированный PostgreSQL, pg_restore и проверка таблиц; n8n запускать с прежним ключом шифрования и совместимой версией. Не восстанавливать поверх работающей БД без проверки. Полный том и восстановление пока не испытаны.

## 8. Если нужно вспомнить всё за 30 секунд

Локальный Python 00–03 → безопасный тестовый CSV → n8n → PostgreSQL → DeepSeek + fuzzy → ClickHouse → DataLens. От PostgreSQL отдельно CSV и Markdown. От 03 отдельно BERTopic → n8n → review CSV. Для ежедневного запуска — раздел 1. Для аварии — раздел 2. Для Git — `docs/GIT_RELEASE.md`.
