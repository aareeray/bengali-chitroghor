# ChitroGhor (চিত্রঘর)

**ChitroGhor** is a Letterboxd-inspired social film diary and discovery platform built for Bengali cinema lovers. Track films and series you have watched, rate them on a 0.5–5.0 star scale, write reviews, curate custom lists, manage your watchlist, and see where to stream titles across OTT platforms.

---

## Screenshots

### Home Page
Hero showcase, popular Bengali films this week, recent friend reviews, and editorial features.

![ChitroGhor Home Page](docs/screenshots/home.png)

### Search & Filter
Browse and filter Bengali films and series by keyword, sort order, decade, and genre.

![ChitroGhor Search and Filter](docs/screenshots/search.png)

### Film Detail Page
Bilingual titles (English & Bengali), director/runtime metadata, average rating, action bar, OTT availability, and community reviews.

![ChitroGhor Film Detail Page](docs/screenshots/film-detail.png)

### User Profile
Personal diary stats, four favorite films, recent diary entries, watchlist preview, and curated lists.

![ChitroGhor User Profile](docs/screenshots/profile.png)

### Sign In
Clean dark-themed authentication screen for returning users.

![ChitroGhor Sign In Page](docs/screenshots/login.png)

---

## Features

- **Film & Series Discovery**: Browse Bengali films and web series with bilingual titles (`title_en`, `title_bn`), synopses, directors, release years, runtimes, and OTT platform tags (e.g., Hoichoi, ZEE5, Amazon Prime).
- **Watch Logs & Reviews**: Log watched titles with half-star ratings (`0.5`–`5.0`), watch dates, text reviews, spoiler flags, and DNF markers.
- **Watchlist Management**: Save films to a personal watchlist with priority ordering and notes.
- **Custom Lists**: Create public or private curated lists with ranked items and commentary.
- **Social Graph & Awards**: Database support for user follows (`Follow`) and film awards (`Award`).
- **JWT Authentication**: Register and sign in securely using `bcryptjs` password hashing and `jsonwebtoken` (Passport JWT middleware).
- **TMDB Seeding Script**: Includes `backend/src/scripts/seedTmdb.ts` for populating film metadata from TMDB.
- **Dark Cinema UI**: Responsive Letterboxd-inspired interface styled with Tailwind CSS.

---

## Tech Stack

### Frontend
- **Framework**: Next.js 14 (App Router), React 18, TypeScript
- **Styling**: Tailwind CSS 3, PostCSS
- **State Management**: Zustand 5
- **Forms & HTTP**: React Hook Form, Axios
- **Icons**: Lucide React

### Backend
- **Runtime**: Node.js, Express 4, TypeScript
- **ORM & Database**: Prisma 7 (`@prisma/adapter-pg`), PostgreSQL
- **Auth & Security**: `bcryptjs`, `jsonwebtoken`, `passport`, `passport-jwt`, `cors`
- **Dev Tooling**: `nodemon`, `ts-node`, `dotenv`, `axios`

### Deployment
- Configured for Render via [`render.yaml`](render.yaml) (Node web service pointing to `backend`).

---

## Project Structure

```text
.
├── backend/
│   ├── prisma/
│   │   └── schema.prisma         # PostgreSQL data models (User, Film, Log, Watchlist, List, ListItem, Follow, Award)
│   ├── prisma.config.ts          # Prisma 7 datasource configuration
│   ├── src/
│   │   ├── config/db.ts          # PostgreSQL Pool & Prisma client setup
│   │   ├── controllers/          # auth, film, log, watchlist, list controllers
│   │   ├── middleware/           # JWT auth middleware
│   │   ├── routes/               # Express route definitions (/api/v1/*)
│   │   ├── scripts/seedTmdb.ts   # TMDB seed script
│   │   └── index.ts              # Express app entry point
│   ├── package.json
│   └── tsconfig.json
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── films/[id]/page.tsx
│   │   │   ├── login/page.tsx
│   │   │   ├── profile/page.tsx
│   │   │   ├── register/page.tsx
│   │   │   ├── search/page.tsx
│   │   │   ├── layout.tsx
│   │   │   ├── globals.css
│   │   │   └── page.tsx
│   │   ├── components/
│   │   │   ├── layout/Navbar.tsx
│   │   │   └── ui/               # Button, Card, Modal
│   │   ├── lib/api.ts            # Axios instance with Bearer token interceptor
│   │   └── store/useAuthStore.ts # Zustand auth state
│   ├── .env.example
│   ├── package.json
│   └── tailwind.config.ts
├── docs/
│   └── screenshots/              # README screenshots
└── render.yaml                   # Render deployment configuration
```

---

## Database Schema

Defined in [`backend/prisma/schema.prisma`](backend/prisma/schema.prisma):

| Model | Description |
| :--- | :--- |
| `User` | Accounts with email, username, hashed password, bio, location, and profile photo. |
| `Film` | Films & series with bilingual titles/synopses, type (`FILM`/`SERIES`), director, year, runtime, poster, and `ott_platforms[]`. |
| `Log` | User watch entries with rating (`0.5`–`5.0`), date, review text, `spoiler`, and `dnf` flags. |
| `Watchlist` | Unique `(user_id, film_id)` queue items with priority and notes. |
| `List` | User-curated collections with name, description, and `isPublic` visibility. |
| `ListItem` | Join records linking `List` and `Film` with optional `rank` and `commentary`. |
| `Follow` | Self-referential user following graph. |
| `Award` | Award records associated with films (`award_name`, `year`, `category`, `won`). |

---

## API Endpoints

Base URL (local): `http://localhost:5000`

### Health Check
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Returns API status (`{ status: "ok", message: "ChitroGhor API is running" }`). |

### Auth (`/api/v1/auth`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | No | Register a new user account. |
| `POST` | `/api/v1/auth/login` | No | Authenticate and receive a JWT. |

### Films (`/api/v1/films`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/films` | No | List films (supports query filtering such as OTT platform). |
| `GET` | `/api/v1/films/:id` | No | Fetch details for a single film. |

### Logs (`/api/v1/logs`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/logs` | Required | Create a watch log / review. |
| `GET` | `/api/v1/logs/user/:id` | No | Fetch watch logs for a user. |
| `DELETE` | `/api/v1/logs/:id` | Required | Delete a watch log entry. |

### Watchlists (`/api/v1/watchlists`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/watchlists` | Required | Add a film to the authenticated user's watchlist. |
| `GET` | `/api/v1/watchlists/user/:id` | No | Fetch a user's watchlist. |
| `DELETE` | `/api/v1/watchlists/:id` | Required | Remove a watchlist item. |

### Lists (`/api/v1/lists`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/lists` | Required | Create a new custom list. |
| `POST` | `/api/v1/lists/:id/items` | Required | Add a film to an existing list. |
| `GET` | `/api/v1/lists/:id` | No | Fetch a list and its items. |

---

## Local Development Setup

### Prerequisites
- **Node.js** 18+ (20+ recommended)
- **npm**
- **PostgreSQL** database (local or hosted, e.g. Neon)

### 1. Clone the repository
```bash
git clone https://github.com/aareeray/bengali-chitroghor.git
cd bengali-chitroghor
```

### 2. Configure & run the Backend
```bash
cd backend
npm install
```

Create `backend/.env`:
```env
PORT=5000
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE?sslmode=require"
JWT_SECRET="your_jwt_secret"
TMDB_API_KEY="your_tmdb_api_key"
```

Push the Prisma schema and generate the client:
```bash
npx prisma generate
npx prisma db push
```

Start the backend dev server:
```bash
npm run dev
```
The API will run at `http://localhost:5000`.

### 3. Configure & run the Frontend
In a separate terminal:
```bash
cd frontend
npm install
```

Optionally create `frontend/.env.local` (defaults to `http://localhost:5000/api/v1`):
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1
```

Start the Next.js dev server:
```bash
npm run dev
```
The web app will run at `http://localhost:3000`.

---

## Available Scripts

### Backend (`backend/`)
- `npm run dev` — Start development server with `nodemon` + `ts-node`
- `npm run build` — Compile TypeScript to `dist/`
- `npm start` — Run compiled server (`node dist/index.js`)

### Frontend (`frontend/`)
- `npm run dev` — Start Next.js development server
- `npm run build` — Create production build
- `npm start` — Start production Next.js server
- `npm run lint` — Run ESLint

---

## Deployment

### Backend (Render)
This repository includes a [`render.yaml`](render.yaml) blueprint configured for Render:
- **Root Directory**: `backend`
- **Build Command**: `npm install && npm run build`
- **Start Command**: `npm start`
- **Required Env Vars**: `DATABASE_URL`, `TMDB_API_KEY` (`JWT_SECRET` is auto-generated; `PORT` defaults to `5000`)

### Frontend (Vercel / Any Next.js Host)
Deploy the `frontend/` directory and set:
```env
NEXT_PUBLIC_API_URL=https://your-backend-domain.com/api/v1
```

---

## Notes
- Several frontend pages currently include mock preview data while wiring up live backend queries.
- Never commit `backend/.env` or API secrets to version control.
