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

# Changelog for Amazon Redshift Driver

## v1.11.0 (2026-12-08)

### New Features

- Align table types with JDBC driver

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v1.10.0 (2026-12-01)

### New Features

- Add some XDBC metadata in GetInfo
- Add OID/typmod schema field metadata to result sets

## v1.9.0 (2026-11-10)

### New Features

- Add build for Windows/arm64
- Allow passing username with cluster_type=redshift-iam to have the driver fetch the credentials for that user (instead of assuming the IAM user)

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v1.8.1 (2026-10-21)

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v1.8.0 (2026-10-13)

### New Features

- Include temporary tables in GetObjects results
- Support fetching a new IdP access token for each connection using a configurable token endpoint

### Bug Fixes

- Fix IdP token authentication failing with a "failed to authenticate" error
- Update dependencies to pick up CVE fixes

## v1.7.0 (2026-09-09)

### New Features

- Cache AWS Identity Center browser authentication tokens on disk to reduce repeated browser prompts across connections and processes

### Bug Fixes

- Fix `redshift.connect_timeout` and `redshift.connect_timeout_ms` being incorrectly reported as unknown options
- Update dependencies to pick up CVE fixes and bump the Go version

## v1.6.0 (2026-08-18)

### Bug Fixes

- Bump the Go version to pick up CVE fixes
- Report 0 affected rows instead of -1 for DDL statements

## v1.5.0 (2026-07-31)

### New Features

- Support dictionary-encoded bind parameters and the Arrow null type
- Make VARBYTE size configurable and increase default size for GeoArrow data staged as VARBYTE in bulk ingest
- Support server-side statement cancellation

## v1.4.0 (2026-07-07)

### Bug Fixes

- Correctly query decimal values whose decimal representation ended in multiple zeroes

(redshift-v1-3-0)=
## v1.3.0 (2026-05-25)

### New Features

- Add `REDSHIFT:type` metadata on result set schema fields to provide the database's type name
- Preserve SRID in GEOMETRY and GEOGRAPHY columns
- Ingest GeoArrow arrays as GEOMETRY/GEOGRAPHY (this uses a staging table as these types cannot be directly uploaded)

### Bug Fixes

- Ingest Arrow strings as VARCHAR(MAX) instead of TEXT
- Pass credentials to COPY in bulk ingest, when AWS access key/secret key are specified directly
- Fix GetTableSchema only being usable once per connection

## v1.2.1 (2026-03-11)

### New Features

- Improve ingest performance by uploading fewer, larger files

## v1.1.0 (2026-01-07)

### New Features

- Support IdP token authentication
- Support more options for IdP browser authentication
- Support bind/ingest for Arrow list and struct types (as Redshift SUPER columns)
- Support GEOMETRY, GEOGRAPHY, HLLSKETCH, and SUPER

## v1.0.0 (2025-09-18)

- Initial release
