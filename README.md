# Адвент «Нарядим ёлку с нейросетями»

Адвент-календарь на декабрь 2026 для Telegram-группы «Открытый проект».
Публичная страница: https://eyeanton.github.io/advent-2026/

## Что где
- `index.html` — вся страница (CSS и JS в одном файле), без сборки.
- `data/advent.json` — подарки (`gifts`), коробки-инструменты (`tools`), навыки (`skills`).
- `tree.webp`, `gift-1-op.webp` — картинки.

## Как обновить подарок
1. Поправить нужный объект в `data/advent.json` (поле `id` не менять).
2. Коммит и пуш в `main`: GitHub Pages обновит страницу через пару минут.

Поля подарка: `date` (YYYY-MM-DD, открывается в этот день), `title`, `kind`, `post`, `prompt`,
`prompt_hint`, `image` (файл из корня), `link`, `link_label`, `attach{type,what,todo}`,
`steps[]`, `needs[]`, `skills[]` (id из `skills`), `call{title,time,link,button}`.

Открытые подарки хранятся в `localStorage` браузера каждого зрителя — на сервере ничего нет.
