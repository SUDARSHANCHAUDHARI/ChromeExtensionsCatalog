# Chrome Extensions Category Audit

Audit date: 2026-08-16

> **Stale:** this audit is dated 2026-08-16 and has not been regenerated. It counts 29 repositories; README.md now lists 31, so the figures below are out of date.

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
| JavaScript | 6 |
| Unknown | 23 |

GitHub reports JavaScript for `Reloadr`, `Napr`, `Purgr`, `Dedupr`, `Jumpr`, and `Driftr`. The other 23 repositories do not currently report a primary language.

## Implementation coverage

- `Reloadr`, `Napr`, `Purgr`, `Declinr`, `Scratchr`, `Parkr`, `Dedupr`, `Jumpr`, `Calmr`, `Zonr`, `Driftr`, `Annotr`, `Shotr`, and `Pastr` contain extension implementation files in addition to their documentation and license.
- The other 15 repositories currently contain a root README and LICENSE only.

Implementation coverage is an inventory observation, not a runtime-readiness claim. Napr (`6aa09b0`), Purgr (`2c1230e`), Declinr (`e13f447`), Scratchr (`a6cfcba`), Parkr (`375fbc2`), Dedupr (`0a9b5d7`), Jumpr (`698eb41`), Calmr (`68e5993`), Zonr (`13e7248`), Driftr (`829e9e5`), Annotr (`99782dc`), Shotr (`b3ea69b`), and Pastr (`06a7e0e`) passed headless manifest, path, JavaScript syntax, module import, icon, placeholder, and diff checks; none has yet been loaded into Chrome for runtime testing. GitHub's language endpoint still returned no language data for Declinr, Scratchr, Parkr, Calmr, Zonr, Annotr, Shotr, or Pastr immediately after their pushes.

## Local worktree state

All 29 child repository worktrees were clean when this catalog was created. The catalog process did not edit, stage, commit, stash, or discard child-repository content.

## Scope and limitations

- This is a read-only metadata and repository-state inventory.
- Repository descriptions come from each child repository's README.
- Visibility, archive state, and primary language come from GitHub repository metadata.
- Security, release readiness, Chrome Web Store readiness, and runtime correctness require separate project-level audits.
