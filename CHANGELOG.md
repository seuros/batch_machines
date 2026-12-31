# Changelog

## [0.5.6](https://github.com/seuros/batch_machines/compare/batch_machines/v0.5.5...batch_machines/v0.5.6) (2026-12-31)


### Bug Fixes

* **deps:** raise the feedback-machines floor to 0.9.0 and the flow-machines floor to 0.4.2 ([07c6e90](https://github.com/seuros/batch_machines/commit/07c6e90db87d083a8c4d421deb2a4ec0bebf703b))
* **deps:** require feedback-machines 0.8 and matryona-machines 0.7 ([da68563](https://github.com/seuros/batch_machines/commit/da68563b771aca4f2b563758f30982a698333b01))
* **deps:** require magnus 0.10 and matryona-machines 0.8 ([d5f0bb6](https://github.com/seuros/batch_machines/commit/d5f0bb6023529f5b4d9984ec4525407a18b4e05f))

## [0.5.5](https://github.com/seuros/batch_machines/compare/batch_machines/v0.5.4...batch_machines/v0.5.5) (2026-11-24)


### Features

* admit batches of unit-cost items atomically ([a61d5c2](https://github.com/seuros/batch_machines/commit/a61d5c2f589ee38c2e033d2e259dda1a9b3b0af6))

## [0.5.4](https://github.com/seuros/batch_machines/compare/batch_machines/v0.5.3...batch_machines/v0.5.4) (2026-11-16)


### Bug Fixes

* accept every instant the gem returns ([728dbb6](https://github.com/seuros/batch_machines/commit/728dbb647498703a429da7c82de4533d27225ccf))

## [0.5.3](https://github.com/seuros/batch_machines/compare/batch_machines/v0.5.2...batch_machines/v0.5.3) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([9030929](https://github.com/seuros/batch_machines/commit/9030929996bfe215a71b316254408db433b3a8f6))

## [0.5.2](https://github.com/seuros/batch_machines/compare/batch_machines/v0.5.1...batch_machines/v0.5.2) (2026-11-16)


### Features

* accept an Integer controller output in Batch#adapt ([676da13](https://github.com/seuros/batch_machines/commit/676da134787cb86aa12156445eaec2fbce346cc5))

## [0.5.1](https://github.com/seuros/batch_machines/compare/batch_machines/v0.5.0...batch_machines/v0.5.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 ([8737aa0](https://github.com/seuros/batch_machines/commit/8737aa0f16af8ed9362876300d02a7ed5c99251e))

## [0.5.0](https://github.com/seuros/batch_machines/compare/batch_machines/v0.4.0...batch_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* read retarget/adapt reals exactly with matryona 0.3

### Features

* read retarget/adapt reals exactly with matryona 0.3 ([cb5eee4](https://github.com/seuros/batch_machines/commit/cb5eee456ac5a5455d6fe9a3ccac3e0dc5445cbb))

## [0.4.0](https://github.com/seuros/batch_machines/compare/batch_machines/v0.3.0...batch_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2 (symbols!, frozen-first)

### Features

* adopt matryona-machines 0.2 (symbols!, frozen-first) ([8c964b4](https://github.com/seuros/batch_machines/commit/8c964b4fbc9c0a051da4e4e187378a6dcd718fe7))

## [0.3.0](https://github.com/seuros/batch_machines/compare/batch_machines/v0.2.0...batch_machines/v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* seal Flush, resolve it at load, re-check frozen before keeping

### Features

* seal Flush, resolve it at load, re-check frozen before keeping ([3cde5ab](https://github.com/seuros/batch_machines/commit/3cde5ab2b43cdd2d30dc10729570f53a705e7d8c))

## [0.2.0](https://github.com/seuros/batch_machines/compare/batch_machines/v0.1.4...batch_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* converted to the fleet conventions. One exhaustive Refusal per crate, Result from every operation that can refuse, a refusal changes nothing, provable idempotent repeats are honoured, Ruby mirrors the core. No compatibility aliases. Requires flow-machines >= 0.3 and feedback-machines >= 0.3. configure_pid is gone; Ruby answers symbols and a Flush value.

### Features

* answer Result&lt;_, Refusal&gt;, stop refused pushes recording the clock, adapt a caller-owned controller ([a3746a5](https://github.com/seuros/batch_machines/commit/a3746a5c91bf437e38389cb5aee5022b3b760797))

## [0.1.4](https://github.com/seuros/batch_machines/compare/batch_machines/v0.1.3...batch_machines/v0.1.4) (2026-11-06)


### Features

* expose the pending deadline and weighted pushes ([9044fa3](https://github.com/seuros/batch_machines/commit/9044fa323859bcd6fb6cf9a7b5c884bf503fedc4))

## [0.1.3](https://github.com/seuros/batch_machines/compare/batch_machines/v0.1.2...batch_machines/v0.1.3) (2026-11-06)


### Bug Fixes

* crates.io keywords and categories for the core ([b150571](https://github.com/seuros/batch_machines/commit/b150571563871f7af013b716402aa169688deaf2))

## [0.1.2](https://github.com/seuros/batch_machines/compare/batch_machines/v0.1.1...batch_machines/v0.1.2) (2026-11-06)


### Bug Fixes

* keep test sources out of the packaged gem and crate ([2287c10](https://github.com/seuros/batch_machines/commit/2287c1089fefd9154740078a6977598f47033d0e))

## [0.1.1](https://github.com/seuros/batch_machines/compare/batch_machines-v0.1.0...batch_machines/v0.1.1) (2026-11-06)


### Features

* initial extraction ([da62e4b](https://github.com/seuros/batch_machines/commit/da62e4bb16f3d1eaecc93ebf2a739f86fcfee932))
