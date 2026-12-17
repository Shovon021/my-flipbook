# My Flipbook

A virtual flipbook that looks and feels like a real printed magazine on a
phone. Plain HTML, CSS and JS — one static site, no build step.

- Designed for **landscape**. In portrait it shows an animated
  "Please rotate your phone" screen, and the book opens by itself once the
  phone is turned sideways.
- **Tap to open** requests fullscreen and locks landscape where the browser
  supports it (Android). On iPhone, rotate the phone manually — the rotate
  screen handles it.
- Starts as a closed book (front cover only, centred), opens into two-page
  spreads with a centre spine shadow, and ends on the back cover alone,
  centred. Turning backwards reverses this exactly.
- Real paper page turns with [StPageFlip](https://github.com/Nodlik/StPageFlip):
  pages bend and curl, follow your finger, show their back side, and cast a
  dynamic fold shadow. Drag, swipe or tap. Hard covers, soft inner pages,
  soft paper sound.

## Adding your photos

Put your photos in the **`pages`** folder with exactly these names
(all lowercase, `.jpg`):

| File | Page |
| --- | --- |
| `pages/cover.jpg` | Front cover |
| `pages/01.jpg` | Inner page 1 |
| `pages/02.jpg` | Inner page 2 |
| `pages/03.jpg` … `pages/08.jpg` | Inner pages 3–8 |
| `pages/back.jpg` | Back cover |

Rules:

- **Missing files stay blank.** With no photos at all you get a front cover,
  8 blank off-white inner pages and a back cover.
- **More pages:** keep numbering — `09.jpg`, `10.jpg`, `11.jpg`, … up to
  `40.jpg`. The book detects them automatically. If the inner page count is
  odd, one blank page is added so the spreads stay even.
- **Size:** pages are **2:3** (for example 1000 × 1500 px). Each photo fills
  the whole page (`object-fit: cover`), so a photo with a different shape is
  cropped in the middle, never stretched.
- Keep file sizes reasonable (roughly under 500 KB each) so the book opens
  fast on a phone.

### From your phone (GitHub app or browser)

1. Open this repository on GitHub and tap the **`pages`** folder.
2. Tap **Add file → Upload files**.
3. Choose your photos. Before uploading, rename each photo to its page name
   (`cover.jpg`, `01.jpg`, `02.jpg`, …, `back.jpg`) — or rename it in GitHub
   after uploading by opening the file and tapping the pencil / rename option.
4. Tap **Commit changes**.
5. Wait 1–2 minutes for GitHub Pages to update, then open the flipbook link
   again. If you still see the old pages, close the tab and reopen it.

To replace a photo, upload a new file with the same name and commit. To make
a page blank again, delete its file from the `pages` folder.

## Running it locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly from disk also works for the blank book, but
photos in `pages/` need the local server (or GitHub Pages) to load.

## How it works

- `index.html` — the whole flipbook (markup, styles and script).
- Page turns: StPageFlip 2.0.7 from the jsDelivr CDN, configured with
  `showCover: true`, `usePortrait: false` and an even total page count.
- `pages/` — your photos, loaded automatically by name.
- Paper sound is synthesised with Web Audio; there is no audio file.

StPageFlip is MIT-licensed by Nodlik.
