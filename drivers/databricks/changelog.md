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

# Changelog for Databricks Driver

## v0.5.0 (2026-12-08)

### New Features

- Add a redirect URL option to browser login
- Add client ID and scopes to browser login
- Add external-browser OAuth login
- Add some XDBC info in GetInfo
- Add session parameter options
- Add user agent option
- Add the query ID to result metadata
- Add Azure client secret auth type
- Add OIDC auth type
- Add OAuth scopes option
- Add options to set per-database and per-statement query tags

### Bug Fixes

- Update dependencies to pick up CVE fixes
- Report a lost session as SQLSTATE 08003
- Reuse the connection pool
- Keep the SQLSTATE of connection-level errors
- Keep the default retries when the retry count is unset
- Report a failed result stream instead of ending early
- Annotate result fetch errors with rich metadata
- Report cancelled and timed-out queries as such

## v0.4.0 (2026-11-10)

### New Features

- Add build for Windows/arm64
- Map not-found SQLSTATEs to StatusNotFound
- Add databricks.auth_type

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v0.3.0 (2026-10-22)

### New Features

- Support dictionary arrays in binding and ingestion

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v0.2.0 (2026-10-09)

### New Features

- Support named query parameters
- Support decimal data types

### Bug Fixes

- Update dependencies to pick up CVE fixes

## v0.1.3 (2026-07-15)

### Bug Fixes

- Bumped Go version to address security vulnerabilities (CVEs)

## v0.1.2 (2026-01-28)

- Initial release
