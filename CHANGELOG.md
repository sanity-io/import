<!-- markdownlint-disable --><!-- textlint-disable -->

# 📓 Changelog

All notable changes to this project will be documented in this file. See
[Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [7.1.2](https://github.com/sanity-io/import/compare/v7.1.1...v7.1.2) (2026-12-08)


### Bug Fixes

* **deps:** allow `@sanity/mutator` v7 ([#121](https://github.com/sanity-io/import/issues/121)) ([618b25b](https://github.com/sanity-io/import/commit/618b25b141f6f39dfa6f7ee23934945e94c55cc4))

## [7.1.1](https://github.com/sanity-io/import/compare/v7.1.0...v7.1.1) (2026-11-10)


### Bug Fixes

* **deps:** update non-major ([#115](https://github.com/sanity-io/import/issues/115)) ([f246b28](https://github.com/sanity-io/import/commit/f246b288147dff78e24fbbd66078da1e2f717880))
* rate-limit reference updates (resolve [#114](https://github.com/sanity-io/import/issues/114)) ([#117](https://github.com/sanity-io/import/issues/117)) ([b188784](https://github.com/sanity-io/import/commit/b18878457d359765220842f7e27982394e1bfef2))

## [7.1.0](https://github.com/sanity-io/import/compare/v7.0.4...v7.1.0) (2026-10-27)


### Features

* handle variant definition documents ([c88cf2b](https://github.com/sanity-io/import/commit/c88cf2b2070e42c2a9a7c92a1a9b38b33a571c0c))

## [7.0.4](https://github.com/sanity-io/import/compare/v7.0.3...v7.0.4) (2026-09-18)


### Bug Fixes

* pnpm 11 requires --provenance, does not read from env ([#109](https://github.com/sanity-io/import/issues/109)) ([231c57f](https://github.com/sanity-io/import/commit/231c57f0e4a701276fa9fb46a439a823447dcb3d))

## [7.0.3](https://github.com/sanity-io/import/compare/v7.0.2...v7.0.3) (2026-09-15)


### Bug Fixes

* **deps:** update dependency obug to v3 ([#106](https://github.com/sanity-io/import/issues/106)) ([ec6f5b4](https://github.com/sanity-io/import/commit/ec6f5b496045cf97ddaaed93fcf99d7663f03461))
* **deps:** update non-major ([#104](https://github.com/sanity-io/import/issues/104)) ([1ee9650](https://github.com/sanity-io/import/commit/1ee9650745fe14a01f8f341f8d1f2365efc91403))

## [7.0.2](https://github.com/sanity-io/import/compare/v7.0.1...v7.0.2) (2026-09-15)


### Bug Fixes

* **deps:** replace `tar` with `modern-tar` ([#101](https://github.com/sanity-io/import/issues/101)) ([681a0f3](https://github.com/sanity-io/import/commit/681a0f3baa20a2f17552bca67afe8371a1722a06))
* **deps:** update non-major ([#103](https://github.com/sanity-io/import/issues/103)) ([d3b5499](https://github.com/sanity-io/import/commit/d3b54990cb21708f02f00e8fce8587c455bb2207))

## [7.0.1](https://github.com/sanity-io/import/compare/v7.0.0...v7.0.1) (2026-09-02)


### Bug Fixes

* **deps:** replace gunzip-maybe with native approach ([#99](https://github.com/sanity-io/import/issues/99)) ([fc123fe](https://github.com/sanity-io/import/commit/fc123fe00ac366769b725e718dfa7dc5bd4c9564))

## [7.0.0](https://github.com/sanity-io/import/compare/v6.0.4...v7.0.0) (2026-09-02)


### ⚠ BREAKING CHANGES

* Require node.js v22.12 or higher

### Features

* require node 22.12 or higher, upgrade dependencies ([#97](https://github.com/sanity-io/import/issues/97)) ([9ca85fa](https://github.com/sanity-io/import/commit/9ca85fa71772bc132e5e313fe3b3b0c544853288))


### Bug Fixes

* **deps:** update non-major ([#79](https://github.com/sanity-io/import/issues/79)) ([9a6593b](https://github.com/sanity-io/import/commit/9a6593b01f44bbd167873dfd79fe4f3bb77582fb))
* replace `tar-fs` with `tar` ([#95](https://github.com/sanity-io/import/issues/95)) ([54c23c6](https://github.com/sanity-io/import/commit/54c23c6fd354e74c01e47c71d52a64dbe9dfbd02))

## [6.0.4](https://github.com/sanity-io/import/compare/v6.0.3...v6.0.4) (2026-08-20)


### Bug Fixes

* **deps:** allow client v8 ([#94](https://github.com/sanity-io/import/issues/94)) ([f73ad96](https://github.com/sanity-io/import/commit/f73ad965103fc636a3b61dc4d2151907ca57b1fd))
* exclude server side set metadata from being overridden by local metadata ([#91](https://github.com/sanity-io/import/issues/91)) ([713994c](https://github.com/sanity-io/import/commit/713994cc626d5ffcb605c9f92a4e3d2e5685d68c))

## [6.0.3](https://github.com/sanity-io/import/compare/v6.0.2...v6.0.3) (2026-06-11)


### Bug Fixes

* bump `@sanity/mutator` to v6 ([#85](https://github.com/sanity-io/import/issues/85)) ([b3aa7b8](https://github.com/sanity-io/import/commit/b3aa7b837381257cf6b5eeeef0688464595bc06f))

## [6.0.2](https://github.com/sanity-io/import/compare/v6.0.1...v6.0.2) (2026-05-21)


### Bug Fixes

* **validateAssetDocuments:** distinguish unverifiable assets from missing ones ([b92c2fe](https://github.com/sanity-io/import/commit/b92c2fee9291ef4d3e2e7e9191a33e786d0fef66))

## [6.0.1](https://github.com/sanity-io/import/compare/v6.0.0...v6.0.1) (2026-03-26)


### Bug Fixes

* add concurrency control to release imports ([#75](https://github.com/sanity-io/import/issues/75)) ([3f4afa3](https://github.com/sanity-io/import/commit/3f4afa32e6aacdd7006024697e9e11af92e920ba))
* the flag name for skipping CDRs ([#74](https://github.com/sanity-io/import/issues/74)) ([57aca22](https://github.com/sanity-io/import/commit/57aca2217fbcbbd3a3cafe175a8f45d877870ff4))

## [6.0.0](https://github.com/sanity-io/import/compare/v5.0.1...v6.0.0) (2026-03-17)


### ⚠ BREAKING CHANGES

* drop ftp support + get-uri, split2, lodash-es dependencies ([#70](https://github.com/sanity-io/import/issues/70))

### Features

* drop ftp support + get-uri, split2, lodash-es dependencies ([#70](https://github.com/sanity-io/import/issues/70)) ([a5cbee2](https://github.com/sanity-io/import/commit/a5cbee2899d3d1954f610c2156bd791840213a34))

## [5.0.1](https://github.com/sanity-io/import/compare/v5.0.0...v5.0.1) (2026-03-11)


### Bug Fixes

* **deps:** update dependency tar-fs to v3 ([#63](https://github.com/sanity-io/import/issues/63)) ([fd43976](https://github.com/sanity-io/import/commit/fd439763b8e405dc3cdc77ba15e4592d884d97b5))
* **deps:** upgrade get-uri to v7 ([#69](https://github.com/sanity-io/import/issues/69)) ([3a57c6b](https://github.com/sanity-io/import/commit/3a57c6be95743c6956e68af8da3bb6b593bb1f23))

## [5.0.0](https://github.com/sanity-io/import/compare/v4.1.3...v5.0.0) (2026-03-10)


### ⚠ BREAKING CHANGES

* Removes the standalone import CLI command. Use `sanity dataset import` instead. ([#60](https://github.com/sanity-io/import/issues/60))

### Features

* Removes the standalone import CLI command. Use `sanity dataset import` instead. ([#60](https://github.com/sanity-io/import/issues/60)) ([df2c6b8](https://github.com/sanity-io/import/commit/df2c6b835021920cfe6a4c32d6362c575e27e7f1))

## [4.1.3](https://github.com/sanity-io/import/compare/v4.1.2...v4.1.3) (2026-02-27)

### Bug Fixes

- skip asset uploads for existing docs in createIfNotExists mode ([#54](https://github.com/sanity-io/import/issues/54)) ([98d1068](https://github.com/sanity-io/import/commit/98d1068a2ff0fc6d97bb22c9ac447da6f4cf503e)), closes [#51](https://github.com/sanity-io/import/issues/51)

## [4.1.2](https://github.com/sanity-io/import/compare/v4.1.1...v4.1.2) (2026-02-19)

### Bug Fixes

- **deps:** bump @sanity/cli-core dependency ([#50](https://github.com/sanity-io/import/issues/50)) ([1bbbdef](https://github.com/sanity-io/import/commit/1bbbdef48bee45b45dc79fafd0a1077390a376bc))

## [4.1.1](https://github.com/sanity-io/import/compare/v4.1.0...v4.1.1) (2026-02-09)

### Bug Fixes

- **deps:** use version range for cli-core dependency ([#39](https://github.com/sanity-io/import/issues/39)) ([9506676](https://github.com/sanity-io/import/commit/9506676e303b7c4446a331241c18dcf110d4cf96))

## [4.1.0](https://github.com/sanity-io/import/compare/v4.0.4...v4.1.0) (2026-01-17)

### Features

- check for unicode replacement before import ([#35](https://github.com/sanity-io/import/issues/35)) ([8f7e5dd](https://github.com/sanity-io/import/commit/8f7e5dd4223343732e450192c5eb0e8d2cbf6725))

## [4.0.4](https://github.com/sanity-io/import/compare/v4.0.3...v4.0.4) (2026-01-14)

### Bug Fixes

- handle file:// URIs directly to prevent EBADF errors ([#34](https://github.com/sanity-io/import/issues/34)) ([2f183f6](https://github.com/sanity-io/import/commit/2f183f622b6a824dbdb1eb6d37774699129bb5be)), closes [sanity-io/sanity#11750](https://github.com/sanity-io/sanity/issues/11750)

## [4.0.3](https://github.com/sanity-io/import/compare/v4.0.2...v4.0.3) (2026-01-07)

### Bug Fixes

- **deps:** bump deps for cli-core package ([#33](https://github.com/sanity-io/import/issues/33)) ([735e87e](https://github.com/sanity-io/import/commit/735e87e1f98df2c14b0285d3353b60f28ac55589))

## [4.0.2](https://github.com/sanity-io/import/compare/v4.0.1...v4.0.2) (2026-01-07)

### Bug Fixes

- **deps:** Update dependency @sanity/mutator to v5 ([#31](https://github.com/sanity-io/import/issues/31)) ([62f6539](https://github.com/sanity-io/import/commit/62f6539af505b15b55321c23cb3960ccd45747c2))

## [4.0.1](https://github.com/sanity-io/import/compare/v4.0.0...v4.0.1) (2025-12-16)

### Bug Fixes

- missing `default` condition breaking ESM envs ([f1c4ae4](https://github.com/sanity-io/import/commit/f1c4ae4310b7a127044aecd1dfbf363befb63e41))

## [4.0.0](https://github.com/sanity-io/import/compare/v3.38.3...v4.0.0) (2025-10-02)

### ⚠ BREAKING CHANGES

- convert codebase to ESM and oclif based CLI (#24)

### Code Refactoring

- convert codebase to ESM and oclif based CLI ([#24](https://github.com/sanity-io/import/issues/24)) ([99b246a](https://github.com/sanity-io/import/commit/99b246ad9fea720116a1fe4ded381fbbb3befc54)), closes [#20](https://github.com/sanity-io/import/issues/20) [#21](https://github.com/sanity-io/import/issues/21) [#22](https://github.com/sanity-io/import/issues/22) [#25](https://github.com/sanity-io/import/issues/25)

## [3.38.3](https://github.com/sanity-io/import/compare/v3.38.2...v3.38.3) (2025-07-09)

### Bug Fixes

- **deps:** upgrade dependencies ([#18](https://github.com/sanity-io/import/issues/18)) ([ee107f7](https://github.com/sanity-io/import/commit/ee107f7e64aac2c37f584d259bd6fb14f47d42ce))

## [3.38.2](https://github.com/sanity-io/import/compare/v3.38.1...v3.38.2) (2025-04-02)

### Bug Fixes

- revert [#11](https://github.com/sanity-io/import/issues/11) ([ccd5d5a](https://github.com/sanity-io/import/commit/ccd5d5a20cd04601cdf05b2bfd25b27ba4f70ad1))
- **test:** add test for accepting tar.gz archive as source ([a0bdfa9](https://github.com/sanity-io/import/commit/a0bdfa99bef53f07cf0c0de4cce3d2e7e27942de))

## [3.38.1](https://github.com/sanity-io/import/compare/v3.38.0...v3.38.1) (2025-04-01)

### Bug Fixes

- **deps:** bump tar-fs to v2.1.2 ([#15](https://github.com/sanity-io/import/issues/15)) ([e1142d9](https://github.com/sanity-io/import/commit/e1142d95fa6685fcb903e4ee590c09d3e1196714))

## [3.38.0](https://github.com/sanity-io/import/compare/v3.37.9...v3.38.0) (2025-03-11)

### Features

- support importing content releases ([2d0e4f1](https://github.com/sanity-io/import/commit/2d0e4f1d8d9c1add924f58b10d2a569d723b9033))

## [3.37.9](https://github.com/sanity-io/import/compare/v3.37.8...v3.37.9) (2024-12-11)

### Bug Fixes

- **deps:** upgrade rimraf to latest ([#10](https://github.com/sanity-io/import/issues/10)) ([7f864fe](https://github.com/sanity-io/import/commit/7f864fe754213ce9522c6bba7aa12c7356686e29))

## [3.37.8](https://github.com/sanity-io/import/compare/v3.37.7...v3.37.8) (2024-10-09)

### Bug Fixes

- use named exports for tinyglobby ([#9](https://github.com/sanity-io/import/issues/9)) ([bd42389](https://github.com/sanity-io/import/commit/bd42389694176147700ae2d70bc0a3a2e0aba370))

## [3.37.7](https://github.com/sanity-io/import/compare/v3.37.6...v3.37.7) (2024-10-04)

### Bug Fixes

- **deps:** remove 21 dependencies by switching from globby to tinyglobby ([#6](https://github.com/sanity-io/import/issues/6)) ([8da04f2](https://github.com/sanity-io/import/commit/8da04f2c44a59ef11c413f25d69a1a1a990c9e6f))

## [3.37.6](https://github.com/sanity-io/import/compare/v3.37.5...v3.37.6) (2024-10-04)

### Bug Fixes

- **deps:** upgrade `@sanity/asset-utils`, `@sanity/mutator` ([#8](https://github.com/sanity-io/import/issues/8)) ([1ea9d45](https://github.com/sanity-io/import/commit/1ea9d45ecf085f71a14706063c07d42257d2d175))

## [3.37.5](https://github.com/sanity-io/import/compare/v3.37.4...v3.37.5) (2024-06-03)

### Bug Fixes

- **assets:** group asset patches per document ([#5](https://github.com/sanity-io/import/issues/5)) ([07f4c9b](https://github.com/sanity-io/import/commit/07f4c9b29a3836df1fa1ed03a2436137007b2220))

## [3.37.4](https://github.com/sanity-io/import/compare/v3.37.3...v3.37.4) (2024-05-17)

### Bug Fixes

- remove self-dep ([#2](https://github.com/sanity-io/import/issues/2)) ([b9b2b7d](https://github.com/sanity-io/import/commit/b9b2b7d50490b7fe5998bb969ac3e149437932a9))
