# pdpurge-demo — развёртывание на Linux (и передача другому ассистенту)

> Вставь этот файл в новый чат первым сообщением: «Это мой проект pdpurge-demo, помоги развернуть по этому мануалу».
> Состояние на **09.11.2026** (дыры 1–5 закрыты в тот же день). Составлено по README, docs/DEPLOYMENT.md, docs/DEPLOY_PLAN.md, docs/BATCH_LOADING.md,
> notes/after_installation_check.md, docker/*, .gitignore, TODO.md, sql/setup_batch.sql. Секретов здесь нет.

---

## 0. Что это за проект

**pdpurge** — ML-конвейер обработки обращений техподдержки:
1. **обезличивает** персональные данные (152-ФЗ) локально: 27 детекторов (регулярки с контрольными суммами — ИНН, СНИЛС,
   карты по Луну и т.д., pymorphy3, Natasha NER), recall 1.0 на размеченной выборке; проверка утечек на синтетике — 0 из 995;
2. **кластеризует** обращения по темам (BERTopic) и пополняет справочник;
3. **классифицирует** каждый тикет через LLM (DeepSeek) по справочнику «продукт → раздел → проблема» + намерение;
   схема «LLM + нечёткий матчинг» подняла уверенность с 0,05–0,07 до 0,55–0,83.

**Это демо-версия:** вымышленная компания «Телетрон» (облачная телефония), справочник и все данные **синтетические**
(генератор: 10 месячных выгрузок × 1000 обращений + эталонная разметка). Код и данные бывшего работодателя не используются.
Репозиторий: `github.com/archdataops/pdpurge-demo` (**приватный**), локально `~/Work/git-projects/pdpurge-demo`.
Модуль `pdpurge_core` 0.9.3, тесты 166/166.

### Две зоны
```
ЛОКАЛЬНО (Jupyter, комп)                                   СЕРВЕРНАЯ ЧАСТЬ (n8n + PostgreSQL)
00_csvreader → input/<run_id>/source.csv                   pdpurge_Ticket_Upload        ← куски CSV → tickets (batch_id)
01_obfuscate → intermediate/<run_id>/   (сырые ПДн!)        pdpurge_Ticket_Classification ← партия → DeepSeek → ticket_classifications
02_verify_and_finalize → output/<run_id>/passed.csv         pdpurge_Taxonomy_Enrichment  ← топики BERTopic → taxonomy
03_clean_for_pipeline → processed/<run_id>/cleaned.csv
04_bertopic ──вебхук──────────────────────────────────────► обогащение справочника
05_classify_sender ──куски по 1000──────────────────────────► загрузчик → затем классификация по batch_id
```
Блокноты к БД напрямую не ходят — только через вебхуки n8n (`N8N_BASE_URL`, по умолчанию `http://localhost:5678`).

---

## 1. Правила (обязательно)

- **Только синтетические данные.** Реальные обращения/ПДн в этот проект не загружать.
- Блокноты 01–02 (обезличивание сырых текстов) — **только локально**, не на сервере.
- Секреты (`.env`, пароль БД, ключ DeepSeek, `N8N_ENCRYPTION_KEY`) — не в git и не в чат. Хранить в менеджере паролей.
- n8n — только на `127.0.0.1:5678`; доступ с другой машины — SSH-туннель.
- Коммиты — личная почта `noo199167@gmail.com`; репозиторий приватный (вопрос прав на код открыт — см. п. 6).
- Публичное демо **без свободного ввода текста** — иначе становлюсь оператором ПД (уведомление РКН и т.д.).
- Пользователь — на Linux (Ubuntu 24.04), AuDHD: команды давать пошагово, одной копируемой командой, указывать где выполнять.

---

## 2. Где разворачивать (решение на 09.11.2026)

Документация написана под Windows (`D:\…`, cmd) и сервер Beget `45.141.76.38` — **оба неактуальны**:
комп теперь на Linux, Beget потерян (авария 02.11.2026).

**Рекомендуемый вариант для демо/портфолио — всё на домашнем компе:** блокноты в conda-окружении + n8n и Postgres
в Docker Desktop (`docker/docker-compose.yml`). Бесплатно, данные синтетические, 152-ФЗ-вопросов нет.

Сервер Timeweb (`ssh hhserver`, 1 vCPU / 1 ГБ) занят сборщиком вакансий `hh-collector` — **n8n + второй Postgres туда
не влезут**. Если понадобится сервер: апгрейд до 2–4 ГБ в панели Timeweb (дороже), не гонять классификацию 06:17–10:00 МСК
(работают сборщики), бэкап по образцу `hh-collector/scripts/backup.sh`, описать в `hh-collector/docs/ARCHITECTURE.md`.

---

## 3. Известные дыры — статус

| # | Проблема | Статус |
|---|---|---|
| 1 | В `sql/` не было DDL основных таблиц — Postgres в Docker падал на `ALTER TABLE tickets` | ✅ 09.11: `sql/00_schema.sql` (6 таблиц по `docs/DATABASE.md`, идемпотентно, проверено на Postgres 16) |
| 2 | Справочник `taxonomy.json` не загружался в таблицу `taxonomy` | ✅ `tools/build_taxonomy_seed.py` → `sql/01_taxonomy_seed.sql` (ON CONFLICT DO NOTHING) |
| 3 | `test_input.csv` был в `.gitignore`, тесты без него не шли | ✅ `tests/test_input.csv` + исключение в `.gitignore` (если владелец подтвердил, что файл синтетический) |
| 4 | Не было `N8N_ENCRYPTION_KEY` | ✅ в `docker/.env.example` и compose; Postgres доступен DBeaver на `127.0.0.1:5434` |
| 5 | Документация только под Windows/Beget, дубли, устаревшие версии и имена | ✅ `docs/DEPLOY_LINUX.md` (этот мануал), `notes/deployment.md` → ссылка, версии 0.9.3, имя воркфлоу V2.5 |
| 6 | `n8n/pdpurge_Ticket_Classification_V2_cloud_export.json` — облачный экспорт | ✅ 09.11: автопроверка не нашла `instanceId`, ID креденшелов и внешних адресов |
| 7 | Markdown-ячейки блокнотов 00–05 и PNG-диаграммы 02, 05, 06 не проверены на упоминания реальной компании | ⚠ пролистать до любой публикации |
| 8 | Авторы и почты в истории git | ✅ 09.11: в истории один автор, личная почта |
| 9 | Python 3.13 нужен, в Ubuntu 24.04 — 3.12 | conda-окружение (п. 4.1) |

## 4. Развёртывание на компе (Linux), шаг за шагом

### 4.1. Код и окружение (Python 3.13 через conda)
```bash
cd ~/Work/git-projects/pdpurge-demo && git pull
conda create -y -n pdpurge python=3.13
conda activate pdpurge
pip install --upgrade pip && pip install -r requirements.txt ipykernel     # ~3–4 ГБ (PyTorch), 10–30 мин
python -m ipykernel install --user --name=pdpurge --display-name "pdpurge"
python -c "import pdpurge_core; print('OK', pdpurge_core.__version__)"    # ожидается 0.9.3
```
`setuptools<81` обязателен (Natasha). Путь проекта блокноты находят сами (папка выше `notebooks/`) или из `PDPURGE_ROOT`.

### 4.2. Тесты
```bash
mkdir -p input && cp tests/test_input.csv input/
for t in tests/test_step1.py tests/test_step3_checksums.py tests/test_step4_natasha.py \
         tests/test_step5_6_7.py tests/test_step9_cleaner.py tests/test_step12_names.py; do python "$t" || break; done
```
Ожидается 166/166 (test_step1 — «OK: все 25 проверок пройдены»).

### 4.3. Синтетические данные
```bash
python tools/synth/generate.py      # synthetic/crm_export/crm_export_2026-01..10.csv (cp1251, ;) + synthetic/labels/*.csv
python tools/synth/leak_check.py    # проверка утечек ПДн после обезличивания
```
В данных заложены события: обрывы связи в марте, сбой вебхуков в мае, транскрибация в июле, рост голосовых роботов к осени,
всплеск биллинга в начале месяцев (`synthetic/README.md`).

### 4.4. n8n + Postgres в Docker
```bash
cp docker/.env.example .env          # в корень проекта; заполнить PG_PASSWORD и N8N_ENCRYPTION_KEY
#   N8N_ENCRYPTION_KEY: openssl rand -hex 24   → сохранить в менеджер паролей (без него n8n не расшифрует креденшелы)
cd docker && docker compose --env-file ../.env up -d && docker compose ps && cd ..
```
При **первом** старте (пустой том `pgdata`) Postgres сам выполнит `sql/` по алфавиту: `00_schema.sql` → `01_taxonomy_seed.sql`
→ `setup_batch.sql`. Если том уже был — вручную:
`for f in sql/00_schema.sql sql/01_taxonomy_seed.sql sql/setup_batch.sql; do docker compose -f docker/docker-compose.yml exec -T postgres psql -U <PG_USER> -d n8n-ticketanalytics -f - < $f; done`.
Справочник поменял → `python tools/build_taxonomy_seed.py` и снова `01_taxonomy_seed.sql`.

n8n: http://localhost:5678 (при первом входе — создать владельца). DBeaver: `127.0.0.1:5434`, база `n8n-ticketanalytics`,
пользователь/пароль из `.env` (5433 занят `hh-local`).

### 4.5. Воркфлоу n8n
1. Import из `n8n/`: `pdpurge_Ticket_Upload.json`, `pdpurge_Ticket_Classification.json` (V2.5, два входа),
   `pdpurge_Taxonomy_Enrichment.json`.
2. Создать креденшелы: **Postgres** (host `postgres`, база `n8n-ticketanalytics`, user/пароль из `.env`) и **DeepSeek**
   (Header Auth, ключ — с platform.deepseek.com, в чат не присылать).
3. Переназначить креденшелы во **всех** Postgres- и HTTP-узлах (импорт сбрасывает привязку).
4. `batchSize` узла `Loop Tickets` = **8**.
5. Активировать загрузчик и обогащение (Active) — их вебхуки должны принимать запросы.
6. Проверить справочник: `select count(*) from taxonomy;` — 46 веток в демо.

### 4.6. Прогон конвейера
```bash
conda activate pdpurge && export N8N_BASE_URL=http://localhost:5678 && jupyter notebook
```
Kernel → `pdpurge`. Блокноты по порядку 00 → 05 (00 по умолчанию читает январскую выгрузку).
Классификация: до ~3 000 тикетов — форма «загрузить CSV»; больше — блокнот 05 кусками (запомнить `batch_id`) → форма «Выбрать партию».

### 4.7. Проверка
```sql
SELECT batch_id, rows_total, chunks_received, chunks_total, status FROM batch_meta ORDER BY created_at DESC;   -- ready / classified
SELECT COUNT(*) FROM ticket_classifications WHERE created_at > NOW() - INTERVAL '1 hour';
```
Смоук: 5 строк из `cleaned.csv` через форму → в `ticket_classifications` +5, в Executions нет красных узлов.

---

## 5. Что дальше (цели проекта)

**Кейс для портфолио (TODO §3):** прогнать 10 синтетических выгрузок; точность классификации по `synthetic/labels`
(продукт / раздел / намерение) и доля «Не классифицировано»; нашёл ли BERTopic заложенные события; графики → README;
текст «задача → архитектура → метрики → выводы».

**Конечные артефакты (TODO §0):** BI-дашборд (Metabase или Superset; витрина `mart_ticket_topics`: месяц × продукт × раздел ×
проблема × намерение), ежемесячные .md-отчёты (SQL → Jinja2, LLM только формулирует выводы по готовым цифрам),
черновики статей базы знаний (проверяет человек).

**Публичное демо (docs/DEPLOY_PLAN.md)** — отдельная задача, кода пока нет: библиотека `anonymize(text) -> (masked_text, entities)`,
метрики recall/precision/F1 по сущностям в CI, FastAPI (`POST /anonymize`, `GET /health`) + Streamlit **без свободного ввода**
(выбор из 5–10 синтетических примеров), Docker + Caddy (HTTPS), лимиты, без логирования текстов. Хостинг — VPS 2 ГБ
(не Beget) или Hugging Face Spaces. Потом — статья на Хабре «Обезличивание ПДн в русских текстах перед отправкой в LLM».

## 6. Открытые вопросы владельца

- Права на код: только приватный репозиторий + показ на собеседовании, или спросить разрешение у бывшего работодателя.
- Сервер для n8n: оставаться на компе или платить за апгрейд Timeweb.
- Чистая история git перед любым показом/публикацией.
