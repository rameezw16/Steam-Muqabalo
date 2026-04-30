# STEAM Muqablo 2026 — Reimagine Sindh

A simple two-page static website for the STEAM Muqablo 2026 competition.

## Pages

- **index.html** — About page with write-up, vision, timeline, challenge descriptions, and scrollable PDF embed
- **gallery.html** — Photo gallery with lightbox

## How to run

No server or build step needed. Just open `index.html` or `gallery.html` in any browser.

## Adding photos

1. Drop image files (JPG, PNG, WebP) into this folder
2. Open `gallery.html` and find the `images` array near the bottom:
   ```js
   const images = [
     "photo1.jpg",
     "photo2.jpg",
   ];
   ```
3. Add the filename and save — it appears in the grid automatically

## PDF

The competition pack PDF must be named `competition-pack.pdf` and placed in this folder. It is embedded in `index.html` and opens in a new tab via the button below it.

## File structure

```
Steam-Muqabalo/
├── index.html           # About page
├── gallery.html         # Photo gallery
├── competition-pack.pdf # Competition pack (required)
├── photo1.jpg           # Gallery images
└── ...
```
