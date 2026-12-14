# OpsDesk frontend

React 19 + TypeScript single-page app (Vite) for the OpsDesk API. See the [root README](../README.md) for the full project, setup and design notes.

```bash
npm install
npm run dev      # http://localhost:5173, talks to http://localhost:4000/api
npm run lint     # oxlint
npm run build    # type-check and production build
```

Set `VITE_API_URL` to point at a different API (the live demo uses the Render-hosted backend).

| File | What it does |
|---|---|
| `src/App.tsx` | Layout, "Acting as" user switcher, filters, paginated item list, stats |
| `src/ItemDetail.tsx` | Item view, edits with version checks, conflict banner, optimistic claim/transition with rollback, concurrency demo buttons |
| `src/CreateModal.tsx` | Create form that sends an `Idempotency-Key`, plus a "submit twice" demo |
| `src/JobsDrawer.tsx` | Background job queue view |
| `src/api.ts` | Fetch wrapper that adds the `x-user-id` header and surfaces API errors |
