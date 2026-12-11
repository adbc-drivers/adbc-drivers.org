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

# SingData

:::{toctree}
:maxdepth: 1
:hidden:

Changelog <changelog.md>
v0.1.0-alpha.5 <v0.1.0-alpha.5.md>
v0.1.0-alpha.2 <v0.1.0-alpha.2.md>
:::

{badge-primary}`Driver Version|v0.1.0-alpha.5` {badge-secondary}`Release Date|2026-12-11` {badge-success}`Tested With|SingData 1`

:::{warning}
This is documentation for a prerelease version.
:::

This driver provides access to [SingData][singdata], a cloud-native
lakehouse platform for data analytics.

## Installation

The SingData preview driver can be installed with [dbc](https://docs.columnar.tech/dbc):

```bash
dbc install --pre singdata
```

## Connecting

To connect, configure the connection options below to match your environment and run the following:

```python
from adbc_driver_manager import dbapi

conn = dbapi.connect(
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
)
```

Note: The example above is for Python using the [adbc-driver-manager](https://pypi.org/project/adbc-driver-manager) package but the process will be similar for other driver managers.

### Connection Options

| Option | Description | Required |
|--------|-------------|----------|
| `singdata.service` | SingData service endpoint | Yes |
| `singdata.workspace` | Workspace name | Yes |
| `singdata.instance` | Instance name | Yes |
| `singdata.vcluster` | Virtual cluster name | Yes |
| `username` | Username for authentication | Yes |
| `password` | Password for authentication | Yes |
| `singdata.schema` | Default schema | No |
| `singdata.protocol` | Service protocol override | No |
| `singdata.pat` | Personal access token (alternative to username/password) | No |

### Connection String Format

The driver accepts a DSN-style connection string in the `uri` option:

```
<username>:<password>@<protocol>(<service>)/<schema>?virtualCluster=<vcluster>&workspace=<workspace>&instance=<instance>
```

Components:
- `service`: (required) SingData service endpoint
- `workspace`: (required) Workspace name
- `instance`: (required) Instance name
- `vcluster`: (required) Virtual cluster name
- `username`: (required) Username for authentication
- `password`: (required) Password for authentication
- `schema`: (optional) Default schema, defaults to "public"

:::{note}
Reserved characters in connection string values must be URL-encoded. For example, `@` becomes `%40`.
:::

Examples:

- `admin:secret123@https(api.clickzetta.com)/public?virtualCluster=default&workspace=myworkspace&instance=prod`
- `admin:secret123@https(api.clickzetta.com)/analytics?virtualCluster=default&workspace=myworkspace&instance=prod`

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
<th style="text-align: center;">SingData</th>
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

❌

</td>
</tr>
<tr>
<td>

Target Schema

</td>
<td colspan="1" style="text-align: center;">

❌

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

❌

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
<th style="text-align: center;">SingData</th>
</tr>
</thead>
<tbody>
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

BINARY

</td>
<td style="text-align: center;">

binary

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

decimal128

</td>
</tr>
<tr>
<td style="text-align: left;">

DOUBLE

</td>
<td style="text-align: center;">

double

</td>
</tr>
<tr>
<td style="text-align: left;">

FLOAT

</td>
<td style="text-align: center;">

float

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

SMALLINT

</td>
<td style="text-align: center;">

int16

</td>
</tr>
<tr>
<td style="text-align: left;">

STRING

</td>
<td style="text-align: center;">

string

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP

</td>
<td style="text-align: center;">

timestamp[us] (with time zone)

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP_NTZ

</td>
<td style="text-align: center;">

timestamp[us]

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
<th colspan="2" style="text-align: center;">SingData Type</th>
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

BINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

binary_view

</td>
<td colspan="2" style="text-align: center;">

BINARY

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
<tr>
<td style="text-align: left;">

decimal128

</td>
<td colspan="2" style="text-align: center;">

DECIMAL

</td>
</tr>
<tr>
<td style="text-align: left;">

double

</td>
<td colspan="2" style="text-align: center;">

DOUBLE

</td>
</tr>
<tr>
<td style="text-align: left;">

fixed_size_binary

</td>
<td colspan="2" style="text-align: center;">

BINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

float

</td>
<td colspan="2" style="text-align: center;">

FLOAT

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

halffloat

</td>
<td style="text-align: center;">

FLOAT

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

BINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

large_string

</td>
<td colspan="2" style="text-align: center;">

STRING

</td>
</tr>
<tr>
<td style="text-align: left;">

string

</td>
<td colspan="2" style="text-align: center;">

STRING

</td>
</tr>
<tr>
<td style="text-align: left;">

string_view

</td>
<td colspan="2" style="text-align: center;">

STRING

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ms]

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

TIMESTAMP_NTZ

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[ns]

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

TIMESTAMP_NTZ

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[s]

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

TIMESTAMP_NTZ

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[us]

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

TIMESTAMP_NTZ

</td>
</tr>
<tr class="row-with-cell-borders">
<td style="text-align: left;">

timestamp[us] (with time zone)

</td>
<td style="text-align: center;">

(NA/not tested)

</td>
<td style="text-align: center;">

TIMESTAMP

</td>
</tr>
</tbody>
</table>

## Compatibility

This driver was tested on:

- SingData `v0.0.23`

## Previous Versions

To see documentation for previous versions of this driver, see the following:

- [v0.1.0-alpha.2](./v0.1.0-alpha.2.md)

[singdata]: https://www.singdata.com/
