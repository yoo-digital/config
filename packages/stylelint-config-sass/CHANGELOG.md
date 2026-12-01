# Change log

## 5.0.0

### Major Changes

- [#42](https://github.com/yoo-digital/config/pull/42) [`057af4e`](https://github.com/yoo-digital/config/commit/057af4e25704d8e6dd77c1e818ad12a78dd013ad) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Require stylelint 18 (`peerDependencies.stylelint` is now `^18`). Updated `stylelint-config-standard` to `~41.1.0` (CSS), `stylelint-config-standard-scss` to `~18.0.0` (Sass), `stylelint-config-property-sort-order-smacss` to `~12.0.0` and `stylelint-order` to `~9.0.0`.

## 5.0.0-canary.0

### Major Changes

- [#42](https://github.com/yoo-digital/config/pull/42) [`057af4e`](https://github.com/yoo-digital/config/commit/057af4e25704d8e6dd77c1e818ad12a78dd013ad) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Require stylelint 18 (`peerDependencies.stylelint` is now `^18`). Updated `stylelint-config-standard` to `~41.1.0` (CSS), `stylelint-config-standard-scss` to `~18.0.0` (Sass), `stylelint-config-property-sort-order-smacss` to `~12.0.0` and `stylelint-order` to `~9.0.0`.

## 4.0.3

### Patch Changes

- [#37](https://github.com/yoo-digital/config/pull/37) [`2a5eda8`](https://github.com/yoo-digital/config/commit/2a5eda89cb62f6212bd9400bd6ed7a01779e65bc) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Update stylelint-order to 8.1.3

## 4.0.2

### Patch Changes

- [#31](https://github.com/yoo-digital/config/pull/31) [`87ecd65`](https://github.com/yoo-digital/config/commit/87ecd65a35c0d6710cae75fecac8de78314c5854) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Bumped internal dependency patch versions (`stylelint-order` to `~8.1.1`) and removed the redundant `prettier` field/dependency, since Prettier config resolution already cascades from the consuming project's own config. No rule behavior changes.

- [#31](https://github.com/yoo-digital/config/pull/31) [`0b6be92`](https://github.com/yoo-digital/config/commit/0b6be92e90a6a9de2a137eeb7d252784cd5c24cb) Thanks [@RadLikeWhoa](https://github.com/RadLikeWhoa)! - Added `// @ts-check` + JSDoc typing to `index.js` and a hand-written `index.d.ts` (typed via stylelint's own `Config` type), wired up via the `types` field, so a `stylelint.config.ts` importing this package resolves correct types. No runtime behavior change.

## 4.0.2-canary.1

### Patch Changes

- Added `// @ts-check` + JSDoc typing to `index.js` and a hand-written `index.d.ts` (typed via stylelint's own `Config` type), wired up via the `types` field, so a `stylelint.config.ts` importing this package resolves correct types. No runtime behavior change.

## 4.0.2-canary.0

### Patch Changes

- Bumped internal dependency patch versions (`stylelint-order` to `~8.1.1`) and removed the redundant `prettier` field/dependency, since Prettier config resolution already cascades from the consuming project's own config. No rule behavior changes.

## 4.0.1

### Patch Changes

- f6084cd: Disable selector-no-qualifying-type as it does not apply to sass projects

## 4.0.0

### Major Changes

- 292ccd6: Update CSS ordering

## 4.0.0-canary.0

### Major Changes

- 292ccd6: Update CSS ordering

## 3.0.3

### Patch Changes

- 9561dfc: Migrate the project to a new github repository and update all links

## Version 3.0.0 (2024-02-22)

Make sure you install Stylelint v16. The migration guide can be found [here](https://stylelint.io/migration-guide/to-16/). In case you are still running v14, check the migration guide of [v15](https://stylelint.io/migration-guide/to-15). A bunch of stylistic/formatting linting rules were removed. We are no longer supporting these rules. Instead we recommend using our [Prettier config](https://github.com/yoo-digital/prettier) `@yoo-digital/prettier`.

- Updated to v16 of `stylelint`
- Removed dependency `stylelint-config-property-sort-order-smacss` in favor of `stylelint-order`. Property sorting following SMACSS standard is now covered by `@yoo-digital/prettier`. [More info](https://github.com/yoo-digital/prettier)

## Version 2.0.0

- Changed `order/order` rule: SCSS variables have to be defined before CSS custom properties. `$` has to come before `--`.

## Version 1.0.0

You will have to update to v1.0.0 in order to be compatible with stylelint v14 ([see migration guide](https://stylelint.io/migration-guide/to-14/)).

- Updated to v14 of `stylelint`
- Removed `stylelint-scss` peer-dependency in favor of `stylelint-config-standard-scss`
