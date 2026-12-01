---
blogpost: true
date: 2026-12-01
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

# New ADBC driver for Amazon Athena

A new ADBC driver for [Amazon Athena](https://aws.amazon.com/athena/) is available through [dbc](https://docs.columnar.tech/dbc/). Install version 0.1.1 with:

```console
$ dbc install athena
```

The driver supports SQL query execution, bind parameters, and table schema discovery. See the [ADBC Driver for Amazon Athena documentation](/drivers/athena/index.md).

The driver is developed by AWS and is built and distributed by the ADBC Driver Foundry. It is implemented in Rust, and reads Arrow or JSON results through the API. It supports various authentication methods for AWS.

To get started, provide a connection URI with a `athena://` scheme, and optionally a workgroup name:

```
athena://my-workgroup
```

The driver can then be used like any other driver. For example, load it in Python with `adbc-driver-manager`, replacing the workgroup name with your own:

```python
from adbc_driver_manager import dbapi

with (
    dbapi.connect(
        driver="athena",
        db_kwargs={
            "uri": "athena://my-workgroup",
        },
    ) as con,
    con.cursor() as cursor,
):
    cursor.execute("SELECT 42")
    table = cursor.fetch_arrow_table()
```

Bug reports and feature requests are welcome through [GitHub Issues in the `amazon-athena` repository](https://github.com/adbc-drivers/amazon-athena/issues) in the ADBC Driver Foundry. You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
