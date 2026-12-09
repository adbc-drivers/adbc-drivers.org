---
# Copyright (c) 2026 ADBC Drivers Contributors
{}
---

# Microsoft SQL Server

:::{toctree}
:maxdepth: 1
:hidden:

Changelog <changelog.md>
v1.9.0 <v1.9.0.md>
v1.8.0 <v1.8.0.md>
v1.7.1 <v1.7.1.md>
v1.7.0 <v1.7.0.md>
v1.6.2 <v1.6.2.md>
v1.6.1 <v1.6.1.md>
v1.6.0 <v1.6.0.md>
v1.5.0 <v1.5.0.md>
v1.4.1 <v1.4.1.md>
v1.4.0 <v1.4.0.md>
v1.3.1 <v1.3.1.md>
v1.3.0 <v1.3.0.md>
v1.2.0 <v1.2.0.md>
v1.1.0 <v1.1.0.md>
v1.0.0 <v1.0.0.md>
:::

:::{note}
This project is not associated with Microsoft.
:::

[{badge-primary}`Driver Version|v1.9.0`](#driver-mssql-v1.9.0 "Permalink") {badge-secondary}`Release Date|2026-12-09` {badge-success}`Tested With|Microsoft SQL Server 2022` {badge-success}`Tested With|Microsoft SQL Server 2025` {badge-success}`Tested With|Fabric Data Warehouse azure`

This driver provides access to [Microsoft SQL Server][mssql].

## Installation & Quickstart

The driver can be installed with [dbc](https://docs.columnar.tech/dbc):

```bash
dbc install mssql
```

## Connecting

To use the driver, provide a SQL Server connection string as the `uri` option. The driver supports URI format and DSN-style connection strings, but URIs are recommended.

```python
from adbc_driver_manager import dbapi

dbapi.connect(driver="mssql", db_kwargs={"uri": "mssql://sa:password@localhost:1433"})
```

Note: The example above is for Python using the [adbc-driver-manager](https://pypi.org/project/adbc-driver-manager) package but the process will be similar for other driver managers.  See [adbc-quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

### Connection String Format

SQL Server URI syntax:

```
mssql://[user:[password]]@host[:port][/instance][?param1=value&param2=value]

sqlserver://[user:[password]]@host[:port][/instance][?param1=value&param2=value]
```

This follows the format of [Microsoft's official Go MSSQL driver](https://github.com/microsoft/go-mssqldb/tree/main?tab=readme-ov-file#the-connection-string-can-be-specified-in-one-of-three-formats).

Components:

- `scheme`: `mssql://` or `sqlserver://` (required) - both schemes are supported
- `user/password`: (optional) Credentials for standard SQL Server authentication.
- `host`: (required) The hostname or IP address of the SQL Server machine.
- `port`: (optional) Defaults to 1433.
- `instance`: (optional) The name of the SQL Server instance (e.g., SQLExpress).
- `Query Parameters`: Additional configuration options. For a list of common parameters, see the [Microsoft's official Go MSSQL driver](https://github.com/microsoft/go-mssqldb?tab=readme-ov-file#common-parameters)

:::{note}
Reserved characters in URI elements must be URI-encoded. For example, `@` becomes `%40`.
:::

Examples:

- `mssql://username:mypass@localhost?database=master&connection+timeout=30`
- `mssql://username:mypass@localhost:1234?database=master&connection+timeout=30`
- `mssql://username@localhost/SQLExpress?database=master&connection+timeout=30`
- `sqlserver://sa@localhost/SQLExpress?database=master&connection+timeout=30`
- `sqlserver://sa:mypass@localhost?database=master&connection+timeout=30`
- `sqlserver://sa:mypass@localhost:1234?database=master&connection+timeout=30`


### EntraID (Azure Active Directory) Authentication

EntraID (Azure Active Directory) authentication is enabled by adding a `fedauth` parameter to your connection URI. For more information, see the documentation for [Microsoft's official Go MSSQL driver](https://github.com/microsoft/go-mssqldb?tab=readme-ov-file#azure-active-directory-authentication).

#### Using an executable for workload identity federation

A workload connecting to Azure SQL Database or a Fabric Warehouse can supply a fresh external OIDC assertion on demand. Configure a federated identity credential on your Entra application with the helper's issuer, subject, and audience (commonly `api://AzureADTokenExchange`). Grant that application's service principal access to the target database or warehouse.

Set the options when creating the ADBC database. This example connection profile uses the public Azure SQL scope. Use your warehouse's SQL endpoint and database name for Fabric.

```toml
profile_version = 1
driver = "mssql"

[Options]
uri = "mssql://CLIENT_ID%40TENANT_ID@my-server.database.windows.net:1433?database=my_database&fedauth=WorkloadIdentityExecutable&encrypt=true"
"mssql.auth.workload_identity_executable.executable" = '["/opt/bin/workload-assertion", "--audience", "api://AzureADTokenExchange"]'
"mssql.auth.workload_identity_executable.executable_timeout_ms" = "30000"
```

The username is the client ID followed by an optional URL-encoded `@tenantID`. Omitted IDs default to `AZURE_CLIENT_ID` and `AZURE_TENANT_ID`.

The executable option is a JSON array of strings, giving the absolute path of a trusted executable followed by its literal arguments.

:::{warning}
A profile with this setting can run code as the application user.
:::

The helper must exit successfully and write one compact signed JWT to stdout; total stdout is limited to 64 KiB. A launch failure, nonzero exit, timeout, or malformed output fails authentication.

<!-- Once cookbook is merged, we can update this to link the example. -->

#### Connecting with a Pre-Acquired Access Token

If your application already manages its own EntraID token acquisition and refresh (for example, it runs inside an orchestration platform that mints tokens on its behalf), you can hand a token directly to the driver instead of having the driver acquire one itself. Set `fedauth=ActiveDirectoryServicePrincipalAccessToken` and supply the token as the password, either as the password portion of the URI (as with standard SQL authentication) or as an explicit `password` query parameter:

```
mssql://:<access_token>@<host>/?fedauth=ActiveDirectoryServicePrincipalAccessToken

mssql://<host>/?fedauth=ActiveDirectoryServicePrincipalAccessToken&password=<access_token>
```

Despite the name, this accepts any valid EntraID access token, not only tokens obtained via a service principal — the driver forwards the token to the server as-is and does not inspect how it was obtained. The token must:

- Be scoped/audienced for the target resource (e.g. `https://database.windows.net/.default` for Azure SQL Database and Microsoft Fabric).
- Be issued for the correct tenant.
- Not be expired; the driver does not refresh it, so you must reconnect with a fresh token once the current one expires.

:::{note}
This authentication mode is implemented by [Microsoft's official Go MSSQL driver](https://github.com/microsoft/go-mssqldb), but as of this writing is not listed in its README alongside the other `fedauth` values — it is only demonstrated in one of its example programs. It is nonetheless a supported, working authentication path.
:::

:::{warning}
Treat the access token as a secret. Avoid logging connection URIs that embed a token, and prefer sourcing it from a secrets manager or environment variable rather than hardcoding it.
:::

This driver also supports other types of connection strings that are supported by [Microsoft's official Go MSSQL driver](https://github.com/microsoft/go-mssqldb/tree/main?tab=readme-ov-file#the-connection-string-can-be-specified-in-one-of-three-formats).

#### Troubleshooting

An error like this means that you may be trying to log in to the wrong database; specify `&database=<your-database-here>` if needed:

```
[mssql] Could not create connection with EntraID auth: login error: Login failed for user '<token-identified principal>'. (ErrorNumber 18456, State 1, Class 14, LineNo 1)
```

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
<th style="text-align: center;">Microsoft SQL Server</th>
<th style="text-align: center;">Fabric Data Warehouse</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="2">

Bind Parameters

</td>
<td colspan="2" style="text-align: center;">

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
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

Append

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

Create/Append

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

Replace

</td>
<td colspan="2" style="text-align: center;">

✅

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

✅

</td>
</tr>
<tr>
<td>

Non-nullable fields are marked NOT NULL

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td rowspan="4">

Catalog (GetObjects)

</td>
<td>

depth=catalogs

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

depth=db_schemas

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

depth=tables

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td>

depth=columns (all)

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td colspan="2">

Get Parameter Schema

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td colspan="2">

Get Table Schema

</td>
<td colspan="2" style="text-align: center;">

✅

</td>
</tr>
<tr>
<td colspan="2">

Prepared Statements

</td>
<td colspan="2" style="text-align: center;">

✅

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
<th style="text-align: center;">Microsoft SQL Server</th>
<th style="text-align: center;">Fabric Data Warehouse</th>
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
<tr>
<td style="text-align: left;">

BIT

</td>
<td colspan="2" style="text-align: center;">

bool

</td>
</tr>
<tr>
<td style="text-align: left;">

CHAR

</td>
<td colspan="2" style="text-align: center;">

string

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
<tr>
<td style="text-align: left;">

DATETIME

</td>
<td colspan="2" style="text-align: center;">

timestamp[us] (with time zone)

</td>
</tr>
<tr>
<td style="text-align: left;">

DATETIME2

</td>
<td colspan="2" style="text-align: center;">

timestamp[us] (with time zone)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

DATETIMEOFFSET(0)

</td>
<td style="text-align: center;">

timestamp[us] (with time zone)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

DATETIMEOFFSET(7)

</td>
<td style="text-align: center;">

extension&lt;arrow.timestamp_with_offset&gt;, timestamp[ns] (with time zone), timestamp[us] (with time zone) ⚠️ [^1]

</td>
<td style="text-align: center;">

❌ [^1]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

DATETIMEOFFSET(p) (1 &lt;= p &lt;= 3)

</td>
<td style="text-align: center;">

timestamp[us] (with time zone)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

DATETIMEOFFSET(p) (4 &lt;= p &lt;= 6)

</td>
<td style="text-align: center;">

timestamp[us] (with time zone)

</td>
<td style="text-align: center;">

❌

</td>
</tr>
<tr>
<td style="text-align: left;">

DECIMAL

</td>
<td colspan="2" style="text-align: center;">

decimal128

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
<tr class="row-with-cell-borders">
<td style="text-align: left;">

GEOGRAPHY

</td>
<td style="text-align: center;">

extension&lt;geoarrow.wkb&gt;

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

GEOMETRY

</td>
<td style="text-align: center;">

extension&lt;geoarrow.wkb&gt;

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

IMAGE

</td>
<td style="text-align: center;">

binary

</td>
<td style="text-align: center;">

(NA/not tested)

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

MONEY

</td>
<td style="text-align: center;">

decimal128

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

NCHAR

</td>
<td style="text-align: center;">

string

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

NTEXT

</td>
<td style="text-align: center;">

string

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

NTEXT (mssql.query.large_text_type = large_string)

</td>
<td style="text-align: center;">

large_string

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

NTEXT (mssql.query.large_text_type = string_view)

</td>
<td style="text-align: center;">

string_view

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

NVARCHAR

</td>
<td style="text-align: center;">

string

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
<tr class="row-with-cell-borders">
<td style="text-align: left;">

SMALLDATETIME

</td>
<td style="text-align: center;">

timestamp[us] (with time zone)

</td>
<td style="text-align: center;">

(NA/not tested)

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

SMALLMONEY

</td>
<td style="text-align: center;">

decimal128

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

SQL_VARIANT

</td>
<td style="text-align: center;">

extension&lt;parquet.variant&gt;

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TEXT

</td>
<td style="text-align: center;">

string

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TEXT (mssql.query.large_text_type = large_string)

</td>
<td style="text-align: center;">

large_string

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TEXT (mssql.query.large_text_type = string_view)

</td>
<td style="text-align: center;">

string_view

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME

</td>
<td colspan="2" style="text-align: center;">

time64[ns] ⚠️ [^2]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME(0)

</td>
<td colspan="2" style="text-align: center;">

time32[s]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME(1)

</td>
<td colspan="2" style="text-align: center;">

time32[ms]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME(2)

</td>
<td colspan="2" style="text-align: center;">

time32[ms]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME(3)

</td>
<td colspan="2" style="text-align: center;">

time32[ms]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME(4)

</td>
<td colspan="2" style="text-align: center;">

time64[us]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME(5)

</td>
<td colspan="2" style="text-align: center;">

time64[us]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIME(6)

</td>
<td colspan="2" style="text-align: center;">

time64[us]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TIME(7)

</td>
<td style="text-align: center;">

time64[ns]

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

TINYINT

</td>
<td style="text-align: center;">

uint8

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr>
<td style="text-align: left;">

UNIQUEIDENTIFIER

</td>
<td colspan="2" style="text-align: center;">

extension&lt;arrow.uuid&gt;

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
<tr class="row-with-cell-borders">
<td style="text-align: left;">

XML

</td>
<td style="text-align: center;">

string

</td>
<td style="text-align: center;">

(NA/not tested)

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
<col span="1" style="width: 18.75%;">
<col span="1" style="width: 18.75%;">
</colgroup>
<thead>
<tr>
<th rowspan="3" style="text-align: left; vertical-align: middle;">Arrow Type</th>
<th colspan="2" style="text-align: center;">Microsoft SQL Server Type</th>
<th colspan="2" style="text-align: center;">Fabric Data Warehouse Type</th>
</tr>
<tr>
<th style="text-align: center;">Bind</th>
<th style="text-align: center;">Ingest</th>
<th style="text-align: center;">Bind</th>
<th style="text-align: center;">Ingest</th>
</tr>
</thead>
<tbody>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

binary

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX)

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

binary_view

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX)

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX) ⚠️ [^4] [^5]

</td>
</tr>
<tr>
<td style="text-align: left;">

bool

</td>
<td colspan="4" style="text-align: center;">

BIT

</td>
</tr>
<tr>
<td style="text-align: left;">

date32[day]

</td>
<td colspan="4" style="text-align: center;">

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

DECIMAL ⚠️ [^6]

</td>
<td style="text-align: center;">

DECIMAL

</td>
<td style="text-align: center;">

DECIMAL ⚠️ [^6]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

double

</td>
<td style="text-align: center;">

DOUBLE PRECISION

</td>
<td style="text-align: center;">

FLOAT

</td>
<td style="text-align: center;">

DOUBLE PRECISION

</td>
<td style="text-align: center;">

FLOAT

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

extension&lt;arrow.timestamp_with_offset&gt;

</td>
<td colspan="2" style="text-align: center;">

DATETIMEOFFSET

</td>
<td colspan="2" style="text-align: center;">

❌

</td>
</tr>
<tr>
<td style="text-align: left;">

extension&lt;arrow.uuid&gt;

</td>
<td colspan="4" style="text-align: center;">

UNIQUEIDENTIFIER

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

extension&lt;geoarrow.wkb&gt;

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

GEOGRAPHY, GEOMETRY

</td>
<td colspan="2" style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

extension&lt;parquet.variant&gt;

</td>
<td colspan="2" style="text-align: center;">

SQL_VARIANT

</td>
<td colspan="2" style="text-align: center;">

(NA/not tested)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

fixed_size_binary

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX)

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX)

</td>
</tr>
<tr>
<td style="text-align: left;">

float

</td>
<td colspan="4" style="text-align: center;">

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
<td colspan="4" style="text-align: center;">

SMALLINT

</td>
</tr>
<tr>
<td style="text-align: left;">

int32

</td>
<td colspan="4" style="text-align: center;">

INT

</td>
</tr>
<tr>
<td style="text-align: left;">

int64

</td>
<td colspan="4" style="text-align: center;">

BIGINT

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

large_binary

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX)

</td>
<td style="text-align: center;">

VARBINARY

</td>
<td style="text-align: center;">

VARBINARY(MAX)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

large_string

</td>
<td style="text-align: center;">

NVARCHAR

</td>
<td style="text-align: center;">

NVARCHAR(MAX)

</td>
<td style="text-align: center;">

VARCHAR(MAX)

</td>
<td style="text-align: center;">

VARCHAR

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

string

</td>
<td style="text-align: center;">

NVARCHAR

</td>
<td style="text-align: center;">

NVARCHAR(MAX)

</td>
<td style="text-align: center;">

VARCHAR(MAX)

</td>
<td style="text-align: center;">

VARCHAR

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

string_view

</td>
<td style="text-align: center;">

NVARCHAR

</td>
<td style="text-align: center;">

NVARCHAR(MAX)

</td>
<td style="text-align: center;">

VARCHAR(MAX)

</td>
<td style="text-align: center;">

VARCHAR ⚠️ [^4] [^7]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time32[ms]

</td>
<td style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

TIME(7)

</td>
<td style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

TIME(3)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time32[s]

</td>
<td style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

TIME(7)

</td>
<td style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

TIME(0)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time64[ns]

</td>
<td style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

TIME(7)

</td>
<td colspan="2" style="text-align: center;">

TIME(6)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

time64[us]

</td>
<td style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

TIME(7)

</td>
<td style="text-align: center;">

TIME

</td>
<td style="text-align: center;">

TIME(6)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ms]

</td>
<td colspan="2" style="text-align: center;">

DATETIME2

</td>
<td colspan="2" style="text-align: center;">

DATETIME2(3)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ms] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

DATETIME2

</td>
<td colspan="2" style="text-align: center;">

DATETIME2(3)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ns]

</td>
<td colspan="2" style="text-align: center;">

DATETIME2 [^3]

</td>
<td style="text-align: center;">

DATETIME2(6) [^3]

</td>
<td style="text-align: center;">

DATETIME2(6) [^8]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ns] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

DATETIME2 [^3]

</td>
<td style="text-align: center;">

DATETIME2(6) [^3]

</td>
<td style="text-align: center;">

DATETIME2(6) [^8]

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[s]

</td>
<td colspan="2" style="text-align: center;">

DATETIME2

</td>
<td colspan="2" style="text-align: center;">

DATETIME2(0)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[s] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

DATETIME2

</td>
<td colspan="2" style="text-align: center;">

DATETIME2(0)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[us]

</td>
<td colspan="2" style="text-align: center;">

DATETIME2

</td>
<td colspan="2" style="text-align: center;">

DATETIME2(6)

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[us] (with time zone)

</td>
<td colspan="2" style="text-align: center;">

DATETIME2

</td>
<td colspan="2" style="text-align: center;">

DATETIME2(6)

</td>
</tr>
</tbody>
</table>

### OpenTelemetry Support

:::{warning}
Support for OpenTelemetry is experimental and breaking changes may be made.
:::

If `adbc.telemetry.trace_parent` is set, the traceparent will be propagated to the database via `SET_CONTEXT_INFO` as [specified by OpenTelemetry semantic conventions](https://github.com/open-telemetry/semantic-conventions/blob/v1.37.0/docs/database/sql-server.md#context-propagation). This does result in an extra round-trip to the database before each query.

## Microsoft Fabric Data Warehouse Support

[Microsoft Fabric Data Warehouse](https://learn.microsoft.com/fabric/data-warehouse/data-warehousing) (hereafter referred to as 'FDW') is described as a "relational warehouse on a data lake foundation". It uses T-SQL, the same dialect of SQL as used by Microsoft SQL Server, and can be connected to over the same protocol using the same driver with some additional configuration.

### Limitations

<!-- https://stackoverflow.com/a/78162891 -->
<!-- https://www.reddit.com/r/MicrosoftFabric/comments/1rmam9y -->
- Bulk ingest into a temporary table is not supported.
- Various data types differ between FDW and regular SQL Server. Consult Microsoft documentation for more details.

### Connecting

Get the hostname:

1. Open the warehouse in the web UI.
1. In the top toolbar, click the gear icon to open the settings panel.
1. Choose the "SQL endpoint" tab.
1. Copy the hostname, which will look something like "xxxxxxxxxxxxxxxxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxx.datawarehouse.fabric.microsoft.com".
1. Build the connection URI:

   ```
   mssql://xxxxxxxxxxxxxxxxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxx.datawarehouse.fabric.microsoft.com/?fedauth=ActiveDirectoryDefault
   ```

Log in to Azure:

1. Ensure the Azure CLI is installed.
1. Run `az login`.

Now you can connect with the connection URI.

### Bulk Ingest

Fabric Data Warehouse supports ingesting data from Parquet files in object storage as well as the `INSERT BULK` command that the driver normally uses to pipe data into the database. We have found Parquet files perform better, but they require configuring a staging area (either in Azure Blob Storage, Azure Data Lake Storage Gen2, or Fabric OneLake) where the driver will upload Parquet files. As long as the staging area is configured, however, the difference is transparent to you as a user of the ADBC driver. The driver defaults to uploading Parquet files when connected to FDW.

#### Using `INSERT BULK`

Set the option `mssql.ingest.method` (see below).

#### Using Azure Blob Storage or Azure Data Lake Storage Gen2 as a Staging Area

To use Azure Blob Storage (either directly, or through Azure Data Lake Storage Gen2), the user used to log in to FDW must have read permissions on the container. *It must have these permissions even if it is already an owner of the data.*

First, to configure/check the necessary permissions:

1. Open the [Azure portal](https://portal.azure.com/).
1. Open the storage account you wish to use.
1. On the left, expand "Data storage" and choose "Containers".
1. Choose the container you wish to use.
1. On the left, choose "Access Control (IAM)".
1. Choose the "Role assignments" tab.
1. The user must have the roles "Reader" and "Storage Blob Data Reader" (so FDW can read the uploaded data) and "Storage Blob Data Contributor" (so the driver can upload data).

If the user does not have the role:

1. Return to the "Check access" tab.
1. Click "Add role assignment".
1. Search for the "Reader" role and select it.
1. Search for the "Storage Blob Data Reader" role and select it.
1. Select "Next" at the bottom.
1. Choose the user(s) to add.
1. Select "Review + assign" at the bottom.
1. Select "Review + assign" again.

:::{note}
It may take a minute or two for permissions to propagate.
:::

:::{note}
We have not found in our experience that setting up and granting permissions to a [Workspace Identity](https://learn.microsoft.com/fabric/security/workspace-identity) is necessary for interactive use.
:::

Then, you must configure the driver:

1. Set the option `mssql.ingest.storage_account` to the name of the storage account.
1. Set the option `mssql.ingest.storage_container` to the name of the storage container.

In the following URLs, `spamandeggs` is the storage account name and `super-secret` is the storage container name:

```
https://spamandeggs.dfs.core.windows.net/super-secret/lineitem.parquet
https://spamandeggs.blob.core.windows.net/super-secret/lineitem.parquet
```

#### Using Microsoft Fabric OneLake as a Staging Area

Instead of Azure Blob Storage, you can instead use a Lakehouse inside a Fabric workspace as a stanging area via OneLake. You must instead set these options:

1. Set the option `mssql.ingest.storage_url` to `https://onelake.blob.fabric.microsoft.com/<WORKSPACE_GUID>`.
1. Set the option `mssql.ingest.storage_container` to `<LAKEHOUSE_GUID>/Files`.

The GUID of the workspace and the Lakehouse can be inferred by opening Microsoft Fabric, browsing to the Lakehouse, and looking at the URL. For example:

```
https://app.fabric.microsoft.com/groups/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/lakehouses/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
                                        ^WORKSPACE_GUID                                 ^LAKEHOUSE_GUID
```

:::{note}
In our testing, the "equivalent" URL that uses the name of the warehouse/lakehouse is not sufficient; only the URL that uses the GUIDs will work.
:::

#### Using a Service Principal

You may want to authenticate with a service principal, e.g. in a pipeline. In general, this works, but please note the following additional requirements when using bulk ingest:

- The service principal must have the storage permissions as described above. It should be granted these at the application level (Azure Portal => Subscriptions => Access control (IAM) => assign roles to the service principal); we have found that assigning the permissions at the storage container level is insufficient.
- The service principal needs the following permissions granted through T-SQL in FDW, in addition to any permissions the user should have regularly:

  ```sql
  GRANT ADMINISTER DATABASE BULK OPERATIONS TO [my-service-principal]
  ```
- The service principal will be unable to access OneLake/Azure Blob Storage/Azure Data Lake Storage Gen2 unless it first generates an authentication token and performs a request with it. This can be done like so:

  ```
  export AUTH_TOKEN=$(az account get-access-token \
    --resource https://api.fabric.microsoft.com \
    --query accessToken \
    -o tsv)
  curl -fsS \
    -H "Authorization: Bearer $AUTH_TOKEN" \
    "https://api.fabric.microsoft.com/v1/workspaces/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/items"
  #                                                 ^ substitute your workspace GUID here
  ```
- This step must be performed periodically or the service principal will appear to "lose" permissions.

## Options

### Options Affecting Queries

`mssql.query.datetimeoffset_type`
: **Values:** `timestamp` or `timestamp_with_offset`. **Default:** `timestamp`

  Selects the Arrow representation of DATETIMEOFFSET query results.

  - `timestamp`: return a timestamp adjusted to UTC, without retaining the original offset.
  - `timestamp_with_offset`: return the [`arrow.timestamp_with_offset` extension type](https://arrow.apache.org/docs/format/CanonicalExtensions.html#timestamp-with-offset), containing a UTC timestamp and the original offset in minutes.

`mssql.query.datetimeoffset_precision`
: **Values:** `preserve_range` or `preserve_precision`. **Default:** `preserve_range`

  Selects the timestamp unit for DATETIMEOFFSET.

  - `preserve_range`: use microseconds to retain the full date range (years 1 through 9999). Fractional precision beyond microseconds is truncated.
  - `preserve_precision`: use seconds for DATETIMEOFFSET(0), milliseconds for DATETIMEOFFSET(1–3), microseconds for DATETIMEOFFSET(4–6), and nanoseconds for DATETIMEOFFSET(7). However, for DATETIMEOFFSET(7), the full range of dates cannot be represented, and values outside that range will raise an error.

`mssql.query.large_text_type`
: **Values:** `string`, `string_view`, or `large_string`. **Default:** `string`

  Determines the Arrow string type to use for `VARCHAR(MAX)` and
  `NVARCHAR(MAX)` (and their deprecated aliases `TEXT` and `NTEXT`) columns.

  This does not affect bulk ingest.

### Options Affecting Bulk Ingest

`mssql.ingest.method`
: **Values:** `auto`, `insert_bulk`, or `parquet`. **Default:** `auto`

  Select how to bulk insert data.

  - `auto`: use `parquet` for Fabric Data Warehouse, else `insert_bulk`
  - `insert_bulk`: use `INSERT BULK`. Support for this is [in preview](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Using-Bulk-Copy-API-for-faster-ingestion-in-Fabric-Data/ba-p/5195627) for Fabric Data Warehouse.
  - `parquet`: upload Parquet files to a storage container and then copy them into the target table. Only supported on Fabric Data Warehouse.

  In our testing, uploading Parquet is faster than using `INSERT BULK`. But for small-ish datasets, `INSERT BULK` may have acceptable performance, and is easier to set up.

`mssql.ingest.allow_unsafe_casts`
: **Type:** boolean. **Default:** false

  Only applies to `parquet` ingests. Some Arrow types must be downcast (e.g. `timestamp[ns]` to `timestamp[us]`); by default this uses a "safe" cast which will not truncate values, but this option will enable "unsafe" casts. Note that the rounding/truncation behavior is unspecified and may change, and is not necessarily the same as what the database does in `INSERT BULK`.

`mssql.ingest.storage_account`
: **Type:** string
  The name of the Azure storage account to use as a staging area. Required for
  bulk ingest into Microsoft Fabric Data Warehouse.

`mssql.ingest.storage_container`
: **Type:** string
  The name of the Azure storage container to use as a staging area. Required
  for bulk ingest into Microsoft Fabric Data Warehouse.

`mssql.ingest.copy_method`
: **Values:** `openrowset`, `copyinto`, or `bulkinsert`. **Default:** `openrowset`

  Selects the T-SQL statement used to load staged Parquet files into the
  target table when ingesting into Microsoft Fabric Data Warehouse. Has no
  effect when ingesting into Microsoft SQL Server (which uses `INSERT
  BULK`).

  In some basic testing, we have not found any difference between these methods.

`mssql.ingest.geo_type`
: **Values:** `auto`, `geometry`, or `geography`. **Default:** `auto`

  What type to use when `geoarrow.wkb` is detected.

  - `auto`: in the GeoArrow metadata, if the detected SRID is nonzero and `edges` is `spherical`, then use GEOGRAPHY. Else use GEOMETRY.
  - `geometry`: always use GEOMETRY.
  - `geography`: in the GeoArrow metadata, if the detected SRID is nonzero, then use GEOGRAPHY. Else use GEOMETRY.

  In all cases, if the detected SRID is nonzero, then it will be applied. Also, if the data contains an embedded SRID (i.e. it is EWKB), the embedded SRID will take precedence for that row.

  :::{note}
  SQL Server requires a valid SRID for GEOGRAPHY columns.
  :::

  :::{note}
  In driver version 1.4.x, the logic was different (and slightly inconsistent internally) and this option was not publicly documented. The original behavior would always use GEOGRAPHY when the SRID was not detected, which was semantically incorrect.
  :::

## Compatibility

This driver was tested on:

- Microsoft SQL Server `12.0.2000.8 SQL Azure`

- Microsoft SQL Server `16.0.4335.5 Enterprise Evaluation Edition (64-bit)`

- Microsoft SQL Server `17.0.5075.4 Enterprise Evaluation Edition (64-bit)`

## Previous Versions

To see documentation for previous versions of this driver, see the following:

- [v1.8.0](./v1.8.0.md)
- [v1.7.1](./v1.7.1.md)
- [v1.7.0](./v1.7.0.md)
- [v1.6.2](./v1.6.2.md)
- [v1.6.1](./v1.6.1.md)
- [v1.6.0](./v1.6.0.md)
- [v1.5.0](./v1.5.0.md)
- [v1.4.1](./v1.4.1.md)
- [v1.4.0](./v1.4.0.md)
- [v1.3.1](./v1.3.1.md)
- [v1.3.0](./v1.3.0.md)
- [v1.2.0](./v1.2.0.md)
- [v1.1.0](./v1.1.0.md)
- [v1.0.0](./v1.0.0.md)

[^1]: Return type is inconsistent depending on how the query was written
[^2]: while the documentation claims 7 digits of precision, the client only receives 6
[^3]: Values rounded to microsecond precision
[^4]: arrow-go cannot write view types to Parquet
[^5]: binary_view is not supported
[^6]: Negative scales are not supported
[^7]: string_view is not supported
[^8]: The driver will refuse to truncate nanoseconds to microseconds by default

[mssql]: https://www.microsoft.com/sql-server
