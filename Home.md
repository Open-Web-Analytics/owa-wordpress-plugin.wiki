The plugin adds the Open Web Analytics (OWA) tracking tag to a WordPress site's public pages. It needs an OWA server, 1.14 or later; it does not install one.

- [[Setup]]: install, connect to OWA, choose what to track
- [[Settings]]: every setting, by version
- [[Multisite]]: one OWA server and password for a network
- [[Page Caches]]: purging cached pages when a site's tag changes

## OWA 1.x and 2.x

The plugin detects which version the OWA server runs and shows only that version's settings. See [[Setup]].

| | 1.x | 2.x (beta) |
|---|---|---|
| Authentication | API key and Secret Auth Key | Application password |
| Tag | OWA's tracker, configured in WordPress | The Observation Profile's tracking bundle |
| Tracker options | In WordPress | On the OWA server |
| Admin pages tracked | Optional | No |
| Multisite network mode | No | Yes |
