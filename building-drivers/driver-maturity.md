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

(driver-maturity)=
# Driver Maturity

Use these feature lists to assess whether a driver is ready for a prerelease
or its first full release.

Prereleases use a version suffix such as `v0.1.0-alpha.1`. A first release is
the first version without a prerelease suffix, such as `v0.1.0`.

## Pre-release Driver Feature List

- Driver can be built, loaded through an ADBC driver manager, and installed
  on Linux, macOS, and Windows, with any platform exceptions explicitly
  documented.
- Connects using a documented authentication method.
- Supports connecting through the ADBC `uri` option using a documented,
  driver-appropriate scheme, such as `presto://` or `mysql://`.
- Executes basic SQL queries and returns valid Arrow results.
- Supports an initial set of database types, including null values.
- Provides basic error reporting and resource cleanup.
- Integrates with the shared validation suite; implemented features have
  passing tests.
- Documents installation, usage, supported features, and known limitations.

## First Release Driver Feature List

- Meets all pre-release requirements.
- Provides installable Linux, macOS, and Windows packages. Linux/ARM64 and
  Windows/ARM64 builds are recommended but may be omitted when necessary.
- Reliably executes queries, including empty results, multiple result
  batches, and statements without result sets.
- Correctly handles common database types, Unicode, nulls, decimals, and
  timestamps; documents conversion and precision limitations.
- Supports basic metadata discovery: `GetInfo`, `GetObjects` through tables
  and columns, and `GetTableSchema`.
- Supports parameter binding through Arrow batches and streams where
  applicable.
- Supports bulk ingestion with create and append modes for writable
  backends; documents other ingestion modes individually.
- Handles invalid SQL, invalid options, missing objects, and unsupported
  operations with appropriate errors.
- Supports repeated execution and parameter rebinding; remains usable after
  recoverable errors.
- Correctly manages connection, statement, reader, and bound-data lifetimes,
  including early termination of result consumption.
- Provides connection/query timeouts for remote databases and validates
  cancellation where supported.
- Tests the primary authentication method and TLS configuration where
  applicable.
- Passes required shared validation tests against the release binaries and
  declared database/backend versions.
- Publishes a quickstart, type mappings, compatibility information, and known
  limitations.
- Has no unresolved release-blocking crashes, data corruption, or resource
  leaks in supported workflows.
- Supports transactions, including autocommit control, commit, and rollback.
- Supports parameter-schema introspection through `GetParameterSchema` for
  prepared statements.
- Supports query-result-schema discovery through `ExecuteSchema`, describing
  the output columns without executing the query.
- Supports bulk ingestion into temporary tables.
- Reports constraint metadata through `GetObjects`, including primary keys,
  foreign keys, unique constraints, and check constraints where applicable.

## Optional Features

The following features are optional for the first release. Advertised support
should be validated and documented.

- **Statistics:** Exposes table and column statistics through `GetStatistics`.
- **Partitioned results:** Supports `ExecutePartitions` and `ReadPartition`
  so that portions of a query result can be retrieved independently.
