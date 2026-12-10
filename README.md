# Global Military Command

Responsive React + Vite administrative command workspace with an Electron desktop wrapper and a world-map reference interface.

## Features
- Global overview dashboard and geographic region selector
- Personnel directory with add, search, and remove
- Equipment inventory and administrative logistics
- Internal local message centre
- Reports and briefings
- Demo role selector, JSON export, and browser-local persistence
- Responsive desktop and mobile layout
- Electron packaging for Windows, macOS, and Linux

## Run
Requires Node.js 20+.

```bash
npm install
npm run dev
```

Desktop development: `npm run desktop:dev`

Web build: `npm run build`

Desktop installers: `npm run dist:desktop`

## Scope
This is a high-level administrative demo with sample records. It is not connected to military networks or live operational feeds. It excludes real-time targeting, weapons employment, surveillance, live troop tracking, tactical route optimization, and operational mission execution.

## Data and production
Demo records are stored in browser local storage. Role selection is not production authentication. A production deployment requires secured authentication, server-side authorization, a database, backups, and audit retention.
