---
blogpost: true
date: 2026-12-17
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

# Updated ADBC driver for BigQuery

Version [1.17.0](/drivers/bigquery/v1.17.0.md) of the ADBC driver for BigQuery is now available via [dbc](https://docs.columnar.tech/dbc/). To install or update, run:

```console
$ dbc install bigquery
```

Version 1.17.0 has several improvements and bug fixes, including:

- Support partitioned query results through `ExecutePartitions` and `ReadPartition`
- Add options for an application's OAuth access token and an impersonation subject
- Support setting integer options through `SetOption`
- Fix deadlocks when streaming parameterized query results and propagate Arrow iterator errors
- Improve credential validation and error sanitization
- Apply authentication options and resolve target catalogs consistently during bulk ingest

For more details, see the [full changelog](/drivers/bigquery/changelog.md). To learn how to use the driver, check out the [documentation](/drivers/bigquery/index.md) and [quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

Bug reports and feature requests are welcome through [GitHub Issues in the `bigquery` repository](https://github.com/adbc-drivers/bigquery/issues). You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
