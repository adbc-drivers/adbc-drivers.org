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

# Changelog for MariaDB Driver

## v0.2.0 (2026-12-08)

### New Features

- Cancel queries with KILL QUERY instead of closing the connection
- Add some XDBC info in GetInfo

### Bug Fixes

- Update dependencies to pick up CVE fixes
- Handle BIGINT UNSIGNED

## v0.1.6 (2026-11-10)

Initial release.
