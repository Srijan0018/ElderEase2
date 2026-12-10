# Web_App — the ElderEase website

React 19 + TypeScript + Vite + Tailwind. Large text, high contrast, keyboard friendly.

| Path | What it does |
| --- | --- |
| `src/pages/` | Landing, sign-in, register, onboarding, dashboard, profile (saved details), documents, settings, activity, extension guide, help, account |
| `src/api/` | API client and provider-status hook |
| `src/auth/AuthContext.tsx` | Session handling (local JWT or Supabase) |
| `src/components/` | Page shell and shared UI pieces |
| `src/styles/global.css` | Global styles (imports `shared/design/tokens.css`) |

Run from the project root: `npm install` then `npm run dev:web` → http://localhost:5173
