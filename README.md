# aimirah.mixtape

The full Claude Code component catalogue for aimirah.mixtape — 2,130 components at a pinned
upstream commit, browsable with ranked search, filters, a windowed pager, and a single-file
bundle that stays under budget (≤ 550 kB raw / 150 kB gzip).

- App, generator scripts and docs: [`aimirah-mixtape/`](aimirah-mixtape/README.md)
- Minimal shared workspace package it builds against (`@aimirah/shared`): [`shared/`](shared/)
- Regression suite: `npm test` (runs `tests/mixtape-catalog.test.ts` and `tests/shared-storage.test.ts`)

```bash
npm ci
npm test
npm run build -w aimirah-mixtape   # prebuild regenerates public/* from the pinned snapshot, then tsc + vite + check-budget
```
