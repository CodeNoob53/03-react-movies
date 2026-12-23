# 03-react-movies

Пошук фільмів за ключовим словом через [TMDB API](https://developer.themoviedb.org/).
Домашнє завдання «Заняття 6. Побічні ефекти» (GoIT, React).

## Запуск

1. Скопіюйте `.env.example` у `.env` і впишіть свій TMDB Read Access Token:

   ```
   VITE_TMDB_TOKEN=your_token
   ```

2. Встановіть залежності та запустіть:

   ```bash
   npm install
   npm run dev
   ```

На Vercel додайте `VITE_TMDB_TOKEN` у Project Settings → Environment Variables.

## Стек

Vite, React, TypeScript, axios, react-hot-toast, CSS-модулі, modern-normalize.
