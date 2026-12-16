---
# Copyright (c) 2025 ADBC Drivers Contributors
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

# Available Drivers

The ADBC Driver Foundry provides a set of ADBC drivers for different
vendors.  All drivers implement the ADBC 1.1 interface and can be used from
different languages including Go, Python, R, Rust, and more.

Documentation for the following ADBC Driver Foundry drivers is hosted on this website:

- {doc}`athena/index` {vendor-supported}`athena`
- {doc}`bigquery/index`
- {doc}`cassandra/index`
- {doc}`clickhouse/index` {vendor-supported}`clickhouse`
- {doc}`databricks/index`
- {doc}`datafusion/index`
- {doc}`druid/index`
- {doc}`exasol/index` {vendor-supported}`exasol`
- {doc}`firebolt/index` {vendor-supported}`firebolt`
- {doc}`db2/index` {vendor-supported}`db2`
- {doc}`kinetica/index` {vendor-supported}`kinetica`
- {doc}`mariadb/index` {vendor-supported}`mariadb`
- {doc}`motherduck/index` {vendor-supported}`motherduck`
- {doc}`mssql/index`
- {doc}`mysql/index`
- {doc}`oracle/index` {vendor-supported}`oracle`
- {doc}`presto/index`
- {doc}`quack/index`
- {doc}`quixote/index` {vendor-supported}`quixote`
- {doc}`redshift/index`
- {doc}`singdata/index` {vendor-supported}`singdata`
- {doc}`singlestore/index` {vendor-supported}`singlestore`
- {doc}`snowflake/index`
- {doc}`spark/index`
- {doc}`trino/index`

:::{toctree}
:hidden:
:maxdepth: 1

athena/index.md
bigquery/index.md
cassandra/index.md
clickhouse/index.md
databricks/index.md
datafusion/index.md
druid/index.md
exasol/index.md
firebolt/index.md
db2/index.md
kinetica/index.md
mariadb/index.md
motherduck/index.md
mssql/index.md
mysql/index.md
oracle/index.md
presto/index.md
quack/index.md
quixote/index.md
redshift/index.md
singdata/index.md
singlestore/index.md
snowflake/index.md
spark/index.md
trino/index.md
:::

The following drivers are also installable with [dbc](https://docs.columnar.tech/dbc/), but their documentation is hosted elsewhere:

- [chDB](https://clickhouse.com/docs/chdb/install/adbc) {vendor-supported}`chdb`
- [DuckDB](https://duckdb.org/docs/stable/clients/adbc) {vendor-supported}`duckdb`
- [Flight SQL](https://arrow.apache.org/adbc/current/driver/flight_sql.html)
- [PostgreSQL](https://arrow.apache.org/adbc/current/driver/postgresql.html)
- [SQLite](https://arrow.apache.org/adbc/current/driver/sqlite.html)
- [Oracle Database (legacy)](https://docs.columnar.tech/drivers/oracle)
- [SAP HANA](https://docs.columnar.tech/drivers/sap-hana)
- [Teradata](https://docs.columnar.tech/drivers/teradata)

:::{toctree}
:hidden:
:maxdepth: 1

chDB <https://clickhouse.com/docs/chdb/install/adbc>
DuckDB <https://duckdb.org/docs/stable/clients/adbc>
Flight SQL <https://arrow.apache.org/adbc/current/driver/flight_sql.html>
PostgreSQL <https://arrow.apache.org/adbc/current/driver/postgresql.html>
SQLite <https://arrow.apache.org/adbc/current/driver/sqlite.html>
Oracle Database (legacy) <https://docs.columnar.tech/drivers/oracle>
SAP HANA <https://docs.columnar.tech/drivers/sap-hana>
Teradata <https://docs.columnar.tech/drivers/teradata>
:::

If you'd like to see your driver show up in the list, check out our [Building Drivers](../building-drivers/index.md) guide or email us at [hello@adbc-drivers.org](mailto:hello@adbc-drivers.org).
