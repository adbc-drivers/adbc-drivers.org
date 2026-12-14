---
blogpost: true
date: 2026-12-11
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

# Preview of a new ADBC driver for SingData

A preview release of a new ADBC driver for [SingData](https://www.singdata.com/) is available through [dbc](https://docs.columnar.tech/dbc/). Install version 0.1.0-alpha.5 with:

```console
$ dbc install --pre singdata
```

The driver supports SQL query execution, bulk ingestion, bind parameters, table schema discovery, and prepared statements. See the [ADBC Driver for SingData documentation](/drivers/singdata/index.md). This is a preview release, and more features are actively being developed, so stay tuned.

The driver was developed by SingData with support from the ADBC Driver Foundry. It is implemented in Go.

:::{note}
This driver was previously announced as the driver for ClickZetta, but it has been renamed by the vendor. The previous version of the driver was withdrawn as a result.
:::

To get started, configure the SingData options. The driver can then be used like any other driver. For example, load it in Python with `adbc-driver-manager`, replacing the parameters with your own:

```python
from adbc_driver_manager import dbapi

with (
    dbapi.connect(
        driver="singdata",
        db_kwargs={
            "singdata.service": "your-service-endpoint",
            "singdata.workspace": "your-workspace",
            "singdata.instance": "your-instance",
            "singdata.vcluster": "your-vcluster",
            "username": "your-username",
            "password": "your-password",
            "singdata.schema": "public",
        },
    ) as con,
    con.cursor() as cursor,
):
    cursor.execute("SELECT 42")
    table = cursor.fetch_arrow_table()
```

Bug reports and feature requests are welcome through [GitHub Issues in the `singdata` repository](https://github.com/adbc-drivers/singdata/issues) in the ADBC Driver Foundry. You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
