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
