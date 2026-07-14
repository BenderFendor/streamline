# Streamline

Track movies, TV shows, and anime in one centralized dashboard.

## Features

- Browse trending and popular movies, TV shows, and anime via TMDB and AniList APIs
- Search and filter by genre, format, status, and category
- View detailed pages for shows, anime, and cast/crew members
- Maintain a personal watchlist with progress tracking, episode counts, and ratings
- Export watchlist to Markdown for local backup
- AMOLED dark theme with cinematic UI effects

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Environment

Create `.env.local` with:

```
NEXT_PUBLIC_TMDB_API_KEY=your_tmdb_access_token
```

## Stack

Next.js 16, TypeScript 5, React 19, Tailwind CSS 3.4

## Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start dev server |
| `npm run build` | Production build |
| `npm run lint` | Run ESLint |
| `npx tsc --noEmit` | Type check |
| `bash scripts/self-test` | Full verification |

## Project Structure

```
src/app/          Pages and layouts (App Router)
src/app/components/  Shared UI components
src/app/lib/      API functions and types
src/app/api/      API routes (auth, watchlist)
docs/             Agent and project documentation
scripts/          Build and verification scripts
.agent/           Agent harness configuration
```
