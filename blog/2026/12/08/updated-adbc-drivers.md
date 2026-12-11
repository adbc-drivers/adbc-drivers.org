---
blogpost: true
date: 2026-12-08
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

# New and updated ADBC drivers for Amazon Redshift, Apache Spark, BigQuery, ClickZetta, Databricks, MariaDB, Microsoft SQL Server, MySQL, Presto, Snowflake, and Trino

The ADBC Drivers Contributors have released an update to drivers for Amazon Redshift, Apache Spark, BigQuery, Databricks, MariaDB, Microsoft SQL Server, MySQL, Presto, Snowflake, and Trino, as well as a preview of a new driver for ClickZetta. All are available now via [dbc](https://docs.columnar.tech/dbc/).

To update, run `dbc install <driver>` (with `--pre` for ClickZetta and Presto).

Additionally: we have patched the Arrow Flight SQL driver with the same CVE fixes; that is available as v1.13.2.

## Updated Drivers

**[ADBC Driver for Amazon Redshift](https://github.com/adbc-drivers/redshift) version [1.11.0](/drivers/redshift/v1.11.0.md)**

- Update dependencies to pick up CVE fixes
- Align table types with JDBC driver

**[ADBC Driver for Apache Spark](https://github.com/adbc-drivers/spark) version [0.5.0](/drivers/spark/v0.5.0.md)**

- Update dependencies to pick up CVE fixes
- Options for arbitrary extra headers on requests
- Use TLS by default in Spark Connect

**[ADBC Driver for BigQuery](https://github.com/adbc-drivers/bigquery) version [1.16.0](/drivers/bigquery/v1.16.0.md)**

- Update dependencies to pick up CVE fixes
- Align table types with JDBC driver
- Add XDBC info in GetInfo
- Improve GetObjects performance

**[ADBC Driver for ClickZetta](https://github.com/adbc-drivers/clickzetta) version [0.1.0-alpha.2](/drivers/singdata/v0.1.0-alpha.2.md)**

:::{warning}
This driver was renamed to SingData and the driver under the ClickZetta name was withdrawn. Please use SingData instead.
:::

- Initial release

**[ADBC Driver for Databricks](https://github.com/adbc-drivers/databricks) version [0.5.0](/drivers/databricks/v0.5.0.md)**

- Update dependencies to pick up CVE fixes
- Improvements for OAuth, OpenID Connect, and browser-based authentication
- Options for user agent, session parameters, query IDs, query tags
- Add XDBC info in GetInfo

**[ADBC Driver for MariaDB](https://github.com/adbc-drivers/mariadb) version [0.2.0](/drivers/mariadb/v0.2.0.md)**

- Update dependencies to pick up CVE fixes
- Support query cancellation
- Add XDBC info in GetInfo

**[ADBC Driver for Microsoft SQL Server](https://github.com/adbc-drivers/mssql) version [1.9.0](/drivers/mssql/v1.9.0.md)**

- Update dependencies to pick up CVE fixes
- Fixes for Azure-based authentication
- Support for executable workload identity authentication
- Fixes for GetObjects, ExecuteSchema, GetInfo, GetTableTypes
- Support query cancellation

**[ADBC Driver for MySQL](https://github.com/adbc-drivers/mysql) version [0.9.0](/drivers/mysql/v0.9.0.md)**

- Update dependencies to pick up CVE fixes
- Add XDBC info in GetInfo
- Support OpenID Connect token authentication
- Support query cancellation

**[ADBC Driver for Presto](https://github.com/adbc-drivers/presto) version [0.1.0-alpha.6](/drivers/presto/v0.1.0-alpha.6.md)**

- Update dependencies to pick up CVE fixes

**[ADBC Driver for Snowflake](https://github.com/adbc-drivers/snowflake) version [1.17.0](/drivers/snowflake/v1.17.0.md)**

- Update dependencies to pick up CVE fixes
- Add XDBC info in GetInfo

**[ADBC Driver for Trino](https://github.com/adbc-drivers/trino) version [0.9.0](/drivers/trino/v0.9.0.md)**

- Update dependencies to pick up CVE fixes
- Add XDBC info in GetInfo
- Support query cancellation
- Support reusing OAuth token across connections/processes

To learn more about any of these drivers, check out the [documentation](/index.md) and [quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

Bug reports and feature requests are welcome at the repositories linked above. You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
