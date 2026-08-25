# Moodstrip

A mood-based color palette generator. Type a word, get five colors tuned to work together (background, surface, text, primary, accent), plus a live mockup card so you can see how the palette actually behaves in a UI, not just as swatches on a page.

**[Live demo →](#)** *(update this link once deployed to GitHub Pages)*

## How it works

- A set of moods (`calm`, `moody`, `feral`, `nostalgic`, etc.) map to hand-tuned palettes rather than raw color math, so the results look art-directed instead of random.
- Any other word runs through a deterministic hash → HSL generator, so it still produces a coherent, repeatable palette even for words that aren't in the curated list.
- Click any swatch to copy its hex code to your clipboard.

## Stack

Vanilla HTML/CSS/JS. No build step, no dependencies. Fonts are pulled from Google Fonts (Space Grotesk, IBM Plex Mono, General Sans).

## Run it locally

Just open `index.html` in a browser. No install needed.

## Deploy to GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Set the source to the `main` branch, root folder.
4. Your live link will appear at `https://<username>.github.io/<repo-name>/`.
