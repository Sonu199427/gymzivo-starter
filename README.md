# GYMZIVO Starter (v0.1)

A mobile-friendly, offline-capable prototype for learning and pilot testing.

## Current features
- Add and list members
- Membership plan and start date
- Mark attendance (one per member per day)
- Record manual payment entries
- Dashboard counts
- JSON backup/restore
- CSV member export
- Browser IndexedDB storage
- Basic PWA shell caching

## Important limitations
- Data is stored only in the current browser profile on the current device.
- No cloud database, login, tenant separation, staff roles, server API, multi-device sync, payment gateway, encryption-at-rest or production security yet.
- This is NOT ready for real customer/member data or commercial launch.
- Do not use real member personal data until authentication, access control, privacy controls, encrypted backups and server-side storage are implemented and audited.
- Do not rely on browser storage as the only copy. Export backups regularly.
- The membership active count is a simple estimate based on plan duration, not a complete billing engine.

## Run on Android
A PWA requires HTTPS to install and use its service worker. Easiest route:
1. Create a GitHub repository named `gymzivo-starter`.
2. Upload the contents of this folder to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch, branch `main`, folder `/ (root)`.
4. Open the published HTTPS URL in Chrome on Android.
5. Chrome menu > Add to Home screen / Install app.

GitHub Pages deployment may take a few minutes. Keep the repository public if using the free GitHub Pages plan for a personal project; check current GitHub plan terms before commercial use.

## Backup
Use the app's Backup tab > Download backup. Keep the JSON file in at least two safe places. Import is additive/upsert by record ID and does not delete existing records.

## Next development steps
1. Add proper server-side authentication.
2. Add a PostgreSQL backend and API.
3. Implement tenant isolation and branch permissions.
4. Add reliable offline event queue and conflict handling.
5. Add server-side audit logs and encrypted off-site backups.
6. Add automated tests, security review and restore drills.
7. Review all third-party licences and applicable privacy law before commercial release.
