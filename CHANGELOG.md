# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
### Added
- Audiobookshelf and LibriSync are backed up to the NAS (nas-02) whenever it is online
- LibriSync Server downloads new Audible purchases into the Audiobookshelf library
### Fixed
- NAS backup reads the library from the compose bind mount, not the bookshelf_audiobooks volume (#29)
### Changed
- `./update` runs `docker compose up -d --remove-orphans`, so removed containers leave the host too
- Watchtower updates on a WATCHTOWER_SCHEDULE cron (default hourly) and removes superseded images
- Replaced Watchtower with audiobookshelf-update.timer, an hourly ./update at UPDATE_MINUTE (#32)
### Deprecated
### Removed
- Dozzle log viewer: logs now go to the journal and VictoriaLogs, so it duplicated that
### Deployment Changes
- WATCHTOWER_POLL_INTERVAL replaced by WATCHTOWER_SCHEDULE (6-field cron); override via .env

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created