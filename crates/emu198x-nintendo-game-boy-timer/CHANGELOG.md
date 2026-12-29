# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2](https://github.com/emu198x/nintendo-game-boy-timer/compare/emu198x-nintendo-game-boy-timer-v0.1.1...emu198x-nintendo-game-boy-timer-v0.1.2) - 2026-12-29

### Performance

- run the timer through many cycles at once

## [0.1.1] - 2026-11-30

### Changed

- Released from its own repository, [emu198x/nintendo-game-boy-timer](https://github.com/emu198x/nintendo-game-boy-timer), with its history. Adds tests for plain TIMA, TMA and TAC writes; no change in behaviour.

## 0.1.0

### Added

- First release under the `emu198x-nintendo-game-boy-timer` name. Until now the crate was
  `nintendo-game-boy-timer`, versioned with the Emu198x suite and unpublished; the entries below are from that name.

## [0.2.0](https://github.com/emu198x/emu198x/releases/tag/nintendo-game-boy-timer-v0.2.0) - 2026-06-04

### Other

- *(release)* independent per-machine versioning, baseline 0.2.0
- Open Emu198x for public release
- Add Game Boy skipped boot profiles
- Improve Game Boy mooneye baseline
- add mooneye sweep and close timer reload coverage
- pass phase 2 verification gates
- Add nintendo-game-boy-timer crate — Phase 1 step 3
