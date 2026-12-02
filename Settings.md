OWA > Settings. A setting marked 1.x or 2.x shows only when the OWA server runs that version (see [[Setup]]). **Save Changes** saves every tab. Nothing is stored until you click it.

## General

| Setting | Version | |
|---|---|---|
| Enable OWA | | Adds the OWA tracking tag to the site's public pages. |
| OWA Server Endpoint | | The OWA server's URL. **Check** finds OWA there and detects its version. Below the field, the page shows the version found and when it was last checked, with **Check again**. |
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
| Don't Track Logged-in Users | | Logged-in users get the tracker paused, so nothing is sent to OWA, while OWA's heatmap and Domstream player still open on the site. On by default. |
| Track WP Admin Pages | 1.x | Tags `/wp-admin` pages. |

With 2.x, set tracker options on the OWA server.

## Advanced

| Setting | Version | |
|---|---|---|
| Debug Mode | 1.x | Debug output in the log and the browser console. |

## Not tracked

Previews and the Customizer are never tagged. Admin pages are tagged only in 1.x, with **Track WP Admin Pages** on. Logged-in users are not tracked unless **Don't Track Logged-in Users** is off.
