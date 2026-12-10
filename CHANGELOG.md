# Changelog

All notable changes are listed here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.1]

### Fixed
- Initialize settings drawer sliders/switches to defaults and block storage writes while hidden or unsynced (fixes Firefox clamping unsynced range inputs to 22px / 1.2 / 600px).
- Reset `#hnmain` `min-width: 0` and align default `--width` to `1060px` so narrow page widths keep tabs aligned with the story column.

## [1.0.0]

First release.

### Added
- Flat redesign of news.ycombinator.com: tabs, toolbar, date heading, short ages, optional fixed header.
- Five themes, Sans / Serif / bundled Inter type, text size, line spacing and page width.
- Table and list views with selectable columns and bold titles.
- Bookmarks (stories, comments, highlights, users) with JSON backup and restore.
- New-reply badges and marked new comments with step-through arrows.
- Selection popup, user hover cards, history panel, control pad, keyboard shortcuts, date picker.
- Popup with a master on/off switch; off restores the original HN exactly.
- Real-Firefox smoke test and Playwright suite.

[Unreleased]: https://github.com/kheirou/hacker-news-refresh/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/kheirou/hacker-news-refresh/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/kheirou/hacker-news-refresh/releases/tag/v1.0.0
