# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start Vite dev server with HMR
npm run build     # Production bundle (outputs to dist/)
npm run preview   # Preview the production build
npm run lint      # ESLint across the project
```

There is no test framework configured. If one is added, update this file.

### Local Supabase

```bash
supabase start    # Start local Supabase (API :54321, DB :54322, Studio :54323)
supabase stop
supabase db reset # Re-run all migrations and seed data
```

## Architecture

This is a **single-page React 19 app** backed by Supabase (PostgreSQL). The entire application lives in `src/App.jsx` (~770 lines) — there is intentionally no component splitting beyond small UI primitives.

### Data layer

A `DB` object at the top of `App.jsx` wraps all Supabase calls. All tables use permissive RLS (`allow all for anon`) — there is no user auth.

Four tables:
- `weekly_logs` — weekly cardio/strength/steps counts, keyed by `week_key` (ISO date of Monday)
- `weight_entries` — daily weight log keyed by `entry_date`
- `health_metrics` — time-series data imported from Apple Health (VO2 max, resting HR, HRV, steps, weight), keyed by `recorded_at`
- `workout_log` — individual workout records with `type` constrained to `'strength' | 'run'`

Writes use Supabase `upsert()` with `onConflict` to make all saves idempotent.

### Week key convention

Weeks are identified by the ISO date (`YYYY-MM-DD`) of their **Monday**. The helper `getMonday()` derives this from any date. All weekly aggregation and upsert logic keys off this string.

### Styling

All styles are inline JS objects. A set of theme constants at the top of `App.jsx` defines the dark color scheme (`BG`, `CARD`, `BORDER`, `ACCENT`, `TEXT`, etc.). Never introduce a CSS file or CSS-in-JS library — extend the existing constants instead.

### Charts

`WeightChart` and `SparklineChart` are hand-rolled SVG components with interactive hover tooltips. There is no charting library. Both components scale data to SVG viewport coordinates internally.

### Workout rotation

Three workout templates (A, B, C) are defined in the `WORKOUTS` constant. The app suggests the next workout by inspecting recent `workout_log` entries and cycling A → B → C.

### Environment

Supabase credentials come from `.env` as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, consumed via `import.meta.env.VITE_*`. Never commit `.env`.

### PWA

Configured via `vite-plugin-pwa` in `vite.config.js`. The service worker auto-updates. App icons and manifest are in `public/`.
