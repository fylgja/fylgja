# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 2.3.0 - 2026-12-22

### Added

- Toggle buttons with `aria-pressed="true"` now get the button active state, so they no longer need `.is-active` next to the attribute.

## 2.2.0 - 2026-10-31

### Added

- `--family-emoji` custom property, so the emoji fallbacks can be swapped or reused on their own.
- Defaults for popovers that are not a dialog, such as a menu or a tooltip. They get the dialog surface (background, color, radius, shadow) with a smaller padding and no browser border, customizable with `--popover-bg`, `--popover-color`, `--popover-radius`, `--popover-padding`, and `--popover-shadow`.
- `auto` and `hint` popovers are anchored to their invoker in browsers with anchor positioning. Set where they open with `--popover-position` (any `position-area` value) and the gap with `--popover-offset`. `manual` popovers keep the centered default.
- Search input clear button scales with the font size and follows the text color. Customize it with `--search-clear-size`, `--search-clear-gap`, `--search-clear-color`, and `--search-clear-icon`.
- Theme colors the `legend` of a `fieldset` holding an invalid field with `--form-error-color`.
- Print styles show the content of a closed `details`, and undo a collapsed height from an open and close animation.

### Fixed

- The list reset for `[role="list"]` and lists inside a `nav` now also covers `menu`, which gets the same browser list styles as `ul`.

### Changed

- An `auto` or `hint` popover opened from a script without a `source` now has no anchor and opens at the top start of the viewport, not centered. Open it with an invoker (`commandfor` or `popovertarget`) or `showPopover({ source })`.
- System font family no longer relies on `system-ui`.
  It resolves to fonts that render CJK text incorrectly on Windows,
  such as Yu Gothic UI mangling Greek letters and Chinese punctuation.
  The stack now leads with `-apple-system` and `BlinkMacSystemFont`,
  which keep the native look on Apple platforms while letting other systems pick a locale appropriate font.
- Mono font family to include `SF Mono`, `Monaco`, `Cascadia Mono` and `Liberation Mono` as fallbacks.

### Removed

- The `$font-family` Sass variable, it was never applied to `--family-system`.
  Set `--family-system` in your own CSS instead.

## 2.1.6 - 2026-06-10

### Changed

- Mono font family to include `SFMono-Regular` as a fallback.

## 2.1.4 - 2026-02-21

### Changed

- Increased specificity for `.form-input` and `.btn` to override base styles
- Optimized print styles by replacing legacy `page-break-*` properties with modern `break-*` properties

### Removed

- Redundant `:is()` usage on class-only button selectors

## 2.1.3 - 2026-01-02

### Changed

- Make the Scoped Typography also work with the `<article>` tag, for a classless experience.

## 2.1.2 - 2025-12-27

### Changed

- Improved the default for light mode surface colors

### Removed

- Container size theme styles

## 2.1.1 - 2025-08-04

### Changed

- Selector for smooth scrolling to improve render performance

## 2.1.0 - 2025-08-01

### Added

- Support for `[aria-disabled="true"]` on buttons to better accommodate JavaScript-driven disabled states.
- Support for `[aria-selected="true"]` on buttons to better accommodate JavaScript-driven active states.

### Changed

- Removed `-webkit-tap-highlight-color` on buttons to prevent the default browser highlight from affecting the active color.
  Also add consistency between link and normal buttons when clicked or tapped.
- Trimmed down the selector for the default styles for the `::file-selector-button`, not scoping it by default under the `input:file`

### Removed

- `article` element from scoped preflight styles, allowing only class-based options.
  This change was made because lists of products or posts can also be considered articles,
  making the previous default behavior for the scoped version less appropriate.
- Opacity style from disabled form state, allowing custom color options and fixed the A11Y bug with `input:file`
- `flow-root` from `article` and `section`, makes more sense as a utility
- the cursor style from `abbr[title]`,
  This feature, should be avoided and inline explanation should be used instead for better A11Y.
- margin between sibling fieldsets, for easier access for flex and grid layouts

## 2.0.0 - 2025-03-12

Fylgja Base has been completely rebuilt,
consolidating core v1 classless components into a single,
highly optimized package.

Designed for minimal size without sacrificing features,
it delivers a comprehensive starter, normalization, and preflight CSS solution.

## 1.0.0 - 2021-06-22

Initial Release 🎉
