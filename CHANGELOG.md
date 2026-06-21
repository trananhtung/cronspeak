# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-06-21

### Added

- Initial release.
- `describe` / `describe_with` — turn a 5-field cron expression into English.
- Support for `*`, single values, lists, ranges, and steps (`*/n`, `a-b/n`, `a/n`).
- Month (`JAN`–`DEC`) and weekday (`SUN`–`SAT`) names; `0` and `7` both Sunday.
- Macros `@yearly`/`@annually`, `@monthly`, `@weekly`, `@daily`/`@midnight`, `@hourly`.
- 12-hour and 24-hour clock output via `Options` / `TimeFormat`.
- Typed `CronError` for empty input, wrong field count, and invalid values/steps.
- `#![no_std]` support (requires `alloc`); zero dependencies.

[0.1.0]: https://github.com/trananhtung/cronspeak/releases/tag/v0.1.0
