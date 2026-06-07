# Mitra's Collection — Website

A simple, elegant one-page website for **Mitra's Collection**, a ladies'
accessories shop in Kolkata — cosmetics, gold-plated & artificial jewellery
(to buy and to rent), handicrafts, purses, umbrellas and gifts, plus free
weekly handicraft classes.

It's a static site (plain HTML, CSS and JavaScript — no build step, no
dependencies), so it runs anywhere and is ready for **GitHub Pages**.

## Project structure

```
mitras-collection-website/
├── index.html        # the whole page (all sections live here)
├── styles.css        # all styling
├── script.js         # small interactions (sticky header, mobile menu, scroll reveals)
├── images/           # photos, logo banner and favicon
└── README.md         # this file
```

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `mitras-collection`).
2. Upload **everything inside this folder** to the repository root — so
   `index.html` sits at the top level of the repo (not inside a sub-folder).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Pick the **`main`** branch and the **`/ (root)`** folder, then **Save**.
6. Wait a minute, then your site is live at
   `https://<your-username>.github.io/<repo-name>/`.

> Tip: if you ever want a custom domain (e.g. `mitrascollection.in`), add it
> under Settings → Pages → Custom domain.

## Preview locally before publishing

From inside this folder, run any one of these and open the printed URL:

```bash
# Python (already on most Macs)
python3 -m http.server 8080

# or, if you have Node
npx serve .
```

Then visit `http://localhost:8080`.

## How to edit common things

Almost everything lives in **`index.html`**. Open it in any text editor and
search (Cmd/Ctrl+F) for the text you want to change.

| What you want to change | Where / how |
|---|---|
| **WhatsApp number** | Search for `919431136085` and replace every match. See the note below about the country code. |
| **WhatsApp community / group link** | Search for `chat.whatsapp.com` and replace the link. |
| **Instagram link** | Search for `instagram.com/mitrascollection`. |
| **Google Maps "Get directions" link** | Search for `maps.app.goo.gl`. |
| **Map shown on the page** | Search for `output=embed` and edit the address in that `<iframe src="...">`. |
| **Store hours** | Search for `11:00 AM` (currently "Monday – Sunday, 11:00 AM – 9:00 PM"). |
| **Free classes start date** | Search for `22` / `June` in the "Free Classes" section. |
| **Address** | Search for `Krishna Kunja` / `Dwarir Road`. |
| **Headline / wording** | Just edit the visible text in the relevant section. |

### A note on the WhatsApp number (+91)

WhatsApp links need the **country code** with no `+`, spaces or dashes. The
shop number `9431136085` is an Indian number, so it's written throughout as
**`919431136085`** (i.e. `91` + the 10-digit number). If the number ever
changes, keep this format: country code followed by the full number.

## Replacing or adding photos

1. Put your new image in the `images/` folder.
2. In `index.html`, find the old image name (e.g. `shop-interior-1.jpg`) and
   point it at your new file.
3. Keep file sizes reasonable (ideally under ~300 KB each) so the page loads
   fast on phones.

Current images in use:

- `logo-mark.png` — the brand mark (overlapping-hands dove) shown in the header & footer
- `favicon.png` — square version of the mark, used as the browser-tab icon
- `banner-elevate.jpg` — social-share / preview image
- `shop-interior-1.jpg` — wide "inside the store" band
- `poster-collection.jpg` — rentals section poster (shows the logo)
- `shop-interior-2-crop.jpg`, `shop-front-night.jpg`, `storefront-day.jpg` — gallery

### Changing the logo

The header and footer both use `images/logo-mark.png`, and the browser-tab icon
uses `images/favicon.png` (a square crop of the same mark). To update the logo,
replace those two files (keep the names), or point the `<img class="brand__mark">`
tags and the favicon `<link>` in `index.html` at new files. The "Mitra's /
COLLECTION" wordmark beside the mark is styled text (`.brand__name` /
`.brand__sub` in `styles.css`), not part of the image.

## Notes

- No tracking, no cookies, no external scripts — only Google Fonts are loaded.
# mitrascollection-website
