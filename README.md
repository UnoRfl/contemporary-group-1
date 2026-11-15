<p align="center"><img src=".github/assets/banner.png" alt="contemporary-group-1 banner" width="100%"></p>

# What Globalization Has Done For Us

A group study on globalization — how trade, investment, jobs and technology grew the
Philippine economy. Built as an eight-slide presentation that also reads as a normal
web page on a phone.

**Group 1 · The Contemporary World**
Leader: Caine Wesley Francisco
Bermil · Bermudo · De Villa · Francisco · Germina · Rafael · Romualdo · Tolentino · Trinidad

## Live site

> https://**YOUR-USERNAME**.github.io/contemporary-group-1/

Replace `YOUR-USERNAME` with your GitHub username once Pages is switched on
(see *Publishing* below).

## Viewing it

| | |
|---|---|
| **Desktop / laptop** | `←` `→` or `Space` to move between slides. Thumbnail rail on the left. `Ctrl/⌘ + P` prints or saves one slide per page. |
| **Phone or tablet, landscape** | Full-screen deck. Swipe or tap the left/right half of the screen. The ⛶ button goes fullscreen. |
| **Phone or tablet, portrait** | Opens the reading view — the same material as one scrollable page, because a 16:9 slide in portrait puts body text at about 5px. Tap **Slides** for the deck, **Read** to come back. |

The URL tracks the current slide (`#1` … `#8`), so you can link someone straight to
one slide.

## Publishing (GitHub Pages)

1. Create a repository named `contemporary-group-1` (public).
2. Upload `index.html`, `favicon.svg` and `og-cover.jpg` to the root of it.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, folder `/ (root)`, then **Save**.
4. Wait about a minute and open the URL above. Any later upload of `index.html`
   goes live the same way.

Nothing here needs a build step or a server — it is one self-contained HTML file.

### Optional: strict link previews

Chat apps resolve the relative `og:image` fine in practice. If you want the strictly
correct absolute form, edit these two lines near the top of `index.html`:

```html
<meta property="og:image" content="https://YOUR-USERNAME.github.io/contemporary-group-1/og-cover.jpg">
<meta property="og:url"   content="https://YOUR-USERNAME.github.io/contemporary-group-1/">
```

## What's in the file

| File | |
|---|---|
| `index.html` | The whole thing — slides, reading view, styles and scripts, no external requests. |
| `favicon.svg` | Tab icon. |
| `og-cover.jpg` | Preview image used when the link is shared. |

## Performance notes

The deck was rebuilt to hold 60fps. The short version:

- The ambient background blobs animated a large `filter: blur()` forever, on all eight
  slides plus all eight rail thumbnails at once — 38 live Gaussian blurs. The blur is
  visually redundant on a gradient that already fades to transparent, so it's gone, and
  the drift now runs only on the slide you're looking at.
- The drift keyframes were resampled onto a cosine, which puts the original ease-in-out
  motion into the keyframe data and frees the timing function to quantise time. Same
  path and speed, a fraction of the paint work.
- Entrance builds no longer all fire during load; each slide plays its own on arrival.
- The cursor glow is mouse-only now (it used to stick a permanent halo on phones after
  one tap) and measures its own cost on the first mouse movement, stepping its blend
  mode down if the machine can't keep up.

Measured before → after, same machine: **7.7 → 55 fps** idle, **8.5 → 39 fps** while
moving the mouse, p95 frame time **233ms → 33ms**.
