# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Fixed

- Margin trim no longer targets direct child `dialog` or `[popover]` elements, so centered dialogs and popovers are not pinned to the edges of a card

## 2.0.3 - 2026-10-31

### Changed

- Published through GitHub Actions with npm provenance

## 2.0.0 - 2025-08-01

The card component has been completely refactored for improved clarity and efficiency.

It is now fully decoupled from external dependencies, making integration simpler.

The card uses the standard flow layout, offering easier and more flexible layout options.

Modularity has been enhanced: elevated/shadow styles are now optional and can be enabled as needed,
rather than included by default.

## 1.1.4 - 2023-02-19

### Changed
- Simplified `@layer` support,
  CSS can use native, for SCSS use the new variable `$container-layer`,
  the options from v1.1 are deprecated

## 1.1.3 - 2022-11-05

### Changed
- use Fylgja Theme atLayer for building the `@layer` variant

### Fixed
- imports for PostCSS import [#121](https://github.com/fylgja/fylgja/issues/121)

## 1.1.0 - 2022-07-24

### Added
- support for `@layer` in components scope

## 1.0.0 - 2021-06-22

Initial Release 🎉
