# TENANT CONNECT

A mobile-first apartment management **prototype** built with vanilla HTML, CSS and JavaScript. It is designed to publish directly from the repository root on GitHub Pages.

## Quick start

1. Download and unzip the project.
2. Open `index.html` in a modern browser for a quick local preview. Some PWA features require HTTPS or localhost.
3. On GitHub, create a repository (for example, `tenant-connect`).
4. Upload **the contents** of this project folder to the repository root. Keep `index.html`, `app.js`, `styles.css`, `manifest.json`, `service-worker.js`, `.nojekyll`, `README.md` and `assets/` together.
5. In the repository, open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
7. Wait for GitHub Pages to publish. Your URL will normally be:
   `https://YOUR-GITHUB-USERNAME.github.io/tenant-connect/`
   Replace the username and repository name with yours. For a repository named `YOUR-GITHUB-USERNAME.github.io`, the URL is `https://YOUR-GITHUB-USERNAME.github.io/`.

## Android installation

1. Open the published HTTPS website in Chrome on Android.
2. Open Chrome's menu (⋮).
3. Tap **Install app** or **Add to Home screen** (wording depends on Chrome version).
4. Confirm. Tenant Connect will appear on your home screen.
5. For the best offline experience, open the site online once before going offline.

The service worker caches the app shell. Browser support and install prompts vary by device.

## Demo access

- Tenant mode: choose a sample resident from the tenant list.
- Administrator mode: demonstration PIN is **2468**.
- Sample residents: Alex Tenant (B-204), Mary Wanjiku (A-102), Peter Otieno (C-301).
- Sample houses: A-101, A-102, B-204, C-301, C-302.

All sample records are clearly marked in the interface. Use the **Reset demo data** action in the administrator area to restore the original sample dataset.

## What works in this prototype

- Tenant profile selection, dashboard and permitted profile edits.
- Manual M-Pesa payment submissions (amount, transaction reference, date and optional screenshot); admin can verify or reject.
- Maintenance tickets with categories, priorities, optional image, admin response and status changes.
- Building notices: administrator can create, edit and delete; residents can read.
- Community posts and comments; administrator can remove posts.
- Tenant record creation, editing, searching and removal; house assignment and occupancy overview.
- Administrator overview metrics and occupancy chart.
- Browser-local persistence using `localStorage`.
- Responsive mobile-first layout and installable PWA shell.

## Important prototype limitations

**This is not a production tenant-management or payment system.**

- GitHub Pages is static hosting. There is no server or shared database.
- `localStorage` is isolated to one browser profile/device. Changes made by one resident are **not** visible to other residents or the administrator on their devices. Clearing browser data can erase records.
- The tenant selector is a demonstration convenience, **not identity verification**. A user can select another tenant.
- PIN `2468` is visible in the frontend source and is **not secure authentication**. It only gates the demo administrator interface in this browser.
- Local browser data and uploaded photos are not backed up or securely stored. Large image uploads are compressed/resized before being stored, but browser storage limits still apply.
- M-Pesa entries are manual submissions only. No STK push, Daraja integration, bank connection, or automatic transaction verification exists.
- No email/SMS/push notifications, audit log, server-side validation, role enforcement, or cross-device synchronization.
- Do not enter real tenant personal information, identity documents, payment credentials or sensitive financial information.

## Future production architecture

The frontend keeps data operations centralized in `app.js` so a future backend adapter can replace the local repository. A production Supabase implementation should include:

- Supabase Auth with verified tenant identities and secure administrator roles.
- Postgres tables with `building_id` on tenant, unit, notice, payment, complaint, post and comment records.
- Row Level Security policies: tenants can read/update only permitted fields on their own profile and create/read their own submissions; administrators have building-scoped management rights.
- Supabase Storage buckets with private access policies for profile and evidence images.
- Server-side validation, audit logging, rate limiting, backups and appropriate retention/privacy controls.
- Never place a Supabase `service_role` key or other private secret in browser code. Only a public anon key may be used in the frontend, protected by RLS.

Suggested initial entities: `buildings`, `units`, `profiles`, `memberships`, `payments`, `maintenance_tickets`, `notices`, `forum_posts`, `forum_comments`, `audit_events`.

## File structure

```text
tenant-connect/
├── index.html
├── styles.css
├── app.js
├── manifest.json
├── service-worker.js
├── README.md
├── .nojekyll
└── assets/
    └── icon.svg
```

## Local development

No build step or package manager is required. Serve the folder using any static server (for example, VS Code Live Server or `python -m http.server`). Service workers require localhost or HTTPS.
