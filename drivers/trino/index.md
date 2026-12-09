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

# Trino

:::{toctree}
:maxdepth: 1
:hidden:

Changelog <changelog.md>
v0.9.0 <v0.9.0.md>
v0.8.0 <v0.8.0.md>
v0.7.0 <v0.7.0.md>
v0.6.1 <v0.6.1.md>
v0.6.0 <v0.6.0.md>
v0.5.3 <v0.5.3.md>
v0.5.2 <v0.5.2.md>
v0.5.1 <v0.5.1.md>
v0.5.0 <v0.5.0.md>
v0.4.0 <v0.4.0.md>
v0.3.1 <v0.3.1.md>
v0.3.0 <v0.3.0.md>
v0.2.0 <v0.2.0.md>
v0.1.0 <v0.1.0.md>
:::

[{badge-primary}`Driver Version|v0.9.0`](#driver-trino-v0.9.0 "Permalink") {badge-secondary}`Release Date|2026-12-08` {badge-success}`Tested With|Trino 484`

This driver provides access to [Trino][trino], a free and
open-source distributed SQL query engine.

## Installation

The Trino driver can be installed with [dbc](https://docs.columnar.tech/dbc):

```bash
dbc install trino
```

## Connecting

To use the driver, provide a Trino connection string as the `uri` option. The driver supports URI format and DSN-style connection strings, but URIs are recommended.

```python
from adbc_driver_manager import dbapi

dbapi.connect(
    driver="trino",
    db_kwargs={"uri": "http://user@localhost:8080?catalog=tcph&schema=tiny"},
)
```

Note: The example above is for Python using the [adbc-driver-manager](https://pypi.org/project/adbc-driver-manager) package but the process will be similar for other driver managers.  See [adbc-quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

### Connection String Format

```
trino://[user[:password]@]host[:port][/catalog[/schema]][?attribute1=value1&attribute2=value2...]
```

Components:
- Scheme: trino:// (required)
- `user`: Optional (for authentication)
- `password`: Optional (for authentication, requires user)
- `host`: Required (no default)
- `port`: Optional (defaults to 8080 for HTTP, 8443 for HTTPS)
- `catalog`: Optional (Trino catalog name)
- `schema`: Optional (schema within catalog)
- Query params: Trino connection attributes

:::{note}
Reserved characters in URI elements must be URI-encoded. For example, `@` becomes `%40`. If you include a zone ID in an IPv6 address, the `%` character used as the separator must be replaced with `%25`.
:::

#### HTTPS/SSL Configuration

HTTP Basic authentication is only supported on encrypted connections over HTTPS.

By default, connections use HTTPS. To connect using HTTP, add `SSL=false` as a query parameter:

- `trino://localhost:8080/catalog?SSL=false` → Uses HTTP on port 8080
- `trino://localhost/catalog?SSL=false` → Uses HTTP on default port 8080
- `trino://localhost:8443/catalog?SSL=true` → Uses HTTPS on port 8443
- `trino://localhost:8080/catalog` → Uses HTTPS on port 8080
- `trino://localhost/catalog` → Uses HTTPS on default port 8443

SSL Certificate Verification:

To trust a private CA, provide its certificate using `SSLCertPath` or `SSLCert`.

Use `SSLVerification=NONE` to disable certificate verification while maintaining
an encrypted HTTPS connection:

- `trino://localhost:8443/catalog?SSLVerification=NONE` → Uses HTTPS with certificate verification disabled

Client Certificate Authentication:

For mutual TLS, use HTTPS and provide the client certificate using
`SSLClientCertPath` or `SSLClientCert`, and its private key using
`SSLClientKeyPath` or `SSLClientKey`.

See [Trino JDBC Documentation](https://trino.io/docs/current/client/jdbc.html#parameter-reference) for complete parameter reference and [Trino Concepts](https://trino.io/docs/current/overview/concepts.html#catalog) for more information.

Examples:

- `trino://localhost:8080/hive/default`
- `trino://user:pass@trino.example.com:8080/postgresql/public`
- `trino://trino.example.com/hive/sales?SSL=true`
- `trino://user@localhost:8443/memory/default?SSL=true&source=myapp`
- `trino://user@localhost:8443/hive/default?SSLVerification=NONE` (for self-signed certificates)
- `trino://user@localhost:8080/memory/default?session_properties=task_concurrency:2;query_priority:1`

The driver also supports the Trino DSN format (see [Go Trino Client documentation](https://github.com/trinodb/trino-go-client?tab=readme-ov-file#dsn-data-source-name)), but URIs are recommended.

## Feature & Type Support

<table class="docutils data align-default" style="width: 100%">
<colgroup>
<col span="1" style="width: 25%;">
<col span="1" style="width: 25%;">
<col span="1" style="width: 50.0%;">
</colgroup>
<thead>
<tr>
<th colspan="2">Feature</th>
<th style="text-align: center;">Trino</th>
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
</tr>
<tr>
<td>

Append

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

Create/Append

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

Replace

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

Temporary Table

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
</tr>
<tr>
<td>

Target Schema

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

Non-nullable fields are marked NOT NULL

</td>
<td colspan="1" style="text-align: center;">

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
</tr>
<tr>
<td>

depth=db_schemas

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

depth=tables

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

depth=columns (all)

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td colspan="2">

Get Parameter Schema

</td>
<td colspan="1" style="text-align: center;">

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
</tr>
<tr>
<td colspan="2">

Prepared Statements

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td colspan="2">

Transactions

</td>
<td colspan="1" style="text-align: center;">

✅

</td>
</tr>
</tbody>
</table>

### Types

#### Database to Arrow

<table class="docutils data align-default" style="width: 100%;">
<colgroup>
<col span="1" style="width: 50.0%;">
<col span="1" style="width: 50.0%;">
</colgroup>
<thead>
<tr>
<th style="text-align: left; vertical-align: middle;">Database Type</th>
<th style="text-align: center;">Trino</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">

ARRAY

</td>
<td style="text-align: center;">

list

</td>
</tr>
<tr>
<td style="text-align: left;">

BIGINT

</td>
<td style="text-align: center;">

int64

</td>
</tr>
<tr>
<td style="text-align: left;">

BOOLEAN

</td>
<td style="text-align: center;">

bool

</td>
</tr>
<tr>
<td style="text-align: left;">

DATE

</td>
<td style="text-align: center;">

date32[day]

</td>
</tr>
<tr>
<td style="text-align: left;">

DECIMAL

</td>
<td style="text-align: center;">

decimal64

</td>
</tr>
<tr>
<td style="text-align: left;">

DOUBLE PRECISION

</td>
<td style="text-align: center;">

double

</td>
</tr>
<tr>
<td style="text-align: left;">

INT

</td>
<td style="text-align: center;">

int32

</td>
</tr>
<tr>
<td style="text-align: left;">

INTERVAL DAY TO SECOND

</td>
<td style="text-align: center;">

month_day_nano_interval

</td>
</tr>
<tr>
<td style="text-align: left;">

INTERVAL YEAR TO MONTH

</td>
<td style="text-align: center;">

month_day_nano_interval

</td>
</tr>
<tr>
<td style="text-align: left;">

IPADDRESS

</td>
<td style="text-align: center;">

string

</td>
</tr>
<tr>
<td style="text-align: left;">

REAL

</td>
<td style="text-align: center;">

float

</td>
</tr>
<tr>
<td style="text-align: left;">

SMALLINT

</td>
<td style="text-align: center;">

int16

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME

</td>
<td style="text-align: center;">

time64[us]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP

</td>
<td style="text-align: center;">

timestamp[us]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP WITH TIME ZONE

</td>
<td style="text-align: center;">

timestamp[us] (with time zone)

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(0)

</td>
<td style="text-align: center;">

timestamp[s]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(0) WITH TIME ZONE

</td>
<td style="text-align: center;">

timestamp[s] (with time zone)

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(p) (1 &lt;= p &lt;= 3)

</td>
<td style="text-align: center;">

timestamp[ms]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(p) (1 &lt;= p &lt;= 3) WITH TIME ZONE

</td>
<td style="text-align: center;">

timestamp[ms] (with time zone)

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(p) (4 &lt;= p &lt;= 6)

</td>
<td style="text-align: center;">

timestamp[us]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(p) (4 &lt;= p &lt;= 6) WITH TIME ZONE

</td>
<td style="text-align: center;">

timestamp[us] (with time zone)

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(p) (7 &lt;= p &lt;= 9)

</td>
<td style="text-align: center;">

timestamp[ns]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP(p) (7 &lt;= p &lt;= 9) WITH TIME ZONE

</td>
<td style="text-align: center;">

timestamp[ns] (with time zone)

</td>
</tr>
<tr>
<td style="text-align: left;">

UUID

</td>
<td style="text-align: center;">

extension&lt;arrow.uuid&gt;

</td>
</tr>
<tr>
<td style="text-align: left;">

VARBINARY

</td>
<td style="text-align: center;">

binary

</td>
</tr>
<tr>
<td style="text-align: left;">

VARCHAR

</td>
<td style="text-align: center;">

string

</td>
</tr>
</tbody>
</table>

#### Arrow to Database

<table class="docutils data align-default" style="width: 100%;">
<colgroup>
<col span="1" style="width: 25%;">
<col span="1" style="width: 37.5%;">
<col span="1" style="width: 37.5%;">
</colgroup>
<thead>
<tr>
<th rowspan="3" style="text-align: left; vertical-align: middle;">Arrow Type</th>
<th colspan="2" style="text-align: center;">Trino Type</th>
</tr>
<tr>
<th style="text-align: center;">Bind</th>
<th style="text-align: center;">Ingest</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">

binary

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

binary_view

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

bool

</td>
<td colspan="2" style="text-align: center;">

BOOLEAN

</td>
</tr>
<tr>
<td style="text-align: left;">

date32[day]

</td>
<td colspan="2" style="text-align: center;">

DATE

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

DECIMAL, NUMERIC ⚠️ [^1]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

decimal32

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

DECIMAL

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

decimal64

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

DECIMAL

</td>
</tr>
<tr>
<td style="text-align: left;">

double

</td>
<td colspan="2" style="text-align: center;">

DOUBLE PRECISION

</td>
</tr>
<tr>
<td style="text-align: left;">

extension&lt;arrow.uuid&gt;

</td>
<td colspan="2" style="text-align: center;">

UUID

</td>
</tr>
<tr>
<td style="text-align: left;">

fixed_size_binary

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

float

</td>
<td colspan="2" style="text-align: center;">

REAL

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

halffloat

</td>
<td style="text-align: center;">

REAL

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr>
<td style="text-align: left;">

int16

</td>
<td colspan="2" style="text-align: center;">

SMALLINT

</td>
</tr>
<tr>
<td style="text-align: left;">

int32

</td>
<td colspan="2" style="text-align: center;">

INT

</td>
</tr>
<tr>
<td style="text-align: left;">

int64

</td>
<td colspan="2" style="text-align: center;">

BIGINT

</td>
</tr>
<tr>
<td style="text-align: left;">

large_binary

</td>
<td colspan="2" style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

large_string

</td>
<td colspan="2" style="text-align: center;">

VARCHAR

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

string

</td>
<td style="text-align: center;">

IPADDRESS, VARCHAR

</td>
<td style="text-align: center;">

VARCHAR

</td>
</tr>
<tr>
<td style="text-align: left;">

string_view

</td>
<td colspan="2" style="text-align: center;">

VARCHAR

</td>
</tr>
<tr>
<td style="text-align: left;">

time32[ms]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
</tr>
<tr>
<td style="text-align: left;">

time32[s]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
</tr>
<tr>
<td style="text-align: left;">

time64[ns]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
</tr>
<tr>
<td style="text-align: left;">

time64[us]

</td>
<td colspan="2" style="text-align: center;">

TIME

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ms]

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(3)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ms] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(3) WITH TIME ZONE

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ns]

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(9)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ns] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(9) WITH TIME ZONE

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[s]

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(0)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[s] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(0) WITH TIME ZONE

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[us]

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(6)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[us] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

TIMESTAMP(6) WITH TIME ZONE

</td>
</tr>
</tbody>
</table>

Year/month and day/time intervals, including parameterized interval types, are
returned as Arrow month-day-nanosecond intervals. Fractional seconds beyond nine
digits are truncated to nanoseconds.

## Options

`trino.session_user`, `trino.impersonation_user`
: **Type:** string.

  Impersonate a different user (run queries as that user) while logging in as the specified user. If both options are provided, it is not specified which one will be followed.

`trino.http_header.<Name>`
: **Type:** string.

  Send the HTTP header `<Name>` with the given value to the Trino server, for example to route queries through a gateway or proxy. Headers that the driver or the HTTP client manage (`Authorization`, `Accept-Encoding`, `X-Trino-User`, `X-Trino-Catalog`, `X-Trino-Schema`, `X-Trino-Session`, `X-Trino-Role`, `X-Trino-Transaction-Id`, `X-Trino-Prepared-Statement`, hop-by-hop headers, and similar) cannot be set.

  - On the database, the header is sent on every request, and overrides one with the same name that the driver sets from the URI (e.g. `X-Trino-Client-Tags` from `clientTags`). An empty value is ignored.
  - On a statement, the header is sent on every request of the queries run by this statement (submitting them, fetching their results, and cancelling them), and overrides one with the same name set by the driver or on the database. It applies to every execution of the statement (including `AdbcStatementExecuteSchema` and bulk ingestion) until it is changed; changing it does not affect a query that is already running. Set an empty string to remove the header.

  For example, set `trino.http_header.X-Trino-Client-Tags` on a statement to replace the connection's client tags (from `clientTags` in the URI) for this statement's queries, e.g. to select a [resource group](https://trino.io/docs/current/admin/resource-groups.html).

`trino.external_authentication`
: **Type:** boolean. **Default:** `false`. **URI Parameter:** `externalAuthentication`

  Log in through the server's OAuth 2.0 external authentication, opening the browser when the server asks for a login. If no browser can be opened, the login URL is printed to standard error, to open it in a browser.

`trino.token_cache`
: **Type:** string. **Default:** `keyring`.

  Where to keep the token obtained through external authentication (`trino.external_authentication`). In both modes, all databases in the process that connect to the same server as the same user share one token, so the user logs in once rather than once per database, and databases with the same options that connect at the same time wait for a single login.

  - `keyring`: also save the token in the OS keyring (macOS Keychain, Windows Credential Manager, or the Secret Service on Linux), so that later processes reuse it until the server rejects it. If no keyring is available, the token is only kept in memory.
  - `memory`: keep the token in memory only, for the lifetime of the process.

`trino.statement.last_query_id`
: **Read-only.** **Type:** string.

  Get the query ID of the currently executing or last executed query. This can safely be retrieved concurrently. Note that in some cases, a single query on the ADBC side may result in multiple queries on the Trino side (e.g. a bulk ingest will result in one query for each batch of rows), and so there may not be a canonical query ID as such; this option will retrieve the ID of the last query that happened to execute.

## Compatibility

This driver was tested on:

- Trino `Trino 484`

## Previous Versions

To see documentation for previous versions of this driver, see the following:

- [v0.8.0](./v0.8.0.md)
- [v0.7.0](./v0.7.0.md)
- [v0.6.1](./v0.6.1.md)
- [v0.6.0](./v0.6.0.md)
- [v0.5.3](./v0.5.3.md)
- [v0.5.2](./v0.5.2.md)
- [v0.5.1](./v0.5.1.md)
- [v0.5.0](./v0.5.0.md)
- [v0.4.0](./v0.4.0.md)
- [v0.3.1](./v0.3.1.md)
- [v0.3.0](./v0.3.0.md)
- [v0.2.0](./v0.2.0.md)
- [v0.1.0](./v0.1.0.md)

[^1]: Negative scales are not supported

[trino]: https://trino.io/
