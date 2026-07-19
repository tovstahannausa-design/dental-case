# Lumina Dental — Portfolio Website

A **single-file, zero-dependency** dental practice website built as a front-end portfolio case. All CSS and JavaScript are inlined — no build step, no npm, no framework. Open `index.html` and it just works.

---

## Live Demo

Deploy with GitHub Pages (see below) or simply open `index.html` in any modern browser.

---

## Features

- **Parallax hero** — custom scroll engine drives video scrubbing + sticky section transitions via `requestAnimationFrame`
- **Animated services tabs** — horizontal tabs with top-border timer animation that auto-advances every 5 s
- **Before / After sliders** — pointer-drag reveal with auto-demo on load
- **Testimonials marquee** — three independent rows scrolling at different speeds; static grid on mobile
- **Booking modal** — intercepts all `#book` anchors and opens a lightbox with call CTA
- **Privacy Policy & Terms of Service modals** — full legal content in scrollable overlays
- **Custom cursor** — dot + lagged ring with hover/click states (desktop only)
- **ShinyText headings** — CSS `background-clip: text` shimmer on H1 and H2
- **Mobile hamburger nav** — slide-in panel with smooth-scroll anchor links
- **Confetti on form submit** — canvas-based burst animation
- **Back to top** — resets the custom scroll engine cleanly
- **Favicon set** — SVG + ICO + PNG 16/32/48/180/192/512 + Web App Manifest

---

## Tech Stack

| Layer | Approach |
|---|---|
| Markup | Semantic HTML5 |
| Styling | Vanilla CSS (CSS custom properties, `@keyframes`, `backdrop-filter`, `clamp()`) |
| Scripting | Vanilla JavaScript (ES5-compatible patterns, no dependencies) |
| Fonts | Google Fonts — Playfair Display, Manrope, Inter |
| Images | Cloudinary (responsive image CDN) |
| Video | Cloudinary (MP4, scrubbed frame-by-frame by scroll engine) |

---

## File Structure

```
lumina-dental/
├── index.html          ← source (readable, this is the deployed file)
├── dist/
│   └── index.html      ← minified build (~13% smaller, comments stripped)
├── favicon.svg         ← scalable favicon (SVG)
├── favicon.ico         ← classic favicon (16 + 32 + 48 px bundled)
├── favicon-16.png
├── favicon-32.png
├── favicon-48.png
├── apple-touch-icon.png ← 180×180 for iOS
├── favicon-192.png     ← Android / PWA
├── favicon-512.png     ← PWA splash
├── site.webmanifest    ← Web App Manifest
└── README.md
```

---

## Deploy to GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Set **Source** to `main` branch, root folder `/`
4. GitHub will serve `index.html` automatically — no build step needed

That's it. The site is live in ~30 seconds.

---

## Local Development

No build tools required:

```bash
# Option 1 — Python (built-in)
python3 -m http.server 8080

# Option 2 — Node (if installed)
npx serve .

# Option 3 — VS Code
# Install "Live Server" extension and click "Go Live"
```

Then open `http://localhost:8080`.

---

## Customisation Notes

- **Colors** — all defined as CSS custom properties in `:root` (top of `<style>` block)
- **Content** — all text is inline HTML; search for section IDs (`#hero`, `#services`, `#team`, etc.)
- **Images / Video** — Cloudinary URLs; swap with your own CDN paths
- **Phone / Address** — search for `(847) 392-5174` and `400 W. Rand Rd`
- **Scroll engine** — marked `🔒 НЕ ЧІПАЙ` (don't touch); everything else is marked `✏️` and safe to edit

---

## Browser Support

| Browser | Support |
|---|---|
| Chrome / Edge 90+ | ✅ Full |
| Firefox 90+ | ✅ Full |
| Safari 15.4+ | ✅ Full |
| iOS Safari 15.4+ | ✅ Full |
| Samsung Internet 14+ | ✅ Full |

`backdrop-filter` requires a Chromium or WebKit engine. Firefox renders correctly without blur fallback.

---

## License

This is a **portfolio / demo project**. The design and code are available for reference and educational use. Business name, logo, phone number, and address are fictional placeholders.

Photography via [Pexels](https://pexels.com) & [Unsplash](https://unsplash.com) under their respective free-use licenses.
