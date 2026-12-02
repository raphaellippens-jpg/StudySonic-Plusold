# StudySonic+ V2.1 — complete frontend archive

This package is based on the supplied StudySonic V1.9 website archive, with the supplied V1.9-only application added as `v19.html`, `v19.css`, and `v19.js`. It contains the historical application files `v1.html` through `v19.html` and their corresponding assets where supplied.

## Version mapping
- `v1.html`–`v9.html` = V0.1–V0.9
- `v10.html` = V1
- `v11.html`–`v19.html` = V1.1–V1.9

The public boundary is inclusive: the boundary version stays on normal StudySonic. Only versions strictly above it appear in StudySonic+. The default fallback boundary in `config.js` is V1.3.

## Supabase
Uses the StudySonicInf project and browser-safe publishable key in `config.js`. The frontend expects `user_profiles`, `app_settings`, `register_device(p_device_token_hash,p_device_name)`, and `check_version_access(p_requested_version,p_device_token_hash)`. The current database must expose `app_settings.public_boundary` for SonicManage to change the boundary dynamically; if that column is not present yet, the site falls back to `DEFAULT_PUBLIC_BOUNDARY` in `config.js`.

The global `app_settings.latest_plus_version` and per-user `user_profiles.max_version` continue to act as the maximum premium version entitlement through the existing `check_version_access` RPC. The public boundary is a separate setting.

## Deploy
Upload every file in this ZIP directly to the root of the `StudySonic-Plus` GitHub repository. Keep all files together: each release page depends on its matching CSS/JS and the common access guard.

No SQL, Edge Function source, service-role key, or other backend source is included. Do not expose service-role or secret keys.

## Release status
The supplied V1.9 website README marks V1.6, V1.7 and V1.8 as bugged. Those releases are retained in the archive for completeness but are labelled unavailable in the portal.

## Testing
ZIP structure and integrity were checked. The portal has not been live-tested against the Supabase project or deployed GitHub Pages.
