# datasette-import-from-url

[![PyPI](https://img.shields.io/pypi/v/datasette-import-from-url.svg)](https://pypi.org/project/datasette-import-from-url/)
[![Changelog](https://img.shields.io/github/v/release/simonw/datasette-import-from-url?include_prereleases&label=changelog)](https://github.com/simonw/datasette-import-from-url/releases)
[![Tests](https://github.com/simonw/datasette-import-from-url/actions/workflows/test.yml/badge.svg)](https://github.com/simonw/datasette-import-from-url/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/simonw/datasette-import-from-url/blob/main/LICENSE)

Import CSV, TSV and JSON into Datasette from a URL

## Installation

This plugin requires Python 3.11 or later and Datasette 1.0a49 or later. To install from a local checkout, run the following command in the checkout directory.

```bash
datasette install .
```

To try it directly with [uv](https://docs.astral.sh/uv/), run the following command and open the one-time root sign-in link.

```bash
uv run datasette serve --create data.db --internal internal.db --root
```

## Usage

Open **Database actions → Import from URL** to create a table, or **Table actions → Import from URL** to insert into an existing table.

1. Paste a URL. Leave the format set to **Auto-detect** or choose CSV, TSV or JSON. For an authenticated HTTPS source, expand **Custom HTTP headers** and enter one header per line, for example `Authorization: Bearer YOUR_TOKEN`.
2. Click **Preview rows**. Datasette requests up to 1 MiB and stops reading after 20 complete rows or 1 MiB, whichever comes first. The server closes the stream even when the source ignores the Range header. In-flight network data can exceed the amount the parser reads.
3. For a new table, confirm the table name, choose an imported column as the primary key or let SQLite generate one, rename or skip columns and check their SQLite types. For an existing table, map incoming fields to writable columns or skip them. Matching names are selected automatically.
4. Click **Start import**. The dialog shows progress and a link to the result. You can close it while Datasette works.

If you don't select a primary key for a new table, the importer adds `id INTEGER PRIMARY KEY` so row identifiers survive `VACUUM`. If an imported column is already named `id`, the generated column is named `id_`. The importer adds underscores until the name is free, accounting for case, renamed columns and JSON keys discovered after preview.

Existing tables use append by default. A conflicting key rolls back the import. **Update rows with matching primary keys (upsert)** is available with the `update-row` permission on tables that have a declared primary key. Map all key columns, including every part of a composite key. An upsert updates the mapped columns and leaves unmapped columns on existing rows alone.

### Supported data

The plugin follows the [Datasette Lite URL importer](https://github.com/simonw/datasette-lite/blob/main/webworker.js). It accepts UTF-8 with or without a byte order mark. GitHub file and gist links are converted to raw links when no custom headers are supplied.

- CSV uses the first row as the header. The importer tries commas and semicolons on the first five physical lines and prefers the delimiter that splits the header into multiple fields and gives consistent row widths. If the sample is ambiguous, it uses Datasette Lite’s separator count. TSV uses tabs. Quoted values can span lines. A row with more fields than the header stops the import to prevent data loss.
- JSON can be an array of objects, newline-delimited objects, or an object whose values are objects. The last form adds a `_key` column and suggests it as the primary key.
- For a JSON object containing arrays, the preview picks the longest nonempty top-level array of objects it can see, preferring the first on ties. A later array can be outside the preview budget. Check the displayed array name or use **Back** and set **JSON array key** to choose a different top-level key. The full import uses the previewed key.
- For example, [Movie Scene Map’s filming locations](https://moviescenemap.com/data/filming-locations.geojson) imports the `features` array. Each row has `type`, `geometry` and `properties`. Nested arrays and objects are stored as JSON text, so you can use SQLite’s JSON functions to query them.

```sql
select
    json_extract(properties, '$.name') as place,
    json_extract(geometry, '$.coordinates[0]') as longitude,
    json_extract(geometry, '$.coordinates[1]') as latitude
from "filming-locations"
limit 10
```

Type suggestions use the preview. Select text for identifiers where leading zeros matter. SQLite uses the confirmed column affinity, so a later non-numeric value can remain text in a numeric column. New tables include additional JSON keys discovered later. Existing tables keep their schema and receive only mapped fields.

### Permissions and network access

Only grant `import-from-url` to trusted actors. Even previewing a URL makes a request from the Datasette server. The root actor enabled by `--root` has these permissions by default. To grant access to another actor, use a database-level permissions block in `datasette.yaml`.

```yaml
databases:
  data:
    permissions:
      import-from-url:
        id: alice
      create-table:
        id: alice
      insert-row:
        id: alice
      update-row:
        id: alice
```

The actor must be able to view the database and insert rows. Creating a table also requires `create-table`. Existing tables require `view-table` to show the destination schema. Omit `update-row` to disable upserts. The plugin checks permissions before preview, on confirmation, at the start of the task and before the final write.

The downloader accepts public HTTP and HTTPS URLs on their default ports. It checks IPv4 and IPv6 answers at connection time, rejects the entire answer set if any address is non-public or blocked, and connects to a verified numeric address while retaining the original host for TLS verification. It does not use environment proxies. Each redirect goes through the same checks, with a maximum of five redirects. HTTPS downgrades and URLs with embedded credentials are rejected. Custom headers require HTTPS and are dropped when a redirect changes the origin. Routing, framing and other reserved headers cannot be overridden.

Also enforce [outbound network restrictions](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) on the host or container. Block internal services, metadata endpoints and any public IP ranges with private routing or privileged access from the server. Address classification alone cannot identify those deployment-specific routes. Keep HTTP debug logging and request-body logging disabled when handling sensitive sources. Importing a private resource can make its contents visible to anyone who can read the destination table.

### Streaming and history

Confirmation starts a [Datasette background task](https://docs.datasette.io/en/latest/internals.html#background-tasks) that fetches the source again. The signed preview expires after 30 minutes. The task compares the previewed rows with the new response and stops if they changed. It uses asynchronous HTTP/2 with HTTP/1.1 fallback, `ijson` for incremental JSON parsing and `aiocsv` for delimited files. Sources must support uncompressed responses.

Rows are staged in batches in a temporary file. Allow disk space for the staged data, database and SQLite journal. The destination write runs in one transaction after the download closes. Cancelling during download discards the staged data. Once the database write is queued, the plugin waits for its outcome. The parser limits reads between records to about 8 MiB and nested JSON depth to 128. A table can have up to 2,000 columns.

The `import_from_url_history` table in Datasette’s internal database records the actor, destination, source origin, format, operation, status, processed row count, timestamps and a safe error message. Paths, query strings and custom headers are omitted. A table name suggested from a URL can still include part of its filename. Pass `--internal internal.db` to persist history across restarts. Jobs run in the server process and do not resume after a restart. An abrupt shutdown can leave an unfinished history entry.

## Development

```bash
uv run pytest
# Optional browser integration test
uv run --with playwright playwright install chromium
uv run --with playwright pytest tests/test_browser.py
```

The tests use simulated network responses. The browser test exercises the real modal, Datasette routes, background tasks and SQLite writes.
