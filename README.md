# Russian Rummy Timer ⏱️

A progressive web app that keeps track of whose turn it is in a game of Russian Rummy, with a countdown timer for each player's turn.

**Live demo:** https://russian-rummy.vercel.app

## Features

- Game setup: add the players and choose the turn length
- Per-turn countdown that moves to the next player automatically when time runs out, or on a tap
- Player list that highlights whose turn it is
- Installable PWA with a service worker and an offline page, so it works at the table without a connection
- Game state saved in `localStorage`, and vibration feedback on supported phones

## Tech stack

Next.js (App Router) · React · TypeScript · Tailwind CSS · shadcn/ui (Radix UI)

## Run locally

```bash
pnpm install   # or bun install
pnpm dev
```

Open http://localhost:3000.
