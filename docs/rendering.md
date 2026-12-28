# Render the profile with Blood

Run `scripts/render` from the repository root to rebuild [Kevin’s profile](../README.md). The build works offline with [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26), Bash, Clang 19 and LLD on Linux. Set `BLOOD_CC` for a different compatible compiler.

| Layer | Evidence in this repo | Why chosen |
| --- | --- | --- |
| Blood | [Workspace](../workspace.blood), [activity data](../core/activity.blood) | Pin the compiler and keep chart calculations independent of I/O. |
| SVG | [Artwork](../app/art.blood), [brand inputs](../brand/) | Compose the real wordmark, fluid and ink stamps into separate link targets. |
| GitHub Markdown | [Profile and chart](../app/main.blood) | Give the demos, project links and source changes their own keyboard targets and alt text. |

Edit the Blood sources. A clean staging directory keeps obsolete images out of new renders. Direct edits to the generated README and SVG files will be overwritten. Run `scripts/render --check` to compare a new build without replacing the published files.

## Bloodstack reference

The [28-project catalog](https://github.com/blood-stack/bloodstack/tree/87066086c8a67850c5e2fbe38c4aed63f2f64bdb/plans/prototype) provides the order, names, descriptions, wordmark, ink filter, color values and type. The [Hack license](../brand/LICENSE-Hack.md) covers the lettering and subset web fonts. The [fluid simulation license](../brand/LICENSE-blood) accompanies the captured backgrounds.

Chrome captured the real Blood WebAssembly canvas with reduced motion, using the desktop and portrait layouts. The PNG regions in `brand/` are frozen inputs. Blood embeds them and both Hack weights in the header SVGs. Below 701 px, picture sources change the layout to a portrait header and wider icons. GitHub clients that ignore picture sources receive the desktop layout.

## Showcase captures

The four GIFs come from the live site, not hand-drawn art. `assets/blood.gif` records the hero fluid splashing and dragging under the mouse. `assets/bullet.gif`, `assets/brightwick.gif` and `assets/bvid.gif` record the top three catalog demos in site order. `assets/icons/*.png` are 160×96 crops of each of the 28 section panels.

All captures run on a virtual display with Chrome's SwiftShader WebGL, then `ffmpeg` records the X11 display and palette-quantises the cut:

```bash
Xvfb :99 -screen 0 1280x800x24 &
DISPLAY=:99 google-chrome --kiosk --window-size=1280,800 \
  --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader \
  --ignore-gpu-blocklist URL
DISPLAY=:99 ffmpeg -f x11grab -video_size 1280x800 -framerate 15 -i :99 -t 8 clip.mp4
ffmpeg -i clip.mp4 -vf 'crop=1240:700:20:60,scale=960:-1:flags=lanczos,fps=13' \
  -vf 'split[a][b];[a]palettegen=stats_mode=diff[p];[b][p]paletteuse' -loop 0 out.gif
```

Interaction is driven with `xdotool` (move, click, keys), while the bvid and icon captures use `Page.captureScreenshot` over the Chrome DevTools Protocol. Keep each GIF under 4 MB, 8 seconds and 800-960 px wide; re-record when a demo changes. Fluid interaction, game controls and the mobile drawer run on [bloodstack.dev](https://bloodstack.dev/). The README itself runs no JavaScript.

To refresh the catalog, compare `PROJECTS` in `app/art.blood` with the ordered links in the site's `#toc`. Update the headings, tests and affected captures together. Rebuild and verify all link destinations before committing.

## Activity data

The chart is a dated snapshot. It counts Kevin-Mok’s GitHub commit contributions to public repositories under `blood-stack`. The link below it runs a fresh GitHub search. This replaces the Python calendar HTML importer and the old all-account graph. The curve passes through every measured point and stays between adjacent counts.

To reproduce the snapshot with GitHub CLI, run the query below in Bash. It returns the number of repositories and the total for each day with commits. Missing days count as zero. GitHub can recalculate old contributions when default branches or visibility change.

```bash
gh api graphql -f query='
query {
  user(login: "Kevin-Mok") {
    contributionsCollection(from: "2026-12-21T00:00:00Z", to: "2026-12-27T23:59:59Z") {
      commitContributionsByRepository(maxRepositories: 100) {
        repository { nameWithOwner isPrivate }
        contributions(first: 7) { nodes { occurredAt commitCount } }
      }
    }
  }
}' --jq '
[.data.user.contributionsCollection.commitContributionsByRepository[]
 | select(.repository.isPrivate == false and (.repository.nameWithOwner | startswith("blood-stack/")))]
 | {repos: length, days: ([.[].contributions.nodes[]] | group_by(.occurredAt[0:10])
 | map([.[0].occurredAt[0:10], (map(.commitCount) | add)]))}'
```

On December 28, 2026 this returned 21 repositories and 212, 234, 192 and 225 commits on December 24–27. To publish a different week, update the query, counts, dates, repository total and corresponding test expectations together. The query considers up to 100 repositories for the account. Confirm full coverage before using a larger dataset.

## Verification

Run `blood check core app`, `blood lint core app`, `blood test core app` and `scripts/render --check`. Use [the visual checks](smoke-tests.md) after changing the art or links.
