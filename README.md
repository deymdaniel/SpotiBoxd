# SpotiBoxd

A web app for logging, rating, and reviewing music albums, built with Next.js, Prisma, PostgreSQL, and the Last.fm API.

Live site: https://spoti-boxd.vercel.app

## What it does

- Search albums through the Last.fm API and view tracklists and album details.
- Rate albums from 1 to 5 stars and write reviews.
- Save albums to a favorites list or a listen list.
- Sign up and log in with JWT session cookies, with separate user and admin views.

## Tech stack

- Next.js 16, React 19, TypeScript, Tailwind CSS
- PostgreSQL and Prisma
- Last.fm API
- `jose` and `bcryptjs` for authentication

## Running locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file with your database URL, Last.fm API key, and JWT secret:

   ```env
   DATABASE_URL=postgresql://user:password@localhost:5432/spotiboxd
   LASTFM_API_KEY=your_lastfm_api_key
   JWT_SECRET=a_long_random_secret_at_least_32_chars
   ```

3. Push the Prisma schema and start the dev server:

   ```bash
   npx prisma db push
   npm run dev
   ```

Open http://localhost:3000 in your browser.
