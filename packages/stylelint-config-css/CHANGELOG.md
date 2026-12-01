# Change log

## 2.0.0

### Major Changes

- [#42](https://github.com/yoo-digital/config/pull/42) [`057af4e`](https://github.com/yoo-digital/config/commit/057af4e25704d8e6dd77c1e818ad12a78dd013ad) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Require stylelint 18 (`peerDependencies.stylelint` is now `^18`). Updated `stylelint-config-standard` to `~41.1.0` (CSS), `stylelint-config-standard-scss` to `~18.0.0` (Sass), `stylelint-config-property-sort-order-smacss` to `~12.0.0` and `stylelint-order` to `~9.0.0`.

## 2.0.0-canary.0

### Major Changes

- [#42](https://github.com/yoo-digital/config/pull/42) [`057af4e`](https://github.com/yoo-digital/config/commit/057af4e25704d8e6dd77c1e818ad12a78dd013ad) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Require stylelint 18 (`peerDependencies.stylelint` is now `^18`). Updated `stylelint-config-standard` to `~41.1.0` (CSS), `stylelint-config-standard-scss` to `~18.0.0` (Sass), `stylelint-config-property-sort-order-smacss` to `~12.0.0` and `stylelint-order` to `~9.0.0`.

## 1.0.2

### Patch Changes

- [#37](https://github.com/yoo-digital/config/pull/37) [`2a5eda8`](https://github.com/yoo-digital/config/commit/2a5eda89cb62f6212bd9400bd6ed7a01779e65bc) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Update stylelint-order to 8.1.3

## 1.0.1

### Patch Changes

- [#31](https://github.com/yoo-digital/config/pull/31) [`87ecd65`](https://github.com/yoo-digital/config/commit/87ecd65a35c0d6710cae75fecac8de78314c5854) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Bumped internal dependency patch versions (`stylelint-order` to `~8.1.1`) and removed the redundant `prettier` field/dependency, since Prettier config resolution already cascades from the consuming project's own config. No rule behavior changes.

- [#31](https://github.com/yoo-digital/config/pull/31) [`0b6be92`](https://github.com/yoo-digital/config/commit/0b6be92e90a6a9de2a137eeb7d252784cd5c24cb) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Added `// @ts-check` + JSDoc typing to `index.js` and a hand-written `index.d.ts` (typed via stylelint's own `Config` type), wired up via the `types` field, so a `stylelint.config.ts` importing this package resolves correct types. No runtime behavior change.

## 1.0.1-canary.1

### Patch Changes

- Added `// @ts-check` + JSDoc typing to `index.js` and a hand-written `index.d.ts` (typed via stylelint's own `Config` type), wired up via the `types` field, so a `stylelint.config.ts` importing this package resolves correct types. No runtime behavior change.

## 1.0.1-canary.0

### Patch Changes

- Bumped internal dependency patch versions (`stylelint-order` to `~8.1.1`) and removed the redundant `prettier` field/dependency, since Prettier config resolution already cascades from the consuming project's own config. No rule behavior changes.

## 1.0.0

### Major Changes

- 292ccd6: Update CSS ordering

## 1.0.0-canary.0

### Major Changes

- 292ccd6: Update CSS ordering
