---
"@commercetools/sync-actions": patch
---

Move `jest` and `esbuild` from `dependencies` to `devDependencies`. They are only used by the `build` (`tsc && node esbuild.mjs`) and `test` (`jest --runInBand`) scripts, so consumers of the published package were needlessly installing jest's whole dependency tree at runtime.
