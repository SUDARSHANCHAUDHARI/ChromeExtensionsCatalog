# Chrome Extensions Category Audit

Audit date: 2026-08-16

## Summary

- Repositories: 29
- Private: 29
- Public: 0
- Archived: 0
- Root README present: 29/29
- Root LICENSE present: 29/29
- Local repositories with uncommitted changes: 0/29

## Primary languages

| Language | Repositories |
|---|---:|
| JavaScript | 3 |
| Unknown | 26 |

GitHub reports JavaScript for `Reloadr`, `Napr`, and `Purgr`. The other 26 repositories do not currently report a primary language.

## Implementation coverage

- `Reloadr`, `Napr`, `Purgr`, `Declinr`, `Scratchr`, and `Parkr` contain extension implementation files in addition to their documentation and license.
- The other 23 repositories currently contain a root README and LICENSE only.

Implementation coverage is an inventory observation, not a runtime-readiness claim. Napr (`6aa09b0`), Purgr (`2c1230e`), Declinr (`e13f447`), Scratchr (`a6cfcba`), and Parkr (`375fbc2`) passed headless manifest, path, JavaScript syntax, module import, icon, placeholder, and diff checks; none has yet been loaded into Chrome for runtime testing. GitHub's language endpoint still returned no language data for Declinr, Scratchr, or Parkr immediately after their pushes, so the language table remains unchanged pending remote classification.

## Local worktree state

All 29 child repository worktrees were clean when this catalog was created. The catalog process did not edit, stage, commit, stash, or discard child-repository content.

## Scope and limitations

- This is a read-only metadata and repository-state inventory.
- Repository descriptions come from each child repository's README.
- Visibility, archive state, and primary language come from GitHub repository metadata.
- Security, release readiness, Chrome Web Store readiness, and runtime correctness require separate project-level audits.
