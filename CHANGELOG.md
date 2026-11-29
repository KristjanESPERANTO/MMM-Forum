# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.2.0](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.1.2...v1.2.0) (2026-11-29)

### Added

* **config:** add module config schema ([06382d6](https://github.com/KristjanESPERANTO/MMM-Forum/commit/06382d601534390879b38ab99165ae9e4d7bdfdf))

### Chores

* simplify eslint config ([37b5f78](https://github.com/KristjanESPERANTO/MMM-Forum/commit/37b5f78d66533af32cf2ff2bc1be703efdfc1cea))
* switch changelog config to mjs ([dd0aa10](https://github.com/KristjanESPERANTO/MMM-Forum/commit/dd0aa108b2989db47d13b08572bd6933c7f8b17f))
* update devDependencies ([3d424b4](https://github.com/KristjanESPERANTO/MMM-Forum/commit/3d424b4349cfe85b52f4a2a8bd13d9f3e2354e85))

## [1.1.2](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.1.1...v1.1.2) (2026-09-30)

### Fixed

* count only unread chat rooms ([7a6a3d7](https://github.com/KristjanESPERANTO/MMM-Forum/commit/7a6a3d7ccb86af1ffb11acb2ecefdaf3801a7b66))
* handle API errors and expired sessions ([091a140](https://github.com/KristjanESPERANTO/MMM-Forum/commit/091a140d79afe9613f0ed58c9125fb3a93c91f8b))
* stop stacking polling intervals ([1b3ee38](https://github.com/KristjanESPERANTO/MMM-Forum/commit/1b3ee38eddeff433f6b25f1ddd244bff6d1caca3))

### Chores

* remove JSON linting ([5fc891b](https://github.com/KristjanESPERANTO/MMM-Forum/commit/5fc891b3800c2c81542fbc24e8d31a43963a2221))
* update devDependencies ([81dadcc](https://github.com/KristjanESPERANTO/MMM-Forum/commit/81dadccfa9246a34346e83d22fcaf573498d5d88))
* update Node.js setup action ([0d87782](https://github.com/KristjanESPERANTO/MMM-Forum/commit/0d877825e46e91ad8a38c65b6f2e5114d940a83f))

### Tests

* add unit coverage ([c0115fe](https://github.com/KristjanESPERANTO/MMM-Forum/commit/c0115fea2d2a4ae33f8e4e5da695c4b167f1567d))

## [1.1.1](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.1.0...v1.1.1) (2026-07-15)


### Fixed

* **messages:** parse NodeBB chat title tokens ([7cf69dc](https://github.com/KristjanESPERANTO/MMM-Forum/commit/7cf69dc4333f484366cf51b74bf0679573905876))


### Chores

* update actions/checkout to v7 ([3b444e3](https://github.com/KristjanESPERANTO/MMM-Forum/commit/3b444e3d55918ccb2463b268be78d65ad469e0bc))
* update devDependencies ([720135e](https://github.com/KristjanESPERANTO/MMM-Forum/commit/720135ef70a406445ae646354c7923cf5c7dd917))

## [1.1.0](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.12...v1.1.0) (2026-03-18)


### Added

* add i18n and polish UI ([c7c1885](https://github.com/KristjanESPERANTO/MMM-Forum/commit/c7c1885f8a91df052b70aeb972f2644528edb8e5))


### Chores

* simplify prepare script ([305c99b](https://github.com/KristjanESPERANTO/MMM-Forum/commit/305c99b90f6fa0c28c7e89f1ee3c0fe8e6014408))
* update dependencies ([fcbf677](https://github.com/KristjanESPERANTO/MMM-Forum/commit/fcbf6777cc13ebe35c06e5616bbf6fc96f1726a1))
* update README ([ae63664](https://github.com/KristjanESPERANTO/MMM-Forum/commit/ae63664bb7df57783874e7559d0dde774ed9f7c4))


### Code Refactoring

* replace dayjs with vanilla JavaScript relative time formatting ([bbbf272](https://github.com/KristjanESPERANTO/MMM-Forum/commit/bbbf27299310eb1f66711555cb951049f10c20cb))

## [1.0.12](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.11...v1.0.12) (2026-02-07)


### Fixed

* add "flexbox" to cspell configuration words list ([62b34be](https://github.com/KristjanESPERANTO/MMM-Forum/commit/62b34be2469e7419133e267c289e00368d08b17b))


### Chores

* add demo config ([c7e993a](https://github.com/KristjanESPERANTO/MMM-Forum/commit/c7e993aa8b60e1509c75f9473530df71f41fe820))
* change runner from ubuntu-latest to ubuntu-slim in automated tests workflow ([7283a3c](https://github.com/KristjanESPERANTO/MMM-Forum/commit/7283a3ca1be29d169f706d479ebd2410bfc6dc5d))
* replace husky with simple-git-hooks for pre-commit linting ([724f890](https://github.com/KristjanESPERANTO/MMM-Forum/commit/724f890ee7b52a9eaa253baeb002afb2d389efeb))
* update dependencies ([36fa433](https://github.com/KristjanESPERANTO/MMM-Forum/commit/36fa43397f56e61acd6d6e9218ad2a323d3deb70))
* update eslint config ([d1bafea](https://github.com/KristjanESPERANTO/MMM-Forum/commit/d1bafead77df010ba4e957d5e1ad76411d5b6fee))
* update GitHub Actions to use checkout and setup-node version 6 ([4c5e33a](https://github.com/KristjanESPERANTO/MMM-Forum/commit/4c5e33a80cf7c2326fca29a799d1ce963f4ef937))
* update release setup ([7d63add](https://github.com/KristjanESPERANTO/MMM-Forum/commit/7d63add7145b062829517d2b02e1453aaa2199bc))

## [1.0.11](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.10...v1.0.11) - Maintenance Release (2025-10-08)

### Changed

- chore: update dependencies
- chore: update Node.js setup action to version 5
- docs: change section headers

### Fixed

- style: improve layout and formatting (necessary after MM switched to flexbox)

## [1.0.10](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.9...v1.0.10) - Maintenance Release (2025-08-22)

### Added

- chore: add automated tests workflow for linting and spell checking
- chore: add dependabot configuration for GitHub Actions and npm updates

### Changed

- chore: update dependencies

## [1.0.9](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.8...v1.0.9) - Maintenance Release (2025-06-15)

### Changed

- chore: add `type` field to `package.json`
- chore: remove unused `globalIgnores` import from ELint config
- chore: update dependencies
- chore: update ELint config to use `js/all` rules

## [1.0.8](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.7...v1.0.8) - Maintenance Release (2025-05-17)

### Changed

- chore: review linter setup
- chore: update devDependencies
- chore: update pre-commit hook to use lint-staged and enhance lint-staged configuration
- refactor: update scripts to use 'node --run'

## [1.0.7](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.6...v1.0.7) - Maintenance Release (2025-04-21)

### Changed

- chore: clean up ESLint rules by removing unnecessary settings and improving consistency
- chore: update devDependencies
- chore: update ESLint configuration to use new import plugin structure
- docs: add 'npm install' command to developer commands section

## [1.0.6](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.5...v1.0.6) - Maintenance Release (2025-03-12)

### Changed

- chore: simplify stylelint-prettier config
- chore: update devDependencies
- chore: replace bumpp by commit-and-tag-version
- chore: remove some disabled ESLint rules
- chore: update commit guidelines

## [1.0.5](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.4...v1.0.5) - Maintenance Release (2025-02-23)

### Changed

- chore: Update devDependencies
- chore: Simplify ESLint calls
- chore: Replace `eslint-plugin-import` with `eslint-plugin-import-x`

## [1.0.4](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.3...v1.0.4) - Maintenance Release (2025-01-22)

### Added

- chore: Enable husky
- chore: Update devDependencies

## [1.0.3](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.2...v1.0.3) - Maintenance Release (2024-12-17)

### Changed

- chore: Enable linter rule `no-missing-label-refs`
- chore: Update devDependencies

## [1.0.2](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.1...v1.0.2) - Maintenance Release (2024-12-10)

### Added

- chore: Add Code of Conduct

### Changed

- chore: Update devDependencies
- chore: Update format `package.json`

## [1.0.1](https://github.com/KristjanESPERANTO/MMM-Forum/compare/v1.0.0...v1.0.1) - Maintenance Release (2024-11-26)

### Added

- chore: Add rules for markdownlint

### Changed

- chore: Update devDependencies
- chore: Fix heading and license in README.md
- chore: Optimize wording in README.md

## [1.0.0](https://github.com/KristjanESPERANTO/MMM-Forum/releases/tag/v1.0.0) (2024-11-13)

Initial release.
