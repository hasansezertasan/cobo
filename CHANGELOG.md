# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.2](https://github.com/hasansezertasan/cobo/compare/v0.6.1...v0.6.2) (2026-12-22)


### Documentation

* record the maintainer interview rationale ([#254](https://github.com/hasansezertasan/cobo/issues/254)) ([7fb9218](https://github.com/hasansezertasan/cobo/commit/7fb92188796618de6768d11e810b18cee1ec18bb))
* stop calling the Docker action's missing PR step a Docker limit ([#268](https://github.com/hasansezertasan/cobo/issues/268)) ([4cc3442](https://github.com/hasansezertasan/cobo/commit/4cc3442840b9bd93c98326cd60c0135b930c7332))

## [0.6.1](https://github.com/hasansezertasan/cobo/compare/v0.6.0...v0.6.1) (2026-12-10)


### Documentation

* record why cobo seals verbatim and stays out of Copier renders ([#251](https://github.com/hasansezertasan/cobo/issues/251)) ([bd904cc](https://github.com/hasansezertasan/cobo/commit/bd904ccbff1ad3e5c77f08c7ef29b43b74cd17b1))

## [0.6.0](https://github.com/hasansezertasan/cobo/compare/v0.5.1...v0.6.0) (2026-10-08)


### Features

* **action:** accept a token for pushing and opening the PR ([#235](https://github.com/hasansezertasan/cobo/issues/235)) ([1d4a45b](https://github.com/hasansezertasan/cobo/commit/1d4a45b3cef84659f756f47d6fa70b7acd448cb0))

## [0.5.1](https://github.com/hasansezertasan/cobo/compare/v0.5.0...v0.5.1) (2026-10-01)


### Bug Fixes

* **deps:** update dependency gitpython to v3.1.60 ([#165](https://github.com/hasansezertasan/cobo/issues/165)) ([773f566](https://github.com/hasansezertasan/cobo/commit/773f56632cf00f92bf60f7007ff7cd32b460ac6c))
* **deps:** update dependency gitpython to v3.1.62 ([#186](https://github.com/hasansezertasan/cobo/issues/186)) ([0a01664](https://github.com/hasansezertasan/cobo/commit/0a016645c3efa18a07d54365c1a860f0b14bd1ca))
* **deps:** update python dependencies (non-major) ([#173](https://github.com/hasansezertasan/cobo/issues/173)) ([d077945](https://github.com/hasansezertasan/cobo/commit/d077945104df26536fae90e3509bd6767606780b))
* **eol:** keep lone CRs when normalizing to lf ([#226](https://github.com/hasansezertasan/cobo/issues/226)) ([c4406a0](https://github.com/hasansezertasan/cobo/commit/c4406a00a12e76d43a72c539b8a1c459748450f8))

## [0.5.0](https://github.com/hasansezertasan/cobo/compare/v0.4.0...v0.5.0) (2026-08-13)


### ⚠ BREAKING CHANGES

* **paths:** drop platformdirs for a single ~/.cobo root folder ([#150](https://github.com/hasansezertasan/cobo/issues/150))

### Bug Fixes

* **deps:** update dependency gitpython to v3.1.58 ([#132](https://github.com/hasansezertasan/cobo/issues/132)) ([1dfc4cb](https://github.com/hasansezertasan/cobo/commit/1dfc4cb0cbcee030e69426c656bc384fc0a9728d))
* **deps:** update dependency gitpython to v3.1.59 ([#142](https://github.com/hasansezertasan/cobo/issues/142)) ([e710868](https://github.com/hasansezertasan/cobo/commit/e710868f984500cb49585bc2f2bb9282796737f5))
* **deps:** update dependency platformdirs to v4.11.1 ([#140](https://github.com/hasansezertasan/cobo/issues/140)) ([c79cae7](https://github.com/hasansezertasan/cobo/commit/c79cae7e1e5f83b35fa50fc9218b374693dfadee))
* **deps:** update dependency platformdirs to v4.11.2 ([#143](https://github.com/hasansezertasan/cobo/issues/143)) ([fd39eea](https://github.com/hasansezertasan/cobo/commit/fd39eeaee78f3b9bdb8b9800cd8dacd44c969212))
* **deps:** update dependency typer to v0.27.1 ([#127](https://github.com/hasansezertasan/cobo/issues/127)) ([133fbd9](https://github.com/hasansezertasan/cobo/commit/133fbd92d2da951b81ba8b8267f77c9af2d7381f))


### Code Refactoring

* **paths:** drop platformdirs for a single ~/.cobo root folder ([#150](https://github.com/hasansezertasan/cobo/issues/150)) ([a24715d](https://github.com/hasansezertasan/cobo/commit/a24715d1566cc6ff637226a72b221690726421e2))

## [0.4.0](https://github.com/hasansezertasan/cobo/compare/v0.3.0...v0.4.0) (2026-07-31)


### Features

* add `--eol` normalization to seal LF content ([#121](https://github.com/hasansezertasan/cobo/issues/121)) ([5abadb9](https://github.com/hasansezertasan/cobo/commit/5abadb9bde1346b70b58e280066b303f9783f05a))


### Bug Fixes

* **deps:** update dependency gitpython to v3.1.56 ([#110](https://github.com/hasansezertasan/cobo/issues/110)) ([41cd7a6](https://github.com/hasansezertasan/cobo/commit/41cd7a63ea96854efc2d0251d4bbef77506e1167))
* **deps:** update dependency gitpython to v3.1.57 ([#112](https://github.com/hasansezertasan/cobo/issues/112)) ([c311aca](https://github.com/hasansezertasan/cobo/commit/c311aca95871b1a6fba9cdac7d79438d94fa4949))


### Documentation

* correct version-ownership docs to reflect hatch-vcs ([#119](https://github.com/hasansezertasan/cobo/issues/119)) ([6dfe974](https://github.com/hasansezertasan/cobo/commit/6dfe9741bd22e7c7e02835dfa1e4699f8919c0b5))

## [0.3.0](https://github.com/hasansezertasan/cobo/compare/v0.2.0...v0.3.0) (2026-07-23)


### Features

* dogfood cobo on its own .gitignore via tracked cobo.lock ([#105](https://github.com/hasansezertasan/cobo/issues/105)) ([b0649d6](https://github.com/hasansezertasan/cobo/commit/b0649d66ed28376736267faf1e2482580bd5381b))
* keep dumped fragments up to date (lockfile + update Action) ([#55](https://github.com/hasansezertasan/cobo/issues/55)) ([b739353](https://github.com/hasansezertasan/cobo/commit/b739353a3de5f83a2aad78018a93675b053ad7cf))


### Bug Fixes

* **ci:** create release tag eagerly via force-tag-creation ([#49](https://github.com/hasansezertasan/cobo/issues/49)) ([bae2d13](https://github.com/hasansezertasan/cobo/commit/bae2d1365c092f20f2d73e2f4e7d338906f4f435))
* **deps:** update dependency gitpython to v3.1.51 ([#79](https://github.com/hasansezertasan/cobo/issues/79)) ([e03636b](https://github.com/hasansezertasan/cobo/commit/e03636bc72939a692d67666bf962952217dded27))
* **deps:** update dependency gitpython to v3.1.52 ([#85](https://github.com/hasansezertasan/cobo/issues/85)) ([c71572c](https://github.com/hasansezertasan/cobo/commit/c71572c7f006102499ec43232674cffcca3693e6))
* **deps:** update dependency gitpython to v3.1.53 ([#90](https://github.com/hasansezertasan/cobo/issues/90)) ([9d0c212](https://github.com/hasansezertasan/cobo/commit/9d0c2129ae556de9112ddd60287ffde04eb89db9))
* **deps:** update dependency gitpython to v3.1.55 ([#98](https://github.com/hasansezertasan/cobo/issues/98)) ([3e4949a](https://github.com/hasansezertasan/cobo/commit/3e4949ac0883a132f9202fb1ffd4ceaedf8e3296))
* **deps:** update dependency platformdirs to v4.10.0 ([#33](https://github.com/hasansezertasan/cobo/issues/33)) ([516bb14](https://github.com/hasansezertasan/cobo/commit/516bb14d683fceff0d1282a2036fa72e83345227))
* **deps:** update dependency platformdirs to v4.10.1 ([#88](https://github.com/hasansezertasan/cobo/issues/88)) ([890bb4a](https://github.com/hasansezertasan/cobo/commit/890bb4ae4e076e35a327738d9405667599448f10))
* **deps:** update dependency typer to v0.26.8 ([#60](https://github.com/hasansezertasan/cobo/issues/60)) ([36ccf98](https://github.com/hasansezertasan/cobo/commit/36ccf981cb8d0eb9bbcca27e88ef1606855da09c))
* **deps:** update dependency typer to v0.27.0 ([#84](https://github.com/hasansezertasan/cobo/issues/84)) ([0adf174](https://github.com/hasansezertasan/cobo/commit/0adf1749527395e16176ed5a718b779ffd318081))
* **deps:** update python dependencies (non-major) ([#94](https://github.com/hasansezertasan/cobo/issues/94)) ([e9d2182](https://github.com/hasansezertasan/cobo/commit/e9d2182c0483c9b0fa8480a33c49080873b79d14))

## [0.2.0](https://github.com/hasansezertasan/cobo/compare/v0.1.0...v0.2.0) (2026-06-23)


### Features

* **render:** lead provenance header with cobo attribution line ([#40](https://github.com/hasansezertasan/cobo/issues/40)) ([a77fb12](https://github.com/hasansezertasan/cobo/commit/a77fb1298ba0abdeac10d315d17528a923bffb88))


### Bug Fixes

* **ci:** close phantom release-please PR opened during the draft window ([#19](https://github.com/hasansezertasan/cobo/issues/19)) ([7fa2378](https://github.com/hasansezertasan/cobo/commit/7fa2378a02b6d760c59a3b3f5bbb78375ab0b021))
* **deps:** update dependency typer to v0.26.7 ([#34](https://github.com/hasansezertasan/cobo/issues/34)) ([dde2104](https://github.com/hasansezertasan/cobo/commit/dde21042ecf46f0ae7bddf2501bb99ccd953ab30))

## 0.1.0 (2026-06-20)


### Features

* initial project scaffolding ([#1](https://github.com/hasansezertasan/cobo/issues/1)) ([739bd1a](https://github.com/hasansezertasan/cobo/commit/739bd1a6e444c4dccd6b9bb592a678b338c1ce54))


### Bug Fixes

* **ci:** send uv.lock body via --input to avoid ARG_MAX in sync job ([#16](https://github.com/hasansezertasan/cobo/issues/16)) ([20435ad](https://github.com/hasansezertasan/cobo/commit/20435adfc2fef248fbd4a27947fa171a09c21901))


### Documentation

* **contributing:** resolve outstanding TODOs ([#2](https://github.com/hasansezertasan/cobo/issues/2)) ([ed93332](https://github.com/hasansezertasan/cobo/commit/ed933326f62fec0e42a58a04af97351836f885ab))

## [Unreleased]
