# Genie Frontend

React single-page app for Genie: landing page, chat dashboard, code explorer and admin panel. See the [main README](../README.md) for an overview of the whole project.

## Tech Stack

| Area | Technologies |
|---|---|
| Framework | React 19, TypeScript |
| Build tool | Vite 7 |
| Styling | Tailwind CSS 3 |
| Animation | Framer Motion |
| Routing | React Router 7 |
| Auth | Supabase Auth (GitHub and Google) |
| Other | react-markdown, Lucide icons |

## Setup

Requires Node.js 20.19+ or 22.12+, and the [backend](../backend/README.md) running.

Create `.env.local` in this folder:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_BASE_URL=http://localhost:8000
```

Then:

```bash
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

| Script | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production into `dist/` |
| `npm run preview` | Serve the production build locally |

## Routes

| Path | Page |
|---|---|
| `/home` | Landing page and sign-in |
| `/dashboard` | Chat dashboard (signed-in users) |
| `/admin` | Admin panel (signed-in users; its data requires the admin role) |
| `/auth/callback` | OAuth callback |
| `/test` | Simple page for checking that routing works |

## Project Structure

```
frontend/
├── index.html
├── public/logo.svg
└── src/
    ├── main.tsx                    Entry point
    ├── App.tsx                     Routes
    ├── index.css                   Global styles
    ├── components/
    │   ├── Home.tsx                Landing page
    │   ├── ChatDashboard.tsx       Chat, threads, uploads and code explorer
    │   ├── AdminDashboard.tsx      Users, metrics and pricing
    │   ├── ProtectedRoute.tsx      Redirects signed-out users
    │   └── ui/                     Reusable UI components
    ├── contexts/AuthContext.tsx    Session, plan and role
    ├── hooks/usePricing.ts         Loads the premium plan
    ├── lib/supabaseClient.ts       Supabase client
    └── pages/auth/callback.tsx     OAuth callback
```

## How It Works

- **Sign-in:** Supabase handles OAuth and returns the user to `/auth/callback`. GitHub sign-in requests the `repo` scope so that premium users can manage repositories.
- **Chat:** messages go to `POST /chat/stream`, and the reply is read as newline-delimited JSON with `token`, `end` and `error` events. The GitHub token is sent in the `X-Github-Token` header.
- **Code explorer:** type `show project <project_id> code` in the chat to browse a generated project's files.

## Troubleshooting

- **"Missing Supabase environment variables":** check `.env.local`, then restart the dev server.
- **OAuth fails:** check that the provider is enabled in Supabase and that `http://localhost:5173/auth/callback` is an allowed redirect URL.
- **Chat does not respond:** check that the backend is running and that `VITE_API_BASE_URL` points to it.

## License

[MIT](../LICENSE)
