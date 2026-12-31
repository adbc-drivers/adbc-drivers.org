---
# Copyright (c) 2026 ADBC Drivers Contributors
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#         http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
{}
---

# Changelog for Quixote Driver

## v0.8.0 (2026-12-31)

This release also includes the changes from Quixote 0.7.1 and 0.7.2, which were not published as driver releases. See [Quixote's changelog](https://quixote.sh/changelog/) for the full list of changes and upgrade guidance.

### Breaking Changes

- Read `timedelta` columns in Parquet files as `INTERVAL` (Arrow `duration`) instead of integers; use `epoch(x)` to get seconds
- Return an error from `COPY ... TO` when the file name promises a format other than the one written, such as `result.csv`

### New Features

- Support subtracting one time from another, and comparing, sorting, and aggregating the resulting intervals
- Support Arrow `duration` parameters
- Add list comprehensions, `list_transform`, `list_filter`, and many other list functions
- Read Parquet files whose columns differ with `union_by_name => true`
- Add `map_contains` and `round_even`
- Run range joins, distinct counts, and queries over many Parquet files or nested columns faster
- Use less memory for `GROUP BY` and `DISTINCT` on widely spaced integers

## v0.7.0 (2026-12-30)

See [Quixote's changelog](https://quixote.sh/changelog/) for the full list of changes and upgrade guidance.

### New Features

- Add SQL support for time zones, moving medians, and vectors
- Support Unicode case conversion in `upper`, `lower`, and `initcap`

### Bug Fixes

- Fix `regexp_replace` silently ignoring the `i`, `s`, and `l` options

## v0.6.0 (2026-12-28)

This release fixes queries that gave wrong results in v0.5.1 without an error, so we recommend it to everyone. See [Quixote's changelog](https://quixote.sh/changelog/) for everything in Quixote 0.6.0, including changes that can affect existing queries.

### New Features

- Support `WITH RECURSIVE`, `MERGE INTO`, `LATERAL`, `unnest`, and lists, structs, and maps
- Support window frames (`ROWS`, `RANGE`, `GROUPS`), as-of joins, and joins without an equality condition
- Add many aggregates and functions, including `median`, quantiles, `string_agg`, `strftime`, and `time_bucket`
- Read more Parquet types and encodings, including Brotli, `INT96`, and millisecond and nanosecond timestamps
- Allow bulk ingest of data whose columns differ from the table only in nullability or metadata
- Allow parameters after `LIMIT`, `OFFSET`, and `FETCH FIRST`
- Use much less memory for queries over Parquet, and run many queries faster

### Bug Fixes

- Match columns by name, not by position, when one query reads several bound Parquet paths
- Fix bulk ingest in `replace` mode losing a table's rows after a failed ingest
- Fix a crash when a connection is released before its statements
- Fix wrong results from integer division on `UBIGINT` columns
- Return an error, not a wrong number, when an integer overflows

## v0.5.1 (2026-12-16)

- Initial release
