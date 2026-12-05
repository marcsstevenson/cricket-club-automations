# Repository rules

## Deploying the game day app

- Deploy only from `main`, unless Marc explicitly says otherwise. Merge the change into `main` first, then run `npm run deploy` in `automations/src/game-day-form` from a clean checkout of `origin/main`.
- Never deploy from a feature branch. A branch deploy that isn't merged gets silently reverted by the next deploy from `main` (this happened to the fixture-by-team fix between 21 Nov and 5 Dec 2026).
