# Microvision Enterprises — Frontend

Web application for **Microvision Enterprises**, a healthcare technology partner based in Nairobi, Kenya. It provides a public product catalog for laboratory and medical equipment, a quote-request workflow, and a full admin panel for managing catalog content, quotes, media, and users.

Built as a single-page app with React and Vite, backed by a FastAPI backend, and deployed on Vercel.

## Features

### Public site

- Home, About, Contact, Solutions, Industries, Brands, and Resources pages
- Equipment catalog browsable by category (`/equipment/:categoryId`) and product (`/equipment/:categoryId/:productId`)
- Quote cart (drawer) with a quote-request form at `/request-quote`
- Floating WhatsApp contact button

### Admin panel (`/admin`)

- Dashboard with reports
- Manage products, categories, brands, media, customers, and users
- Quote inbox, content blocks, resources, activity log, and settings
- Admin authentication backed by the API

## Tech stack

| Layer      | Technology                                      |
| ---------- | ----------------------------------------------- |
| Framework  | React 19                                        |
| Build tool| Vite 8                                          |
| Language  | TypeScript 5.7                                  |
| Styling    | Tailwind CSS v4 (`@tailwindcss/vite` plugin)    |
| Routing    | React Router DOM 7                              |
| Animation  | Framer Motion                                   |
| Charts     | Recharts                                        |
| Icons      | Lucide React                                    |
| API client | `fetch` wrapper in `src/api.ts` (FastAPI)      |

## Getting started

### Prerequisites

- Node.js 22 and pnpm (versions are pinned in `.mise.toml` for [mise](https://mise.jdx.dev/) users)
- A running instance of the FastAPI backend

### Install

```bash
pnpm install
```

### Environment variables

Create a `.env` file in the project root (`.env*` is gitignored):

```bash
VITE_API_URL=https://your-backend.example.com
```

`src/api.ts` reads `VITE_API_URL` and appends `/api` to it. The app throws at startup if the variable is missing. When deploying to Vercel, set it in the project's environment variables instead.

### Development

```bash
pnpm dev
```

Starts the Vite dev server on `0.0.0.0:8443` (override with `PORT`). Changes hot-reload.

### Build and preview

```bash
pnpm build    # production build to dist/
pnpm preview  # serve the production build locally
```

### Formatting

```bash
pnpm format
```

Runs [oxfmt](https://github.com/oxc/oxc/tree/main/npm/oxfmt).

## Project structure

```
├── index.html              # Vite HTML shell
├── vercel.json             # SPA rewrite rules for Vercel hosting
├── vite.config.ts          # React + Tailwind v4 plugins, "@" → src alias
└── src/
    ├── main.tsx            # React entrypoint
    ├── App.tsx             # Routes: public pages + /admin section
    ├── index.css           # Global CSS + Tailwind import
    ├── api.ts              # Centralized FastAPI client (VITE_API_URL)
    ├── components/         # Navigation, Footer, CartDrawer, ProductCard, ...
    ├── context/            # CartContext (quote cart state)
    ├── data/               # Company info and static catalog data
    └── pages/
        ├──                 # Public pages (HomePage, EquipmentPage, ...)
        └── admin/          # Admin pages (AdminDashboard, AdminProducts, ...)
```

## Deployment

The app is deployed on Vercel. `vercel.json` rewrites all paths to `index.html` so React Router handles client-side routes. Set `VITE_API_URL` in the Vercel project settings before building.

The FastAPI backend is hosted separately (Railway).

## Contact

- Website: [www.microvisione.com](https://www.microvisione.com)
- Email: info@microvisione.com
- Phone: +254 722 659 782
- Location: Nairobi, Kenya
