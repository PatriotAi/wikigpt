# WikiGPT

Веб-додаток для пошуку та аналізу тем через Wikipedia + AI (OpenAI GPT-6 Luna).

## Що робить

1. Вводиш тему → генеруєш шарабельне посилання
2. За посиланням — автоматично знаходить статтю у Вікіпедії (🇺🇦 uk / 🇬🇧 en) і надсилає її як контекст у GPT-6 Luna
3. Отримуєш структурований AI-аналіз теми з посиланням на джерело

## Запуск

```bash
npm install
npm run dev
```

Відкрий [http://localhost:5173](http://localhost:5173)

## Збірка для продакшну

```bash
npm run build
```

## Налаштування

На головній сторінці збережи свій [OpenAI API ключ](https://platform.openai.com/api-keys) — він зберігається лише у твоєму браузері (localStorage) і передається тільки в OpenAI разом із запитом.

## Стек

- [React 19](https://react.dev/) + [Vite 8](https://vite.dev/)
- [React Router 7](https://reactrouter.com/)
- [Tailwind CSS 4](https://tailwindcss.com/)
- [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/)
- [OpenAI API](https://platform.openai.com/docs/)
