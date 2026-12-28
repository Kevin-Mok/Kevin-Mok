# Render the profile with Blood

Run `scripts/render` from the repository root to rebuild [Kevin’s profile](../README.md) and all three SVGs. The build works offline with [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25), Bash, Clang 19 and LLD on Linux. Set `BLOOD_CC` to use a different compatible compiler.

| Layer | Evidence in this repo | Why chosen |
| --- | --- | --- |
| Blood | [Workspace](../workspace.blood), [activity data](../core/activity.blood) | Keep counts and scaling independent of I/O. |
| SVG | [Artwork](../app/art.blood) | Draw the skyline and project scenes with paths, gradients and deterministic loops. No external fonts or image requests. |
| Markdown | [Profile and chart](../app/main.blood) | Keep descriptions, alt text and links accessible when GitHub scales the artwork down. |

Edit the Blood sources. The binary writes to `target/` and the script copies the outputs into place only after a successful build and render. Direct edits to the README and graphics will be overwritten. Run `scripts/render --check` to compare the build with the published files without replacing them.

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
