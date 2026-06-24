# SNEHITHA Jute & Pillow Manzil — React Only Version

This project was converted from Lovable + TanStack Start to a normal React + Vite single page app.

## What changed

- Removed TanStack Start SSR setup.
- Removed Nitro server build setup.
- Removed Lovable Vite config.
- Added normal Vite React entry files: `index.html`, `src/main.tsx`, `src/App.tsx`.
- Added React Router routes for `/`, `/auth`, and `/admin`.
- Kept Supabase products, contact info, authentication, and admin panel logic.

## Setup

```bash
npm install
```

Create a `.env` file from `.env.example`:

```bash
cp .env.example .env
```

Add your Supabase values:

```env
VITE_SUPABASE_PROJECT_ID=your_supabase_project_id
VITE_SUPABASE_URL=https://your-project-id.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

## Run locally

```bash
npm run dev
```

Open:

```text
http://localhost:8080
```

## Build

```bash
npm run build
```

This normal React version creates a `dist` folder.

## Deploy to Vercel

Use these Vercel settings:

| Setting | Value |
|---|---|
| Framework Preset | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Install Command | `npm install` |

Also add your Supabase variables in Vercel Environment Variables:

```text
VITE_SUPABASE_PROJECT_ID
VITE_SUPABASE_URL
VITE_SUPABASE_PUBLISHABLE_KEY
```

The included `vercel.json` handles page refreshes for React Router.
