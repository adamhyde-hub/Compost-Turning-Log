# Compost Turning Log

An offline windrow turning log, lot number tracker, and WSDA/NOP compliance
record-keeping tool, built for field use with no cell service. Runs entirely
in Safari — no app store, no backend, no account.

All data is stored only in this browser, on this device (localStorage).
Nothing is ever sent anywhere. **Export a backup regularly** (Settings →
Backup & Restore) — that JSON file is your safety net if you switch phones,
clear Safari data, or want a copy off-device.

---

## 1. Deploy it so it has a URL (GitHub Pages — free)

You need this hosted at an `https://` address once, so Safari can install it.
After that first load, it works fully offline.

1. Create a free GitHub account if you don't have one: https://github.com/signup
2. Create a new repository (e.g. `compost-log`) — public is fine, this app
   has no server and stores nothing on GitHub itself.
3. Upload all the files in this folder to the repo, **keeping the folder
   structure** (`index.html`, `manifest.webmanifest`, `sw.js`, and the
   `icons/` folder with its 3 images) — drag-and-drop them in on the
   GitHub website's "Add file → Upload files" screen, or use `git push`
   if you're comfortable with that.
4. In the repo, go to **Settings → Pages**. Under "Build and deployment,"
   set Source to "Deploy from a branch," branch `main`, folder `/ (root)`.
   Save.
5. GitHub gives you a URL like `https://yourname.github.io/compost-log/`.
   It can take a minute or two to go live the first time.

(Netlify or Cloudflare Pages work the same way if you'd rather use those —
just drag the folder onto their upload screen.)

## 2. Install it on your iPhone

1. Open the URL from step 5 above in **Safari** (must be Safari, not Chrome).
2. Tap the Share icon → **Add to Home Screen**.
3. Open it from the home screen icon from now on. It now behaves like an
   app — full screen, no browser bar — and will keep working with zero
   signal.

## 3. Updating it later

If you ever want changes made to the app, replace the files in the GitHub
repo and bump the version number in `sw.js` (`const CACHE_NAME = 'compost-log-v2'`,
etc.) so your phone knows to pull the new version next time it has a
connection. Without that bump, your phone will keep using the cached
offline copy.

---

## What's in the app

- **Dashboard** — every active windrow at a glance: day count, last temp
  reading, total turns, total yards distributed, and an automatic
  compliance status.
- **New Lot** — builds your lot number from the same scheme as your 2020
  spreadsheet (`HUC-B1O19A` style), or lets you type one manually. Records
  the date started, method, location/row, and up to 6 initial feedstock
  ingredients.
- **Lot detail**, with four tabs:
  - *Log* — add a dated reading (East/Middle/West probes, or just one),
    turns, watering, and notes. Full history table, editable/deletable.
  - *Feedstocks* — the initial build recipe, plus a running log of later
    additions (e.g. soil added two weeks in) with their own dates/sources.
  - *Distribution* — who got compost, how much, and when — your
    traceability trail.
  - *Close-out* — change status, record a blend into another lot (this
    writes a linked note on both lots), add closing notes, or delete the
    lot.
- **Compliance status** — automatically finds the longest run of days
  where your logged average temperature stayed at or above your threshold
  (131°F by default) and checks whether that run reached your required
  number of days (15) with enough turns logged inside it (5). It tells you
  exactly which date range qualified. This is a record-keeping aid, not an
  official certification determination — the app says so in-app too.
- **Print / Export Report** (on each lot) — a clean, printable record in
  the same spirit as your original Form #1, ready to hand to an inspector
  or save as a PDF via Safari's print dialog. Also exports that lot's log
  as a CSV.
- **Archive** — search/filter every lot you've ever run, active or closed.
- **Settings** — farm info, the NOP/WSDA thresholds (editable, in case your
  certifier specifies something other than 131°F/15 days/5 turns), the lot
  numbering codes (compost types, farm letter, field numbers, windrow
  letters), your standard seasonal recipes for quick reference, and backup
  & restore.

## A couple of judgment calls worth knowing about

- **Compliance calculation** is a practical best-effort tool, not a legal
  determination — it's transparent about its method (there's a "How this
  is calculated" note right on the lot screen) so you and, if it ever comes
  up, an inspector can see exactly how the date range was derived.
- **Initial feedstocks are capped at 6 ingredient rows** at lot creation
  to keep the form fast to fill out one-handed in the field. If a build
  has more than that, just put the rest as a note, or log them as
  "additions" on the same day.
- **Lot number field codes** beyond what your spreadsheet documented
  (it only specified Field 1 = Southeast Field) are left for you to fill
  in under Settings as you formalize the rest of your field numbering.
