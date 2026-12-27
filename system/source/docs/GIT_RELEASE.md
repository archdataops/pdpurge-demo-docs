# Публикация PDPurge — 05.12.2026

Комплект обновления не является полным репозиторием. Он накладывается на существующий `pdpurge-demo` и сохраняет ядро `pdpurge_core`, исходные синтетические данные, tests и `sql/setup_batch.sql`. Не удалять исходный проект. Новые шаблоны не заменяют конфигурацию действующего VPS. GitHub не заменяет резервную копию БД.

## 1. Скачать архив PDPurge_release_overlay.zip в Downloads

На **локальном ПК**, не на сервере:

```bash
cd ~/Work/git-projects/pdpurge-demo
git status --short
git remote -v
```

Если есть незакоммиченные изменения, остановиться и сохранить их отдельно; не применять `reset --hard`, не делать автоматический stash. Проверить, что origin — нужный репозиторий. Если нет origin — добавить свой URL вручную, не угадывать его.

## 2. Создать ветку и наложить обновление

Когда рабочее дерево чистое:

```bash
git switch -c release/support-intelligence-mvp
```

Распаковать архив в отдельную временную папку, посмотреть список файлов, сохранить прежние версии изменяемых файлов снаружи репы. Команды ниже предполагают, что архив находится в `~/Downloads` и распаковывается в папку `PDPurge_release_overlay`:

```bash
stage=$(mktemp -d)
unzip -q ~/Downloads/PDPurge_release_overlay.zip -d "$stage"
cp -a "$stage/PDPurge_release_overlay/." .
printf '\n' >> .gitignore
cat docs/gitignore-additions.txt >> .gitignore
git status --short
```

Добавить в начало существующего README ссылку на `docs/QUICKSTART.md` и `docs/MVP_STATUS.md` (или заменить README лишь после проверки его актуального содержимого). Старые README и docs/DEPLOYMENT.md остаются как исторические; для нового стенда приоритет у QUICKSTART. Обновлённые notebooks содержат очищенные выводы и безопасный выключенный по умолчанию review webhook.

## 3. Проверить и закоммитить только комплект

```bash
git add -- .gitignore README.md docs/QUICKSTART.md docs/GIT_RELEASE.md docs/MVP_STATUS.md docs/gitignore-additions.txt docs/diagrams/support-intelligence.puml docs/examples n8n/pdpurge_Ticket_Upload.json n8n/pdpurge_Ticket_Classification_V2.6.json n8n/pdpurge_ClickHouse_Recovery_ETL_V1.json n8n/pdpurge_CSV_Export_V1.json n8n/pdpurge_Knowledge_Drafts_V1.json n8n/pdpurge_Taxonomy_Enrichment_Dry_Run_V1.1.json notebooks sql/00_schema.sql sql/clickhouse docker/docker-compose.demo.yml bi/datalens requirements-demo.txt requirements-bertopic.txt synthetic/results
git diff --cached --stat
git diff --cached --name-only
```

Перед commit просмотреть `git diff --cached`. Не публиковать `.env`, пароли, приватные ключи, дампы, audit/originals, реальные обращения или историю их обработки. В экспортированных JSON проверены очевидные привязки и реквизиты; проверка не гарантирует отсутствие секретов в старых tracked-файлах и истории Git. При необходимости сначала проверить их локальным secret scanner. Не пересылать результаты со значениями секретов в чат. Не использовать `git add .` вслепую.

```bash
git commit -m "Release Support Intelligence MVP: ETL, CSV, knowledge drafts and topic review"
git push -u origin release/support-intelligence-mvp
```

На GitHub открыть Pull Request в основную ветку. Проверить файлы, затем Merge. Не force-push. Тег релиза — только после merge, опционально.

## 4. Что не готово

Чистое развёртывание, восстановление из дампа, новые вставки в V2.6, повторный импорт очищенных шаблонов и независимая оценка качества требуют тестов. GUI и автоматическое пополнение taxonomy вне MVP. В архиве нет свежего экспорта живого DataLens и фактической compose-конфигурации VPS: приложены переносимые шаблоны. Не выдавать это за production-ready.
