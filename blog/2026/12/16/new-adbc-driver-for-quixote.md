---
blogpost: true
date: 2026-12-16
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

# New ADBC driver for Quixote

A new ADBC driver for [Quixote](https://quixote.sh/) is available through [dbc](https://docs.columnar.tech/dbc/). Install version 0.5.1 with:

```console
$ dbc install quixote
```

Quixote is a C++20 query engine for Arrow data and Parquet files, with a cost-based SQL optimizer, a standalone Parquet reader and writer, and no dependency on Arrow C++. The ADBC driver is a single self-contained library: each connection opens an in-memory database, and SQL can query Parquet files, directories, or globs directly. See the [ADBC Driver for Quixote documentation](/drivers/quixote/index.md).

The driver is developed by Kenn Software, Inc. and is built and distributed by the ADBC Driver Foundry.

To connect in Python with `adbc-driver-manager`, open an in-memory database:

```python
from adbc_driver_manager import dbapi

conn = dbapi.connect(driver="quixote", autocommit=True)
```

Then query Parquet files directly. For example, aggregate a directory of them:

```python
with conn.cursor() as cursor:
    cursor.execute(
        """
        SELECT region, sum(amount) AS total
        FROM 'data/*.parquet'
        GROUP BY region
        """
    )
    table = cursor.fetch_arrow_table()
```

For more on Quixote, see its [ADBC guide](https://quixote.sh/adbc/), [SQL reference](https://quixote.sh/sql/), and [benchmarks](https://quixote.sh/benchmarks/). Bug reports and feature requests are welcome through [GitHub Issues in the `kenn-io/quixote` repository](https://github.com/kenn-io/quixote/issues). You can also join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
