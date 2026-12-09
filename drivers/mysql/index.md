---
# Copyright (c) 2026 ADBC Drivers Contributors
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

# MySQL

:::{toctree}
:maxdepth: 1
:hidden:

Changelog <changelog.md>
v0.9.0 <v0.9.0.md>
v0.8.0 <v0.8.0.md>
v0.7.1 <v0.7.1.md>
v0.7.0 <v0.7.0.md>
v0.6.1 <v0.6.1.md>
v0.6.0 <v0.6.0.md>
v0.5.0 <v0.5.0.md>
v0.4.0 <v0.4.0.md>
v0.3.1 <v0.3.1.md>
v0.3.0 <v0.3.0.md>
v0.2.0 <v0.2.0.md>
v0.1.0 <v0.1.0.md>
:::

[{badge-primary}`Driver Version|v0.9.0`](#driver-mysql-v0.9.0 "Permalink") {badge-secondary}`Release Date|2026-12-08` {badge-success}`Tested With|MySQL 9.7` {badge-success}`Tested With|Databend 1.2.881`

This driver provides access to [MySQL][mysql], a free and
open-source relational database management system.

:::{note}
For MariaDB, we recommend the [dedicated MariaDB driver](https://github.com/adbc-drivers/mariadb/blob/main/go/docs/mariadb.md).
:::

## Installation

The MySQL driver can be installed with [dbc](https://docs.columnar.tech/dbc):

```bash
dbc install mysql
```

## Connecting

To connect, edit the `uri` option below to match your environment and run the following:

```python
from adbc_driver_manager import dbapi

conn = dbapi.connect(
    driver="mysql", db_kwargs={"uri": "mysql://root@localhost:3306/demo"}
)
```

Note: The example above is for Python using the [adbc-driver-manager](https://pypi.org/project/adbc-driver-manager) package but the process will be similar for other driver managers. See [adbc-quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

### Connection String Format

Connection strings are passed with the `uri` option. The driver supports two formats:

#### MySQL URI Format (Recommended)

The standard MySQL URI format, following MySQL's official specification:

```text
mysql://[user[:[password]]@]host[:port][/schema][?attribute1=value1&attribute2=value2...]
```

Examples:

- `mysql://localhost/mydb`
- `mysql://user:pass@localhost:3306/mydb`
- `mysql://user:pass@host/db?charset=utf8mb4&timeout=30s`
- `mysql://user@(/path/to/socket.sock)/db` (Unix domain socket)
- `mysql://user@localhost/mydb` (no password)

URI Components:
- `scheme`: `mysql://` (required)
- `user`: Optional (for authentication)
- `password`: Optional (for authentication, requires user)
- `host`: Required (must be explicitly specified)
- `port`: Optional (defaults to 3306)
- `schema`: Optional (can be empty, MySQL database name)
- Query params: MySQL connection attributes

:::{note}
Reserved characters in URI elements must be URI-encoded. For example, `@` becomes `%40`. If you include a zone ID in an IPv6 address, the `%` character used as the separator must be replaced with `%25`.
:::

Unix Domain Sockets:
When connecting via Unix domain sockets, use the parentheses syntax to wrap the socket path: `mysql://user@(/path/to/socket.sock)/db`

For complete details, see MySQL's [URI-like connection string format](https://dev.mysql.com/doc/refman/8.4/en/connecting-using-uri-or-key-value-pairs.html#connecting-using-uri) and [Connection Parameters](https://dev.mysql.com/doc/refman/8.4/en/connecting-using-uri-or-key-value-pairs.html#connection-parameters-base) documentation.

#### Go MySQL Driver DSN Format (Alternative)

The driver also accepts the [Go MySQL Driver DSN format](https://github.com/go-sql-driver/mysql?tab=readme-ov-file#dsn-data-source-name):

```text
[username[:password]@][protocol[(address)]]/dbname[?param1=value1&...&paramN=valueN]
```

Examples:

- `user:pass@tcp(localhost:3306)/mydb`
- `user@tcp(127.0.0.1:3306)/mydb`
- `user:pass@unix(/tmp/mysql.sock)/mydb`

### OpenID Connect Authentication

To authenticate with an OpenID Connect token, set the `mysql.auth.oidc.token` option to the token. The server must support it, such as through the `authentication_openid_connect` plugin in MySQL or `authentication_jwt` users in StarRocks.

```python
from adbc_driver_manager import dbapi

con = dbapi.connect(
    driver="mysql",
    db_kwargs={
        "uri": "mysql://user@host:3306/mydb?tls=true",
        "mysql.auth.oidc.token": token,
    },
)
```

- TLS with server verification is required. `tls=skip-verify` and `tls=preferred` are rejected.
- The server's certificate must be trusted by the system. On Linux, a private CA can be trusted by setting the `SSL_CERT_FILE` environment variable to its certificate file before starting the process.
- Unix sockets are not supported.
- If a password is also set, it is ignored.
- The token is fixed when the database is opened. Once it expires, new connections fail and the database must be reopened with a new token.

## Feature & Type Support

<table class="docutils data align-default" style="width: 100%">
<colgroup>
<col span="1" style="width: 25%;">
<col span="1" style="width: 25%;">
<col span="1" style="width: 25.0%;">
<col span="1" style="width: 25.0%;">
</colgroup>
<thead>
<tr>
<th colspan="2">Feature</th>
<th style="text-align: center;">MySQL</th>
<th style="text-align: center;">Databend</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">

Bind Parameters

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td rowspan="8">

Bulk Ingestion

</td>
<td>

Create

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

Append

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

Create/Append

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

Replace

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

Temporary Table

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

Target Catalog

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

Target Schema

</td>
<td colspan="2" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

Non-nullable fields are marked NOT NULL

</td>
<td colspan="2" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td rowspan="4">

Catalog (GetObjects)

</td>
<td>

depth=catalogs

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

depth=db_schemas

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

depth=tables

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td>

depth=columns (all)

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td colspan="2">

Get Parameter Schema

</td>
<td colspan="2" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td colspan="2">

Get Table Schema

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td colspan="2">

Prepared Statements

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
<td colspan="1" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td colspan="2">

Transactions

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
</tbody>
</table>

### Catalog and Schema Support

MySQL only has databases. The driver treats MySQL databases as catalogs and leaves schemas empty. To explicitly specify the database name when querying the catalog, bulk ingesting, or in other operations, pass it as the ADBC catalog.

### Substrait

The driver accepts Substrait plans via `AdbcStatementSetSubstraitPlan` by translating them to SQL. The supported relations, expressions, functions and types are listed in the driver's [Substrait dialect](https://github.com/adbc-drivers/mysql/blob/main/go/substrait_dialect.yaml). Plans that use anything else return `ADBC_STATUS_NOT_IMPLEMENTED`, and malformed plans return `ADBC_STATUS_INVALID_ARGUMENT`.

In addition, the following restrictions apply, which a dialect can't express:

- A plan is a `RelRoot` over any combination of `FilterRel`s, `FetchRel`s, `SortRel`s and `ProjectRel`s over a `ReadRel` over a `NamedTable`, whose name is either `[table]` (resolved against the current database) or `[database, table]`. The `ReadRel` can't have a projection. Its `best_effort_filter` is applied in full if all of it is supported, and ignored otherwise.
- A `FetchRel`'s offset and count must be integer literals (or null).
- Output column names must be unique, ignoring case.
- Types can't have type variations.
- Only `boolean`, `i8`, `i16`, `i32`, `i64`, `fp32` and `fp64` (except infinity and NaN), `decimal` and `date` (from 1000-01-01 to 9999-12-31) values can be literals. Null literals can have any supported type.
- Comparisons are supported for booleans, integers, floating point numbers, decimals, dates and timestamps, and both sides must have the same type, including decimal precision and scale and timestamp precision.
- Sort keys must have one of the types supported in comparisons. Sorts can't use the `CLUSTERED` direction or a comparison function.

Results are those of the generated SQL query, with the types MySQL reports for it, which may differ from the types in the plan. For example, a boolean expression comes back as an integer.

The column types and nullability in the `ReadRel`'s `base_schema` are not checked against the table, and filters and sorts rely on the declared types. They use the values stored in MySQL, which may differ from the declared types:

- A `boolean` column is usually a `TINYINT(1)` in MySQL, which can hold values other than 0 and 1. In expressions, any non-zero numeric value is true. This is done with a comparison, so filters and sorts on a `boolean` column can't use an index on it.
- Zero dates (e.g. `0000-00-00`) are compared and sorted as dates before any other date, and are never NULL in filters and sorts, including with `mysql.query.zero_datetime_behavior=convert_to_null`, which only converts them to NULL in results.

### Types

#### Database to Arrow

<table class="docutils data align-default" style="width: 100%;">
<colgroup>
<col span="1" style="width: 33.333333333333336%;">
<col span="1" style="width: 33.333333333333336%;">
<col span="1" style="width: 33.333333333333336%;">
</colgroup>
<thead>
<tr>
<th style="text-align: left; vertical-align: middle;">Database Type</th>
<th style="text-align: center;">MySQL</th>
<th style="text-align: center;">Databend</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">

BIGINT

</td>
<td colspan="2" style="text-align: center;">

int64

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

BIGINT UNSIGNED

</td>
<td style="text-align: center;">

uint64

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

BIT

</td>
<td style="text-align: center;">

binary

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

BOOLEAN

</td>
<td style="text-align: center;">

int64, int8 ⚠️ [^1]

</td>
<td style="text-align: center;">

int16

</td>
</tr>
<tr>
<td style="text-align: left;">

DATE

</td>
<td colspan="2" style="text-align: center;">

date32[day]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

DATETIME

</td>
<td style="text-align: center;">

timestamp[ms], timestamp[s], timestamp[us] ⚠️ [^1]

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

DECIMAL

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr>
<td style="text-align: left;">

DOUBLE PRECISION

</td>
<td colspan="2" style="text-align: center;">

double

</td>
</tr>
<tr>
<td style="text-align: left;">

INT

</td>
<td colspan="2" style="text-align: center;">

int32

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

JSON

</td>
<td style="text-align: center;">

extension&lt;arrow.json&gt;

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

NUMERIC

</td>
<td style="text-align: center;">

decimal64

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr>
<td style="text-align: left;">

REAL

</td>
<td colspan="2" style="text-align: center;">

float

</td>
</tr>
<tr>
<td style="text-align: left;">

SMALLINT

</td>
<td colspan="2" style="text-align: center;">

int16

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIME

</td>
<td style="text-align: center;">

time64[us]

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP

</td>
<td style="text-align: center;">

timestamp[ms] (with time zone), timestamp[s] (with time zone), timestamp[us], timestamp[us] (with time zone) ⚠️ [^1]

</td>
<td style="text-align: center;">

timestamp[s]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP(0)

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

timestamp[s]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP(0) WITH TIME ZONE

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP(p) (1 &lt;= p &lt;= 3)

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

timestamp[s]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP(p) (1 &lt;= p &lt;= 3) WITH TIME ZONE

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP(p) (4 &lt;= p &lt;= 6)

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

timestamp[s]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP(p) (4 &lt;= p &lt;= 6) WITH TIME ZONE

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIMESTAMP_TZ

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr>
<td style="text-align: left;">

VARBINARY

</td>
<td colspan="2" style="text-align: center;">

binary

</td>
</tr>
<tr>
<td style="text-align: left;">

VARCHAR

</td>
<td colspan="2" style="text-align: center;">

string

</td>
</tr>
</tbody>
</table>

#### Arrow to Database

<table class="docutils data align-default" style="width: 100%;">
<colgroup>
<col span="1" style="width: 25%;">
<col span="1" style="width: 18.75%;">
<col span="1" style="width: 18.75%;">
<col span="1" style="width: 37.5%;">
</colgroup>
<thead>
<tr>
<th rowspan="3" style="text-align: left; vertical-align: middle;">Arrow Type</th>
<th colspan="2" style="text-align: center;">MySQL Type</th>
<th colspan="1" style="text-align: center;">Databend Type</th>
</tr>
<tr>
<th style="text-align: center;">Bind</th>
<th style="text-align: center;">Ingest</th>
<th style="text-align: center;">Ingest</th>
</tr>
</thead>
<tbody>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

binary

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

binary_view

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

bool

</td>
<td colspan="2" style="text-align: center;">

BOOLEAN

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

date32[day]

</td>
<td colspan="2" style="text-align: center;">

DATE

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

decimal128

</td>
<td style="text-align: center;">

DECIMAL

</td>
<td style="text-align: center;">

DECIMAL ⚠️ [^2]

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

double

</td>
<td colspan="2" style="text-align: center;">

DOUBLE PRECISION

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

fixed_size_binary

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

float

</td>
<td style="text-align: center;">

REAL

</td>
<td colspan="2" style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

halffloat

</td>
<td style="text-align: center;">

REAL

</td>
<td colspan="2" style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

int16

</td>
<td colspan="2" style="text-align: center;">

SMALLINT

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

int32

</td>
<td colspan="2" style="text-align: center;">

INT

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

int64

</td>
<td colspan="2" style="text-align: center;">

BIGINT

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

large_binary

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

large_string

</td>
<td colspan="2" style="text-align: center;">

VARCHAR

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

string

</td>
<td colspan="2" style="text-align: center;">

VARCHAR

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

string_view

</td>
<td colspan="2" style="text-align: center;">

VARCHAR

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time32[ms]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time32[s]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time64[ns]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time64[us]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ms]

</td>
<td colspan="2" style="text-align: center;">

DATETIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ms] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ns]

</td>
<td colspan="2" style="text-align: center;">

DATETIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ns] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[s]

</td>
<td colspan="2" style="text-align: center;">

DATETIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[s] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[us]

</td>
<td colspan="2" style="text-align: center;">

DATETIME

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[us] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

uint16

</td>
<td colspan="2" style="text-align: center;">

SMALLINT UNSIGNED

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

uint32

</td>
<td colspan="2" style="text-align: center;">

INT UNSIGNED

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

uint64

</td>
<td colspan="2" style="text-align: center;">

BIGINT UNSIGNED

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

uint8

</td>
<td colspan="2" style="text-align: center;">

TINYINT UNSIGNED

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
</tbody>
</table>

## Options

`mysql.query.zero_datetime_behavior`
: **Values:** `error`, `convert_to_null`. **Default:** `error`.

  Control what to do with DATE and TIMESTAMP values that contain zero components in the date (e.g. `0000-00-00`), which MySQL allows for backwards compatibility. By default, this will error; `convert_to_null` will instead treat these values as equivalent to null.

`mysql.vendor`
: **Values:** `mysql`, `databend`, or another backend identifier. **Default:** `mysql`.

  Controls whether the driver injects MySQL's UTC session timezone parameter into the DSN. Leave this unset for MySQL to use MySQL's `time_zone`. Other non-MySQL backends, including Databend, still get UTC client-side timestamp parsing, but no session timezone parameter is injected.

## Compatibility

This driver was tested on:

- Databend `v1.2.881-ca29960f5c(rust-1.94.0-nightly-2026-04-17T07:20:31.684496168Z)`

- MySQL `9.7.4 (MySQL Community Server - GPL)`

## Previous Versions

To see documentation for previous versions of this driver, see the following:

- [v0.8.0](./v0.8.0.md)
- [v0.7.1](./v0.7.1.md)
- [v0.7.0](./v0.7.0.md)
- [v0.6.1](./v0.6.1.md)
- [v0.6.0](./v0.6.0.md)
- [v0.5.0](./v0.5.0.md)
- [v0.4.0](./v0.4.0.md)
- [v0.3.1](./v0.3.1.md)
- [v0.3.0](./v0.3.0.md)
- [v0.2.0](./v0.2.0.md)
- [v0.1.0](./v0.1.0.md)

[^1]: Return type is inconsistent depending on how the query was written
[^2]: Negative scales are not supported

[mysql]: https://www.mysql.com/
