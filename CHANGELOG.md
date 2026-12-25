# Changelog

## [0.17.2](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.17.1...0.17.2) (2026-12-25)

### Bug Fixes

- **deps:** update dependency parse-standard-args to ^0.7.0 ([#897](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/897)) ([f9fe76e](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/f9fe76eea2cfc4fb47c84e7582ea9c350842e5bf))

## [0.17.1](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.17.0...0.17.1) (2026-12-25)

### Bug Fixes

- **deps:** update dependency throttled-queue to v4 ([#860](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/860)) ([8baea4e](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/8baea4ea40e30ecd210ba9bf4a399a3a211923cf))

## [0.17.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.16.1...0.17.0) (2026-12-19)

### Features

- use parse-standard-args for CLI parsing and friendly errors ([#792](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/792)) ([e760f47](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/e760f4712ef465077d52f6a7deac910b1e3087e8)), closes [#20](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/20)

## [0.16.1](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.16.0...0.16.1) (2026-11-24)

### Bug Fixes

- bump to create-typescript-app@2.87.18 ([#842](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/842)) ([30123e2](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/30123e22cf406c41074254d0c6a0c803adecb11a)), closes [#841](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/841)

## [0.16.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.15.0...0.16.0) (2026-09-21)

### Features

- add Dependabot's dependency bump format to the default --title ([#770](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/770)) ([e2b33b0](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/e2b33b0226ab349beb8508b0c6cb7095715c6420)), closes [#17](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/17)

## [0.15.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.14.0...0.15.0) (2026-09-21)

### Features

- add label filter for issue and PR labels ([#764](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/764)) ([4f93b32](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/4f93b32585be0691066668481a8940d265bf67d5)), closes [#18](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/18)

## [0.14.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.13.2...0.14.0) (2026-09-21)

### Features

- move from chalk to node:util's styleText ([#763](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/763)) ([689571b](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/689571b8630e6538275cdc2d101a57704a1ae934)), closes [#762](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/762)

## [0.13.2](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.13.1...0.13.2) (2026-09-21)

### Bug Fixes

- forward --auth CLI flag to pruneGitHubNotifications ([#761](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/761)) ([6c0e887](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/6c0e8872ce54cec9a8abbcdcdd58527c24480c3a)), closes [#767](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/767)

## [0.13.1](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.13.0...0.13.1) (2026-09-20)

### Bug Fixes

- retry watch mode runs, exiting after three consecutive failures ([#760](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/760)) ([9193f96](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/9193f96ff05ffe6e1ab2f7809920180065776ccf)), closes [#180](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/180), references [#180](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/180)

## [0.13.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.12.0...0.13.0) (2026-09-20)

### Features

- add createdBy filter for thread author ([#759](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/759)) ([f708c1b](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/f708c1b744378fe1f9a5d35b09d0cfad9b31f917)), closes [#19](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/19)

## [0.12.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.11.0...0.12.0) (2026-09-20)

### Features

- add lastCommentBy filter for latest comment author ([#757](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/757)) ([2f9c5ca](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/2f9c5ca89cfa5f58dcf191a68a54eb19983a22a6)), closes [#754](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/754) [#755](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/755), references [#754](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/754) [#755](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/755) [#758](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/758)

## [0.11.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.10.0...0.11.0) (2026-09-20)

### Features

- log processing details with the debug module ([#756](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/756)) ([4cd27f8](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/4cd27f89f850070da250682736c728226fac2e7b)), closes [#753](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/753)

## [0.10.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.9.0...0.10.0) (2026-09-20)

### Features

- log resolved filters when no notifications match ([#752](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/752)) ([b286047](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/b286047d94651ec0d5944a74f1e69cd6d4d4efdd)), closes [#749](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/749)

## [0.9.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.8.0...0.9.0) (2026-09-20)

### Features

- allow "any" reason to match all notification reasons ([#751](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/751)) ([0c7692e](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/0c7692e310453ca1f3f1e5a7856a29d8c49995a9)), closes [#748](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/748)

## [0.8.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.7.1...0.8.0) (2026-09-20)

### Features

- add --help CLI flag ([#750](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/750)) ([64c0079](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/64c0079e3b7ea8e6ab9b0e5f4c243ea8855ccd9e)), closes [#747](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/747)

## [0.7.1](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.7.0...0.7.1) (2026-07-29)

### Bug Fixes

- **deps:** update dependency chalk to v6 ([#683](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/683)) ([d974723](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/d974723688db323a717a1b3a911cccc69f4c654f))

## [0.7.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.6.2...0.7.0) (2026-04-04)

### Features

- also match lock file maintenance titles by default ([#524](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/524)) ([39106e7](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/39106e7937407132112ec19df0fdedd5c629c464)), closes [#523](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/523)

### Bug Fixes

- ran create-typescript-app and ncu -u (March 2026) ([#535](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/535)) ([ac6b09e](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/ac6b09e6ee24e4e38fde2ab4b35039271d9a0758)), closes [#534](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/534)

## [0.6.2](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.6.1...0.6.2) (2025-07-16)

### Bug Fixes

- **deps:** update dependency zod to v4 ([#313](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/313)) ([e0e4fab](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/e0e4fab64bc2d6df76c1fa70cd1fe0184b9ba9a3))

## [0.6.1](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.6.0...0.6.1) (2025-04-04)

### Bug Fixes

- bump to create-typescript-app@2 with transitions action ([#201](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/201)) ([9183833](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/91838339a32c1ff7b198859bba2fbd71106bf75b)), closes [#200](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/200)

## [0.6.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.4.0...0.6.0) (2024-12-21)

### Bug Fixes

- update all dependencies to latest ([336e456](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/336e4561e3a6dd4b0883162f6b5f2c4083e6a1ab))

### Features

- allow multiple title filter ([eb0c4a7](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/eb0c4a7bb0eb3b471c9f9826bbb46b91dcffc205))
- allow multiple title filters ([82ee198](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/82ee198ceff3d4854aa13361021f23c7c0c24bd5))
- use octokit-from-auth package ([#185](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/185)) ([2e05cbc](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/2e05cbca7fb793a38f42cc4a9dd0004be0c1c6bf)), closes [#184](https://github.com/JoshuaKGoldberg/prune-github-notifications/issues/184)

## [0.4.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.3.0...0.4.0) (2024-05-26)

### Features

- use get-github-auth-token for gh auth tokens ([613d187](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/613d187b3a61c3b4e0ea71b614e834fe1a4994d6))

## [0.3.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.2.1...0.3.0) (2024-05-04)

### Features

- --watch mode ([506fffe](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/506fffed8fd0bae7cf35d4f9d120e1d06a3d93e8))

## [0.2.1](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.2.0...0.2.1) (2024-03-07)

### Bug Fixes

- list octokit as a full dependency ([e028fc5](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/e028fc5c9d08fc4ccee73e98105de5f68e8a12a6))

## [0.2.0](https://github.com/JoshuaKGoldberg/prune-github-notifications/compare/0.1.0...0.2.0) (2024-03-02)

### Features

- initial working version ([bdf5e6e](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/bdf5e6e7c6c3f32a38694218e4f56a3a21ada459))

## 0.1.0 (2024-03-02)

### Features

- initialized repo ✨ ([8693bed](https://github.com/JoshuaKGoldberg/prune-github-notifications/commit/8693bede4403bf033093745840abc4a641b604bd))
