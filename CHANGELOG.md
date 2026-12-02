# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.2] - 2026-11-20
### Changed
- Promoted the package to stable .NET 11 tooling and aligned the sample/test framework dependencies with .NET 11.

## [1.0.2-preview.1] - 2026-07-03
### Added
- Task chaining support.
- Nuke task to bump release versions.

### Changed
- Minor enhancements and documentation updates.
- Internal model organization consolidated around `IEither`.

### Fixed
- CI pipeline reliability improvements.
- `null` failure handling now returns a `Failure` instead of a `null` exception.

## [1.0.0-preview.1] - 2026-06-24
### Added
- First public release of `WTorricos.EitherUnion`.
- Core union model with `IEither<T>`, `Ok<T>`, and `Failure`.
- Fluent APIs for sync and async flows (`Map`, `FlatMap`, `Flatten`, `MapFailure`, `Inspect`, `Filter`, `Match`, `Tap`, `OnFailure`, `MapAsync`, `FlatMapAsync`, `MatchAsync`, `ActionAsync`).
- LINQ query support (`Select`, `SelectMany`, `Where`).
- Rich failure context (`ErrorCode`, `Level`, `Timestamp`, `Details`, `TraceId`, `StackTrace`, `InnerError`, `Metadata`).
