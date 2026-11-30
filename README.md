# Neighbourhood Share

**Lend what you own, borrow what you need, from the people on your street.**

Neighbourhood Share is a small web app for a community resource-sharing library. Neighbours list things they are happy to lend (a drill, a ladder, a stand mixer, a board game), and others browse, search and ask to borrow. A trust score, a "my requests" list and a map view round out the idea.

It is a **front-end-first prototype**. The Express server holds eight sample items in memory and has no database, no accounts and no login. Everything you add disappears when the server restarts. It shows the product and the interface; it is not yet a service a real neighbourhood could use.

Live: https://neighbourhood-frontend-theta.vercel.app (client) and https://neighbourhood-backend-theta.vercel.app/api (API).

## Status at a glance

Every number below comes from a real run on 2026-11-30, in this repository.

| What | Result |
|---|---|
| Client build | `npm run build` in `client` succeeds: JS 423.7 kB (133.5 kB gzipped), CSS 61.5 kB (10.8 kB gzipped) |
| Client lint | `npm run lint` in `client`: 10 problems (6 errors, 4 warnings) |
| Tests | none |
| Code | about 4,600 lines of JavaScript and JSX written by the author, 17 commits from 2025-08-03 |
| Server | one file, `server/server.js` (Express 5, 15 endpoints, in-memory data) |
| Client | React 18, Vite, Tailwind 4, Radix UI; 6 pages |
| Committed `node_modules` | **865 files of `server/node_modules` are tracked in git** |
| Real users | none |

## Who it is for

- **A neighbour with spare things** who wants to offer them.
- **A neighbour who needs something once**, such as a ladder or a tent, and would rather borrow than buy.
- **A community manager** who wants to see what is on offer (the stats and map pages).

These are the intended users. Nobody has used the app.

## What you can do

- **Browse** the items on offer, with category, condition, owner, rating and tags.
- **Search and filter** by name, description or tag, by category and by availability.
- **See an item's details** and **request to borrow** it. A request starts as `pending` and can be cancelled from **My Requests**.
- **Add an item** with a name (3 or more characters), a description (10 or more), a category (Tools, Kitchen, Outdoors, Fitness, Games, Electronics, Books, Other), a condition (Like New to Fair) and an optional image and tags.
- **See a map view** of items by location. The server makes up the coordinates: they are random points near Gurgaon, so this page shows the layout only.
- **See a profile** with a trust score, lending and borrowing counts and badges (static sample data).
- **Keep working when the API is down.** The client shows an orange banner and falls back to dummy data in `client/src/data/dummyData.js`.

## Architecture

```
React 18 + Vite + Tailwind 4 + Radix UI  ->  Express 5 (in-memory arrays)
        axios, React Router 7                   no database
```

| Path | What it holds |
|---|---|
| `client/src/pages` | Home, ItemDetails, AddItem, MyRequests, MapView, UserProfile, NotFound |
| `client/src/components` | Navbar, ItemCard, StatsCard, EmptyState, LoadingSpinner, DemoBanner, and `ui/` (shadcn-style Radix components) |
| `client/src/api/items.js`, `lib/axios.js` | API calls; the base URL is the deployed backend in production and `http://localhost:5000/api` in development |
| `server/server.js` | CORS, logging, the item data and all routes |

API: `GET /api/items` (query `category`, `available`, `search`), `GET /api/items/:id`, `POST /api/items`, `POST /api/items/:id/request`, `GET /api/my-requests`, `DELETE /api/my-requests/:id`, `GET /api/map-items`, `GET /api/trust-score/:userId`, `GET /api/categories`, `GET /api/stats`, `GET /api/health`.

## Run it locally

Requires Node 18 or newer.

```bash
git clone https://github.com/Reallyishan009/Neighbourhood-share.git
cd Neighbourhood-share

cd server && npm install && npm run dev    # http://localhost:5000
cd client && npm install && npm run dev    # http://localhost:5173
```

No environment variables are needed.

## Verify it yourself

| Command | What it does |
|---|---|
| `cd client && npm run build` | Production build (succeeds) |
| `cd client && npm run lint` | ESLint (reports 6 errors today) |

There is no test for the API or the client, so item validation, requests and the offline fallback are unchecked by automation.

## Honest limits

- **No database.** Data lives in server memory and resets on restart (and on every serverless cold start when deployed).
- **No accounts.** Every action is by "Current User"; the trust score and profile are fixed sample data.
- **Borrow requests are never answered.** There is no owner approval step, and a request does not mark the item as borrowed.
- **The map uses random coordinates** and is not a real map.
- **CORS is fully open** (`origin: true`, plus a header middleware that sets `*`).
- **`server/node_modules` is committed** (865 files). It should be removed from git and ignored.
- **Lint is red** (6 errors).
- **The server file mixes** seed data, validation and routes in one 500-line file.

## What is left to do

1. Add a database and real accounts.
2. Add an approval flow: the owner accepts or declines, the item becomes unavailable, and a return step closes it.
3. Use real item locations and a map library.
4. Add image upload instead of image links.
5. Add API tests and fix the lint errors.
6. Remove `server/node_modules` from git.

## How AI was used

The repository has no AI configuration files, and the original commits carry no assistant trailers. No claim is made about AI use in the original code.

## License

The previous README says MIT, but no `LICENSE` file is in the repository. Add one, or all rights are reserved by default.
