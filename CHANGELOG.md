# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/) and this project adheres to [Semantic Versioning](https://semver.org/).

## [5.0.3] - 2026-11-30
### Fixed
* Reinstate `IgnoreProperties` check to ignore `umbracoInternalRedirectId` for MNTP and Content pickers, previously always returned `null`

## [5.0.2] - 2026-11-19
### Fixed
* Block List items without settings can't be created, switch `ModelFactory` to use `Activator` factory with typed params

## [5.0.1] - 2026-11-19
### Added
* New `ModelFactory` for more efficiently locating & converting types

### Fixed
* Blocks and media are no longer dropped from properties that allow items of several types sharing an interface
* Multi-Node Tree Pickers set to content, or with no start node type, no longer throw `NotSupportedException` during model generation
* Single Block properties on Umbraco v17-v18 are typed by their allowed element types, rather than as a plain `BlockListItem`

## [5.0.0] - 2026-11-17
### Added
* Support for SuperValueConverters on Umbraco v15.4-v17 (LTS) and v18-v19
* Support for new Content Picker / Element Picker / Member Picker editors
* Support for new "single" Block / Document Picker / Media Picker editors
* Delivery API output is passed through to the Core value converters

### Changed
* Package namespace is now `Umbraco.Community.SuperValueConverters`

### Removed
* Nested Content support, as it was removed from Umbraco
* Support for Umbraco v9-v13, which remains on the 4.x releases

## [4.2.2] - 2026-11-19
### Fixed
* Block List items without settings can't be created, switch `ModelFactory` to use `Activator` factory with typed params

## [4.2.1] - 2026-11-19
### Added
* New `ModelFactory` for more efficiently locating & converting types

### Fixed
* Blocks and media are no longer dropped from properties that allow items of several types sharing an interface

### Removed
* Support for Umbraco 9 and .NET 5

## [4.2.0] - 2026-11-17
### Added
* Support for Block List Editors to return `BlockListItem<TContent>` or `BlockListItem<TContent, TSettings>`
* Support for Media Pickers _(v3)_ to return `MediaWithCrops<TMedia>`

### Deprecated
* SuperValueConverters no longer uses `IPickerSettings` for configuration

## [4.1.1] - 2024-05-30
### Fixed
* Prevent automatically upgrading to Umbraco 14

## [4.1.0] - 2024-02-18
### Added
* Support for SuperValueConverters on Umbraco 13 (LTS)

## [4.0.1] - 2023-01-20
### Fixed
* Multi-Node Tree Picker sometimes returns `IPublishedElement` when multiple allowed types are selected

## [4.0.0] - 2022-11-28
### Added
* Initial release of SuperValueConverters for Umbraco v9, v10 (LTS), and v11

## [3.1.0] - 2022-05-29
### Added
* Optional `IgnoreProperties` collection for specific properties to bypass the converter
* Multi-Node Tree Picker bypasses the converter for "umbracoRedirect" and "umbracoInternalRedirectId" properties
* Improved metadata for `SuperValueConverterBase` methods

## [3.0.1] - 2021-03-15
### Changed
* Targeting `Umbraco.Cms.Infrastructure` as all of `Umbraco.Cms.Web.Common` is not needed

### Fixed
* Core Multi-Node Tree Picker converter was not being replaced correctly during startup

## [3.0.0] - 2021-03-03
### Added
* Initial release of SuperValueConverters for Umbraco 9

## [2.2.1] - 2023-01-20
### Fixed
* Multi-Node Tree Picker sometimes returns `IPublishedElement` when multiple allowed types are selected

## [2.2.0] - 2022-05-29
### Added
* Optional `IgnoreProperties` collection for specific properties to bypass the converter
* Multi-Node Tree Picker bypasses the converter for "umbracoRedirect" and "umbracoInternalRedirectId" properties
* Improved metadata for `SuperValueConverterBase` methods

## [2.1.0] - 2021-01-22
### Added
* Retreiving published content models from Umbraco's type cache
* Support for de-registering core converters

### Fixed
* Improved null checking for picker settings
* Accurately finding shared interfaces for types

## [2.0.1] - 2019-07-25
### Added
* Umbraco 8.1 as the minimum required Umbraco version

### Fixed
* Converters use `IPublishedPropertyType` for compatibility with Umbraco 8.1
* Broken links in Changelog

## [2.0.0] - 2019-07-22
### Added
* Support for Umbraco 8 and `IPublishedElement`
* A single unified model for picker settings across all converters
* Support for the cleaner SDK project format
* Azure DevOps build pipeline configuration

### Removed
* Media picker converter as the functionality is now hanlded by Umbraco 8

## [1.2.0] - 2019-07-22
### Added
* Abstract `SuperValueConverterBase` class to support custom implementations

### Fixed
* Protection level of picker settings models is now internal
* Handling nulls when discovering types by name

## [1.1.0] - 2019-04-14
### Added
* Returning composition interfaces where more than one doctype is allowed and both inherit from the same models
* Updates to documentation on using compositions with Models Builder

### Fixed
* Protection level of extensions, helpers and pre-value mapper is now internal

## [1.0.1] - 2019-03-26
### Added
* New logo for package

### Fixed
* Checking for missing prevalues when mapping
* Handling nulls when mapping prevalues to arrays
* Resolving Nested Content properties with only one doctype

## [1.0.0] - 2019-02-06
### Added
* Initial release of SuperValueConverters for Umbraco 7.7
* Support for Media Picker, Multi-Node Tree Picker and Nested Content
* README file with information about the project and screenshots
* MIT license in the form of a LICENSE.md file

[Unreleased]: https://github.com/callumbwhyte/super-value-converters/compare/release-5.0.3...HEAD
[5.0.3]: https://github.com/callumbwhyte/super-value-converters/compare/release-5.0.2...release-5.0.3
[5.0.2]: https://github.com/callumbwhyte/super-value-converters/compare/release-5.0.1...release-5.0.2
[5.0.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-5.0.0...release-5.0.1
[5.0.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-4.2.0...release-5.0.0
[4.2.2]: https://github.com/callumbwhyte/super-value-converters/compare/release-4.2.1...release-4.2.2
[4.2.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-4.2.0...release-4.2.1
[4.2.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-4.1.1...release-4.2.0
[4.1.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-4.1.0...release-4.1.1
[4.1.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-4.0.1...release-4.1.0
[4.0.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-4.0.0...release-4.0.1
[4.0.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-3.1.0...release-4.0.0
[3.1.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-3.0.1...release-3.1.0
[3.0.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-3.0.0...release-3.0.1
[3.0.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-2.2.0...release-3.0.0
[2.2.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-2.2.0...release-2.2.1
[2.2.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-2.1.0...release-2.2.0
[2.1.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-2.0.1...release-2.1.0
[2.0.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-2.0.0...release-2.0.1
[2.0.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-1.2.0...release-2.0.0
[1.2.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-1.1.0...release-1.2.0
[1.1.0]: https://github.com/callumbwhyte/super-value-converters/compare/release-1.0.1...release-1.1.0
[1.0.1]: https://github.com/callumbwhyte/super-value-converters/compare/release-1.0.0...release-1.0.1
[1.0.0]: https://github.com/callumbwhyte/super-value-converters/tree/release-1.0.0