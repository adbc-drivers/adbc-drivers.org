---
blogpost: true
date: 2026-12-03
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

# Updated ADBC drivers for Amazon Redshift, Apache DataFusion, and DuckDB Quack

The ADBC Drivers Contributors have released an update to drivers for Amazon Redshift, Apache DataFusion, and DuckDB Quack. All are now available via [dbc](https://docs.columnar.tech/dbc/).

To update, run `dbc install <driver>`.

## Updated Drivers

**[ADBC Driver for Amazon Redshift](https://github.com/adbc-drivers/redshift) version [v1.10.0](/drivers/redshift/v1.10.0.md)**

- Add some XDBC metadata in GetInfo
- Add OID/typmod schema field metadata to result sets

**[ADBC Driver for Apache DataFusion](https://github.com/adbc-drivers/datafusion) version [v0.30.0](/drivers/datafusion/v0.30.0.md)**

- Update DataFusion to 56

**[ADBC Driver for DuckDB Quack](https://github.com/adbc-drivers/quack) version [v0.1.1](/drivers/quack/v0.1.1.md)**

- Update DuckDB to 2.0.1

To learn more about any of these drivers, check out the [documentation](/index.md) and [quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

Bug reports and feature requests are welcome at the repositories linked above. You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
