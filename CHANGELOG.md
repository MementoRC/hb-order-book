# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.1](https://github.com/MementoRC/hb-order-book/compare/v0.2.0...v0.2.1) (2026-12-08)


### Bug Fixes

* **ci:** bootstrap the release tag on first promotion ([#45](https://github.com/MementoRC/hb-order-book/issues/45)) ([b7a5d3e](https://github.com/MementoRC/hb-order-book/commit/b7a5d3e7332dafe01cfc8091cf813c354e174c2d))
* **ci:** harden promoted-release tagging per review ([4308eea](https://github.com/MementoRC/hb-order-book/commit/4308eea7b16038938fce0653423392ae7ddb20ac))
* **ci:** harden promotion tagging and move Branch Policy to its own workflow ([#44](https://github.com/MementoRC/hb-order-book/issues/44)) ([8e7f473](https://github.com/MementoRC/hb-order-book/commit/8e7f4738e2b1a36eb99696b7b21ec44bc9720eaf))
* **ci:** harden the main-only release tagging step ([#42](https://github.com/MementoRC/hb-order-book/issues/42)) ([a9f2e9e](https://github.com/MementoRC/hb-order-book/commit/a9f2e9e1a8b37c71a104efdb93c26cf1b594fc42))
* **ci:** match release PR title by suffix when relabelling ([4d68a0f](https://github.com/MementoRC/hb-order-book/commit/4d68a0f2e0e0e14990e3ae0bb7f537438f105934))
* **ci:** tag releases on main via gh release create ([c39c72f](https://github.com/MementoRC/hb-order-book/commit/c39c72f2d2c039e9911133fa64430c13b03ab375))
* **ci:** tag releases on main via gh release create ([2a24625](https://github.com/MementoRC/hb-order-book/commit/2a246259f637665ab310f39edab0899cd675a089))
* **ci:** tag the development parent of the promotion merge ([#43](https://github.com/MementoRC/hb-order-book/issues/43)) ([1241a5e](https://github.com/MementoRC/hb-order-book/commit/1241a5e50e4a2d697d5da2c3a12f0255e6b568a4))

## [Unreleased]

### Added

- `OrderBookEntry`, `PriceLevels` and truncation of price levels (#4).
- `OrderBook`, the package-local `EventHub` and `OrderBookProtocol` (#5).
- `CompositeOrderBook` (#6).
- `frames` extra: `snapshot`, `apply_pandas_diffs`, `apply_numpy_diffs`,
  `apply_numpy_snapshot` (numpy/pandas, lazily imported) (#7).
- `order_book.hb_compat` drop-in surface for hummingbot (#8).

### Removed

- The `frames` pip extra (`hb-order-book[frames]`). hb-* packages are conda-only: install `pandas` and `numpy` from conda-forge to use the DataFrame helpers. (#19)

### Changed

- The six order-book value types are now re-exported from hb-data-type-primitives v0.4.0 instead of defined locally (#12).
