# True Seal Roofing — Website

Single-page website for True Seal Roofing (Chris Cooper), Long Sault, ON.
Serving Cornwall & SD&G. Pure HTML/CSS/JS — no build step. For GitHub Pages.

## Files
- index.html   — the whole site (CSS + JS inline)
- images/      — Chris's real roof photos (cropped, brightened, web-optimised)

## Deploy on GitHub Pages
1. Create a new **Public** repo (e.g. `trueseal-roofing`).
2. Upload `index.html`, `README.md` AND the whole `images` folder to the repo root.
3. Settings -> Pages -> Deploy from a branch -> `main` / `/ (root)` -> Save.
4. Live in ~1 min at `https://YOUR_USERNAME.github.io/trueseal-roofing/`

IMPORTANT: `index.html` must sit in the ROOT with the `images` folder beside it,
or the photos won't load.

## Free Quote button
Opens a popup with TWO options:
  1. Call 613-362-8189
  2. Message on Facebook (facebook.com/profile.php?id=61576574997540)
Nothing to activate — both go straight to Chris.

## Signature feature — Roof Anatomy
Interactive exploded diagram (6 clickable layers: deck, ice & water shield,
underlayment, starter/drip edge, shingles, ridge & vents). Each explains what
it is and why it matters. This is the section that justifies Chris's price
against a cheaper quote. Copy lives in the `DATA` array at the bottom of the file.

## No fake reviews
Google currently shows "Be the first to review" — so there are NO testimonials
on this site. Nothing invented. Trust is carried by real facts: 20+ years
experience, local to SD&G, free quotes. ADD REVIEWS AS SOON AS HE HAS THEM.

## Editing
Colours are CSS variables at the top of the <style> block
(--slate #1E2C3A, --red #D7263D, --sky #EEF3F7).

---
Built by **BizzBooster** — https://www.facebook.com/profile.php?id=61586213690864
