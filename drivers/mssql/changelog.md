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

# Changelog for Microsoft SQL Server Driver

## v1.9.0 (2026-12-09)

### New Features

- Support executable workload identity for SQL authentication
- Return XDBC column metadata in GetObjects
- Return system tables in GetObjects
- Support ExecuteSchema with bound parameters
- Add some XDBC info in GetInfo
- Accept JDBC table type filters
- Cancel query server-side when statement is cancelled
- Upgrade to go-mssqldb 1.12.0

### Bug Fixes

- Update dependencies to pick up CVE fixes
- Properly retrieve Azure credential from driver
- Properly handle `fedauth` case-insensitively

## v1.8.0 (2026-11-10)

### New Features

- Add build for Windows/arm64

### Bug Fixes

- Update dependencies to pick up CVE fixes
- When ingesting into VARCHAR (not NVARCHAR), let the server handle encoding conversions; previously text may have become mangled ([issue #16](https://github.com/adbc-drivers/mssql/issues/16))

## v1.7.1 (2026-10-21)

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v1.7.0 (2026-10-13)

### New Features

- Add `mssql.query.datetimeoffset_type` option to return DATETIMEOFFSET as `arrow.timestamp_with_offset`, preserving the original UTC offset
- Add `mssql.query.datetimeoffset_precision` option to choose between preserving the full date range and fractional-second precision
- Support binding and ingesting `arrow.timestamp_with_offset` as DATETIMEOFFSET (Fabric Data Warehouse does not support DATETIMEOFFSET columns)

### Bug Fixes

- Restore support for querying DATETIMEOFFSET as `timestamp[us, tz=UTC]` by default
- Correct UUID byte order when reading, binding, and ingesting UNIQUEIDENTIFIER values
- Fix GetObjects metadata queries for other catalogs and avoid errors for inaccessible catalogs
- Honor `mssql.ingest.method` when set on a connection
- Update dependencies to pick up CVE fixes

## v1.6.2 (2026-09-10)

### Bug Fixes

- Prevent excessive memory allocation when parsing malformed GeoArrow WKB values
- Update dependencies to pick up CVE fixes and bump the Go version

## v1.6.1 (2026-08-18)

### Bug Fixes

- Bump the Go version to pick up CVE fixes

## v1.6.0 (2026-07-30)

### New Features

- Support dictionary/null binding
- Implement experimental trace propagation

## v1.5.0 (2026-07-07)

### New Features

- Add support for Microsoft Fabric Data Warehouse, including ingest support, OneLake support, `INSERT BULK`, and compatibility improvements
- Add support for querying, binding, and ingesting `SQL_VARIANT`

### Bug Fixes

- {{BREAKING_CHANGE}} When ingesting `geoarrow.wkb`, ingest as GEOGRAPHY only when SRID and `"edges":"spherical"` are defined. See the new option `mssql.ingest.geo_type`
- Fix typos in `INSERT BULK` support

## v1.4.1 (2026-05-22)

### Bug Fixes

- Restore support for SMALLDATETIME, IMAGE, UNIQUEIDENTIFIER, and XML types

(mssql-v1-4-0)=
## v1.4.0 (2026-05-19)

### New Features

- Add `mssql.query.large_text_type` option to choose what Arrow type to use for NVARCHAR(MAX) and other similar database types
- Support passing a catalog/schema name to GetTableSchema
- Add `MSSQL:type` metadata on result set schema fields to provide the database's type name
- Support querying GEOMETRY/GEOGRAPHY types as well-known binary (WKB) with the [GeoArrow](https://geoarrow.org/) extension type, with the SRID inferred from the first batch of data
- Support ingesting GeoArrow WKB

### Bug Fixes

- Support ExecuteSchema for queries with unnamed columns ([mssql#7](https://github.com/adbc-drivers/mssql/issues/7))
- Map TINYINT to Arrow `uint8` instead of `int8`
- Support Kerberos authentication (which was advertised before, but not properly enabled at build time) ([mssql#8](https://github.com/adbc-drivers/mssql/issues/8))

## v1.3.1 (2026-03-11)

### Bug Fixes

- Ingest string columns as `NVARCHAR(MAX)` (instead of the deprecated `NTEXT`)
- Fix a bug where reusing a statement to execute a query after a bulk ingest would give an empty result set

## v1.3.0 (2026-02-19)

### New Features

- Improve query performance by optimizing the underlying [microsoft/go-mssqldb](https://github.com/microsoft/go-mssqldb) library[^opt-1.3.0]

## v1.2.0 (2026-01-12)

### New Features

- Add support for Microsoft Entra ID authentication

## v1.1.0 (2026-01-07)

### New Features

- Add support for querying DATETIME2, CHAR/NCHAR types
- Add for binding/ingesting Arrow large/view/fixed-size string and binary types

## v1.0.0 (2025-09-18)

- Initial release

[^opt-1.3.0]: https://columnar.tech/blog/adbc-driver-optimization-deep-dive
