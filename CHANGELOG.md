# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). The notes of versions up to 0.1.7 are in the
[releases](https://github.com/eskiu-packages/ui-canvas/releases).

## [Unreleased]

### Added

- The GPU canvas on macOS, Linux and Windows.

### Changed

- The six vertices of a quad are written at once instead of number by number.

### Fixed

- An image with a size of 0, below 0 or too large is an error.
