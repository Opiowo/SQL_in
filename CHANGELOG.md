# Change Log

All notable changes to the "sql-in" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## [1.0.2]

- Fixed the `SQL VALUES() Statement` output: the opening bracket now goes before the keyword, `(values ...)`, instead of after it (`values(`), so the result runs in T-SQL

## [1.0.1]

- Replaced the demo images with original diagrams (the previous ones were screen recordings from the upstream author)

## [1.0.0]

- First Marketplace release, published as `keshu`
- Added a "Double Single Quotes" quote style (`''value''`) for use inside an `OPENQUERY` string literal
- Added the `SQL VALUES() Statement` command, turning a selection into a TSQL `VALUES()` statement with a configurable column delimiter (`sqlIn.valuesDelimiter`)
- New icon

## [0.1.0]

- Forked from [sql-in-statements](https://github.com/edwardpcharles/sql-in-statements)
- Added `sqlIn.trimValues` setting to trim whitespace from each value before quoting
- Added `sqlIn.skipEmptyLines` setting to skip empty/whitespace-only lines
- Added `sqlIn.removeDuplicates` setting to drop duplicate values

## [Unreleased] (upstream)

- Initial release
- Updated background color in package
- Updated Readme