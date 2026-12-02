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

# Changelog for Kinetica Driver

## v7.2.2 (2026-12-02)

### New Features

- Update underlying Rust API to 7.2.5.

### Bug Fixes

- Support fail-back with OAuth.
- Prevent fail-back from re-enabling auto-discovery.
- Prevent distributed operations from proceeding before rank URLs have been established.
- Properly report bulk ingest initialization errors when confirming target table.

## v7.2.1 (2026-11-24)

- Initial release
