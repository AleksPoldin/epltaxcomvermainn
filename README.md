# Такском — статический демо-проект (Vercel-ready)

## Как залить на Vercel
1) Загрузите содержимое этой папки в корень репозитория (рядом должны лежать `index.html` и `vercel.json`).
2) В Vercel при импорте репозитория выберите **Framework Preset: Other**.
3) Build Command — пусто (или `npm run build` не нужен).
4) Output Directory — `.` (точка) / оставить по умолчанию для static.

## Адреса страниц
- `/` → index.html (меню)
- `/etrn` → etrn.html
- `/etrn-detail` → etrn-detail.html
- `/epl` → epl.html
- `/epl-detail` → epl-detail.html

`vercel.json` также включает fallback на `index.html`, чтобы при прямом открытии URL не было 404.
