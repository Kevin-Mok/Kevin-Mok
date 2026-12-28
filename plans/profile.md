# Render Kevin Mok's GitHub profile in Blood

Rebuild the profile from a pinned Blood workspace. Lead with current Blood Stack projects and keep the rendered README usable on GitHub without scripts or third-party images.

## Scope and decisions

- Source is Kevin-Mok/Kevin-Mok main at 3888f6db0165f0293d6d7017cb9932e787c377ad, with no license file. The old Python renderer and its two tests cover an interpolated contribution curve whose markers must land exactly on the path. No other project calls the calendar HTML importer. Retire that interface for a dated, offline public organization snapshot.
- Preserve the existing local README's project and workflow changes in the new copy. Keep the original patch in Git's private directory. Leave the older untracked plan, lessons and bytecode alone. No change to profile pins or organization repos.
- The requested rewrite authorizes the following cards. Use the Blood 0.0.25 pin shared with Behold. No third-party fonts, FFI, live badges, credentials, or background jobs.
- On Dec 28, 2026 GitHub's contribution API returned 21 public Blood Stack repos for Dec 21–27 UTC and daily counts 0, 0, 0, 212, 234, 192, 225. Use the last complete week, distinguish the snapshot from a link to ongoing work, and link specific changes.

## Cards and progress

- [x] Check upstream, profile edits, public links, compiler and contribution data.
- [x] Port curve cases and marker alignment tests first. Check the snapshot and rendering contracts in sibling tests.
- [x] Implement core/activity.blood for series geometry and totals, app/art.blood for the skyline and project illustrations, app/main.blood for Markdown, chart and output.
- [x] Replace Python and the old graph once the renderer works. Document the build, data and visual checks.
- [x] Run scripts/check for each pair, blood check, blood lint, blood test and scripts/render --check. Inspect SVG, GitHub rendering, links, staged diff and public privacy.

## Review and rollback

GitHub can resize and proxy SVG. Keep copy and destinations in accessible Markdown. Compare a clean second render byte for byte. Revert the single profile commit to restore the original renderer and assets. Never publish the private patch.

Blood 0.0.25 on Linux. Initial `blood test core app` on the stubs picked 8, passed 0, failed 8 on assertions. After implementing the series, path, chart and profile text, 6 passed with both art tests still red.

Privacy review caught the former contact address in the public template and its output. Use the portfolio, Upwork and LinkedIn instead. The old dotfiles URL now points to a private archive. The public ai-cli-workflow pin preserves that section.

## Delivery review

Milestone `feat: render the GitHub profile and Blood Stack artwork in Blood`. On Dec 28 the following checks passed with exit 0.

- `scripts/check core/activity.blood 3`, `scripts/check app/main.blood 3`, `scripts/check app/art.blood 2` passed 3, 3 and 2 tests respectively.
- `blood check core app`, `blood lint core app`, `blood test core app` reported a successful check, zero findings and 8 passes with 0 failures. `scripts/render --check` reproduced all four files.
- `xmllint --noout assets/*.svg` accepted all graphics. Chrome displayed the GitHub Markdown API output and local images at 390 and 900 px without clipping. This preview used browser defaults for surrounding text.
- The query in docs/rendering.md reproduced all counts. GitHub confirmed the public repositories, release, gist and author links. The showcase and portfolio responded HTTP 200. The staged diff passed `git diff --cached --check` and `privacy-gate check`.

The profile is ready for one commit. The dated chart requires a deliberate update. GitHub search provides current activity separately.

## Revision · match the Bloodstack site

The first design used unrelated skyline and project illustrations. The new visual baseline is the local Bloodstack catalog, its current 28 entries and the desktop and phone screenshots. The reference checkout is changing independently. Read it without changing it. Keep the profile in Blood and use the live site for WebGL, drawer navigation and demos.

- [x] Compare the existing output with Bloodstack's catalog CSS, wordmark, fluid canvas and screenshots.
- [x] Capture the real background, port the visual and navigation contracts to tests and confirm the published profile fails them.
- [x] Render the new header, numbered project links and activity strip. Remove the previous graphics. Keep public source and personal links accessible.
- [x] Compare at phone and desktop widths, verify all destinations and regenerated files, update documentation and run the profile gates.

Revert this revision to restore dd13f58. The earlier local plan and existing lesson remain separate from this change.

Host launcher minimum changed mid-session. Use the installed 0.0.26 workspace pin and remove the duplicate script override. Re-run all checks on that toolchain.

### Revision results

Milestone `feat: match the Bloodstack site on the GitHub profile`. Chrome captured the ruby fluid in both orientations and three demo panels. The catalog matches Bloodstack 8706608. GitHub has a narrower content area than the desktop site, so show two columns across and switch to full-width links on phones. No WebGL runs in the README.

- Initial `blood test core app` on 0.0.26 gave 3 expected failures for the masthead, catalog and independent navigation. Two follow-up tests failed before adding the phone layout and separate links for the featured changes.
- `scripts/check core/activity.blood 3`, `scripts/check app/main.blood 3` and `scripts/check app/art.blood 4` passed. `blood check core app`, `blood lint core app`, `blood test core app` and `scripts/render --check` exited 0 with 10 passing tests and zero lint findings.
- Compared GitHub-rendered Markdown in Chrome at 1420 and 390 px. Content widths matched 846 and 308 px respectively. Fixed narrow-screen gaps with picture sources. All 56 file references resolve and the live site serves all 28 anchors. `xmllint --noout assets/*.svg assets/index/*.svg` exited 0.

### Follow-up · image alignment

The first published check passed at 1420 and 390 px. Extending it to 320 and 820 px exposed gaps from vertically centering short images inside GitHub line boxes. At 768 px the measured gap was 4.45 px. Chrome’s top alignment reduced it to zero in the header and project grid at 320, 390, 768, 820, 920, 1010 and 1420 px. A new image-alignment assertion failed on the previous README. Rebuild the profile with all images top-aligned and verify the live page at those widths.

The follow-up passed `scripts/check app/art.blood 5`, `blood test core app` (11 passes, zero failures), `blood lint core app` (zero findings) and `scripts/render --check`. All 44 image links use top alignment.
