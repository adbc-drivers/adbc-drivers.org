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

# Changelog for Trino Driver

## v0.9.0 (2026-12-08)

### New Features

- Add some XDBC info in GetInfo
- Support query cancellation
- Reuse the OAuth token across connections and processes

### Bug Fixes

- Update dependencies to pick up CVE fixes
- Adopt row cancellation handling

## v0.8.0 (2026-11-10)

### New Features

- Add build for Windows/arm64
- Add option to send extra HTTP headers on requests
- Support client certificate authentication
- Add option to impersonate a user
- Tolerate trailing semicolons in queries

### Bug Fixes

- Update dependencies to pick up CVE fixes
- Serialize timezone-aware timestamps in UTC, fixing precision issues in bulk ingest and parameter binding

## v0.7.0 (2026-10-22)

### New Features

- Bump trino-go-client to v1.4.1
- Support parameterized year/month and day/time intervals as Arrow month-day-nanosecond intervals

### Bug Fixes

- Report fractional-second precision correctly in interval field metadata
- Update dependencies to pick up CVE fixes

## v0.6.1 (2026-10-15)

### Bug Fixes

- Bundle timezone data in shared libraries

## v0.6.0 (2026-10-09)

### New Features

- Support transactions

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v0.5.3 (2026-09-08)

### Bug Fixes

- Update dependencies to pick up CVE fixes and bump the Go version

## v0.5.2 (2026-08-18)

### Bug Fixes

- Handle/test all timestamp precisions
- Bump the Go version to pick up CVE fixes

## v0.5.1 (2026-07-30)

### New Features

- Update dependencies

(trino-v0-5-0)=
## v0.5.0 (2026-07-06)

### New Features

- Add `ARRAY` column type support

### Bug Fixes

- Support TLS connections and validate over TLS

## v0.4.0 (2026-06-09)

### New Features

- Add `trino.statement.last_query_id` option to retrieve the query ID ([trino#84](https://github.com/adbc-drivers/trino/issues/84))
- Support ADBC's GetStatistics API call
- Support specifying the target catalog/schema for bulk ingest

## v0.3.1 (2026-03-10)

Patch release updating dependencies only.

## v0.3.0 (2026-02-19)

### New Features

- Optimize bulk ingest by batching INSERTs accounting for Trino query size limits
- Test and enable Trino UUID and Arrow float16 types
- Add option to bypass TLS certificate validation

## v0.2.0 (2026-02-19)

### New Features

- Improve error messages
- Support binding Arrow binary_view and fixed_size_binary types

### Bug Fixes

- Override the HTTP client timeout to prevent spurious timeouts

## v0.1.0 (2025-10-16)

Initial release.
