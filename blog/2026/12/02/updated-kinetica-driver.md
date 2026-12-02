---
blogpost: true
date: 2026-12-02
author: ADBC Drivers Contributors
hide-toc: true
orphan: true
---

<!--
  Copyright (c) 2026 ADBC Drivers Contributors

  Licensed under the Apache License, Version 2.0 (the "License");
  you may not use this file except in compliance with the License.
  You may obtain a copy of the License at

          http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing, software
  distributed under the License is distributed on an "AS IS" BASIS,
  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
  See the License for the specific language governing permissions and
  limitations under the License.
-->

# Updated ADBC driver for Kinetica

Version [7.2.2](/drivers/kinetica/v7.2.2.md) of the ADBC driver for Kinetica is now available via [dbc](https://docs.columnar.tech/dbc/). To install or update, run:

```console
$ dbc install kinetica
```

Driver 7.2.2 updates its Kinetica Rust API dependency, `gpudb-api`, to [version 7.2.5](https://github.com/kineticadb/kinetica-api-rust/blob/master/CHANGELOG.md). The driver inherits the following fixes from that API update:

- Support fail-back with OAuth authentication.
- Prevent fail-back from re-enabling auto-discovery.
- Wait for worker rank URLs before starting distributed operations.
- Report bulk ingestion initialization errors when checking the target table.

For more details, see the [full changelog](/drivers/kinetica/changelog.md). To learn how to use the driver, check out the [documentation](/drivers/kinetica/index.md) and [quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

The driver is developed by Kinetica DB, Inc. and built and distributed by the ADBC Driver Foundry.

Bug reports and feature requests are welcome through [GitHub Issues in the `kinetica` repository](https://github.com/adbc-drivers/kinetica/issues). You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
