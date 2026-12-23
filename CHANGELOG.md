# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Python 3.14 and 3.15 in the continuous integration pipeline
* Line endings of the files normalized to LF

### Fixed

*

## [0.3.0] - 2026-03-04

### Added

* Support for resending notification emails via `GET /admin/resend?since=<ISO8601>`

## [0.2.10] - 2024-09-09

### Fixed

* Issues with the Dropbox API client

## [0.2.9] - 2024-06-05

### Fixed

* Safety filter for "invisible" files added

## [0.2.8] - 2024-01-17

### Added

* Support for the `NOTIFIER_REPLY_TO` configuration variable

## [0.2.7] - 2023-06-14

### Added

* A new file `extra.txt` with extra dependencies

## [0.2.6] - 2023-06-14

### Changed

* Bumped dependencies

## [0.2.5] - 2023-06-13

### Fixed

* Removed async references

## [0.2.4] - 2023-06-13

### Fixed

* Some small issues

## [0.2.3] - 2023-06-13

### Changed

* Forced admin permissions for accessing all routes (except OAuth)

## [0.2.2] - 2023-06-13

### Changed

* Automatic update of access tokens

## [0.2.1] - 2023-06-13

### Changed

* Bumped `dropbox-api` version

## [0.2.0] - 2023-06-13

### Added

* Support for shared links
* Initial support for the `APIConfig` model

## [0.1.0] - 2023-06-01

### Added

* Initial code structure
* Added `CHANGELOG.md` file
* Scheduler support
* Support for receivers, CC and BCC in email notification
