---
blogpost: true
date: 2026-12-31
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

Version [0.8.0](/drivers/quixote/v0.8.0.md) of the ADBC driver for [Quixote](https://quixote.sh/) is now available via [dbc](https://docs.columnar.tech/dbc/). To install or update, run:

```console
$ dbc install quixote
```

Quixote releases very frequently, and for drivers like this we don't plan to publish every release. We skipped 0.7.1 and 0.7.2, so this update includes the changes from those versions too.

New in 0.8.0:

- Subtracting one time from another gives an interval that you can compare, sort, sum, and average, as in `avg(dropoff - pickup)`.
- SQL has many more ways to work with lists, including comprehensions such as `[x * 2 FOR x IN xs IF x > 1]` and functions such as `list_max`, `list_sort`, and `list_distinct`.
- `read_parquet` can combine files whose columns differ, with `union_by_name => true`.
- Queries over many Parquet files, nested columns, and distinct counts are faster.

From 0.7.1 and 0.7.2:

- Joins on a range, such as matching each trade to the quotes from the five seconds before it, are much faster.
- `GROUP BY` and `DISTINCT` on widely spaced integers use far less memory.
- The new function `round_even` rounds ties to the nearest even digit.

Before you upgrade, check any queries that read `timedelta` columns from Parquet files written by PyArrow, pandas, or Polars. These columns are now intervals instead of integers, so an expression such as `took / 1000000` still runs but no longer returns seconds. Use `epoch(took)` instead.

For more details, see the [driver changelog](/drivers/quixote/changelog.md) and [Quixote's changelog](https://quixote.sh/changelog/), which also lists changes that can affect existing queries. To learn how to use the driver, check out the [documentation](/drivers/quixote/index.md).

Bug reports and feature requests are welcome through [GitHub Issues in the `kenn-io/quixote` repository](https://github.com/kenn-io/quixote/issues). You can also join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
