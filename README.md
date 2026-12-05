# qd-land-test

A throwaway repo for Quordinator's live check of PR landing (QD-74, run in QD-79). Nothing here is real work.

- `dev` is the integration branch. It is protected: the `ci` check is required, and branches must be up to date before merging.
- `ci` waits 20 seconds, then fails if a file named `FAIL` exists. It doesn't run at all for a pull request that only changes files under `noci/`, so its required check never reports there.
- `scripts/land-live-check.mjs` in the Quordinator repo opens task branches here and lands them with `qd-land.mjs`: a pass, a failing check, a check that never reports (BLOCKED) and a base that moves while it waits (BEHIND).

Safe to delete: `gh repo delete midknightmare/qd-land-test`.
