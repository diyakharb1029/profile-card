# Diya Kharb — Profile Card

A responsive, single-file personal profile page for Diya Kharb, Software & AI Engineer. Built for the AveFold Software Engineer practical assignment.

**Live:** _add your GitHub Pages link here_

## Features

- **Profile:** name, role, bio, three technical skills, proof points, and links to GitHub, LinkedIn and email.
- **Light/dark mode toggle:** follows the device setting on first visit, remembers your choice, and reveals the new theme as an expanding circle from the toggle.
- **Responsive layout:** two-column editorial layout on desktop; stacked portrait-first layout on mobile. Tested from 360px to 1440px.
- **Projects panel:** expandable list of EthOS, CryptoVault and VectorShift Pipeline Builder.
- **Copy email:** one click copies the address, with a confirmation toast.
- **Interactive 3D glass object:** drag to spin it 360° with momentum, click to make it wobble, and watch it lean toward your cursor. Keyboard accessible.
- **Micro-interactions:**
  - the role label decodes like a terminal readout
  - the letters of the name lean toward the cursor (tap them on touch screens to send a ripple)
  - skill rows reveal the specific tools on hover
  - the portrait is colour-graded warm and drifts with the cursor, becoming more vivid on hover
  - magnetic buttons, and a cursor ring that appears only over the name ("Play") and the 3D object ("Drag")
  - discoverability: small "Hover the name" / "Drag to spin" hints, and an idle demo that ripples the name and nudges the glass until the visitor tries them; the hints disappear for good after first use
  - live India time in 12-hour format
  - the 3D object wobbles when the theme changes

## How to run

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

`profile.webp` and `profile.jpg` must sit next to `index.html`.

## Technical decisions

**Theme system**
- A small inline script in `<head>` sets `data-theme` before the page paints, so there is no flash of the wrong theme.
- Colours are CSS custom properties switched by `data-theme`.
- The device theme is followed live until the visitor picks one; the choice is then saved in `localStorage`.
- The circular reveal uses the View Transitions API, with an instant switch where it isn't supported or when reduced motion is on.

**3D glass object (Three.js)**
- Three.js is loaded as an ES module from a pinned CDN version through an import map.
- **Subresource Integrity:** the import map includes SHA-384 hashes, so the browser refuses to run the library if the CDN file is ever altered.
- The surface morph, cursor bulge and click wobble all run in the **vertex shader on the GPU**. An earlier version recomputed about 6,000 vertices and their normals on the CPU every frame; moving this to the GPU removed that per-frame work.
- Rotation uses quaternions (no gimbal lock), pointer capture while dragging, and inertia that decays smoothly after release.
- **Performance safeguards:** device pixel ratio capped at 2 (1.5 on small screens), a frame-rate cap, lower geometry detail on mobile, and rendering pauses when the tab is hidden or the object is off-screen. It starts only after the page has loaded.
- **Fallbacks:** if WebGL or the CDN is unavailable, a CSS gradient orb appears instead, with no console errors.

**Progressive enhancement**
- The project content is written in the HTML, so it is readable without JavaScript. JavaScript reads that HTML as its single source of truth and renders the interactive version.
- Project cards are built with `textContent`, never `innerHTML`, so content can't inject markup.
- Buttons that need JavaScript (theme, projects, copy email) stay hidden until it runs.

**Accessibility**
- The projects panel uses `aria-expanded`, `aria-controls` and `inert`, so collapsed content is skipped by keyboard and screen readers.
- The 3D object is focusable with a clear label: arrow keys rotate it, Enter or Space makes it wobble.
- `prefers-reduced-motion` disables idle animation, inertia, wobble and reveal effects; manual rotation still works.
- The split-letter name is hidden from screen readers and replaced by a single readable label, so it is announced as "Diya Kharb" rather than letter by letter. The decoding role label works the same way.
- The custom cursor ring is decorative, appears only for mouse users, and is disabled with reduced motion; the normal cursor always stays visible.
- Visible focus styles in both themes, 44px minimum tap targets, "(opens in new tab)" for screen readers on external links, and WCAG AA text contrast.

**Fonts and images**
- Google Fonts load without blocking rendering; size-adjusted local fallbacks stop text from jumping when the fonts arrive.
- The portrait uses WebP with a JPEG fallback, and falls back to "DK" initials if both fail.

## Testing checklist

- [ ] Dark and light themes both look correct
- [ ] Theme choice persists after reload
- [ ] With no saved choice, changing the device theme updates the page live
- [ ] Projects panel opens and closes by mouse and keyboard
- [ ] Copy email copies the address and shows the toast
- [ ] Every control is reachable with Tab and usable with Enter/Space
- [ ] 3D object: drag to spin, click to wobble, arrow keys rotate it
- [ ] On a phone, vertical swipes over the 3D object still scroll the page
- [ ] Reduced motion turns off animations
- [ ] Content is readable with JavaScript disabled
- [ ] Offline or without WebGL, the CSS orb appears and nothing breaks
- [ ] Layouts at 360px, 768px and 1440px, with no horizontal scrolling
- [ ] Lighthouse scores: Performance __, Accessibility __, Best Practices __, SEO __

## Tools

Built iteratively with OpenAI Codex. Final content fixes, the micro-interaction layer and this README were prepared with Claude. Tested in Chrome DevTools and Lighthouse.
