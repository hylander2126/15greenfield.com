# 15greenfield.com — 15 Greenfield Bed & Breakfast

Site for Rick Hyland's property in Hampton, NY (future rental B&B).
Static site: one HTML file, no build step, no dependencies.
Images go in the `images/` folder.

## What's on the page
Hero, The House (story), Rooms (3 cards), Amenities, Gallery,
The Area (nearby / day trips / getting here), Rates & Policies table,
and a working Booking inquiry form.

## Before publishing — the [FILL IN] fields
Every unknown is an obvious highlighted `[FILL IN: ...]` in the page.
Search `index.html` for `FILL IN`. The big ones:
1. One-line hook + house story (Rick's words)
2. Room names, prices, sleeps/bath details (delete a card if fewer rooms)
3. Breakfast details, amenities, pet policy
4. Rates table + cancellation / minimum-stay / payment policies
5. Address (road, ZIP), phone, stay@15greenfield.com forwarding
6. Drive times in The Area section

## Adding photos
Each photo slot is a green placeholder box with an HTML comment above it
showing the exact replacement, e.g.:
  <!-- REPLACE with: <img class="real" src="images/house-front.jpg" ...> -->
Drop photos into `images/` with those filenames and swap the div for
the img tag. Suggested shots: house front (hero), porch/interior,
each room, breakfast table, grounds in a few seasons. Phone photos
are fine; landscape orientation works best.

## Booking form — two options
- **Option A (works today, zero setup):** submitting opens the guest's
  email app with a pre-filled inquiry to stay@15greenfield.com.
  Needs email forwarding set up at Namecheap (below).
- **Option B (recommended once live):** free account at formspree.io →
  create a form → replace the `<form>` tag's handling per the comment
  in the HTML. Inquiries then arrive in Rick's inbox directly, no
  mail app needed. Free tier covers a B&B's volume easily.
- Later, if it grows: a real booking engine (e.g. Lodgify, Airbnb
  calendar sync) can replace the form; the page structure won't change.

## Publish on GitHub Pages (free)
1. Create a repo (e.g. `15greenfield.com`) under Steven's GitHub.
2. Push these files (including `images/`) to the repo root.
3. Repo Settings → Pages → Source: deploy from branch `main`, root `/`.
4. Settings → Pages → Custom domain: `15greenfield.com` (the CNAME
   file does this too). Then enable "Enforce HTTPS".

## Point Namecheap DNS at GitHub Pages
Namecheap → Domain List → 15greenfield.com → Advanced DNS:
- A record, host `@`, value `185.199.108.153`
- A record, host `@`, value `185.199.109.153`
- A record, host `@`, value `185.199.110.153`
- A record, host `@`, value `185.199.111.153`
- CNAME record, host `www`, value `<github-username>.github.io`
Remove conflicting parking/redirect records.

## Email forwarding (free)
Namecheap → 15greenfield.com → Domain → Redirect Email:
`stay@15greenfield.com` → Rick's real inbox.

## Ownership / transfer later
- Domain stays registered to Steven (auto-renew ON) until Rick wants it.
- Transfer: push domain to Rick's Namecheap account (free, instant)
  and/or transfer the GitHub repo to his account.
- Interim: Steven (or Muse) updates the site on request — rates,
  photos, seasonal notes.

## Editing
Open `index.html` in any editor (or hand the folder to Claude Code).
Text, colors (`:root` variables), and layout are all in that one file.
