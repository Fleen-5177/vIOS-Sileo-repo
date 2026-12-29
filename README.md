# vIOS Test Repo

Тестовый репозиторий для Sileo в vIOS: **12 твиков**, и все они — чистые JavaScript-пакеты (`DEBIAN/tweak.js`), без декларативных эффектов. Готов к загрузке на GitHub Pages без CORS-проблем.

## Как залить на GitHub Pages

1. Создайте новый публичный репозиторий на GitHub (например, `vIOS-repo`).
2. Загрузите в него **всё содержимое этой папки** (файлы `repo.json`, `Packages`, `Release`, `index.html`, `.nojekyll`, `README.md` и папку `debs/`).
3. Откройте **Settings → Pages**: Source — `Deploy from a branch`, Branch — `main`, папка — `/ (root)`. Сохраните.
4. Через 1–2 минуты сайт будет доступен по адресу `https://<ваш-логин>.github.io/<имя-репозитория>/`.
5. При желании замените `YOUR_GITHUB_USERNAME` в `repo.json` и `index.html` на свой логин (на работу Sileo это не влияет — Sileo берёт адрес из строки, которую вы вводите).

## Как добавить репозиторий в Sileo

1. Установите и запустите **Sileo** (Dopamine ставит его автоматически после джейлбрейка).
2. Откройте **Источники → Изменить → Добавить репозиторий**.
3. Введите адрес `https://<ваш-логин>.github.io/<имя-репозитория>/` (или сразу `.../repo.json`).
4. Нажмите **Добавить репозиторий** — Sileo скачает `repo.json` и покажет пакеты.
5. Откройте твик, нажмите **Установить**, затем **Очередь → Установить**. Sileo скачает `.vdeb` из папки `debs/`, установит пакет, сохранит `tweak.js` в `/private/var/db/vios-tweaks/scripts/<id>/tweak.js` и создаст plist в `Library/TweakInject/`.

## Пакеты

- **Свой оператор / Custom Carrier** (`com.example.customcarrier`) — Заменяет название оператора в Пункте управления на ваш текст. Опции: `text` (text).
- **Прозрачный док / Clear Dock** (`com.example.cleardock`) — Убирает стеклянный фон и тень у дока на домашнем экране. Опции: без опций.
- **JS-часы / JS Clock** (`com.example.jsclock`) — Чистый JavaScript-твик: заменяет часы в строке состояния на свой формат и смещение часового пояса. Опции: `format` (select), `offsetMinutes` (number).
- **Цвет часов Cover Sheet / Cover Sheet Clock Color** (`com.example.coverclock`) — Меняет цвет часов в Cover Sheet на любой CSS-цвет. Опции: `color` (text).
- **Без подписей иконок / No Icon Labels** (`com.example.noiconlabels`) — Скрывает названия приложений под иконками на домашнем экране. Опции: без опций.
- **Скрыть полоску «Домой» / Hide Home Bar** (`com.example.hidehomebar`) — Скрывает полоску «Домой» на домашнем экране и экране блокировки. Опции: без опций.
- **Свечение строки состояния / Glow Status Bar** (`com.example.glowstatus`) — Добавляет мягкое свечение вокруг значков и текста строки состояния. Опции: без опций.
- **Своё время / Custom Time** (`com.example.customtime`) — Форматирует часы в строке состояния по своему шаблону (HH, mm, ss). Опции: `format` (text).
- **Заряд в процентах / Battery Percent** (`com.example.batterypercent`) — Показывает заряд батареи в процентах вместо иконки в строке состояния. Опции: без опций.
- **Ночной режим / Night Shift** (`com.example.nightshift`) — Применяет тёплый цветовой фильтр к SpringBoard. Включается тумблером, яркость настраивается числом. Опции: `enabled` (toggle), `warmth` (number).
- **Скругление иконок / Icon Corner Radius** (`com.example.iconradius`) — Меняет радиус скругления иконок приложений на домашнем экране. Опции: `radius` (number).
- **Заметка на экране блокировки / Lock Screen Note** (`com.example.lockscreennote`) — Добавляет свою строку текста под часами на экране блокировки и в Cover Sheet. Опции: `text` (text).

## Содержимое

- `repo.json` — индекс репозитория для Sileo (имя, описание, `featured`, пакеты со ссылками на `.vdeb`).
- `debs/*.vdeb` — сами пакеты твиков.
- `Packages`, `Release` — индекс в формате APT (на случай других менеджеров пакетов).
- `index.html` — страница-витрина для GitHub Pages.
- `.nojekyll` — чтобы GitHub Pages отдавал файлы как есть.
