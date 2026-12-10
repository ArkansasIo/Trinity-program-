# Global Military Command

Responsive web and desktop administrative command workspace built around the supplied world map.

## Project bundle
The complete React + Vite + Electron source bundle is available in this conversation as `global-military-command-both.zip`. It includes the world map asset, dashboard, map selector, personnel directory, equipment inventory, logistics, communications, reports, administration view, local demo persistence, and desktop wrapper.

## Run
Requires Node.js 20+.

```bash
npm install
npm run dev
```

Desktop development:

```bash
npm run desktop:dev
```

Build web assets with `npm run build`; package a desktop installer with `npm run dist:desktop`.

## Scope
This is a high-level administrative demo using sample records. It is not connected to military networks or live operational feeds. It excludes real-time targeting, weapons employment, surveillance, live troop tracking, tactical route optimization, and operational mission execution.

## Production requirements
The current demonstration stores data in browser local storage. A production deployment still needs secure authentication, server-side authorization, a database, backups, and an audit-retention policy.