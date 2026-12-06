## 1.2.3
- Chore: Raise minimum `analyzer` to 14.0.0 (`>=14.0.0 <15.0.0`) and set `_fe_analyzer_shared` to `>=104.0.0 <112.0.0`, matching what analyzer 14.x requires. Verified against both the lowest and latest resolvable versions.
- Chore: Update dependencies, including `analyzer` 14.7.0, `_fe_analyzer_shared` 111.0.0, `dart_style` 3.1.14, `glob` 2.2.0, `frontend_server_client` 4.2.0 and `hotreloader` 4.5.0.
- Fix: Track the automatic rebuild retry with an internal parameter instead of a `--rebuild-retry` argument, which was forwarded to the build scripts and rejected as an unknown option.

## 1.2.2
- Feat: Add automatic recovery mechanism in `lean_builder.dart` to rebuild pre-build script and retry when isolate spawning fails.
- Fix: Update extension type handling to use `namePart` instead of `primaryConstructor` for compatibility with latest analyzer.
- Fix: Correct `isAbstract` property in method building to use `!node.isComplete` instead of `node.isAbstract`.
- Chore: Add analyzer exclusions for build and platform-specific directories in `analysis_options.yaml`.
- Chore: Update visibility annotations in test utilities for better API clarity.
- Fix: Widen `_fe_analyzer_shared` bounds to `>=98.0.0 <106.0.0` and `dart_style` to `>=3.1.8 <4.0.0` to match the declared `analyzer` range.

## 1.2.1
- Chore: Update `analyzer` to support versions 10.0.0 to 14.x and bump `_fe_analyzer_shared` to ^105.0.0.

## 1.2.0
- Feat: Support private named parameters in constructors.
- Chore: Update `analyzer` and `_fe_analyzer_shared` dependency versions.
- Chore: Set minimum Dart SDK version to 3.12.0.

## 0.1.11
- Chore: update to analyzer 13.x and compatible _fe_analyzer_shared versions

## 0.1.10
- Chore: allow fe_analyzer_shared 93.0.0
## 0.1.9
- FIX: fix a compatibility issue with analyzer 12.0.0
## 0.1.8
- Chore: update analyzer and _fe_analyzer_shared version constraints

## 0.1.7
- Chore: change analyzer constrans to support 10.0.0 and fix depericatons
- Chore: bump watcher version to 1.2.1

## 0.1.6
- Chore: Add test helpers for lean_builder package
- fix: revert to using watcher 1.1.4 because 1.2 is broken on macos
## 0.1.5
- feat: improve build performance and efficiency
- fix: minor bug fixes and stability improvements

## 0.1.4
- chore: update dependencies

## 0.1.3
- fix: a couple windows related path issues
- fix: correctly resolve relative asset imports
- fix: URI handling for directories with spaces in their paths
- fix: stop canonicalizing paths from `package:` URIs
- fix: update references from name2 to name in IdentifierRef and related classes
- chore: downgrade meta package to version ^1.12.0 for compatibility

## 0.1.2
- chore: update analyzer packages to a compatible version range
## 0.1.1
- chore: update dependencies
## 0.1.0+1
- chore: downgrade some pinned dependencies to avoid breaking changes
## 0.1.0
- chore: update analyzer packages and remove deprecated code
- chore: update dependencies
## 0.1.0-alpha.13
- fix: preBuildScriptUri path decoding error #4
## 0.1.0-alpha.12
- chore: update lints package constrain to ^6.0.0
- fix: track changes of path hosted packages
## 0.1.0-alpha.11
- chore: Remove flutter_test dependency from pubspec.yaml
## 0.1.0-alpha.10
- feat: introduce PathMatcher for flexible asset finding
- fix: assets reader does not follow symlinks now
- fix: formatter page-width role is now included before any generated content'
## 0.1.0-alpha.9
- fix: exclude none-dart files from being scanned for references by ReferencesScanner
## 0.1.0-alpha.8
- fix: add missing 'applies' property to @LeanBuilder
- fix: none dart outputs are now properly tracked
## 0.1.0-alpha.7
- fix: downgrade lints package version from 6.0.0 to 5.1.1
## 0.1.0-alpha.6
- fix: Add default constructor for classes with no constructors.
- feat: Add page_width role with fixed number for all generated files.
## 0.1.0-alpha.5
- pre-build script snapshot is now generated on run not shipped
## 0.1.0-alpha.4
- expose Asset
- fix fields are bing resolved multiple times
## 0.1.0-alpha.3
- clean up some code
## 0.1.0-alpha.2
- fix: fix some early bugs.
## 0.1.0-alpha.1
- cleanup: remove unused code

## 0.1.0-alpha

- Initial version.
