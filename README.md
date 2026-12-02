# 3DS Theme Image Converter

Convert any image to the exact sizes a Nintendo 3DS theme needs. Runs entirely in your browser — your images never leave your device.

**Try it:** https://fatalbert-hue.github.io/3ds-theme-image-converter/

## What it does

- Drop, browse, or paste any image, then frame it for the size you need.
- Drag to reposition, scroll or pinch to zoom, or use the slider.
- Choose fill-crop (fills the frame) or whole-image fit (with a bar colour).
- Download the result as an exact-size PNG or JPG.

## Sizes

Pick any size with the Width × Height boxes, or use a quick-fill preset:

| Preset | Size |
| --- | --- |
| Top screen | 412 × 240 |
| Bottom screen | 320 × 240 |
| App border (large) | 64 × 128 |
| App border (small) | 32 × 64 |
| Folder (closed) | 128 × 64 |
| Folder (open) | 128 × 64 |

Each size keeps its own framing, so you can set up the top screen, bottom screen, borders, and folders without redoing your crop each time. "Download both screens" saves the top and bottom images together.

Note: app borders and folders only show their middle area (large border 36 × 72, small border 25 × 50, closed folder 74 × 64, open folder 82 × 64), so keep the important part of your art centred.

## Why 412 × 240?

The 3DS top screen is 400 pixels wide per eye, but the theme format's top-screen background texture displays at 412 × 240 inside a 512 × 256 texture. Themezer asks for 412 × 240, and that's what this tool produces.

## Use

Open the page, or clone this repo and open `index.html` — it's a single self-contained file with no build step and no server needed.
