# Nikah invitation website — Yead & Raisa

A static website (plain HTML, CSS and JavaScript — no build step) with two invitation links:

| Link | Who it is for | Theme | Groom's name |
|---|---|---|---|
| https://yeadraisa.pages.dev/yead  | Groom's side | light blue | Yead |
| https://yeadraisa.pages.dev/raisa | Bride's side | light pink | Ekra |

The root page (`/`) is a small neutral page, so nobody lands on the wrong invitation.

## What the invitation does
1. A sealed envelope tied with an organza ribbon. Tapping anywhere unties the ribbon, opens the flap and slides the card out.
2. A ~30-second watercolor story: Bismillah scene with swans, the names under a flowering arch, and a January 2027 calendar with a heart on the date.
3. The details page with a **Get directions** button (Google Maps) and **Back to envelope**.
Phones set to "reduce motion" skip straight to the details.

## Folder layout
```
index.html, 404.html     neutral landing page
yead/index.html          groom's side
raisa/index.html         bride's side
assets/                  watercolor textures, link-preview images, favicons
```

## Preview locally
```
python3 -m http.server 8000
```
Then open http://localhost:8000/yead/ and http://localhost:8000/raisa/

## Deploy (Cloudflare Pages, free)
- Project name: **yeadraisa** (gives https://yeadraisa.pages.dev; it cannot be renamed later)
- Production branch: **main** · Framework preset: **None** · Build command: **exit 0** · Build output directory: **/**
- Every push to `main` redeploys automatically.
- A domain bought later can be added under the Pages project → **Custom domains**.

## Link previews (WhatsApp / Messenger)
The `og:image` and `og:url` tags in `yead/index.html` and `raisa/index.html` point at `https://yeadraisa.pages.dev`.
If the site ends up at a different address, replace it in both files and push.

## Editing text
All wording is plain HTML inside `yead/index.html` and `raisa/index.html` (search for the text you want to change).
Keep both files in step when changing shared details such as the venue or time.
