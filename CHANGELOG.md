# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- License changed from MIT to PolyForm Noncommercial 1.0.0, the same as wpview-android: commercial
  use is not allowed. Versions up to and including 0.2.0 stay under MIT.
- GitHub Actions are pinned to commit SHAs.
- Development dependencies updated.

### Added

- `.nvmrc` with the Node.js version used for development (24).
- pre-commit hooks: secret scanning before commit (gitleaks) and before push (repo-doctor guard).
- `SECURITY.md` and this changelog.
- `.npmrc` with `ignore-scripts=true`: dependency install scripts do not run; CI and the publish
  workflow build `dist/` explicitly and check the package contents.

## [0.2.0] - 2026-12-06

### Added

- First release on npm as [`icenux-wpview`](https://www.npmjs.com/package/icenux-wpview)
  (the name `wpview` is not available on npm). Later releases are published automatically
  from this repository with npm Trusted Publishing.
- MIT license.

### Changed

- The package is built on `prepack`; installation is tested with Bun in CI.
- Dependabot runs on Mondays; development dependencies updated.

### Fixed

- `npm audit` findings in development dependencies (`cross-spawn`, `minimatch`).

## [0.1.1] - 2026-11-25

### Added

- CI workflow and Dependabot.

### Changed

- Dependencies updated.

## [0.1.0] - 2026-11-07

First public version: a touch-first photo viewer and editor as a standalone React plugin (`<WpView>`).

### Added

- Viewing photos and videos with gestures (swipe, pinch-zoom, panning a zoomed photo),
  keyboard and a filmstrip of thumbnails.
- Slideshow (order, photo/video filter, fade / slide / none transitions).
- Star rating, tags, file name, settings panel.
- Client-side editing: rotate left/right and crop; animated GIFs are edited frame by frame
  and stay animated.
- Share button (`share` capability, `onShare` event).
- wpview only emits intent (`onRate`, `onEdit`, `onDelete`, …); the consumer owns policy
  and server communication. See `CONTRACT.md`.

[Unreleased]: https://github.com/Icenux/wpview/compare/0.2.0...HEAD
[0.2.0]: https://github.com/Icenux/wpview/compare/0.1.1...0.2.0
[0.1.1]: https://github.com/Icenux/wpview/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/Icenux/wpview/releases/tag/0.1.0
