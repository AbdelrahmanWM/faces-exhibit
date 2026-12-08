# 3 Billion Faces, Zero Consent

A class exhibit for ENGR 392, Concordia University (2026), about Clearview AI and facial recognition. Visitors use **Search Yourself**, a fake face search engine called FaceIndex, and find out what Clearview AI does with photos from the open web. FaceIndex is fictional. The facts are about Clearview AI, and every one is cited on the artifact's Concepts and sources screen.

Plain HTML, CSS and JS. No build step, no frameworks, no external requests. Nothing is uploaded: there is no camera, no file input and no storage.

## Files

| File | What it is |
|---|---|
| `index.html` | Exhibition page: title, launch button, key facts, wall label, screenshots, curatorial statement, link to the future page |
| `search-yourself.html` | The interactive artifact (self-contained, one file) |
| `future.html` | Placeholder for the "Revocable Face (2035)" page |
| `404.html` | "Page not found" page that GitHub Pages shows for bad links |
| `screenshots/` | PNGs of the artifact (1280x800, plus one 390x844 mobile shot), used in the gallery and the report |

## Filling in placeholders

Every placeholder contains the word `PLACEHOLDER`. To find them all:

```
grep -n PLACEHOLDER *.html
```

- **Curatorial statement** (`index.html`, ~500 words): replace the dashed `<div class="placeholder">` under "Curatorial statement" with your `<p>` paragraphs.
- **Revocable Face (2035)** (`future.html`): replace the whole file, but keep the name `future.html` so the links from `index.html` and `search-yourself.html` still work. Keep a link back to `index.html`.

Delete the HTML comment above each placeholder when you replace it. To change the artifact's text, edit the block marked `EDIT CONTENT HERE` at the top of the script in `search-yourself.html`. Check any new fact against a source and add it to the `SOURCES` list.

The wall label is done. Edit it in `index.html` under `<div class="label">`, and keep it in plain language with no citations.

## Handy links

- `search-yourself.html#sources` opens the artifact straight at its concepts and sources screen.
- On the exhibition page, clicking a screenshot opens it larger. Use the arrow keys to move between them and Esc to close.
- The artifact returns to its start screen after 2 minutes without input, so it can run on a kiosk.
- Every screen of the artifact is a step in the browser history, so the browser's back button (or a phone's back gesture) goes back one screen. The on-screen Back buttons do the same. The "← EXHIBIT" badge in the header of every page returns to the exhibition page.

## Publishing

The site is served by GitHub Pages from the `main` branch root. Push to `main` and the live site updates in a minute or two. `404.html` links to `/faces-exhibit/`, so update it if the repo is renamed.
