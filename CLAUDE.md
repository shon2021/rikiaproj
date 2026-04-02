# CLAUDE.md — RiKiA Artist Portfolio

## Project Overview

A static portfolio website for **Riki Alter (ריקי אלתר)**, an Israeli painter specializing in oil and acrylic paintings. The site is in Hebrew (RTL) and enables visitors to browse artwork and send purchase inquiries via WhatsApp.

**Architecture:** Single-file static site — all HTML, CSS, and JavaScript live in `index.html` inside `rikia zip.zip`. No frameworks, no build tools, no backend.

---

## Repository Structure

```
rikiaproj/
├── rikia zip.zip        # Deployable website archive (11 MB)
│   ├── index.html       # Entire site: HTML + <style> + <script>
│   └── images/
│       ├── img_01.jpg … img_25.jpg   # Painting images & artist photo
│       └── painting_final.png        # High-res painting preview (4 MB)
├── README.md            # Empty
└── CLAUDE.md            # This file
```

**To work on the site:** extract the zip, edit `index.html`, re-zip when done.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5, `lang="he" dir="rtl"` |
| Styling | CSS3 — Grid, Flexbox, custom properties, keyframe animations |
| Scripting | Vanilla JavaScript (ES6+) — no frameworks |
| Fonts | Google Fonts: Playfair Display (headings), Inter (body) |
| Contact | WhatsApp Web API (`https://wa.me/`) |
| Hosting | Any static file host (no server required) |

---

## CSS Design System

CSS custom properties defined at `:root`:

```css
--bg:    #f0efec   /* page background (warm off-white) */
--card:  #e8e7e3   /* card/image backgrounds */
--white: #fff
--text:  #1c2b3a   /* primary text (dark navy) */
--light: #4a5568   /* secondary text */
--muted: #8a9bb0   /* muted / labels */
--line:  #dddad3   /* borders and dividers */
```

**Fonts:**
- `"Playfair Display", serif` — headings, titles, artistic text (italic often)
- `"Inter", sans-serif` — body text, labels, navigation

**Responsive breakpoint:** `@media (max-width: 700px)` — mobile layout

---

## Page Sections (in order)

1. **`<nav>`** — Sticky top bar; 3-column grid: left empty, center `.logo` "RiKiA", right `.nav-links`
2. **`.hero`** — Full-viewport (`92vh`) image with Ken Burns animation, frosted-glass text box, CTA buttons
3. **`#gallery` `.gw`** — 3-column painting grid (16 cards), each opens the detail modal on click
4. **`.div-art`** — Decorative section divider
5. **`.gallery-show`** — Auto-rotating 5-image slideshow (30s cycle, CSS crossfade animation)
6. **`.div-fade`** — Second decorative divider leading to About
7. **`#about`** — Two-column: overlapping diagonal images left, artist bio right
8. **`#contact`** — Phone numbers for Orna Kahana and Riki Alter
9. **`<footer>`** — Copyright
10. **`.lb`** (lightbox modal) — Full-screen image viewer with keyboard nav
11. **`.dm-overlay`** (detail modal) — Painting details + WhatsApp inquiry form

---

## JavaScript Architecture

### Image Registry (`I`)
All image paths stored in a single object with short keys:
```js
const I = {
  p1: "images/img_01.jpg",  // painting 1
  p2: "images/img_02.jpg",  // painting 2 (קריעת ים סוף)
  // ...
  hero: "images/img_13.jpg",
  artist: "images/img_12.jpg",
  nyc: "images/img_25.jpg"
};
```
Images are assigned to DOM elements by ID after the registry is declared.

### Painting Data (`PAINTINGS_DATA`)
All painting metadata keyed by the same short keys as `I`:
```js
const PAINTINGS_DATA = {
  "p2": { n: "קריעת ים סוף", w: "140", h: "120", p: "₪650", d: "description..." },
  // ...
};
```
Fields: `n` (name), `w` (width cm), `h` (height cm), `p` (price), `d` (description).

### Gallery Order (`allKeys`)
```js
const allKeys = ["p2","p3","p6","n1","n2","n3","n4","n5","p4","e1","e2","e3","e4","f1","f2","nyc"];
```
Index in this array maps 1:1 to the 16 `.card` elements in the grid. `openDetail(i)` uses `allKeys[i]` to look up data.

### Key Functions

| Function | Purpose |
|----------|---------|
| `openDetail(i)` | Opens detail modal for gallery card at index `i` |
| `dmClose()` | Closes detail modal, restores scroll |
| `dmBg(e)` | Closes modal on backdrop click |
| `dmSend()` | Validates form, opens WhatsApp to both contacts, shows confirmation |
| `ol(i)` | Opens lightbox at index `i` from `LP` array |
| `ln(d)` | Navigates lightbox ±1 |
| `cl()` | Closes lightbox |
| `updateDots()` | Syncs `.gs-dot` active state to `gsCur` |

### Scroll Reveal Animation
Elements with class `.rev` start invisible (`opacity:0; transform:translateY(20px)`). An `IntersectionObserver` adds class `.on` when they enter the viewport, triggering CSS transitions. Cards stagger at 60ms intervals.

### WhatsApp Integration
On form submit, `dmSend()` opens two WhatsApp windows (500ms apart):
- Orna Kahana: `wa.me/972526470624`
- Riki Alter: `wa.me/972525000308`

Message is URL-encoded and includes: name, phone, painting name, dimensions, and purchase intent.

---

## Naming Conventions

The CSS uses **abbreviated class names** throughout:

| Class | Meaning |
|-------|---------|
| `.nl` / `.nr` | Nav left / Nav right |
| `.ci` / `.cn` / `.cp` | Card image / Card name / Card price |
| `.ci-inner` | Inner wrapper for overflow/zoom |
| `.is` | Image status badge (e.g. "in situ") |
| `.ac` | About content column |
| `.ae` / `.an` / `.at` / `.ap` | About eyebrow / name / text / photo row |
| `.api` / `.apt` / `.apn` | About photo image / text / name |
| `.ab` | About "learn more" button |
| `.dm-*` | Detail modal elements |
| `.lb` / `.lbi` / `.lbx` / `.lbn` | Lightbox / inner / close / nav buttons |
| `.gs` / `.gs-dot` | Gallery show slide / dot indicator |
| `.rev` | Reveal-on-scroll element |
| `.sh` | Scroll hint (hero bottom) |

---

## Development Workflow

### Making Changes
1. Extract the zip: `unzip "rikia zip.zip" -d site/`
2. Edit `site/index.html`
3. Re-zip: `cd site && zip -r "../rikia zip.zip" .`
4. Commit and push on branch `claude/add-claude-documentation-R1T4K`

### Testing
Open `index.html` directly in a browser — no server needed. Test:
- Gallery card clicks → detail modal
- Form submission → WhatsApp opens (disable popup blocker)
- Lightbox navigation (arrow keys, buttons)
- Mobile layout at ≤700px viewport
- Scroll reveal animations

### No Build Process
There are no npm scripts, no compilation, no bundling. The file is production-ready as-is.

---

## Key Conventions to Follow

1. **Single file** — keep all CSS in `<style>` and JS in `<script>` tags within `index.html`. Do not split into separate files unless restructuring the entire project.
2. **Hebrew RTL** — all visible text is Hebrew. The `html` element has `lang="he" dir="rtl"`. Maintain RTL layout awareness when adding CSS.
3. **CSS variables** — always use `var(--bg)`, `var(--text)`, etc. for colors; never hardcode hex values that duplicate the design system.
4. **Image keys** — when adding a new painting, add its path to `I`, its metadata to `PAINTINGS_DATA`, and its key to `allKeys`. Then add a `.card` element to the grid.
5. **No external dependencies** — the site intentionally has zero JS dependencies. Do not add npm packages or CDN scripts (Google Fonts is the only exception and is already present).
6. **Abbreviated class names** — match the existing terse CSS class naming style (2-4 chars) for new components.
7. **Painting prices** — all currently set to `₪650`. Update individually in `PAINTINGS_DATA`.
8. **WhatsApp numbers** — `ORNA = '972526470624'` and `RIKI = '972525000308'` are constants at the top of the second `<script>` block.

---

## Contact Information (in source)

- **Orna Kahana (אורנה כהנא):** +972-52-647-0624
- **Riki Alter (ריקי אלתר):** +972-52-500-0308
