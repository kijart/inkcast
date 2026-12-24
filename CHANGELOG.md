# Changelog

## [0.3.0](https://github.com/kijart/inkcast/compare/0.2.0...0.3.0) (2026-12-24)


### Features

* redesign the logo as an ink drop casting waves ([32d9412](https://github.com/kijart/inkcast/commit/32d9412462f0d8255ce395a2f842aaa503f827da))

## [0.2.0](https://github.com/kijart/inkcast/compare/0.1.0...0.2.0) (2026-12-21)


### ⚠ BREAKING CHANGES

* the container no longer runs as root, so config.toml must be readable by its user (65532 by default, or the one set with --user or PUID/PGID).
* **status:** the status page, JSON API and /health are on by default, on port 8000. Set status_port = 0 to turn them off.

### Features

* add the inkcast logo to the status page and README ([8944219](https://github.com/kijart/inkcast/commit/8944219dd0e2ce80ea951687be7f04c9573b0134))
* **status:** add a /health endpoint ([4497752](https://github.com/kijart/inkcast/commit/4497752d2bcb2c52e634ddfbb338b5cded98768b))
* **status:** serve the status page on port 8000 by default ([abd01ea](https://github.com/kijart/inkcast/commit/abd01ea5ffc4b575269f23e569f86dd7e3744a89))
* **status:** show the version in the footer and open the JSON API in a new tab ([66d77bf](https://github.com/kijart/inkcast/commit/66d77bf9b16890ac82b5dc8992ef116310292a2a))


### Build

* harden the image and the compose file ([9d9c241](https://github.com/kijart/inkcast/commit/9d9c24182af3465eae1cab537a49e9d9fa638048))

## 0.1.0 (2026-12-16)


### Features

* add built-in about:device page with the display's own data ([5f2efce](https://github.com/kijart/inkcast/commit/5f2efce4d6fcf7209087eb8722ca7740d952405f))
* initial release of inkcast ([8509175](https://github.com/kijart/inkcast/commit/8509175171ef1a6e2419ef46b9e7413d3631332a))
* **status:** add GitHub repository link to footer ([55035fe](https://github.com/kijart/inkcast/commit/55035fe3e56622faa002401cf7b9898e53ffde5a))
