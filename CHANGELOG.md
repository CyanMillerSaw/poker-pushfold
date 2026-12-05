# Changelog

All notable changes to Pushfold are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## 1.1.1 — 05 December 2026

A maintenance release.

### Fixes

- EV table keeps the same hand order across recalcs
- ICM chart survives app restart

## [1.1.0] - 2026-12-02

### Added
- Prize pool equity shown as a share of the total payout, not only in chips
- Bubble factor table for three payout structures side by side

### Fixed
- Shove answers for 9-player final tables at 2-3 big blinds

**Windows 10/11, macOS, Linux. MIT license.**


## [1.0.0] - 2026-11-27

### Added
- Spot screen: your hand, the players in order of action with their stacks, blinds and payout on the left; one answer on the right, SHOVE or FOLD, with the full shoving range on a 13×13 grid and its share of all starting hands.
- Call screen: mark the player who went all in and get CALL or FOLD with the calling range.
- 2 to 9 players, stacks in big blinds or chips, blinds with an optional ante (paid by the big blind or by everyone).
- Prize equity by the Independent Chip Model (Malmuth-Harville) and push/fold equilibrium ranges, with a single-caller approximation and card removal.
- Payout presets: winner takes all, 6-max sit & go 65/35, 9-max sit & go 50/30/20, 18-player sit & go 40/30/20/10, satellite with equal seats, and your own structure with up to 9 paid places, typed as percentages or amounts.
- Saved spots in a local SQLite file, filtered by answer; Ctrl+S saves the spot on screen, "Copy as text" puts it on the clipboard.
- Settings: stacks in big blinds or chips, who pays the ante, four-colour or two-colour deck, starting payout, update check once a day or never.
- Windows installer and portable zip, macOS universal DMG, Linux AppImage and .deb.

### Notes
- Pushfold is a study tool. It has no screen reading, no hand-history import and no connection to any poker client.

[Unreleased]: https://github.com/CyanMillerSaw/poker-pushfold/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/CyanMillerSaw/poker-pushfold/releases/tag/v1.0.0
