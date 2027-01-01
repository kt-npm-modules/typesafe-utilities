# @ktarmyshov/typesafe-utilities

## 1.0.7

### Patch Changes

- 9ae3244: dependabot: dependency updates for PR #135
- e323489: dependabot: dependency updates for PR #137
- b2fb8e7: dependabot: dependency updates for PR #138
- e1cc80e: dependabot: dependency updates for PR #139
- a4e5018: dependabot: dependency updates for PR #140

## 1.0.6

### Patch Changes

- ee0a719: dependabot: dependency updates for PR #129
- a53d6b4: dependabot: dependency updates for PR #131
- 83b3b57: dependabot: dependency updates for PR #132
- 6fb7808: dependabot: dependency updates for PR #133
- 8599b43: dependabot: dependency updates for PR #134

## 1.0.5

### Patch Changes

- c55fde8: dependabot: dependency updates for PR #124
- eabf930: dependabot: dependency updates for PR #126
- bd04aab: dependabot: dependency updates for PR #127
- 5f78306: dependabot: dependency updates for PR #128

## 1.0.4

### Patch Changes

- 4635a98: dependabot: dependency updates for PR #116
- 26cb070: dependabot: dependency updates for PR #118
- 8ff9347: dependabot: dependency updates for PR #122
- c685231: dependabot: dependency updates for PR #123

## 1.0.3

### Patch Changes

- 5a59678: dependabot: directory '/', update @types/node
- 5a59678: dependabot: directory '/', update eslint
- 5a59678: dependabot: directory '/', update globals
- 5a59678: dependabot: directory '/', update publint
- 5a59678: dependabot: directory '/', update typescript-eslint
- 5a59678: dependabot: directory '/', update globals
- 5a59678: dependabot: directory '/', update typescript-eslint
- 923bd6b: dependabot: directory '/', update @changesets/cli
- 923bd6b: dependabot: directory '/', update @changesets/cli
- 64c29d0: dependabot: directory '/', update @vitest/coverage-v8
- 5a59678: dependabot: directory '/', update eslint
- 5a59678: dependabot: directory '/', update publint
- 5a59678: dependabot: directory '/', update vitest
- 5a59678: dependabot: directory '/', update @types/node
- 5a59678: dependabot: directory '/', update eslint
- 5a59678: dependabot: directory '/', update typescript-eslint

## 1.0.2

### Patch Changes

- 71c3601: dependabot: directory '/', update @types/node
- 71c3601: dependabot: directory '/', update @vitest/coverage-v8
- 71c3601: dependabot: directory '/', update type-fest
- 71c3601: dependabot: directory '/', update typescript-eslint
- 71c3601: dependabot: directory '/', update vitest
- 68ce9eb: dependabot: directory '/', update @types/node
- 68ce9eb: dependabot: directory '/', update eslint
- 68ce9eb: dependabot: directory '/', update prettier
- 68ce9eb: dependabot: directory '/', update typescript-eslint
- 65c9b6f: dependabot: directory '/', update @changesets/cli
- 65c9b6f: dependabot: directory '/', update prettier
- 65c9b6f: dependabot: directory '/', update typescript-eslint
- 11f5c98: dependabot: directory '/', update @types/node
- 11f5c98: dependabot: directory '/', update eslint
- 11f5c98: dependabot: directory '/', update globals
- 11f5c98: dependabot: directory '/', update publint

## 1.0.1

### Patch Changes

- 3269e95: dependabot: directory '/', update @types/node
- 3269e95: dependabot: directory '/', update @vitest/coverage-v8
- 3269e95: dependabot: directory '/', update eslint
- 3269e95: dependabot: directory '/', update typescript-eslint
- 3269e95: dependabot: directory '/', update vitest
- 6aaec01: dependabot: directory '/', update globals
- 6aaec01: dependabot: directory '/', update typescript-eslint
- c057908: dependabot: directory '/', update @types/node
- b2f9d3c: dependabot: directory '/', update @types/node
- b2f9d3c: dependabot: directory '/', update eslint
- b2f9d3c: dependabot: directory '/', update prettier
- b2f9d3c: dependabot: directory '/', update typescript-eslint
- 7255ee9: dependabot: directory '/', update eslint
- 7255ee9: dependabot: directory '/', update type-fest
- 7255ee9: dependabot: directory '/', update typescript-eslint
- d5f8e13: dependabot: directory '/', update @types/node
- d5f8e13: dependabot: directory '/', update prettier
- d5f8e13: dependabot: directory '/', update typescript-eslint

## 1.0.0

### Major Changes

- 2c1cdc6: Align with `npm-typescript-template` and fix a build-output corruption.

  **Breaking:**
  - `engines.node` is now `>=22` (was `>=20.0.0`); Node 20 consumers will see an `EBADENGINE` warning.
  - The package now declares an `exports` map (`./dist/index.js` / `./dist/index.d.ts`) instead of a bare `types` field. Consumers that previously deep-imported into `dist/` will no longer resolve.
  - TypeScript bumped to `^6.0.3` and `module`/`moduleResolution` switched to `nodenext`. This is contributor-facing only — runtime semantics are unchanged.

  **Build pipeline fix:**
  - `tsconfig.json` now sets `rootDir: "./src"` so emit is flat (`src/foo.ts → dist/foo.js`) instead of leaking `src/` into the output tree.
  - `tsconfig-test.json` now extends a shared `tsconfig.base.json` with `noEmit: true`, so type-checking tests can never write into `./dist`.
  - `check` script is now `tsc --project tsconfig.json --noEmit`. Previously it ran bare `tsc --skipLibCheck`, silently emitting files into `dist/` on every type-check.

  **Tooling additions:**
  - `vitest` + `@vitest/coverage-v8` introduced; existing type-only tests rewritten as vitest specs using `expectTypeOf`.
  - `scripts/` extended with `contribution-reset.sh`, `package-review-src.sh`, `package-openspec.sh`; `npm-link.sh` replaced with the safer allowlist version (no-op by default).

  **No changes to the public API:** `filter`, `partial`, `paths`, `record` exports remain identical.

## 0.3.12

### Patch Changes

- 972f76d: dependabot: directory '/', update @eslint/compat from 2.0.3 to 2.0.4
- 972f76d: dependabot: directory '/', update @types/node from 25.5.0 to 25.5.2
- 972f76d: dependabot: directory '/', update eslint from 10.1.0 to 10.2.0
- 972f76d: dependabot: directory '/', update typescript-eslint from 8.58.0 to 8.58.1
- 0f3bca8: dependabot: directory '/', update @changesets/cli
- 0f3bca8: dependabot: directory '/', update @eslint/compat
- 0f3bca8: dependabot: directory '/', update @types/node
- 0f3bca8: dependabot: directory '/', update eslint
- 0f3bca8: dependabot: directory '/', update globals
- 0f3bca8: dependabot: directory '/', update prettier
- 0f3bca8: dependabot: directory '/', update publint
- 0f3bca8: dependabot: directory '/', update type-fest
- 0f3bca8: dependabot: directory '/', update typescript-eslint

## 0.3.11

### Patch Changes

- bc2c7f3: dependabot: directory '/', update @changesets/cli from 2.29.8 to 2.30.0
- bc2c7f3: dependabot: directory '/', update @eslint/compat from 2.0.2 to 2.0.3
- bc2c7f3: dependabot: directory '/', update @types/node from 25.2.0 to 25.5.0
- bc2c7f3: dependabot: directory '/', update publint from 0.3.17 to 0.3.18
- bc2c7f3: dependabot: directory '/', update rimraf from 6.1.2 to 6.1.3
- bc2c7f3: dependabot: directory '/', update type-fest from 5.4.3 to 5.5.0
- bc2c7f3: dependabot: directory '/', update typescript-eslint from 8.54.0 to 8.57.2
- bc44aee: dependabot: directory '/', update eslint from 9.39.2 to 10.1.0
- 3cbe021: dependabot: directory '/', update typescript-eslint from 8.57.2 to 8.58.0

## 0.3.10

### Patch Changes

- 73b48dc: dependabot: directory '/', update @eslint/compat
- 73b48dc: dependabot: directory '/', update @types/node
- 73b48dc: dependabot: directory '/', update type-fest
- 73b48dc: dependabot: directory '/', update typescript-eslint

## 0.3.9

### Patch Changes

- 2cba029: dependabot: directory '/', update typescript-eslint
- 9749559: dependabot: directory '/', update @eslint/compat
- 9749559: dependabot: directory '/', update @types/node
- 9749559: dependabot: directory '/', update typescript-eslint
- 25f37fa: dependabot: directory '/', update @types/node
- 25f37fa: dependabot: directory '/', update prettier
- 25f37fa: dependabot: directory '/', update type-fest
- 25f37fa: dependabot: directory '/', update typescript-eslint
- 6fee933: dependabot: directory '/', update @types/node
- 6fee933: dependabot: directory '/', update prettier
- 6fee933: dependabot: directory '/', update publint
- 6fee933: dependabot: directory '/', update typescript-eslint

## 0.3.8

### Patch Changes

- d015845: dependabot: directory '/', update typescript-eslint

## 0.3.7

### Patch Changes

- f9ef87f: dependabot: directory '/', update @eslint/compat
- f9ef87f: dependabot: directory '/', update @types/node

## 0.3.6

### Patch Changes

- be6dd45: dependabot: directory '/', update @eslint/compat
- be6dd45: dependabot: directory '/', update @types/node
- be6dd45: dependabot: directory '/', update eslint
- be6dd45: dependabot: directory '/', update rimraf
- b004612: dependabot: directory '/', update eslint
- b004612: dependabot: directory '/', update type-fest
- b004612: dependabot: directory '/', update typescript-eslint

## 0.3.5

### Patch Changes

- 2e6b111: dependabot: directory '/', update @types/node
- 2e6b111: dependabot: directory '/', update eslint
- 2e6b111: dependabot: directory '/', update typescript-eslint
- 2e6b111: dependabot: directory '/', update typescript
- 3dede85: dependabot: directory '/', update @types/node
- 3dede85: dependabot: directory '/', update publint
- 3dede85: dependabot: directory '/', update typescript-eslint
- 850d9c0: dependabot: directory '/', update @types/node
- 850d9c0: dependabot: directory '/', update eslint
- 850d9c0: dependabot: directory '/', update type-fest
- 850d9c0: dependabot: directory '/', update typescript-eslint
- a9c71a1: dependabot: directory '/', update @types/node
- a9c71a1: dependabot: directory '/', update publint
- a9c71a1: dependabot: directory '/', update typescript-eslint

## 0.3.4

### Patch Changes

- f5068d3: dependabot: directory '/', update @types/node
- f5068d3: dependabot: directory '/', update eslint
- f5068d3: dependabot: directory '/', update typescript-eslint
- 6812b30: dependabot: directory '/', update @changesets/cli
- 6812b30: dependabot: directory '/', update @types/node
- 6812b30: dependabot: directory '/', update eslint
- 6812b30: dependabot: directory '/', update publint
- 6812b30: dependabot: directory '/', update type-fest
- 6812b30: dependabot: directory '/', update typescript-eslint
- ca95803: dependabot: directory '/', update @eslint/compat
- ca95803: dependabot: directory '/', update typescript-eslint

## 0.3.3

### Patch Changes

- eba41ed: dependabot: directory '/', update @eslint/compat
- eba41ed: dependabot: directory '/', update @types/node
- eba41ed: dependabot: directory '/', update eslint
- eba41ed: dependabot: directory '/', update typescript-eslint
- eba41ed: dependabot: directory '/', update typescript
- b327592: dependabot: directory '/', update @changesets/cli
- b327592: dependabot: directory '/', update @types/node
- b327592: dependabot: directory '/', update typescript-eslint
- 438280d: dependabot: directory '/', update eslint
- 438280d: dependabot: directory '/', update typescript-eslint
- c9a3383: dependabot: directory '/', update typescript-eslint

## 0.3.2

### Patch Changes

- 7657738: dependabot: directory '/', update @types/node
- 7657738: dependabot: directory '/', update eslint
- 7657738: dependabot: directory '/', update typescript-eslint
- 7a69496: dependabot: directory '/', update @types/node
- 7a69496: dependabot: directory '/', update eslint
- 7a69496: dependabot: directory '/', update typescript-eslint
- f56a3d6: dependabot: directory '/', update @types/node
- f56a3d6: dependabot: directory '/', update eslint-config-prettier
- f56a3d6: dependabot: directory '/', update typescript-eslint
- 74df196: dependabot: directory '/', update @types/node
- 74df196: dependabot: directory '/', update eslint
- 74df196: dependabot: directory '/', update typescript-eslint

## 0.3.1

### Patch Changes

- 5b653f8: dependabot: directory '/', update @types/node
- 5b653f8: dependabot: directory '/', update eslint
- 63aebac: dependabot: directory '/', update @types/node
- 63aebac: dependabot: directory '/', update typescript-eslint
- 53813ad: dependabot: directory '/', update @eslint/compat
- 53813ad: dependabot: directory '/', update @types/node
- 53813ad: dependabot: directory '/', update eslint
- 53813ad: dependabot: directory '/', update typescript-eslint
- 18fcd44: dependabot: directory '/', update @changesets/cli
- 18fcd44: dependabot: directory '/', update @types/node
- 18fcd44: dependabot: directory '/', update typescript-eslint
- 650ab75: dependabot: directory '/', update @eslint/compat
- 650ab75: dependabot: directory '/', update @types/node
- 650ab75: dependabot: directory '/', update eslint
- 650ab75: dependabot: directory '/', update prettier
- 650ab75: dependabot: directory '/', update typescript-eslint

## 0.3.0

### Minor Changes

- 3c96a60: renamed DeepPartial to PartialDeep, but type-fest is fine as well, so will probably be removing

### Patch Changes

- d70e2e7: dependabot: directory '/', update @eslint/compat
- 208448a: dependabot: directory '/', update eslint
- 90ea4f7: dependabot: directory '/', update @changesets/cli
- 90ea4f7: dependabot: directory '/', update @types/node
- 90ea4f7: dependabot: directory '/', update typescript-eslint
- ef189be: dependabot: directory '/', update @types/node
- ef189be: dependabot: directory '/', update type-fest
- 55e4ec1: dependabot: directory '/', update @types/node
- 55e4ec1: dependabot: directory '/', update eslint-config-prettier
- a9a0a56: dependabot: directory '/', update @types/node
- 2997bff: dependabot: directory '/', update eslint-config-prettier
- 1ef1f46: dependabot: directory '/', update @changesets/cli
- 1ef1f46: dependabot: directory '/', update typescript-eslint
- 54e11f2: dependabot: directory '/', update @types/node
- c508127: dependabot: directory '/', update @types/node
- c508127: dependabot: directory '/', update eslint
- cf498cc: dependabot: directory '/', update @types/node
- 238aeb6: dependabot: directory '/', update @types/node
- 3c93db9: dependabot: directory '/', update @types/node
- 3c93db9: dependabot: directory '/', update typescript-eslint

## 0.2.3

### Patch Changes

- 4159822: dependabot: directory '/', update @types/node
- b112739: dependabot: directory '/', update type-fest
- e19fc8c: dependabot: directory '/', update @types/node
- e19fc8c: dependabot: directory '/', update typescript-eslint

## 0.2.2

### Patch Changes

- 00b38ef: Add UnknownStringRecord
- 7c0a062: dependabot: directory '/', update eslint
- 7c0a062: dependabot: directory '/', update typescript-eslint

## 0.2.1

### Patch Changes

- 9772f5b: export filter types

## 0.2.0

### Minor Changes

- 914aab2: Add filter, deep filter types

## 0.1.1

### Patch Changes

- 9d8292f: Add DeepPartial type
- c535b5c: dependabot: directory '/', update eslint
- d9f2fb0: dependabot: update @changesets/cli
- 8e46187: dependabot: update @changesets/cli
- 831b479: dependabot: update @changesets/cli
- b8f615d: dependabot: update @types/node
- d9f2fb0: dependabot: update publint
- d9f2fb0: dependabot: update typescript-eslint

## 0.1.0

### Minor Changes

- 8461b2d: First release ready

### Patch Changes

- 8bd9bca: dependabot: update @types/node
- 1c5ee5a: dependabot: update eslint-config-prettier
- 1c5ee5a: dependabot: update publint
