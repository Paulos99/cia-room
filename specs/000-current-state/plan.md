# Как сайт устроен сейчас

Дата сверки: 2026-11-29. Это карта файлов, не план новой фичи.

## Публикация

GitHub Pages, репозиторий `Paulos99/cia-room`, ветка `main`, каталог `/` (корень). API Pages: `build_type: legacy`, последняя успешная сборка на коммите `4d9f475` (9 октября 2026), ошибки в истории последних сборок нет.

Файла `.nojekyll` нет. Jekyll обрабатывает репозиторий.

Что из этого следует, проверено запросами к живому сайту:

- HTML, CSS, JS, картинки и JSON без фронтматтера копируются как есть. `README.md` отдаётся как `text/markdown`, `README.html` нет.
- Файл, имя которого начинается с `_`, на сайт не попадает. `литература/_names.txt` отвечает 404.
- Каталоги с точкой (`.git` и будущие `.specify`, `.cursor`) Jekyll не публикует.

`_config.yml` в корне задаёт `exclude`. В Jekyll 3.9 массив `exclude` из конфига заменяет список по умолчанию, а не дополняет его. Поэтому в файле повторены исключения Jekyll (`Gemfile`, `node_modules`, `vendor/bundle/` и соседние) и `CNAME` из настроек GitHub Pages, плюс служебные пути этого репозитория: `specs`, `graphify-out`, `AGENTS.md`.

Страницы сайта в `exclude` не входят. `.nojekyll` не добавляем: с ним Pages перестал бы прятать файлы на `_`, и выкладка разошлась бы с текущей.

`js/vendor/` это не корневой `vendor/`. Правило `vendor/bundle/` трёхмерную библиотеку не выкидывает. `three.min.js` на сайте открывается.

## Файлы, из которых состоит сайт

| Путь | Роль |
|---|---|
| `index.html` | Главная, правка руками |
| `privacy.html`, `consent.html` | Юридические страницы, правка руками |
| `about/index.html`, `blog/index.html`, `services/*/index.html` | Пять услуг, блог, «О ЦИА». Их перезаписывает `scripts/build-pages.py` |
| `css/main.css` | Вход стилей, дальше `@import` |
| `css/variables.css`, `css/theme.css` | Токены и темы |
| `css/base.css`, `css/components.css`, `css/header.css`, `css/sections.css`, `css/mobile.css`, `css/visuals.css`, `css/ambient.css`, `css/acoustic-floats.css` | Вёрстка |
| `js/config.js` | Публичный конфиг. Эталон полей: `js/config.example.js` |
| `js/main.js` | Контакты, якоря, общая инициализация |
| `js/theme.js` | Светлая и тёмная тема |
| `js/visuals/hero-visual.js` | Сцена героя |
| `js/vendor/three.min.js` | Вендорный Three.js, без сборщика |
| `js/vendor/gsap.min.js`, `ScrollTrigger.min.js`, `lenis.min.js` | Анимации и плавный скролл |
| `js/form.js`, `js/diagnose.js`, `js/diagnose-storage.js` | Заявка и проблемомер |
| `js/object-modals.js`, `js/articles.js`, `js/site-nav.js`, `js/animations.js`, `js/smooth-scroll.js`, `js/seo.js`, `js/analytics.js`, `js/mobile-ui.js`, `js/services.js`, `js/faq.js`, `js/media-slots.js`, `js/cia-identity.js`, `js/acoustic-ambient.js` | Остальное поведение страниц |
| `js/visuals/viz-common.js`, `room-layers.js`, `object-types.js`, `report-visual.js`, `form-visual.js` | Прочие рисунки на canvas / SVG |
| `content/` | JSON источников. Объекты и города здесь архив, не маршруты |
| `templates/*.tpl` | Шаблоны сборщика. Расширение `.tpl`, чтобы не плодить HTML |
| `assets/` | Картинки, иконка, OG |
| `sitemap.xml`, `robots.txt`, `llms.txt`, `llms-full.txt` | Карта, роботы, выжимка для моделей |
| `docs/SITE_STRUCTURE.md`, `docs/LEAD_FORM_INTEGRATION.md` | Как устроены страницы и заявка |
| `server/lead-webhook/` | Пример приёмника заявок, на Pages не исполняется |

В корне ещё лежат редакционные `.txt`, PDF замера и папка `литература/` (djvu, doc). Это не страницы. Pages отдаёт их вместе с сайтом, кроме имён на `_`.

## Как связаны скрипты

Сборщика модулей нет. Страница подключает файлы тегами `<script>` по порядку. Общий объект конфигурации: глобальный `CIA_CONFIG`. Между файлами договорённости через `window`: `CIA_DIAGNOSE_STORAGE`, `CIA_SMOOTH_SCROLL`, `CIA_REVEAL_SERVICE_PANEL`, `cia:theme-change`.

Кэш: в HTML у `css/main.css` стоит `?v=site-motion-1`, у части скриптов свои значения (`scroll2`, `ten-pages-1`, `embedded-1`, `site-motion-1`, `hero-why2`, `mobile10`). Внутри `main.css` версия `hero-why-v2` есть у `base.css`, `sections.css`, `mobile.css`. У `variables.css`, `theme.css`, `ambient.css`, `components.css`, `header.css`, `visuals.css` параметра нет.

## Локальный просмотр

Из README: `python -m http.server 8080` и открыть `http://localhost:8080/`. Отдельной команды установки зависимостей для самого сайта нет. У приёмника заявок свой `package.json` в `server/lead-webhook/`.
