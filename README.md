# Pocket Constellations

A tiny sky-doodle app where users create constellations by placing stars on a canvas, connecting them with lines, and naming each pattern with a short myth or caption. Includes a gallery of saved constellations (localStorage), a “random sky seed” generator to spawn starting star fields, and export to PNG for sharing. Clear component boundaries: Starfield Canvas (draw/place/connect), Myth Editor (title + text), Gallery Grid (load/rename/delete), and Controls Panel (seed, colors, snap-to-grid, export).

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
