# this & that.

For all the little things. A local-first, installable everyday notebook by whatif-lab.

## v1.1.2

Visible installed version, a one-time release notice, an Update available banner, an Update now button, and Settings > About > Check for updates. From this version onward, new workers wait until accepted or all old app windows are closed. Checks occur on launch, return to the app, online events and once per minute while visible. The previous version cannot show the new banner; close all old app windows and reopen after deployment to get v1.1.2. If necessary close again after the worker has downloaded. Do not clear website data. Personal storage key and schema are unchanged. The notice uses a separate local key. Update prompts are in-app, not background push notifications.

## v1.1.1

Budget > Categories > Manage lets you hide or show categories on the dashboard without deleting any records. Gas is available in the full category list by default (initially hidden unless already present in your data). Hidden categories remain available for expenses and budget limits; existing spending and limits still count in totals. Custom categories can be created using New category. Dashboard visibility is stored locally and included in backups. Previous reminders, themes, notebooks, expenses and budgets are preserved by the unchanged storage key and compatible schema.

## v1.1.0

Things to Remember: one-time, weekly, monthly and annual events; configurable advance alerts; optional best-effort notifications while the app runs; individual ICS calendar export with recurrence and alarm. Calendar apps may ignore imported alarms or recurrence rules: verify both after import. Calendar copies do not sync with this app; editing or deleting a reminder requires separately updating imported calendar events. On-device notification delivery while the PWA is closed is not supported without external scheduling infrastructure. Old backups migrate automatically with an empty reminder list.

## v1.0.1

Four color themes (Sage, Warm Paper, Soft Pastel, Slate), independently selectable Light/Dark/Match device mode, and optional matching of default notebook colors. Existing saved notebook colors and data are retained.

Eight ready-to-use notebooks: Groceries, Household, To-do, Errands, Wishlist, Restock, Packing List and Meal Plan. Create additional notebooks, customize colors/icons, pin, hide and reorder them. Quick Jot, shopping mode, optional prices and quantities, receipt-based budget tracking (CAD), completed item history, and JSON backup/restore are included. No external libraries, accounts, analytics, or backend.

## Deploy with GitHub Pages

1. Create `whatif-lab/this-and-that` as a public repository (GitHub Free).
2. Extract the release ZIP and upload the contents directly to the root of the `main` branch, not the enclosing folder. Commit changes.
3. Open Settings > Pages > Build and deployment. Choose Deploy from a branch, `main`, `/(root)`, then Save.
4. When the deployment succeeds, open the published URL shown in Pages, expected to be `https://whatif-lab.github.io/this-and-that/`.
5. Install the web app through Safari > Share > Add to Home Screen on iPhone (Open as Web App if shown), or Chrome > menu > Install app / Add to Home screen on Android.

The `.nojekyll` file is optional for this plain static site; if a file picker hides it, upload the other files and create an empty `.nojekyll` file in GitHub if needed.

## First-use checks

- All eight default notebooks are visible; add an item in Groceries and another in Household.
- Open Shopping, check one item, finish shopping, enter a receipt total, and verify the unchecked item remains and one expense appears.
- Set a budget and confirm remaining balance. Reload to verify data persistence.
- Export a backup, add a temporary item, then restore the backup and verify that item is gone. Restore replaces current data.
- After loading online and allowing the service worker to install, test opening offline.

## Privacy and updates

All data is stored locally in browser storage under the stable key `whatif-lab.this-and-that.data`. No cloud sync. Backups are plain JSON containing your personal data; keep them private and do not commit them to GitHub. Browser storage can be cleared or evicted, and separate installations/browsers may not share data. No encryption or PIN lock in this release. Due dates are recorded. True server-driven background push is not implemented. Biweekly periods are fixed 14-day cycles anchored to January 5, 2026. A shopping receipt is assigned to one selected budget category; individual estimated prices do not create expense entries.

Before an update, export a backup. Preserve the URL, storage key, and schema compatibility. Increment VERSION in `app.js`, update the release-description text, increment CACHE in `sw.js`, and match the versioned app.js URL in `index.html` and the worker FILES list for every future release. Do not clear site data to force an update. Close and reopen the web app when a new service worker becomes active.

## Status

Reminder and theme update. Full device and deployment testing required before relying on it for important records.
