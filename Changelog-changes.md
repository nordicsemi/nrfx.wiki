## Preparing changelog

Changelog file was created to track changes in the nrfx project. Remember that this file is
created for developers. Make it simple and clear.

### Added entries

Changelog file is splitted into two main sections:
 * Version section contains release version and date.
 * Changes section connected to version section.

Changes sections are strictly connected to release version. New change desctiption should be added
in one of the section:
 * Added - if new feature was added.
 * Changed - if code was updated or API was changed.
 * Fixed - if bug was fixed.
 * Removed - if function or code functionality was removed.

Every entry should be written in the past tense.

### Example

Every change has to be placed in proper section in unreleased version. Only code owners can create
release and give it right version.

```
# Changelog
All notable changes to this project are documented in this file.

## [Unreleased]
### Added
- Added function for checking if a TIMER instance is enabled.

### Changed
- Refactored SPIM driver and HAL.

### Fixed
- Fixed definitions related to compare channels in the TIMER HAL.

## [1.0.0] - 2020-02-20
```
