# Personal Borders changelog

[Personal Borders](Home)

## [1.2.0] - 2026-12-11

### Added

- Minecraft 26.4 support.

### Changed

- A context with an invalid or out-of-range value falls back for that context only, with a warning in the server log.
- The Nether border center is no longer multiplied by 8. The center is the same number in every dimension.
- The Nether and the End use their own vanilla border when no node applies.

## [1.1.0] - 2026-10-14

### Added

- NeoForge support.
- Minecraft 1.21, 1.21.11 and 26.1 - 26.3 support.

### Changed

- The mod adds each missing template node, also when other `personal-borders` nodes exist.

### Fixed

- Server stalls when a player joined.
- Players without a personal border did not get the changes of `/worldborder`.
- The border was not sent again after a dimension change.
- The End exit portal used the End border instead of the Overworld border.

## [1.0.0] - 2025-02-17

### Added

- First release for Fabric 1.21.1 and 1.21.2 - 1.21.4.
- Minecraft 1.21.5 (2025-03-30), 1.21.6 - 1.21.8 (2025-06-29) and 1.21.9 - 1.21.10 (2025-10-19) support.
