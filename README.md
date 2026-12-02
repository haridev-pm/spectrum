# SPECTRUM 3.0 — Official TechFest Website (HTML / CSS / JavaScript)

> Self-contained version: CSS and JS are built into every .html file. Keep all .html files in the same folder.

Plain static site. **No Node, no build step, no frameworks.**

## Run it
Double-click `index.html`, or serve the folder for a more realistic test:
```
python3 -m http.server 8000      # then open http://localhost:8000
```
(Google Fonts load from the internet; the site still works offline with fallback fonts.)

## Files (all in ONE folder)
```
index.html  about.html  competitions.html  workshops.html  events.html
venue.html  contact.html  register.html  admin.html
event.html     <- ONE details template used by every competition/workshop/event
styles.css     <- all styling (colours are CSS variables at the top)
data.js        <- ★ ALL editable content lives here
common.js      <- navbar, footer, cards, countdown, registration form, validation
listing.js  event.js  admin.js
```
Event pages are opened as `event.html?id=logo-designing` (a static site cannot serve `/competitions/logo-designing` without server rewrites).

## Edit content (all in `data.js`)
- **Event year / dates / countdown:** `SITE.eventYear` (currently **2027** — please confirm), `startMonthDay`, `endMonthDay`, `startTime`, `dateText`.
- **Venue address, map, directions, travel:** `SITE.address`, `mapEmbedUrl` (paste only a `https://www.google.com/maps/embed...` URL), `directions`, `travelInfo`.
- **Contact phone/email & social links:** `SITE.contact`, `SITE.social` (empty `url` shows "coming soon").
- **General coordinators:** `COORDINATORS` array (replace `[Name]`).
- **Event coordinator:** each event has a `coordinator` object; the helper `DEFAULT_COORD` is the placeholder used by all of them. Set per event by adding `{ coordinator: { name, phone, email } }` as the last argument of `comp(...)`/`evt(...)`, or edit the `coordinator` of a `work(...)` result.
- **Add a competition:** copy a `comp("id", "Title", "Category", "Individual|Team|Both", maxTeamSize, "iconName", "short", "description", [rules], "duration", [evaluation])` line in `COMPETITIONS`. The `id` must be unique and URL-safe.
- **Add a workshop:** copy a `work(...)` block in `WORKSHOPS` (duration and seat count are the last two values).
- **Add an event:** copy an `evt(...)` block in `OTHER_EVENTS`.
- Icon names: pen, help, code, layout, bug, image, present, sparkles, brain, shield, bot, map, mic, gamepad, cpu, bulb, star (list in `ICONS` in `common.js`).

## Registration (DEMO)
Each event page has its own form with validation, a unique ID (`SP3-XXX-XXXXXX`), loading, success and error states.
**Registrations are saved only in the visitor's own browser (localStorage). Organisers will NOT receive them.** Do not use the demo to collect real registrations.

To connect a real backend, replace `saveRegistration()` in `common.js` with a `fetch()` POST to your API (the record shape is built in the submit handler). Also move duplicate checks, seat counting and ID generation to the server. Options: Firebase/Firestore, Supabase, Google Apps Script + Sheet, or your own Node/PHP API.

## Admin (`admin.html`) — DEMO ONLY, NOT SECURE
No login; shows data from the current browser only (overview, per-event counts, search/filter, details, CSV export, edit/add events, coordinators). Edits made here are also browser-only. For production: build it behind server-side authentication/authorisation, read registrations from your database, and don't publish this page. Remove `admin.html` and `admin.js` before deploying if unused.

## Deploy
Upload the whole folder to any static host: Netlify (drag & drop), GitHub Pages, Cloudflare Pages, Vercel, or your college web server. Keep the folder structure unchanged.
