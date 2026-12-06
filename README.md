# Musa Khan — Portfolio

**Live portfolio:** [musa.localplayer.dev](https://musa.localplayer.dev/)

A single-page portfolio for Musa Khan, graphic designer and developer in Delhi, India.
One static page serves two bodies of work, switched by the URL hash:

- `#design` — the design portfolio, built around a real-time CRT that cycles eight posters.
- `#tech` — the engineering project list.

## Preview

The site is plain static files in `public/`; there is no build step.

```sh
cd public
python -m http.server 8000
```

Then open <http://localhost:8000>. Any static file server works (VS Code Live Server,
`npx serve public`, Netlify, Vercel, GitHub Pages, …).

Keep `index.html` and `assets/` deployed together at the same root: all asset paths are
relative so the site also works from a subpath.

## Structure

```
public/
├── index.html              page, styles, boot/routing logic, TV viewer
└── assets/
    ├── audio/              three-track background playlist (mp3)
    ├── el/                 cut-out artwork (transparent PNGs)
    ├── fonts/              Helvetica and VCR webfonts
    ├── js/contours.js      silhouette data for the tracking overlay (generated)
    ├── js/GLTFLoader.js    loader matching the pinned three.js r128 build
    ├── js/three.min.js     local r128 copy, used only if the CDN is unreachable
    ├── js/track.js         motion-tracking overlay drawn on canvas
    ├── models/             television_02.glb
    ├── posters/01–08.jpg   design work shown on the TV
    └── Musa_Khan_Resume*.pdf
```

## Editing content

- **Posters** — drop eight JPEGs at `assets/posters/01.jpg` … `08.jpg`, or change the
  `POSTERS` array in the TV script inside `index.html`.
- **Tech projects** — edit the list in `#techWork` in `index.html` (name, one-line
  description, link).
- **Resumes** — replace the PDFs named in `assets/`; both routes are configured in the
  `ROUTES` object.
- **Bio and contact** — the `#about` and `#contact` sections.

## Technical notes

- three.js r128 is loaded from cdnjs, with `assets/js/three.min.js` as an automatic
  fallback if the CDN is blocked. `GLTFLoader.js` is local and must stay on r128.
- Each section is a 16:9 "stage" scaled to cover the screen and centred, so on other
  aspect ratios the edges crop evenly. Phones and portrait tablets (≤1100px wide) switch
  to a stacked layout, set in the `NARROW SCREENS` media query.
- On the contact section the words hang off the phone ("contact" from its left edge,
  "me." from its right), so the gap stays fixed. Change it with `right` on
  `.lay--contact` and `left` on `.lay--me`.
- The poster screen is a 1024×728 canvas textured onto a curved plane in front of the
  TV model, composited with scanlines and a colour spill light sampled from the poster.
- The soundtrack button cycles a three-track playlist (`All Caps`, `20 Min`,
  `Sloppy Joe`) on a loop; the current track name shows on hover. Tracks live in
  `assets/audio/` (filenames are set in the `PLAYLIST` array in `index.html`).
  Hovering the music button shows "now playing: <track>".
- If WebGL is unavailable the viewer falls back to a still poster instead of failing.
- Posters, model and viewer loop are paused while the section is off screen or the tab
  is hidden.
- `prefers-reduced-motion` disables the spin, parallax, flicker and reveal animations.
