# Marginalia — React + TypeScript + Three.js (V9)

## Open the finished website (no installation)
1. Extract the entire ZIP to a folder.
2. Double-click **index.html** in Chrome or Edge.
3. Scroll normally down from the book carousel. The selected book appears closed; continue scrolling to open the cover and turn the two curved pages. Scroll upward to reverse the same animation.

All four pages, illustrations, fonts and the compiled JavaScript are local. No CDN, API key or live server is required. Modern browser and WebGL 2 recommended. The scroll-driven DOM fallback is used if WebGL cannot initialize. V9 deliberately keeps the direct scroll-controlled book animation active even when Windows or the browser enables Reduce Motion. The footer’s Effects toggle optionally reduces decorative motion without disabling the book. The on-screen percentage indicates the real book scroll position.

## Edit the project
- Node.js 20+ recommended.
- Run `npm install` in this folder.
- Run `npm run build` to type-check and rebuild **app.js**.
- Run `npm run dev` to host the finished website locally.
- Run `npm run test:math` for the scroll-pose and flexible-page geometry checks.

### Source
- `src/main.tsx` – React pages, reading list, compass, timer, cursor and scroll reveal
- `src/Shelf.tsx` – horizontal book carousel
- `src/BookScene.tsx` – Three.js WebGL mesh scene, native-scroll progress, camera and page turns
- `src/math.ts` – scroll phases, easing and continuous paper-arc geometry
- `src/textures.ts` – cover and paper illustration/text textures
- `src/data.ts` – original fictional book catalog
- `styles.css` – responsive editorial design, 600ms hover effects
- `app.js` – prebuilt production React/Three.js bundle, included for offline use

The entire scroll scene reads the browser's actual document position every animation frame, with no button, global wheel interception, or external scroll-animation dependency. The carousel accepts horizontal trackpad gestures, Shift+wheel, arrow buttons and drag. Normal vertical scrolling is always native. The 3D stage pins to the viewport for a range of at least 2200px of desktop scroll travel (1500px on mobile). Book cover and two independently curved sheets respond reversibly to scroll progress.

All twelve titles, writers and synopses are fictional. The reading list is stored in the browser (file-URL storage behavior may differ between browsers). The reading timer runs locally and silently.


## V9 digital editions and compass
- Each of the twelve fictional archive titles now includes a new original, complete short-story edition in English. The PDF has five pages (cover + four story pages). These are **short adaptations**, not the fictional 200–300-page archival editions.
- Select **Read PDF** in Collection, the home book summary, the detail view, or the compass recommendation. The offline reader displays the PDF's actual rendered pages and offers single or double spread, selectable Text mode, zoom, page navigation, reading-progress persistence, Open PDF and Download PDF.
- Drag the compass needle or its inner dial freely in either direction. Pointer capture works with mouse or touch, a damped animation tracks your movement, and release snaps to the closest of four moods. Keyboard arrow keys and mood buttons also work.
- The existing V8 scroll-driven Three.js book remains unchanged in its physics, and works even when the OS requests reduced motion. New effects are confined to decorative sections.
- The PDF source stories live in `src/stories.json`; `scripts/generate-books.py` can regenerate the PDFs and exact page previews using ReportLab, Pillow and PyMuPDF (`python -m pip install reportlab pillow pymupdf`).
