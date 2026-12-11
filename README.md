# Уроки 8Б — Расписание класса и версия для iPhone

Файлы в этой папке предназначены для загрузки в репозиторий **`https://github.com/rigut1482-design/uroki-8b-schedule`** (ветка `main`).

## Что загрузить на GitHub
Загрузи все файлы из папки `github-publish/` в корень репозитория `rigut1482-design/uroki-8b-schedule`:
- `schedule.json` — общее расписание класса (приложения Android и iPhone подтягивают его автоматически по адресу `https://raw.githubusercontent.com/rigut1482-design/uroki-8b-schedule/main/schedule.json`).
- `index.html`, `manifest.json`, `sw.js`, `icon.svg` — PWA-версия приложения для iPhone.

## Как включить ссылку для iPhone (GitHub Pages)
1. Открой репозиторий `rigut1482-design/uroki-8b-schedule` → **Settings** → **Pages**.
2. В разделе **Source** выбери `Deploy from a branch`, ветка `main`, папка `/ (root)` → **Save**.
3. Через 1–2 минуты откроется ссылка `https://rigut1482-design.github.io/uroki-8b-schedule/`.
4. На iPhone открой ссылку в **Safari** → **Поделиться** → **На экран «Домой»** — появится иконка приложения «Уроки 8Б», работающего на весь экран и офлайн!

Также файл `Уроки-8Б-iPhone.html` можно просто скинуть одноклассникам в Telegram/WhatsApp — он работает автономно прямо из файла.

## Как обновлять расписание для всего класса прямо из приложения
1. На GitHub открой **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Выбери только репозиторий `uroki-8b-schedule`, право **Contents → Read and write**.
3. В приложении («Класс · ДЗ · GitHub» → **Загрузить на GitHub для всех**) вставь токен один раз и нажми **Опубликовать**.
4. Через несколько секунд расписание обновится у всех одноклассников автоматически (а любой ученик при желании может сбросить общее расписание в настройках).
