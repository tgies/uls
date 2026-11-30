# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.8](https://github.com/tgies/uls/compare/v0.1.7...v0.1.8) - 2026-11-30

### Added

- *(update)* coordinate service imports in one scoped batch

### Fixed

- *(deps)* upgrade zip to 9.9 and rusqlite to 0.42 ([#90](https://github.com/tgies/uls/pull/90))
- *(db)* retain original settings across batch setup retries

### Other

- *(deps)* bump dirs from 6.0.0 to 7.0.0 ([#76](https://github.com/tgies/uls/pull/76))
- *(cli)* start weekly imports without a counting pass ([#71](https://github.com/tgies/uls/pull/71))
- *(parser)* reuse DAT line buffers and avoid duplicate prefix allocations ([#72](https://github.com/tgies/uls/pull/72))
- *(deps)* bump phf from 0.13.1 to 0.14.0
- *(db)* index entity states
- *(db)* index entity ZIP codes

### Added

- Update Amateur and GMRS to one exact date with `update --service all --through`,
  sharing index restoration across weekly imports and returning a versioned batch result.

### Fixed

- Commit archive data and its update metadata together, preserving earlier
  committed archives and restoring indexes/settings when a later import fails.

### Changed

- Reuse the DAT line buffer and inspect record prefixes without allocating
  every field a second time.
- Start weekly imports without decompressing every DAT file to count records
  first; progress now shows elapsed time and records processed.

## [0.1.7](https://github.com/tgies/uls/compare/v0.1.6...v0.1.7) - 2026-07-24

### Added

- *(update)* add machine-readable exact-date planning and bounded `--through` apply

### Fixed

- *(update)* preserve the maximal contiguous daily prefix across later gaps
- *(update)* validate FCC archive dates and weekly coverage boundaries
- *(update)* represent an unavailable bootstrap source as a valid empty plan
- *(db)* roll back weekly and daily imports on parser or insert failure
- *(query)* remain warning-free under the latest supported Clippy

### Other

- *(update)* add deterministic command-orchestration coverage

### Security

- *(deps)* update the vulnerable transitive `crossbeam-epoch` development dependency

## [0.1.6](https://github.com/tgies/uls/compare/v0.1.5...v0.1.6) - 2026-06-22

### Other

- update Cargo.toml dependencies

## [0.1.5](https://github.com/tgies/uls/compare/v0.1.4...v0.1.5) - 2026-06-09

### Added

- *(cli)* add shell completion generation

### Fixed

- *(update)* resume daily chain after the Sunday daily on fresh weekly
- *(update)* skip redundant daily download that coincides with weekly
- *(cli)* use sort_by_key for license dedup sort
- *(db)* close code span in operator_class doc comment
- *(db)* scope weekly metadata query connection to avoid pool deadlock
- *(download)* send versioned default User-Agent on invalid-config fallback

### Other

- *(cli)* add tests for cli commands, staleness warning, and update orchestration
- *(update)* extract weekdays_to_check for direct test coverage
- *(core)* add unit tests for record models and codes
- *(deps)* bump criterion 0.5 -> 0.8
- *(parser)* add dat parsing and zip archive integration tests
- *(db)* add tests for bulk inserter, schema, importer, and queries
- *(download)* add client behavior, catalog, and config tests
- *(query)* add tests for engine, search filters, and output formatting
- *(api)* add tests for error responses and routing endpoints

## [0.1.4](https://github.com/tgies/uls/compare/v0.1.3...v0.1.4) - 2026-03-16

### Added

- *(query)* display PO Box in address output when available

### Fixed

- *(cli)* correct update command in staleness warning

### Other

- link online demo

## [0.1.3](https://github.com/tgies/uls/compare/v0.1.2...v0.1.3) - 2026-02-23

### Fixed

- *(db)* prefer most recently granted record when no active license exists

## [0.1.2](https://github.com/tgies/uls/compare/v0.1.1...v0.1.2) - 2026-02-23

### Fixed

- *(update)* include Sunday daily files and fix chain gap detection

## [0.1.1](https://github.com/tgies/uls/compare/v0.1.0...v0.1.1) - 2026-02-23

### Fixed

- *(db)* prefer active license in callsign lookup

### Other

- switch to per-crate versioning for independent releases

## [0.1.0] - 2026-02-21

### Added

- Quick callsign lookups (`uls W1AW`)
- Advanced search by name, location, FRN, and more (`uls search`)
- FRN lookup (`uls frn`)
- Automatic FCC data downloads with weekly full and daily delta updates (`uls update`)
- Local SQLite database with optimized bulk import (~147K records/sec)
- REST API server (`uls serve`) with axum
- Multiple output formats: table, JSON, CSV, YAML
- Support for Amateur Radio (HA/HV) and GMRS (ZA) radio services
- Parser for all 89 FCC ULS pipe-delimited record types
- ETag-based HTTP caching for efficient downloads
- Database management commands (`uls db init`, `uls db info`, `uls db vacuum`)
- Database statistics (`uls stats`)
- Cross-platform binary releases for Linux (x86_64, aarch64), macOS (x86_64, aarch64), and Windows (x86_64)

[0.1.0]: https://github.com/tgies/uls/releases/tag/v0.1.0
