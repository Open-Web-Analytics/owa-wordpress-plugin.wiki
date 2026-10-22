OWA > Settings. A setting marked 1.x or 2.x shows only for that server version. **Save Changes** saves every tab; nothing is stored until you click it.

## General

| Setting | Version | |
|---|---|---|
| OWA Server Version | | 1.x or 2.x (beta). Default 1.x. |
| Enable OWA | | Adds the tracking tag. |
| OWA Endpoint | | The OWA server's URL. Checked with OWA when it changes, and stored as the URL OWA answers at (see [[Setup]]). |
| API Key | 1.x | Your OWA user's API key. |
| Secret Auth Key | 1.x | `OWA_AUTH_KEY` from the server's `owa-config.php`. |
| Application Password | 2.x | From OWA: My Preferences > Application Passwords. |
| Observation Profile | | The Observation Profile to track; the plugin stores its site ID. Labeled Website ID in 1.x. Shown once OWA accepts the credentials. |

Keys and passwords are write-only: the page shows whether one is saved, never its value.

## Tracking

| Setting | Version | |
|---|---|---|
| Track Clicks | 1.x | Clicks on the page. |
| Track Domstreams | 1.x | Mouse movements. |
| Track Named Users | | Sends logged-in users' user names. |
| Don't Track Logged-in Users | | No tag for logged-in users. On by default. |
| Track WP Admin Pages | 1.x | Tags `/wp-admin` pages. |

With 2.x, set tracker options on the OWA server.

## Advanced

| Setting | Version | |
|---|---|---|
| Debug Mode | 1.x | Debug output in the log and the browser console. |

## Not tracked

Previews and the Customizer are never tagged. Logged-in users are not tagged unless **Don't Track Logged-in Users** is off.
