# Check the GitHub profile

Rebuild the profile and compare it with [Bloodstack](https://bloodstack.dev/) in Chrome. Check desktop and phone sizes before following the project links.

## Header and showcase

**Action** Run `scripts/render --check` and `scripts/showcase`. Open [Kevin’s profile](https://github.com/Kevin-Mok) at 1420, 820, 390 and 320 CSS pixels.

**Expected** The real droplet logo, Hack lettering and red highlights sit over the ruby fluid. No white seams separate the header links. The ruby fluid animation plays first, then the three project animations (bullet, brightwick, bvid) run side by side on desktop and stacked on phones. In Chrome DevTools, confirm all four selected image URLs end in `.webp`. Each animation loops at a nominal 60 fps. The top bvid row intentionally steps at 19 fps.

## Directory

**Action** Scroll the catalog of 28 tiny screenshots.

**Expected** Seven icons per desktop row (three per phone row), in site order from bullet to bmoi, each with a readable tooltip. Icons stay sharp and load within a second on mobile data.

## Link targets

**Action** Follow the fluid animation, each project animation and a project icon at the start, middle and end of the list.

**Expected** The fluid animation opens the site hero. Project animations and icons open the matching demo. The activity chart links to the organization and author search. The dated graph remains separate from current search results.
