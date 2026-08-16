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
| JavaScript | 2 |
| Unknown | 27 |

GitHub reports JavaScript for `Reloadr` and `Napr`. The other 27 repositories do not currently report a primary language.

## Implementation coverage

- `Reloadr` and `Napr` contain extension implementation files in addition to their documentation and license.
- The other 27 repositories currently contain a root README and LICENSE only.

Implementation coverage is an inventory observation, not a runtime-readiness claim. Napr passed headless manifest, path, JavaScript syntax, module import, icon, placeholder, and diff checks at commit `6aa09b0`; it has not yet been loaded into Chrome for runtime testing.

## Local worktree state

All 29 child repository worktrees were clean when this catalog was created. The catalog process did not edit, stage, commit, stash, or discard child-repository content.

## Scope and limitations

- This is a read-only metadata and repository-state inventory.
- Repository descriptions come from each child repository's README.
- Visibility, archive state, and primary language come from GitHub repository metadata.
- Security, release readiness, Chrome Web Store readiness, and runtime correctness require separate project-level audits.
