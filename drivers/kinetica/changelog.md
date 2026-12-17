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

## v7.2.3 (2026-12-17)

### Bug Fixes

- Send a unique `ksessionid` header per connection so load balancers configured to use it can keep requests on one server
- Correct the documented default of `kinetica.max_retries` to `3`

## v7.2.2 (2026-12-02)

### New Features

- Update Kinetica Rust API dependency to 7.2.5.

## v7.2.1 (2026-11-24)

- Initial release
