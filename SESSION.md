# AutoShine Detailing & Spraypainting — Session Notes

## Project info
- **Location:** `C:\Users\Administrator\autoshine`
- **GitHub:** https://github.com/TysonCoding-Sudo/autoshine (public, branch `main`)
- **Stack:** Plain HTML + CSS + vanilla JS (no build step). Serve with `python -m http.server`.
- **Business:** AutoShine Detailing & Spraypainting — 838 Allemansdrift, Mbibane, 0449 (Mpumalanga)
- **Phone / WhatsApp:** 066 296 8646 (`+27662968646` — set in `js/main.js` CONFIG)

## Commit history
| Commit | What |
|---|---|
| `33e9df5` | Initial single-page site build |
| `db9b52d` | Gallery: stock photos replaced the hand-drawn SVGs |
| `5a1561c` | Perf pass: removed blur/will-change/backdrop-filter jank, rAF smooth scroll, throttled tilt/magnet |
| `2898219` | Neon neumorphic redesign, hero 3D bg removed, gallery photo placeholders |

## Current theme (as of 2898219)
- Dark neumorphism: base `#12141a`, cards `#1d212c` with raised dual shadows (`--shadow-soft`) and inset wells (`--shadow-inset`)
- Brand gradient: cyan `#22d3ee` → violet `#a78bfa` (`--gold-grad` alias kept; `--gold` = cyan)
- Micro-accents: pink `#f472b6`, lime `#a3e635`

## Gallery placeholders (TODO list for photos)
Placeholders live in `images/gallery/` — folder currently EMPTY. Each gallery figure shows the expected filename:

1. `images/gallery/ceramic-coating.jpg` — Ceramic Coating
2. `images/gallery/spray-painting.jpg` — Panel Respray
3. `images/gallery/leather-revive.jpg` — Leather Revive
4. `images/gallery/headlight-glow.jpg` — Headlight Glow
5. `images/gallery/machine-polish.jpg` — Machine Polish
6. `images/gallery/engine-bay.jpg` — Engine Bay Detail

**To add a photo:** drop the file into `images/gallery/` with the name above, then in `index.html` replace:
```html
<div class="gallery__ph">...</div>
```
with:
```html
<img src="images/gallery/<name>.jpg" alt="<describe>" width="400" height="300" loading="lazy" decoding="async" />
```
(4:3 ratio, ~1200x900 works best. The CSS `.gallery__ph` rule can stay — it only applies to the placeholder.)

## Key behaviour notes
- Brand/phone/WhatsApp config in `js/main.js` top (`CONFIG`)
- Contact form opens WhatsApp with a pre-filled message (no backend)
- Smooth scroll is JS rAF-based (750ms ease-in-out) — respects `prefers-reduced-motion`; CSS `scroll-padding-top: 84px` handles anchors
- Tilt / magnetic effects are rAF-throttled; custom cursor desktop-only
- Below-fold sections use `content-visibility: auto` for paint skipping

## Related / old repo
- `C:\Users\Administrator\autoshine-detailing` — old React/Vite 3D glassmorphism AutoShine build; NovaAI commits were removed via force-push (history now ends at the AutoShine build + App.css fix). Repo: `TysonCoding-Sudo/autoshine-detailing`. Kept as a fallback/experiment — NOT the live site.

## Ideas not yet done
- Real photos in gallery (above)
- Favicon, Open Graph meta, sitemap (SEO)
- Deploy via GitHub Pages / Vercel when client approval reached