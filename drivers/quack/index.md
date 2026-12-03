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

# DuckDB Quack

:::{toctree}
:maxdepth: 1
:hidden:

Changelog <changelog.md>
v0.1.1 <v0.1.1.md>
v0.1.0 <v0.1.0.md>
v0.1.0-alpha.3 <v0.1.0-alpha.3.md>
v0.1.0-alpha.2 <v0.1.0-alpha.2.md>
v0.1.0-alpha.1 <v0.1.0-alpha.1.md>
:::

[{badge-primary}`Driver Version|0.1.1`](#driver-quack-0.1.1 "Permalink") {badge-secondary}`Release Date|2026-12-03` {badge-success}`Tested With|DuckDB Quack 2.0`

This driver provides ADBC access to a DuckDB server exposed through the Quack
remote protocol.

:::{note}
This project is not associated with DuckDB Labs.
:::

## Installation & Quickstart

The driver can be installed with [dbc](https://docs.columnar.tech/dbc):

```bash
dbc install quack
```

## Connecting

Connections require verified TLS by default. Start the local development
fixture with `docker compose up -d --wait test-service`. It includes a Caddy
TLS proxy with a locally issued certificate, so the example skips verification:

```python
from adbc_driver_manager import dbapi

dbapi.connect(
    driver="quack",
    db_kwargs={"uri": "quack://localhost:9496/?token=quack-secret&tls=skip_verify"},
)
```

The plaintext endpoint is also available at
`quack://localhost:9494/?token=quack-secret&tls=false`.

## Connection String Format

Quack URI syntax:

```text
quack://HOST[:PORT]/?token=TOKEN
```

Components:

- `Scheme`: `quack://` (required)
- `HOST`: Quack server host (required)
- `PORT`: Quack server port (optional)
- `token`: shared Quack authentication token (optional)
- `tls`: `true` (default) verifies the server certificate and hostname;
  `false` uses plaintext HTTP; `skip_verify` or `skip-verify` requires TLS
  without certificate or hostname verification.

The database option `quack.tls` accepts the same values and overrides the URI
setting regardless of setter order. Changes apply to subsequently initialized
connections only. Empty, null, unknown, and duplicate URI `tls` values are
rejected.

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
      <th style="text-align: center;">DuckDB Quack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td colspan="2">Bind Parameters</td>
      <td colspan="1" style="text-align: center;">❌</td>
    </tr>
    <tr>
      <td rowspan="8">Bulk Ingestion</td>
      <td>Create</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td>Append</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td>Create/Append</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td>Replace</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td>Temporary Table</td>
      <td colspan="1" style="text-align: center;">❌</td>
    </tr>
    <tr>
      <td>Target Catalog</td>
      <td colspan="1" style="text-align: center;">❌</td>
    </tr>
    <tr>
      <td>Target Schema</td>
      <td colspan="1" style="text-align: center;">❌</td>
    </tr>
    <tr>
      <td>Non-nullable fields are marked NOT NULL</td>
      <td colspan="1" style="text-align: center;">❌</td>
    </tr>
    <tr>
      <td rowspan="4">Catalog (GetObjects)</td>
      <td>depth=catalogs</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td>depth=db_schemas</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td>depth=tables</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td>depth=columns (all)</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td colspan="2">Get Parameter Schema</td>
      <td colspan="1" style="text-align: center;">❌</td>
    </tr>
    <tr>
      <td colspan="2">Get Table Schema</td>
      <td colspan="1" style="text-align: center;">❌</td>
    </tr>
    <tr>
      <td colspan="2">Prepared Statements</td>
      <td colspan="1" style="text-align: center;">✅</td>
    </tr>
    <tr>
      <td colspan="2">Transactions</td>
      <td colspan="1" style="text-align: center;">✅</td>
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
<th style="text-align: center;">DuckDB Quack</th>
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

NUMERIC

</td>
<td style="text-align: center;">

decimal128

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

TIMESTAMPTZ

</td>
<td style="text-align: center;">

timestamp[us] (with time zone) ⚠️ [^1]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP_MS

</td>
<td style="text-align: center;">

timestamp[ms]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP_NS

</td>
<td style="text-align: center;">

timestamp[ns] ⚠️ [^2]

</td>
</tr>
<tr>
<td style="text-align: left;">

TIMESTAMP_S

</td>
<td style="text-align: center;">

timestamp[s]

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
<col span="1" style="width: 75.0%;">
</colgroup>
<thead>
<tr>
<th rowspan="3" style="text-align: left; vertical-align: middle;">Arrow Type</th>
<th colspan="1" style="text-align: center;">DuckDB Quack Type</th>
</tr>
<tr>
<th style="text-align: center;">Ingest</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">

binary

</td>
<td style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

binary_view

</td>
<td style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

bool

</td>
<td style="text-align: center;">

BOOLEAN

</td>
</tr>
<tr>
<td style="text-align: left;">

date32[day]

</td>
<td style="text-align: center;">

DATE

</td>
</tr>
<tr>
<td style="text-align: left;">

decimal128

</td>
<td style="text-align: center;">

NUMERIC ⚠️ [^3]

</td>
</tr>
<tr>
<td style="text-align: left;">

double

</td>
<td style="text-align: center;">

DOUBLE PRECISION

</td>
</tr>
<tr>
<td style="text-align: left;">

fixed_size_binary

</td>
<td style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

float

</td>
<td style="text-align: center;">

REAL

</td>
</tr>
<tr>
<td style="text-align: left;">

int16

</td>
<td style="text-align: center;">

SMALLINT

</td>
</tr>
<tr>
<td style="text-align: left;">

int32

</td>
<td style="text-align: center;">

INT

</td>
</tr>
<tr>
<td style="text-align: left;">

int64

</td>
<td style="text-align: center;">

BIGINT

</td>
</tr>
<tr>
<td style="text-align: left;">

large_binary

</td>
<td style="text-align: center;">

VARBINARY

</td>
</tr>
<tr>
<td style="text-align: left;">

large_string

</td>
<td style="text-align: center;">

VARCHAR

</td>
</tr>
<tr>
<td style="text-align: left;">

string

</td>
<td style="text-align: center;">

VARCHAR

</td>
</tr>
<tr>
<td style="text-align: left;">

string_view

</td>
<td style="text-align: center;">

VARCHAR

</td>
</tr>
<tr>
<td style="text-align: left;">

time32[ms]

</td>
<td style="text-align: center;">

TIME [^4]

</td>
</tr>
<tr>
<td style="text-align: left;">

time32[s]

</td>
<td style="text-align: center;">

TIME [^4]

</td>
</tr>
<tr>
<td style="text-align: left;">

time64[ns]

</td>
<td style="text-align: center;">

TIME

</td>
</tr>
<tr>
<td style="text-align: left;">

time64[us]

</td>
<td style="text-align: center;">

TIME

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ms]

</td>
<td style="text-align: center;">

TIMESTAMP(3)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ms] (with time zone)

</td>
<td style="text-align: center;">

TIMESTAMP(3) WITH TIME ZONE [^5]

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ns]

</td>
<td style="text-align: center;">

TIMESTAMP(9)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[ns] (with time zone)

</td>
<td style="text-align: center;">

TIMESTAMP(9) WITH TIME ZONE

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[s]

</td>
<td style="text-align: center;">

TIMESTAMP(0)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[s] (with time zone)

</td>
<td style="text-align: center;">

TIMESTAMP(0) WITH TIME ZONE [^5]

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[us]

</td>
<td style="text-align: center;">

TIMESTAMP(6)

</td>
</tr>
<tr>
<td style="text-align: left;">

timestamp[us] (with time zone)

</td>
<td style="text-align: center;">

TIMESTAMP(6) WITH TIME ZONE

</td>
</tr>
</tbody>
</table>

[^1]: DuckDB returns TIMESTAMPTZ values at microsecond precision; additional fractional digits are discarded. See https://duckdb.org/docs/current/sql/data_types/timestamp.
[^2]: DuckDB reserves the extreme nanosecond values and cannot parse the full Arrow timestamp range; this case uses nearby finite values. See https://duckdb.org/docs/current/sql/data_types/timestamp#special-values.
[^3]: Negative scales are not supported
[^4]: DuckDB normalizes TIME values to microsecond precision on readback.
[^5]: DuckDB normalizes TIMESTAMPTZ values to microsecond precision on readback.

## Compatibility

This driver was tested on:

- DuckDB Quack `2.0.1`

## Previous Versions

To see documentation for previous versions of this driver, see the following:

- [v0.1.0](./v0.1.0.md)
- [v0.1.0-alpha.3](./v0.1.0-alpha.3.md)
- [v0.1.0-alpha.2](./v0.1.0-alpha.2.md)
- [v0.1.0-alpha.1](./v0.1.0-alpha.1.md)
