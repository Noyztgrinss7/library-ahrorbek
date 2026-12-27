# Marginalia V9 validation

## PDF publication
- Twelve original fictional short editions, each five PDF pages (illustrated cover and four story pages), totaling 60 pages.
- All twelve PDFs reopened successfully; text extraction, page count, final 'THE END' marker, page-image generation, and text bounding boxes verified.
- All 60 page layouts visually inspected through generated previews/contact sheets.
- Reader exposes twelve Collection PDF links. Actual Chrome-compatible Chromium download of The Silent Valley matched its PDF source byte for byte. Page 2 rendered, spread mode displayed two pages, selectable text mode and Zoom + worked, page 5 selected, and reading progress persisted after reload.
- Compass recommendation PDF opened the correct volume.
- Mobile reader 390px viewport had no horizontal document overflow.

## Compass interaction
- Actual mouse drag: north to east (90°, Noon in Ashes), east to south (180°, The Blue Hour), south to west (270°, The Green Road).
- Actual touch-event drag in mobile Chromium: north to east (90°, Noon in Ashes).
- Pointer capture, continuous angle, damping, nearest-bearing snap, recommendation and PDF link exercised.

## V8 scroll regression preserved
- Test used offline file URLs and emulated reduced-motion preference.
- Sticky Three.js scene travel: 2430px at 1440×900.
- Wheel at 16%: cover at 79.90°, both pages closed.
- Wheel at 52%: cover 180°, first leaf 91.32°.
- Wheel at 98%: all three hinges at 180°.
- Reverse wheel to 0%: cover and pages all returned to 0°.
- No uncaught page JavaScript errors. TypeScript build and scroll maths tests passed.

The PDFs are new short fiction, not the archive's imagined full-length novels. Tests used Chromium in an automated local environment, not the user's specific device.
