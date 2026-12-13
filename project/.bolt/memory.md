# Project memory

## Product intent & audience

- Quick Note — a personal notes SPA: full CRUD (create, read, update, delete), search by title/content, filter by category/priority, sort newest/oldest, favorite toggling, stats counters.
- Categories: Personal, College, Work, Ideas, Reminders, Others; priorities: Low/Medium/High.
- User originally specified a Flask/SQLite backend, but the app was implemented against a provisioned Supabase (cloud Postgres) database because the environment can't host a Python server. Data persistence is real (no hardcoded samples, no localStorage as primary store). User was informed; possible future migration to Flask/SQLite noted.
- Intended REST contract (from spec, for reference if migrating): GET/POST `/api/notes`, GET/PUT/DELETE `/api/notes/:id`, PATCH `/api/notes/:id/favorite`.

## Brand personality & voice

- Professional productivity app feel: clean, minimal, friendly.
- UI copy: welcoming hero ("Welcome to Quick Note!", tagline about capturing thoughts), helpful empty states, friendly error screen with "Try again".

## Visual design & UX direction

- Soft pastel background; white note cards; purple/lavender/blue accents; rounded corners; smooth animations and transitions; modern typography; clean Lucide icons.
- Responsive across desktop, tablet, mobile.
- Layout: navbar (logo, Home, All Notes, Favorites, About, light/dark toggle) → welcome hero with "+ Create New Note" → create/edit form → notes grid.
- Note cards: title, content, category (each category has its own subtle color), priority badge, created date, favorite star, Edit/Delete buttons.
- Note editor is a popup/modal with validation (title + content required), success toast, form cleared after save; Cancel and Clear actions.
- UX patterns: delete confirmation dialog, toast notifications, loading indicators, empty-state messages, error state with retry, notes refresh without page reload, instant client-side search/filtering.
- Dark and light mode both supported.

## Decisions, constraints & rationale

- Stack: Vite + React + Tailwind + lucide-react (per `.bolt/prompt` global instructions); JSX, `@/` path alias.
- Supabase replaces Flask/SQLite due to hosting constraints; all CRUD verified against live DB.
- Data model fields: id, title, content, category, priority, is_favorite, created_at, updated_at (mirrors the spec's SQLite schema).
- Build and typecheck verified passing.

## Open questions & assumptions

- Whether the user wants to migrate to a self-hosted Flask + SQLite backend later (spec said yes; environment forced Supabase).
- Whether the frontend folder structure should eventually match the spec's plain HTML/CSS/JS layout or stay React-based.
- Exact visual details (specific pastel palette hex values, fonts) not yet pinned down.