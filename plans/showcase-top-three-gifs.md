# ExecPlan: Showcase GIFs and the screenshot index

## Goal

Profile README leads with the real Blood fluid simulation as a standalone GIF,
then the site's top three demos in bloodstack.dev order (bullet, brightwick,
bvid) as GIFs, then the 28 projects as a horizontal list of tiny site
screenshots. Bond and behold feature cards retire. A standing rule records the
capture expectation in `/home/kevin/linux-config/AGENTS.md`.

## Assumptions

- Scope of "each proj shown in readme" = the showcase cards, not all 28.
- Source of motion: bloodstack.dev. bvid uses the site's frame-rate panel
  (user-selected).
- GIFs stay at or under 4 MB, 8 s, 800-960 px so GitHub loads them on mobile
  data.

## Checklist

- [x] Add the AGENTS.md rule with a skill-audit admission record.
- [x] Capture, crop and palette-optimise four GIFs (blood, bullet, brightwick,
      bvid) plus 28 icon crops.
- [x] Swap the catalog for a wrapped icon list; drop the row and feature art.
- [x] Update tests, the render script, the rendering and smoke-test docs.
- [x] Remove unreferenced art and captures.
- [x] Render, run `blood check`, `lint`, `test` and `scripts/render --check`.
- [x] Visual check at 848 and 390 px; verify every image reference exists.

## Decisions

- Uniform 16:9 GIFs (960×540/542) so the showcase row reads as one band; fluid
  re-encoded to 800×372 at 3.9 MB from the 15 fps source frames.
- Icons are 160×96 centre crops of live panels, 13% wide (7 per desktop row),
  30% on phones (3 per row), rows wrap with no `<br>`.
- Captures run on Xvfb with SwiftShader WebGL; bvid and icons via CDP
  `Page.captureScreenshot` with document-space clip coordinates.

## Evidence

- `blood check core app`, `blood lint core app` (0 findings), `blood test core
  app` (11 passed, 0 failed), `scripts/render --check` reproduced all files.
- All 43 `assets/` references exist; `xmllint --noout assets/*.svg` clean.
- GitHub Markdown API render inspected at 848 and 390 px.

## Risks and rollback

GIFs dominate repo weight (~10 MB). Revert the commit to restore the SVG index
and feature cards.
