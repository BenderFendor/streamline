# Streamline

Track movies, TV shows, and anime in one dashboard. Streamline is a Next.js web app that pulls catalogs from TMDB and AniList into a single place: browse trending titles, search and filter by genre or format, open detail pages for shows, anime, and cast members, and keep a personal watchlist with progress tracking and ratings. It exists because a watch queue spread across separate apps loses track of where you left off.

## Status

Maintenance. Functional and runnable; last commit July 2026, no active feature work.

## Features

- Browse trending movies and TV from TMDB plus anime from AniList's GraphQL API on the home page
- Search shows by title and filter by media type, genre, and category
- Filter anime by sort order, format, airing status, and genre
- Open detail pages for movies, TV shows, anime, and cast and crew members
- Build a watchlist with progress, episode counts, and ratings through REST API routes
- Export the watchlist to a dated Markdown file downloaded locally
- Cinematic presentation: AMOLED-black theme, floating poster backdrop, custom cursor, and 3D tilt cards

## Screenshots

None captured yet. Add hero shots under `docs/screenshots/` before publishing or pinning this repo.

## Stack

| Layer | Choice |
|-------|--------|
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 3.4 |
| Auth | next-auth 4 (GitHub provider) |
| Icons | lucide-react |
| External data | TMDB API v3 (REST) and AniList (GraphQL) |

## Requirements

- Node.js 20+ and npm (matches the `@types/node ^20` pin; Next.js 16 requires Node 20 or newer)
- A free TMDB API read access token
- Optional: a GitHub OAuth app if you want the NextAuth sign-in route to work

## Install

```bash
git clone <repo-url>
cd streamline
npm install
cp .env.example .env.local   # then fill in NEXT_PUBLIC_TMDB_API_KEY
```

## Configuration

Copy `.env.example` to `.env.local`. Every value is read at build or start time, and the TMDB key is prefixed `NEXT_PUBLIC_`, so it ships to the browser. All `.env*` files are gitignored.

| Variable | Required | Meaning |
|----------|----------|---------|
| `NEXT_PUBLIC_TMDB_API_KEY` | Yes | TMDB read access token used as a bearer token on every TMDB call. This is the long v4 token, not the short v3 key. |
| `GITHUB_ID` | No | GitHub OAuth app client ID for the NextAuth route. |
| `GITHUB_SECRET` | No | GitHub OAuth app client secret. |
| `NEXTAUTH_SECRET` | For sign-in only | Session encryption secret read by next-auth; generate one with `openssl rand -base64 32`. |
| `NEXTAUTH_URL` | For sign-in only | Canonical app URL read by next-auth. |

AniList needs no key; its public rate limit is 90 requests per minute.

## Run

Development:

```bash
npm run dev        # serves http://localhost:3000
```

Production:

```bash
npm run build
npm start
```

## Examples

1. Open `/` for the trending-poster hero page.
2. Click "Start Tracking" to reach `/shows`; search a title or filter by type, genre, and category.
3. Open `/anime` to browse AniList results filtered by format, status, sort order, and genre.
4. On any detail page, add the title to your watchlist, then manage progress and ratings at `/watchlist`.
5. Use "Export" on `/watchlist` to download a Markdown backup named like `streamline-watchlist-2026-08-25.md`.

## Architecture

```
src/app/page.tsx                 Hero home page fetching trending posters
src/app/shows/                   Movie and TV browsing plus detail pages
src/app/anime/                   Anime browsing plus detail pages (AniList)
src/app/person/[id]/             Cast and crew detail pages (TMDB)
src/app/watchlist/               Watchlist UI with Markdown export
src/app/components/              Shared UI: nav, posters, spinner
src/app/lib/api.ts               TMDB REST and AniList GraphQL clients, typed fetchers
src/app/lib/watchlist.ts         Watchlist client helpers and types
src/app/api/watchlist/           Collection GET/POST and item GET/PATCH/DELETE routes
src/app/api/auth/[...nextauth]/  NextAuth GitHub provider configuration
docs/architecture/               Data-flow and layer notes kept with the code
```

Data flow: client components import the fetchers in `lib/api.ts` and call TMDB or AniList directly from the browser. Watchlist mutations go through the `/api/watchlist` route handlers, which hold items in an in-memory array. Details in `docs/architecture/data-flow.md`.

## Testing

There is no test suite. This is a personal catalog front end over two external APIs, so verification is lint, strict typecheck, and a production build:

```bash
bash scripts/self-test     # eslint + tsc --noEmit + next build
bash tools/verify.sh       # adds npm ci and npm audit on top
```

Note that `next.config.ts` sets `typescript.ignoreBuildErrors: true`, so the explicit `tsc --noEmit` step is the only real type gate. There is no CI either; the self-test script plays that role locally.

## Known limits

- The watchlist lives in an in-memory array (`src/app/api/watchlist/route.ts`). Items reset when the server restarts, and storage does not survive past one process.
- `updateWatchlistItem` in `lib/watchlist.ts` sends `PUT`, but the item route implements `PATCH`, so updates through that helper fail with 405.
- Sign-in is half-wired: the NextAuth route points at a `/login` page that does not exist, and no session provider wraps the UI.
- No caching layer exists; every page load hits TMDB or AniList again.
- TypeScript errors do not fail `next build` (see Testing).

## Credits

- Movie, TV, and person data and artwork from [TMDB](https://www.themoviedb.org/).
- Anime data via the [AniList GraphQL API](https://docs.anilist.co/); some anime images come from the MyAnimeList CDN.
- Built on [Next.js](https://nextjs.org/) with next-auth and lucide-react icons.

## License

No license chosen yet; deciding between MIT and Apache-2.0.
