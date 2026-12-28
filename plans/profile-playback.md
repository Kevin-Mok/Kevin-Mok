# Smooth profile playback

Keep the four real demo loops, links and responsive layout. Serve animated WebP at 60 fps with existing GIF fallbacks. Use fresh simulation frames and keep each new file below 3 MB.

- [x] Measure existing timing and check GitHub markup.
- [x] Generate and verify animation frames, size and looping.
- [x] Test renderer and responsive source selection in Chrome.

Revert the change to restore GIF-only markup.

## Review

The new source test failed on the original renderer. All 11 tests now pass, with zero lint findings and a matching render. Chrome selected WebP at 1280 and 390 CSS pixels. The four files total 6,154,754 bytes. Check the published profile after push because GitHub rewrites picture sources.
