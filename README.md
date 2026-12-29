# Tipz.co — Early-Access Landing Page

A premium, one-screen **lead-capture** landing page for Tipz.co. Visitors request
early access via a short form (name, email, interest). The page is deliberately
minimal, dark, and on-brand, and is designed to fit a single screen with **no
vertical scroll** on common desktop, laptop, and mobile viewports.

## Going live: set `KIT_FORM_ID`

Signups go to a Kit form. Near the top of the inline `<script>` in [`index.html`](index.html):

```js
const KIT_FORM_ID = "";
```

- **Empty (default):** review mode. The form checks the email, shows a short loading state, then
  shows the thank-you **without sending anything**, so previews are safe.
- **Set to a Kit form ID** (the number in the form's Kit URL, e.g. `app.kit.com/forms/1234567`):
  live mode. Each signup is posted to that Kit form as `email_address` and `first_name`, plus the
  custom fields `interest` and `interest_detail` (create both in Kit, or Kit drops them).
  Kit's reply can't be read cross-origin, so confirm signups in Kit after the first live test.
  If the Kit form uses double opt-in, new signups must click the confirmation email.

Use a Tipz.co Kit form, not the HITH "Join the Community" form. This repo is served by GitHub Pages
from `main` at `tipz.co`, so merging to `main` publishes. Set `KIT_FORM_ID` in the same reviewed PR.

## Brand implementation
- Approved Tip / Diamond mark from the brand files (`assets/mark-dark-1024.png`), never redrawn, no drop-shadow
- Brand Standards v2.1: Deep Neutral `#0F0B2D` fading toward Black (page background), Electric Purple `#6C00FF` (glow), Orange `#FF6A00` (accent, button, ring)
- Galactic Purple `#35097F` (icons), Midnight Purple `#240759` (text on orange)
- Green `#22C55E` for the "Now live" dot only (Ken, 2026-12-28)
- Inter typography (loaded from Google Fonts + system fallback)
- One-color `Tipz.co` wordmark with an orange period

## Files
- `index.html` — the entire self-contained page (inline CSS + JS)
- `assets/favicon-v2.svg`, `assets/favicon-32.png`, `favicon.ico` (mark on Deep Neutral, aligned to a 16 px grid), `assets/apple-touch-icon.png`
- `assets/og-tipz-v2.1.png` — Open Graph / social preview image
- `assets/logo-primary-dark-1600.png`, `assets/mark-dark-1024.png` — brand assets
- `CNAME` — apex domain `tipz.co`
- `survey/index.html` — studio owner survey at `tipz.co/survey/` (noindex). Answers go to the Google Form "Tipz.co Studio Owner Survey" through `FORM_URL`; if you change a question in the form, match its text and entry ID here

## Deployment
Static, no build step. Served via GitHub Pages at the apex domain `tipz.co`.
Before launch, set `KIT_FORM_ID` and verify HTTPS and canonical root/www routing.
