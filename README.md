# Irene AI — Live OTA Update Server

Live HTTPS Over-The-Air update endpoint for **Irene AI** (`com.irene.ai`).

- **Manifest URL:** `https://happynesssanket-collab.github.io/irene-ota/version.json`
- **Web Bundle:** `https://happynesssanket-collab.github.io/irene-ota/index.html`
- **Live Rules:** `https://happynesssanket-collab.github.io/irene-ota/rules.json`

## How to Push an Automatic Update to Your Phone
1. Edit `index.html` or `rules.json` in this repo.
2. Compute new SHA-256 hashes:
   ```bash
   sha256sum index.html rules.json
   ```
3. Bump `version` and `versionCode` (e.g. `4.3.2` / `432`) and update `sha256` / `rulesSha256` in `version.json`.
4. Commit & push to `main`. Every phone running Irene AI v4.3.1+ will verify SHA-256 and auto-update when online!
