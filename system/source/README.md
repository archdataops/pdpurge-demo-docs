# pdpurge

ML-pipeline классификации обращений техподдержки с обезличиванием
персональных данных по 152-ФЗ.

Решение делает три вещи: обезличивает ПДн в текстах обращений и
транскриптах, кластеризует обращения по темам (BERTopic) и
классифицирует каждый тикет по трёхуровневому справочнику
(продукт → раздел → проблема) через LLM.

> **Демо-версия.** Репозиторий настроен на вымышленную компанию «Телетрон»
> (облачная телефония): справочник, названия продуктов и все данные —
> синтетические. Реальных персональных данных и данных заказчиков здесь нет.
> Под свою компанию решение настраивается в одном файле —
> `pdpurge_core/branding.py` (+ свой `taxonomy/taxonomy.json`).

## Быстрый старт на демо-данных

```bash
pip install -r requirements.txt
python tools/synth/generate.py          # 10 месячных выгрузок × 1000 обращений
```

Появятся `synthetic/crm_export/crm_export_2026-01.csv` … `-10.csv`
(формат выгрузки CRM: cp1251, `;`) и `synthetic/labels/*.csv` — правильные
ответы по каждому обращению (продукт, раздел, проблема, намерение, какие ПДн
внедрены). Дальше блокноты по порядку, начиная с `00_csvreader` — он по
умолчанию читает январскую выгрузку.

В данные заложена динамика для анализа: инцидент с обрывами связи в марте,
сбой вебхуков в мае, проблемы транскрибации в июле, рост голосовых роботов к
осени, всплеск биллинговых вопросов в начале каждого месяца. Подробнее —
`synthetic/README.md`.

## Структура репозитория

```
pdpurge/
├── notebooks/        Jupyter-блокноты локальной зоны (00–05)
├── pdpurge_core/     общий Python-модуль (детекторы, маскинг, io, nlp, topics)
├── n8n/              воркфлоу n8n (загрузчик, классификация, обогащение)
├── sql/              скрипты подготовки БД
├── taxonomy/         исходный справочник тем
├── tests/            приёмочные тесты модуля
├── tools/            утилиты: аудит остаточных ПДн, генератор демо-данных (synth/)
├── docs/             документация и диаграммы
├── requirements.txt
└── .gitignore
```

## Блокноты (порядок запуска)

```
00_csvreader          чтение CRM-выгрузки   → input/<run_id>/source.csv
01_obfuscate          обезличивание 152-ФЗ  → intermediate/<run_id>/
02_verify_and_finalize проверка маскинга    → output/<run_id>/passed.csv
03_clean_for_pipeline очистка для NLP       → processed/<run_id>/cleaned.csv
04_bertopic           кластеризация тем     → топики + вебхук в n8n
05_classify_sender    порционная отправка   → загрузка в БД через n8n
```

## n8n-воркфлоу

- `pdpurge_Ticket_Upload.json` — приём кусков CSV, запись в таблицу `tickets`
- `pdpurge_Ticket_Classification.json` — классификация партии через DeepSeek
- `pdpurge_Taxonomy_Enrichment.json` — обогащение справочника топиками BERTopic

## Установка

Требуется Python 3.13.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

Блокнот 04 при первом запуске скачивает модель sentence-transformer
(~400 МБ) — нужен интернет один раз.

## Подготовка БД

Перед первым запуском порционной загрузки выполнить в БД:

```bash
psql ... -f sql/00_schema.sql        # таблицы
psql ... -f sql/01_taxonomy_seed.sql # справочник (собирается: python tools/build_taxonomy_seed.py)
psql ... -f sql/setup_batch.sql      # порционная загрузка
# в Docker выполняются сами при первом старте Postgres
```

(или выполнить скрипт в DBeaver)


## Развёртывание

Полная инструкция по установке с нуля (в т.ч. для нового сопровождающего) —
в `docs/DEPLOYMENT.md` (Windows) и `docs/DEPLOY_LINUX.md` (Linux, локальный Docker). Кратко:

- **Локально (блокноты):** Python 3.13 → venv → `pip install -r requirements.txt`
- **Сервер (n8n + БД):** импорт воркфлоу из `n8n/` + `sql/setup_batch.sql`
- **Контейнеризация (опционально):** заготовки в `docker/` (Dockerfile + compose)

При передаче проекта — см. чек-лист в конце `docs/DEPLOYMENT.md`.

## Документация

- `docs/SOLUTION.md` — полное описание архитектуры и работы
- `docs/DATABASE.md` — схема базы данных
- `docs/BATCH_LOADING.md` — порционная загрузка и классификация
- `docs/ROADMAP.md` — план развития
- `docs/diagrams/` — диаграммы (PlantUML + PNG)

## Важно про данные и безопасность

- Папки с данными (`input/`, `intermediate/`, `output/`, `processed/`)
  исключены из git через `.gitignore` — они содержат ПДн.
- Креды БД и API хранятся в credential store n8n, не в коде.
- Блокноты не подключаются к БД напрямую — только через вебхуки n8n.
- Путь проекта в блокнотах определяется автоматически (папка выше
  `notebooks/`) или переменной окружения `PDPURGE_ROOT`; адрес n8n —
  переменной `N8N_BASE_URL` (по умолчанию `http://localhost:5678`).

## Тесты

```bash
mkdir -p input && cp tests/test_input.csv input/      # тестам 1 и 5–7 нужна папка input/
python tests/test_step1.py
python tests/test_step3_checksums.py
python tests/test_step4_natasha.py
python tests/test_step5_6_7.py
python tests/test_step9_cleaner.py
python tests/test_step12_names.py
```

Все 166 проверок проходят (Python 3.13, `setuptools<81` нужен Natasha).

## Версия модуля

`pdpurge_core` — 0.9.3
