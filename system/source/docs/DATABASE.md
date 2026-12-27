# Описание базы данных проекта pdpurge

База: `n8n-ticketanalytics`, схема `public`, PostgreSQL.

База содержит 6 таблиц, разбитых на три функциональные группы:

- Классификация тикетов: `tickets`, `ticket_classifications`
- Справочник тем: `taxonomy`
- Кластеризация (BERTopic) и обогащение: `bertopic_runs`, `topics`,
  `topic_mappings`

---

## Схема связей

```
tickets ──< ticket_classifications
                                       
taxonomy ──< topic_mappings >── topics ──< bertopic_runs
   │
   └── (логически используется воркфлоу классификации)

bertopic_runs ──< topics ──< topic_mappings
taxonomy ──< topic_mappings
```

Связи через внешние ключи:
- `ticket_classifications.ticket_id` -> `tickets.ticket_id` (CASCADE)
- `topics.run_id` -> `bertopic_runs.run_id` (CASCADE)
- `topic_mappings.(run_id, topic_id)` -> `topics` (CASCADE)
- `topic_mappings.taxonomy_id` -> `taxonomy.taxonomy_id` (SET NULL)

---

## Таблица tickets

Обращения клиентов. Один тикет — одна строка.

| Колонка | Тип | Описание |
|---------|-----|----------|
| run_id | text | Идентификатор прогона загрузки |
| ticket_id | text | Идентификатор тикета. UNIQUE |
| description | text | Описание обращения |
| transcription | text | Транскрипция звонка |
| created_at | text | Дата создания тикета |
| updated_at | text | Дата обновления тикета |
| uploaded_at | timestamptz | Когда строка загружена в БД (DEFAULT NOW) |

Ограничения:
- UNIQUE (ticket_id) — constraint `tickets_ticket_id_unique`.
  Нужен для upsert: повторная загрузка того же тикета обновляет строку.

---

## Таблица ticket_classifications

Результаты классификации тикетов. Один тикет может быть
классифицирован многократно — разными прогонами (run_id).

| Колонка | Тип | Описание |
|---------|-----|----------|
| classification_id | bigserial | Первичный ключ |
| run_id | text | Идентификатор прогона классификации |
| ticket_id | text | Ссылка на тикет |
| created_at | timestamptz | Когда создана запись |
| updated_at | timestamptz | Когда обновлена |
| product | text | Итоговый продукт (или «Не классифицировано») |
| section | text | Итоговый раздел |
| problem | text | Итоговая проблема |
| taxonomy_confidence | real | Итоговая уверенность 0..1 |
| reasoning | text | Объяснение от LLM |
| llm_product_raw | text | Что LLM выдала до fuzzy-матчинга |
| match_score | real | Скор fuzzy-матчера 0..1 |
| match_top1_product | text | Кандидат 1 — продукт |
| match_top1_section | text | Кандидат 1 — раздел |
| match_top1_problem | text | Кандидат 1 — проблема |
| match_top2_product | text | Кандидат 2 — продукт |
| match_top2_section | text | Кандидат 2 — раздел |
| match_top2_problem | text | Кандидат 2 — проблема |
| match_top3_product | text | Кандидат 3 — продукт |
| match_top3_section | text | Кандидат 3 — раздел |
| match_top3_problem | text | Кандидат 3 — проблема |
| llm_parse_ok | boolean | Успешно ли распарсился JSON от LLM |
| taxonomy_rows_count | integer | Размер справочника на момент классификации |

Ограничения:
- PRIMARY KEY (classification_id)
- UNIQUE (ticket_id, run_id) — constraint `ticket_classifications_unique`.
  Один тикет в одном прогоне = одна строка (идемпотентность upsert).
- FOREIGN KEY (ticket_id) -> tickets(ticket_id) ON DELETE CASCADE
  — constraint `fk_classifications_ticket_id`.

Индексы:
- idx_ticket_classifications_run_id (run_id)
- idx_ticket_classifications_product (product)

---

## Таблица taxonomy

Справочник тем. Трёхуровневый: Продукт -> Раздел -> Проблема.
Одна строка — одна ветка справочника.

| Колонка | Тип | Описание |
|---------|-----|----------|
| taxonomy_id | bigserial | Первичный ключ |
| product | text | Продукт |
| section | text | Раздел |
| problem | text | Проблема |
| source | text | Происхождение ветки (см. ниже) |
| created_at | timestamptz | Когда создана |
| updated_at | timestamptz | Когда обновлена |

source — CHECK на значения:
- seed — заложено при первичном наполнении
- manual — добавлено вручную
- llm_function — новая проблема, созданная обогащением
- llm_branch — новый продукт/раздел, созданный обогащением

Ограничения:
- PRIMARY KEY (taxonomy_id)
- UNIQUE (product, section, problem) — одна тройка = одна ветка

В демо-конфигурации: 46 строк, 8 продуктов (загружаются из `taxonomy/taxonomy.json`).

---

## Таблица bertopic_runs

Прогоны кластеризации BERTopic. Один запуск блокнота 04 — одна строка.

| Колонка | Тип | Описание |
|---------|-----|----------|
| run_id | text | Идентификатор прогона. Первичный ключ |
| created_at | timestamptz | Когда выполнен прогон |
| n_tickets | integer | Сколько тикетов подано на вход |
| n_topics | integer | Сколько топиков получилось (без outliers) |
| n_outliers | integer | Сколько документов в outliers (топик -1) |
| note | text | Произвольная метка прогона |

Ограничения:
- PRIMARY KEY (run_id)

---

## Таблица topics

Топики конкретного прогона BERTopic. Колонки повторяют файл
topics_raw.csv из блокнота 04.

| Колонка | Тип | Описание |
|---------|-----|----------|
| run_id | text | Ссылка на прогон BERTopic |
| topic_id | integer | Номер топика в прогоне |
| size | integer | Сколько тикетов в топике |
| keywords | text | Ключевые слова топика |
| representative_ticket_ids | text | ID характерных тикетов |
| representative_texts | text | Тексты характерных тикетов |

Ограничения:
- PRIMARY KEY (run_id, topic_id)
- FOREIGN KEY (run_id) -> bertopic_runs(run_id) ON DELETE CASCADE
  — constraint `fk_topics_run`.

---

## Таблица topic_mappings

Результат LLM-обогащения справочника. Для каждого топика LLM решает,
к какой ветке taxonomy его отнести. Пишется воркфлоу обогащения.

| Колонка | Тип | Описание |
|---------|-----|----------|
| run_id | text | Ссылка на прогон BERTopic |
| topic_id | integer | Ссылка на топик |
| taxonomy_id | bigint | Ссылка на ветку taxonomy. NULL для unclear/failed |
| category | text | Категория решения LLM (см. ниже) |
| confidence | real | Уверенность 0..1 |
| reasoning | text | Объяснение от LLM |
| raw_response | text | Сырой ответ LLM (для отладки) |
| llm_model | text | Модель LLM (например deepseek-chat) |
| mapped_at | timestamptz | Когда выполнен маппинг |

category — CHECK на значения:
- exact_match — топик соответствует существующей ветке
- new_function — нужна новая Проблема (создаётся в taxonomy)
- new_branch — нужен новый Продукт/Раздел
- unclear — LLM не смогла классифицировать
- mapping_failed — техническая ошибка вызова LLM

confidence — CHECK (0.0 <= confidence <= 1.0).

Ограничения:
- PRIMARY KEY (run_id, topic_id)
- FOREIGN KEY (run_id, topic_id) -> topics ON DELETE CASCADE
  — constraint `fk_mappings_topic`.
- FOREIGN KEY (taxonomy_id) -> taxonomy(taxonomy_id) ON DELETE SET NULL
  — constraint `fk_mappings_taxonomy`.

Индексы:
- idx_topic_mappings_category (category)

---

## Важные замечания по эксплуатации

**Каскадные удаления.** TRUNCATE или DELETE на `taxonomy` затрагивает
`topic_mappings` через внешний ключ. При очистке справочника нужен
`TRUNCATE TABLE taxonomy ... CASCADE` либо предварительная чистка
`topic_mappings`.

**Upsert по ключам.** Запись в `tickets` идёт upsert-ом по `ticket_id`,
в `ticket_classifications` — по паре `(ticket_id, run_id)`. Повторный
прогон не создаёт дубли, а обновляет строки.

**run_id.** Сквозной идентификатор прогона. У классификации,
загрузки тикетов и BERTopic — свои независимые run_id.
