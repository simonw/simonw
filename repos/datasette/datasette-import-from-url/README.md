# datasette-import-from-url

[![PyPI](https://img.shields.io/pypi/v/datasette-import-from-url.svg)](https://pypi.org/project/datasette-import-from-url/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-import-from-url?include_prereleases&label=changelog)](https://github.com/datasette/datasette-import-from-url/releases)
[![Tests](https://github.com/datasette/datasette-import-from-url/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-import-from-url/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-import-from-url/blob/main/LICENSE)

Import CSV, TSV and JSON from a URL into a new or existing [Datasette](https://datasette.io/) table. Datasette streams the file on the server, so large files don't have to fit in memory.

## Installation

Requires Python 3.11 or later and Datasette 1.0a49 or later.

```bash
datasette install datasette-import-from-url
```

To try it locally, run this command and open the one-time sign-in link it prints.

```bash
datasette serve --create data.db --internal internal.db --root
```

## Usage

1. Open a database page to create a table or a table page to add rows. Choose **Import from URL** from the actions menu.
2. Paste a URL and click **Preview rows**. The preview stops after 20 rows or 1 MiB, whichever comes first. For authenticated HTTPS requests, expand **Custom HTTP headers** and enter one header per line.
3. For a new table, rename or skip columns, check their types and choose a primary key or let the plugin add an integer ID. For an existing table, map the columns and optionally enable **upsert** to update rows with matching primary keys.
4. Click **Start import**. You can close the dialog while the import runs in the background. If the import fails, the table is left unchanged.

The plugin records imports in the `import_from_url_history` table in Datasette's internal database. Use `--internal internal.db` to keep that history across restarts.

## Supported formats

- CSV and TSV files with a header row. CSV can use commas or semicolons.
- JSON arrays of objects, newline-delimited JSON and objects keyed by ID.
- JSON objects containing arrays. Check the detected array in the preview, or set **JSON array key** to choose one.

For example, try [Movie Scene Map’s filming locations](https://moviescenemap.com/data/filming-locations.geojson). The plugin detects the `features` array and imports one row per feature, with `geometry` and `properties` stored as JSON text.

## Permissions and security

Only grant `import-from-url` to trusted users. Even a preview makes a request from your server. The root user has access by default. Imports require `insert-row`, plus `create-table` for new tables or `view-table` for existing ones. Upserts also require `update-row`.

The plugin only accepts public HTTP and HTTPS URLs on their default ports. Anyone who can read the destination table can see the imported data, even if the source required authentication.

## Development

Run the tests from a checkout with `uv run pytest`. To include the browser test, run the following commands.

```bash
uv run --with playwright playwright install chromium
uv run --with playwright pytest
```
