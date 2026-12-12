# 3 Billion Faces, Zero Consent

A class exhibit for ENGR 392, Concordia University (2026), about Clearview AI and facial recognition. Visitors use **Search Yourself**, a fake face search engine called FaceIndex, and find out what Clearview AI does with photos from the open web. FaceIndex is fictional. The facts are about Clearview AI, and every one is cited on the artifact's Concepts and sources screen.

Plain HTML, CSS and JS. No build step, no frameworks, no external requests. Nothing is uploaded: there is no camera, no file input and no storage.

## Files

| File | What it is |
|---|---|
| `index.html` | Exhibition page: title, launch button, key facts, wall label, screenshots, curatorial statement, link to the future page |
| `search-yourself.html` | The interactive artifact (self-contained, one file) |
| `future.html` | "Revocable Face (2035)", the speculative future design: a 2035 product page, then a 3-step simulation like the search page (face key that expires and cancels, FRIES consent requests, public search log), an ending, and a "Why each feature" rationale and sources screen |
| `404.html` | "Page not found" page that GitHub Pages shows for bad links |
| `screenshots/` | PNGs of the artifact (1280x800, plus one 390x844 mobile shot), used in the gallery and the report |

## Filling in placeholders

Every placeholder contains the word `PLACEHOLDER`. To find them all:

```
grep -n PLACEHOLDER *.html
```

- **Curatorial statement** (`index.html`, ~500 words): replace the dashed `<div class="placeholder">` under "Curatorial statement" with your `<p>` paragraphs.
- **Revocable Face (2035)** (`future.html`): done. Screenshots for the report: `screenshots/11-future.png` to `15-future-end.png`. To retake one, open `future.html?shot=s-key&done` (steps: `s-start`, `s-key`, `s-ask`, `s-log`, `s-end`, `s-src`; `&done` shows step 1 after cancelling). `shot` turns off animation and shows the step finished.

Delete the HTML comment above each placeholder when you replace it. To change the artifact's text, edit the block marked `EDIT CONTENT HERE` at the top of the script in `search-yourself.html`. Check any new fact against a source and add it to the `SOURCES` list.

The wall label is done. Edit it in `index.html` under `<div class="label">`, and keep it in plain language with no citations.

## Handy links

- `search-yourself.html#sources` opens the artifact straight at its concepts and sources screen.
- On the exhibition page, clicking a screenshot opens it larger. Use the arrow keys to move between them and Esc to close.
- The artifact returns to its start screen after 2 minutes without input, so it can run on a kiosk.
- Every screen of the artifact is a step in the browser history, so the browser's back button (or a phone's back gesture) goes back one screen. The on-screen Back buttons do the same. The "← EXHIBIT" badge in the header of every page returns to the exhibition page.

## Publishing

The site is served by GitHub Pages from the `main` branch root. Push to `main` and the live site updates in a minute or two. `404.html` links to `/faces-exhibit/`, so update it if the repo is renamed.
