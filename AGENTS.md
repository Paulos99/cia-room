# Агенты в репозитории сайта ЦИА Помещения

Сайт https://paulos99.github.io/cia-room/ . Код продукта в этом репозитории. Страницы, тексты и картинки лежат в корне и публикуются GitHub Pages с ветки `main`. Сборщика и CI нет.

Общие правила команды: репозиторий `Paulos99/grokbot-handover`, файл `AGENTS.md`. В этом проекте те же принципы записаны в `.specify/memory/constitution.md`.

## Перед задачей

1. Прочитать `graphify-out/GRAPH_REPORT.md`.
2. Прочитать `specs/000-current-state/spec.md` и спеку той правки, которую берёте.
3. Для вопроса по коду смотреть граф: `graphify query`, `graphify path`, `graphify explain` (правило `.cursor/rules/graphify.mdc`).

## Новая работа

Только так, по шагам, каждый шаг смотреть перед следующим:

`/speckit-specify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`

`specs/000-current-state/tasks.md` реестр долгов, не очередь на implement. Наложение героя на среднем десктопе, устаревшие адреса в `llms.txt`, демо-форма и пустая Метрика без отдельной спеки не чинить.

## После крупных правок кода

Пересобрать граф из корня:

```bash
graphify update .
```

Полная пересборка кода без ключа LLM:

```bash
graphify extract . --code-only
```

Семантика markdown и картинок в этой среде не строилась: нет ключа LLM. Не подставлять ключ в репозиторий. Кэш `graphify-out/cache/` и файл `.graphify_root` с путём машины в git не класть.

## Страницы и выкладка

Правка попадает на сайт только после слияния в `main`. Запрос на слияние описывает конкретное изменение. Сливать после явного «да» владельца.

Не добавлять `.nojekyll`, пока отдельно не решено, что файлы на `_` тоже должны открываться. Служебные каталоги `specs/`, `graphify-out/` и файл `AGENTS.md` перечислены в `exclude` у `_config.yml`, чтобы Jekyll не собрал из них страницы и не оборвал выкладку.

Если меняется CSS или JS, который подключён с `?v=`, поднять параметр. Проверять светлую и тёмную тему и узкую ширину. У героя оставлять один кадр при `prefers-reduced-motion: reduce`.

Секреты не коммитить. В коде только имена полей (`webhookUrl`, `webhookHeaders`, `API_KEY`, `yandexMetrikaId`). Значения ключей в Lockbox.

## Граф и Spec Kit

- Конституция: `.specify/memory/constitution.md`
- Скиллы Spec Kit: `.cursor/skills/speckit-*/SKILL.md`
- Скилл Graphify: `.cursor/skills/graphify/SKILL.md` (официальный файл из пакета `graphifyy`, рядом `references/`)
