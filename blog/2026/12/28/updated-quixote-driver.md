---
blogpost: true
date: 2026-12-28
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


# Updated ADBC driver for Quixote

Version [0.6.0](/drivers/quixote/v0.6.0.md) of the ADBC driver for [Quixote](https://quixote.sh/) is now available via [dbc](https://docs.columnar.tech/dbc/). To install or update, run:

```console
$ dbc install quixote
```

We recommend this update to everyone. It fixes queries that gave wrong results in 0.5.1 without an error. It also adds a lot of SQL, including `WITH RECURSIVE`, `MERGE INTO`, `LATERAL`, lists, structs, and maps, window frames, and as-of joins, and it uses much less memory for queries over Parquet.

For more details, see the [driver changelog](/drivers/quixote/changelog.md) and [Quixote's changelog](https://quixote.sh/changelog/), which also lists changes that can affect existing queries. To learn how to use the driver, check out the [documentation](/drivers/quixote/index.md).

Bug reports and feature requests are welcome through [GitHub Issues in the `kenn-io/quixote` repository](https://github.com/kenn-io/quixote/issues). You can also join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
