# Домашние тренировки

Статическое приложение: один файл `index.html` в корне репозитория. Дневник в `localStorage`. Сборка, сервер и база данных не нужны.

## Публикация на apps.grok.bot

Как для `meeting-prep` и `brain-types-tests`: **новый короткий Cloud-агент** в десктоп Grok Build (не follow-up в длинном чате).

1. Grok Build → **Agents** → **New agent** → режим **Cloud**.
2. Репозиторий: `timgats-stack/home-training`, ветка `master`.
3. Промпт:

```
Deploy this repo as a Grok Build app on apps.grok.bot.
Static index.html at repo root — do not change the training content.
Call publish-app with project_dir=., suggested_slug=home-training,
preview_url=http://127.0.0.1:8000 after python3 -m http.server 8000 --bind 127.0.0.1
note: Домашняя программа тренировок
```

4. Над полем ввода: **Apps** / **home-training** → условия → **Publish** → **Public**.

Целевой URL: https://home-training.apps.grok.bot/