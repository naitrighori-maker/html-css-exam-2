# 🌴 SUNWAVE — Summer Party Landing Page

A single-page, animated hero section built with pure **HTML5** and **CSS3**, promoting a "Summer Party" beach event. Features a layered sunset scene (sun, clouds, palm tree, van, water) and a sticky navigation bar.

---

## 🎯 Objective

- Design an eye-catching, single-screen event landing page for a summer party.
- Practice CSS **positioning** (`absolute`/`fixed`/`relative`), **z-index layering**, **gradients**, and **keyframe animations**.
- Build a fully responsive **hero section** with a fixed navbar that stays on top while scrolling.
- Recreate a beach/sunset aesthetic using only CSS shapes and layered images (no canvas/SVG illustration).

---

## 🔄 Program Flow

```
index2.html loads
      │
      ▼
style2.css linked (<link rel="stylesheet">)
      │
      ▼
┌─────────────────────────────┐
│         .navbar (fixed)      │  ← logo + menu, z-index: 1000
└─────────────────────────────┘
      │
      ▼
┌─────────────────────────────┐
│         section.hero         │  ← 100vh, dark gradient background
│                               │
│   .sun (circle, top-center)  │
│   .cloud1 → .cloud4           │  ← animated float-in (cloudMove)
│   .content                    │
│     ├─ date/time text        │
│     ├─ h1 "Summer"           │
│     ├─ h1 "Party"            │
│     └─ .btn "Book Now"       │  ← hover color transition
│   .van (bottom, centered)    │
│   .tree (bottom-left)        │
│   .water (bottom strip)      │
└─────────────────────────────┘
      │
      ▼
Rendered in browser → interactive hover states
(button hover, nav link hover) + cloud entrance animation
```

**Layering order (z-index), back → front:**
1. `.hero` gradient background
2. `.sun`, `.cloud` (z-index: 2)
3. `.content` (z-index: 2, text/button)
4. `.van`, `.tree` (z-index: 5)
5. `.water` (bottom strip, no z-index — sits by DOM order)
6. `.navbar` (z-index: 1000, always on top, fixed)

---

## ❗ Problem Statements

| # | Issue Found | Explanation |
|---|---|---|
| 1 | **Missing local images** | `van image.png` and `tree image.png` are referenced with relative paths but not included in the project folder — they will show as broken images. |
| 2 | **Duplicate `.van` class defined twice** in `style2.css` | The first `.van` rule (`width:350px; bottom:40px;`) is completely overridden by the second `.van` rule (`width:500px; height:500px; bottom:-20px;`) later in the file — dead/redundant CSS. |
| 3 | **Invalid CSS property** `size:500px;` in `.cloud1` | `size` is not a valid CSS property; it has no effect and should be replaced with `width`/`height`. |
| 4 | **Missing `cloudMove` / `cloudMove2` `@keyframes`** | `.cloud1` and `.cloud4` reference animations (`cloudMove`, `cloudMove2`) that are never defined anywhere in the stylesheet, so no animation actually plays. |
| 5 | **Unicode "styled" text instead of real fonts** | Headings/date use special Unicode characters (𝓢𝓾𝓶𝓶𝓮𝓻, 𝐀𝐮𝐠𝐮𝐬𝐭) instead of `font-family`/`font-style` CSS — this breaks accessibility, screen readers, and text selection/searchability. |
| 6 | **No responsive design** | Fixed pixel widths (`700px` sun, `500px` van/tree) and absolute positioning will break or overflow on tablet/mobile screens — no media queries present. |
| 7 | **Nav links go nowhere** | All `<a href="#">` placeholders — Home, Contact, Events links don't route anywhere. |
| 8 | **"Book Now" button has no functionality** | It's a plain `<button>` with only a `:hover` style — no click handler, link, or form action. |
| 9 | **Accessibility gaps** | No `alt` text on cloud/van/tree images, no ARIA labels, low contrast in places (e.g., dark gradient behind white/blue text may fail WCAG contrast in some areas). |

---

## 👤 Author

**Project:** Sunwave — Summer Party Landing Page
**Files:** `index2.html`, `style2.css`
**Author:** *(add your name here)*
**Role:** Frontend Developer / Student Project

---

## 🖼️ Output Preview

The rendered page (screenshot below) shows:
- Fixed black navbar with 🌴 SUNWAVE logo and Home / Contact / Events links
- Large yellow sun behind bold "Summer Party" heading with date/time
- Navy "Book Now" button
- Four decorative clouds floating around the sun
- A palm tree and van/bus illustration near the bottom
- A blue "water" strip anchoring the bottom of the hero section

![Sunwave Output Preview](./output-preview.jpeg)

> 📌 Note: In the current output, the `van image.png` and `tree image.png` files are missing from the project, so they render as broken image icons unless replaced with the actual asset files (visible as a bus and palm tree in the reference screenshot, likely sourced from `pngtree.com`).

---

## 🚀 How to Run

1. Keep `index2.html` and `style2.css` in the same folder.
2. Add the missing `van image.png` and `tree image.png` assets to that folder.
3. Open `index2.html` directly in any modern browser (no server required).

---

## 🛠️ Suggested Improvements

- [ ] Add real image assets for van and tree
- [ ] Define missing `@keyframes cloudMove` and `cloudMove2`
- [ ] Replace Unicode "fancy text" with proper `font-family` + `font-weight`/`font-style`
- [ ] Remove duplicate `.van` CSS block
- [ ] Fix invalid `size:500px` property in `.cloud1`
- [ ] Add media queries for mobile/tablet responsiveness
- [ ] Wire up nav links and "Book Now" button to real destinations
- [ ] Add `alt` attributes to all `<img>` tags for accessibility
