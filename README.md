# Кира, это для тебя! ✨

Интерактивная новогодняя открытка: зимняя Москва, снегопад, музыка, стеклянные карточки с пожеланиями и салют с секретным сообщением.

Сайт полностью статический. Весь HTML, CSS, SVG и JavaScript находятся в одном файле `index.html`; внешних изображений нет, подключены только шрифты Google Fonts.

## Локальный просмотр

Просто откройте `index.html` в браузере. Для просмотра по HTTP:

```bash
python3 -m http.server 8000
```

Затем откройте <http://localhost:8000>.

## Деплой на Render.com

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/mrgarixxxon-debug/kira)

Либо вручную:

1. В [Render Dashboard](https://dashboard.render.com) выберите **New → Blueprint**.
2. Подключите репозиторий `mrgarixxxon-debug/kira` и ветку `main`.
3. Оставьте путь к Blueprint — `render.yaml`.
4. Нажмите **Deploy Blueprint**.

Render выполнит короткую команду сборки, которая скопирует `index.html` и `robots.txt` в папку `dist`, и опубликует её. После деплоя адрес будет вида `https://kira.onrender.com`.

Каждый пуш в `main` автоматически запускает новый деплой.

## Структура

- `index.html` — сама открытка.
- `robots.txt` — разрешение на индексацию для поисковых систем.
- `render.yaml` — конфигурация статического сайта для Render.
- `prompt_for_kira_new_year.txt` — исходное техническое задание.
