# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.31] - 2027-01-01

### Changed
- Bundled CodeBuddy CLI updated to `2.193.0`

## [1.2.30] - 2026-12-26

### Changed
- Bundled CodeBuddy CLI updated to `2.192.0`

## [1.2.29] - 2026-12-25

### Changed
- Bundled CodeBuddy CLI updated to `2.191.9`

## [1.2.28] - 2026-12-24

### Changed
- Bundled CodeBuddy CLI updated to `2.191.6`

## [1.2.27] - 2026-12-23

### Changed
- Bundled CodeBuddy CLI updated to `2.191.5`

## [1.2.26] - 2026-12-15

### Changed
- Bundled CodeBuddy CLI updated to `2.191.3`

## [1.2.25] - 2026-12-13

### Changed
- Bundled CodeBuddy CLI updated to `2.191.1`

## [1.2.24] - 2026-12-10

### Changed
- Bundled CodeBuddy CLI updated to `2.191.0`

## [1.2.23] - 2026-12-07

### Changed
- Bundled CodeBuddy CLI updated to `2.190.0`

## [1.2.22] - 2026-12-05

### Changed
- Bundled CodeBuddy CLI updated to `2.189.0`

## [1.2.21] - 2026-12-03

### Changed
- Bundled CodeBuddy CLI updated to `2.188.1`

## [1.2.20] - 2026-11-30

### Changed
- Bundled CodeBuddy CLI updated to `2.188.0`

## [1.2.19] - 2026-11-26

### Changed
- Bundled CodeBuddy CLI updated to `2.187.0`

## [1.2.18] - 2026-11-24

### Changed
- Bundled CodeBuddy CLI updated to `2.186.0`

## [1.2.17] - 2026-11-17

### Changed
- Bundled CodeBuddy CLI updated to `2.185.0`

## [1.2.16] - 2026-11-13

### Changed
- Bundled CodeBuddy CLI updated to `2.184.0`

## [1.2.15] - 2026-11-11

### Changed
- Bundled CodeBuddy CLI updated to `2.183.0`

## [1.2.14] - 2026-11-10

### Changed
- Bundled CodeBuddy CLI updated to `2.182.0`

## [1.2.13] - 2026-11-07

### Changed
- Bundled CodeBuddy CLI updated to `2.181.0`

## [1.2.12] - 2026-11-05

### Changed
- Bundled CodeBuddy CLI updated to `2.180.0`

## [1.2.11] - 2026-11-03

### Changed
- Bundled CodeBuddy CLI updated to `2.179.3`

## [1.2.10] - 2026-11-02

### Changed
- Bundled CodeBuddy CLI updated to `2.179.2`

## [1.2.9] - 2026-11-01

### Changed
- Bundled CodeBuddy CLI updated to `2.179.1`

## [1.2.8] - 2026-10-31

### Changed
- Bundled CodeBuddy CLI updated to `2.179.0`

## [1.2.7] - 2026-10-29

### Changed
- Bundled CodeBuddy CLI updated to `2.178.1`

## [1.2.6] - 2026-10-28

### Changed
- Bundled CodeBuddy CLI updated to `2.177.1`

## [1.2.5] - 2026-10-27

### Changed
- Bundled CodeBuddy CLI updated to `2.177.0`

## [1.2.4] - 2026-10-26

### Changed
- Bundled CodeBuddy CLI updated to `2.176.0`

## [1.2.3] - 2026-10-25

### Changed
- Bundled CodeBuddy CLI updated to `2.175.0`

## [1.2.2] - 2026-10-24

### Changed
- Bundled CodeBuddy CLI updated to `2.174.0`

## [1.2.1] - 2026-10-23

### Changed
- Bundled CodeBuddy CLI updated to `2.173.0`

## [1.2.0] - 2026-10-23

### Added
- `auto-update-cli.yml`: daily check of npm for a newer bundled CLI, then bump → build → tag → release
- Bundled CLI version pinned in `package.json` (`codebuddyCliVersion`); `build.yml` verifies it matches the download

### Changed
- Port selection now tries the ports the CLI remembers in `~/.codebuddy/web-ui-port.json` first, so an already running CLI is reused instead of a second server being spawned
- README front matter now describes the one-click start instead of install-time details

## [1.1.1] - 2026-10-23

### Fixed
- App failed to start: `IS_PACKAGED` was used before its declaration, and `PORT` was never defined
- Port conflict no longer kills the occupying process (previously `taskkill /T /F` on whatever held the port); the app now walks to the next free port instead
- "Stop service" only stops a server this app spawned — a reused external CLI is left running

### Changed
- Default port is now 8317, scanning up to 8317+19; override the start of the range with `CODEBUDDY_DESKTOP_PORT`

## [1.1.0] - 2026-10-22

### Changed
- Renamed project and product from "CodeBuddy Harness" to **codebuddy-desktop**
- Chinese README is now the default; English version available at [README_EN.md](README_EN.md)
- Added disclaimer: this is a client wrapper, not reverse engineering or cracking

## [1.0.0] - 2026-10-22

### Added
- Self-contained Windows desktop client for [CodeBuddy Code](https://www.npmjs.com/package/@tencent-ai/codebuddy-code)
- Bundles the full CodeBuddy CLI (~280MB) — zero external dependencies (no Node.js, no npm, no global install required)
- Tray-resident: closing the window minimizes to system tray; click tray icon to restore
- Background service: CLI runs hidden, survives window close, auto-restarts on crash
- Full access permission mode (`fullAccess`) by default
- Auto-login: reads gateway password from `~/.codebuddy/settings.json`
- Single-instance lock: launching twice focuses the existing window
- Boot auto-start option (from tray menu)
- F12 developer tools for debugging
- Desktop + Start Menu shortcuts
