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

# Style Guide

:::{workinprogress}
:::

This style guide provides miscellaneous recommendations for building drivers. These recommendations aren't quite part of the API contract or the specification; instead we intend to ensure a consistent "look-and-feel" for drivers. This page is meant both for humans and for agents. We value consistency and brevity, as it helps all users (whether human or robotic) by avoiding surprises and guiding intuition. For the same reason, it helps developers by reducing the number of choices that must be made, discussed, and defended.

Agents can use this guide during code review and development to ensure drivers follow existing conventions. To that end, a textual version of this page is available through the llms.txt convention; simply add `.md` to the URL.

(style.naming)=
## Naming Conventions

(style.naming.errors)=
### Error Message Strings

Use the format

```
[driver] message
```

Preferably,

```
[driver] could not foo: bar
```

We recommend that:

- `[driver]` should match the driver slug (e.g. used to install and load the driver).
- Try to balance details with brevity. For example, adding a query ID or job link can help a user track down more details on the vendor's side. At the same time, adding too much extra information may make it hard to understand what the actual failure was.

This gives the user context:

- What driver failed? (They may be using multiple drivers)
- What was the driver trying to do? (This helps developers track down where in the code the failure stems from)
- What was the upstream vendor's original error message?

(style.naming.options)=
### Option Naming

ADBC option keys should follow this format:

```
vendor[.components].option
```

Rationale: the `vendor.` prefix differentiates the option from other drivers' options and from those defined by ADBC itself. The ADBC spec uses the `adbc.` prefix[^adbc-prefix], so custom option names should avoid using the same prefix to avoid confusion.

ADBC option keys should follow these rules:

- MUST NOT start with `adbc.`; we already know this is an ADBC driver.
- SHOULD NOT contain a ".sql." subpart, unless the option's purpose is actually related to the SQL dialect itself.

Examples:

- ❌ `adbc.bigquery.sql.endpoint`—setting the API endpoint has nothing to do with SQL, and we already know this is an ADBC driver.
- ✔️ `bigquery.endpoint`

[^adbc-prefix]: There are exceptions, e.g. connection options like `uri` tend not to use prefixes.

---

[{anchor}`§ <style.naming.common-options>`] Certain options tend to reocur, but are not part of the ADBC specification. They should still have generally consistent names and option values.

[{anchor}`§ <style.naming.common-options.query>`] Options that relate to the behavior of queries should be under `vendor.query`. Examples: `bigquery.query.job_creation_mode`.

[{anchor}`§ <style.naming.common-options.query-type>`] Options that control which Arrow type to use for a database type or vice-versa should be named `vendor.query.foobar_type`. Examples: `mssql.query.large_text_type`.

[{anchor}`§ <style.naming.common-options.ingest>`] Options that relate to the behavior of bulk ingest should be under `vendor.ingest`. Examples: `spark.ingest.s3.base_endpoint`.

(style.naming.schema-metadata)=
### Schema Metadata Key Naming

In metadata of Arrow schemas and fields, keys should follow the Arrow convention [^arrow-metadata-key-convention]:

```
NAMESPACE[:sub_namespace]:property_name
```

Examples:

- ❌ `BIGQUERY:Statistics:TotalBytesProcessed`
- ✔️ `BIGQUERY:statistics:total_bytes_processed`

[^arrow-metadata-key-convention]: While not explicitly documented, it is implied in https://arrow.apache.org/docs/format/Columnar.html#custom-application-metadata and in existing usage.

(style.uris)=
## Connection URIs

Drivers should support connecting via URI in addition to the native connection string format of the vendor and/or connecting by setting a list of options (in lieu of a single connection string).

Such URIs should follow these rules:

- MUST accept the scheme with the same name as the driver (e.g. the BigQuery driver must support `bigquery://`).
  - MAY accept other schemes.
  - SHOULD accept other schemes that are commonly supported by the vendor. (For example, `sc://` for Spark Connect in addition to `spark://`.)
- SHOULD accept connection options via query parameters, in addition to AdbcDatabase options.
  - SHOULD keep names consistent between query parameters and options.
  - If both are present, AdbcDatabase options SHOULD take precedence.

Rationale: ADBC driver managers generally can infer the driver name from the URI option, if given, so supporting URIs makes it easy for users to get started without having to specify more options to name the specific driver.

(style.behavior)=
## Behavioral Conventions

[{anchor}`§ <style.behavior.tls-by-default>`] Connections should be secure by default: TLS (or the equivalent) should be opt-out, not opt-in.

[{anchor}`§ <style.behavior.use-extension-types>`] Use Arrow's [canonical extension types](https://arrow.apache.org/docs/format/CanonicalExtensions.html) and other well-known extension types unless there is a well-justified and documented reason to make an exception. Examples:
- Geospatial (geometry, geography) should prefer `geoarrow.wkb` or `geoarrow.wkt` extension types.
- JSON should use `arrow.json`.
- UUID should use `arrow.uuid`.
- Variant types (and similar types, like Redshift's SUPER type) should use `arrow.parquet.variant`.
- Vendor-specific data types without an Arrow representation should use `arrow.opaque`. Examples: HLLSKETCH and TIMETZ in Amazon Redshift.

(style.behavior.metadata)=
### Metadata

Guidelines for the result of GetObjects, and for vendor and XDBC information in the field metadata of result sets.

[{anchor}`§ <style.behavior.metadata.consistency>`] Be generally consistent with the conventions of vendor-official JDBC/ODBC drivers where possible, though note other rules in this section.

[{anchor}`§ <style.behavior.metadata.xdbc.data-type>`] `xdbc_data_type` in GetObjects should use the XDBC data type codes defined by Flight SQL's [`XdbcDataType` enum](https://github.com/apache/arrow/blob/01d328b7732a29acb94e9b79e89d5ef719d11db0/format/FlightSql.proto#L989-L1018). If not defined there, prefer to use a type code defined by JDBC/ODBC (please contribute this back to the Flight SQL standard), or a vendor-specific code. `xdbc_sql_data_type` may contain a vendor-specific type code. Do not use values such as IDs for Arrow data types defined by Arrow libraries.

[{anchor}`§ <style.behavior.metadata.xdbc.type-name>`] `xdbc_type_name` in GetObjects should reflect the database's own spelling and casing of the type name, e.g. for Microsoft SQL Server, use lowercase names. It should omit modifiers, like decimal precision or autoincrement.

[{anchor}`§ <style.behavior.metadata.vendor-type>`] `VENDOR:type` field metadata in result set schemas should be consistent with `xdbc_type_name`.

(style.testing)=
## Testing Conventions

[{anchor}`§ <style.testing.unprivileged>`] Validation should be run with an unprivileged user account, not an administrator account. Especially with agentic development, it's easy to accidentally implement features in terms of system tables/views that a user would not reasonably have access to.
