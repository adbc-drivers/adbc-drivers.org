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

# Changelog for Apache Spark Driver

## v0.5.0 (2026-12-09)

### New Features

- Experimental: add method to relay Spark Connect requests
- Add gRPC error details in error metadata
- Add option to add arbitrary extra headers on requests
- Enable TLS by default for Spark Connect
- Report table types from SHOW TABLE EXTENDED in GetObjects

### Bug Fixes

- Update dependencies to pick up CVE fixes
- Return an invalid-state error for calls after Close
- Match GetObjects name filters on the client

## v0.4.0 (2026-11-10)

### New Features

- Add build for Windows/arm64
- Test against Spark 4.2, 4.3 as well

### Bug Fixes

- Update dependencies to pick up CVE fixes
- For Thrift backends, filter out tables that don't belong to the schema in question

## v0.3.0 (2026-10-22)

### New Features

- Support dictionary-encoded bulk ingestion

### Bug Fixes

- Prevent table listing operations from failing when DESCRIBE TABLE fails on an individual table
- Update dependencies to pick up CVE fixes

## v0.2.2 (2026-10-14)

### Bug Fixes

- Map Spark Connect gRPC errors to the correct ADBC status codes
- Update dependencies to pick up CVE fixes

## v0.2.1 (2026-09-09)

### Bug Fixes

- Update dependencies to pick up CVE fixes and bump the Go version

## v0.2.0 (2026-08-18)

### New Features

- Support Microsoft Fabric Lakehouse with Livy

### Bug Fixes

- Bump the Go version to pick up CVE fixes

(spark-v0-1-0)=
## v0.1.0 (2026-07-20)

### New Features

- Implement GetTableSchema
- Add option to set catalog on initial connect

### Bug Fixes

- Guard against panic in Livy

## v0.1.0-alpha.3 (2026-07-10)

### New Features

- Add the `spark.ingest.location` option to specify the LOCATION clause for CREATE TABLE in bulk ingest
- Improve compatibility with Spark Connect on Amazon EMR
- Improve compatibility with Livy on Amazon EMR

### Bug Fixes

- Bumped Go version to address security vulnerabilities (CVEs)
- Properly release Spark Connect sessions on disconnect
- Accept `auth_type=none` for Livy
- Accept no username with Spark Connect when `auth_type=none`

## v0.1.0-alpha.2 (2026-06-02)

- Initial release
