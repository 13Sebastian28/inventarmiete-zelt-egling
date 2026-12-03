# Inventarmiete Zelt Egling GbR

PWA für Kalender, Vermietungen und Inventarverwaltung.

## Dateien
- `index.html` – App
- `manifest.json` – PWA-Manifest
- `service-worker.js` – Offline-Cache
- `logo-egling.png` – Logo für den Kalenderkopf
- `icon-192.png`, `icon-512.png` – App-Icons

Die App nutzt Supabase. Der Publishable Key ist absichtlich clientseitig; Zugriffe werden durch Supabase Auth und RLS geschützt. Secret-/Service-Role-Schlüssel gehören niemals in dieses Repository.
