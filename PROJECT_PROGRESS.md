# Project progress: SAM_Psychrometrics (2027-Q1)

Last updated: 2026-12-29. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show c297924bb5dc3ff3ea41c77b36139afb1abe2f29:PROJECT_PROGRESS.md`.

## Closeout: SAM_Psychrometrics#16 (2027-Q1 bootstrap) - 2026-12-29

- **PR/status:** [SAM_Psychrometrics#16](https://github.com/SAM-BIM/SAM_Psychrometrics/pull/16) merged into `sow/2027-Q1` at `f8bf085dc3d248634f862f05687de345691c3c2a` on 2026-12-29, on the owner's instruction.
- **Work:** agent files restored from Q4 with 2027-Q1 references (stale Q4 wording corrected before merge), progress record started, 3 deferred internal files removed (lists in the PR).
- **Validation:** PR checks passed; post-merge runs: [Build (Windows) success](https://github.com/SAM-BIM/SAM_Psychrometrics/actions/runs/52579420385).
- **Remaining gaps:** no review was posted. Removed files remain on `sow/2026-Q4`.
- **Follow-up:** keep `sow/2027-Q1` open until the end of March 2027, then release to `master` through `release/2027-Q1` without the internal agent files.

## Frozen Q4 reference

- Frozen branch: `sow/2026-Q4` at `c297924bb5dc3ff3ea41c77b36139afb1abe2f29`. Do not commit to it, except a post-merge docs-only closeout the owner has approved.
- Q4 release: `master` at `e6be00d810189a04fac2c6246c34ce7a36eeda4f` after [SAM-BIM/SAM_Psychrometrics#15](https://github.com/SAM-BIM/SAM_Psychrometrics/pull/15) (release PR, merged by the owner).

## Unfinished work carried into 2027-Q1

- The remaining 22 parameter-name deviations stay deferred. Do not rename a published Grasshopper parameter without an approved, runtime-tested migration each.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
