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

In [Datasette Lite](https://lite.datasette.io/), use `?root=1&install=datasette/datasette-import-from-url`. On versions without the [fallback wheel index](https://github.com/simonw/datasette-lite/pull/108), add a CORS-accessible pure Python wheel for `aiocsv>=1.3` as the first `install=` parameter. The browser streams downloads using Fetch. Use a direct URL that allows cross-origin requests from Lite. Redirects are refused.

## Usage

1. Open a database page to create a table or a table page to add rows. Choose **Import from URL** from the actions menu.
2. Paste a URL and click **Preview rows**. The preview stops after 20 rows or 1 MiB, whichever comes first. It shows the full file size when the server reports it. To send custom headers, expand **Custom HTTP headers** and enter one header per line.
3. For a new table, rename or skip columns, check their types and choose a primary key or let the plugin add an integer ID. For an existing table, map the columns and optionally enable **upsert** to update rows with matching primary keys.
4. Expand **Table metadata** to edit or clear the public source URL and add a title, description, source name, license or about link. The URL defaults to the original download link unless it contains a query string or fragment or you supplied custom headers.
5. Click **Start import**. Choose **View rows so far** to inspect the data, then use your browser’s Back button to return to the progress dialog. **Close** lets the import continue in the background.

Datasette stages rows in batches of 1,000 rows or about 1 MiB. Once the first batch is saved, **Stop and keep rows** ends the download and publishes the saved batches under your chosen table name. For an existing table, it appends or upserts those rows in one transaction, just as it would after a full download. **Cancel and discard** drops the staging table and leaves the destination unchanged.

The plugin records imports in the `import_from_url_history` table in Datasette's internal database. Use `--internal internal.db` to keep the history and table metadata across restarts.

## Supported formats

- CSV and TSV files with a header row. CSV can use commas or semicolons.
- JSON arrays of objects, newline-delimited JSON and objects keyed by ID.
- JSON objects containing arrays. Check the detected array in the preview, or set **JSON array key** to choose one.

If every nonblank, non-null value in a sampled column is a JSON object, **Unpack JSON** offers to create a column for each key seen in the preview. This works with JSON inside CSV and TSV too. Unpacking skips the original column by default. To preserve keys that appear later, change **Skip column** to **text** or map the original to an existing column.

Try [Movie Scene Map’s filming locations](https://moviescenemap.com/data/filming-locations.geojson). Select `properties` under **Unpack JSON** to get columns such as `name`, `latitude` and `longitude` for each feature.

## Datasette Agent

With [datasette-agent](https://github.com/datasette/datasette-agent) installed, ask it to suggest an import. Its `preview_import_url` tool shows the full URL and asks before fetching it. Check the URL for private data. The preview goes to the model and is saved in the chat. Use a direct public URL since the tool stops at redirects.

The `show_import_url_form` tool opens a prefilled dialog for review. You still choose **Preview rows** and **Start import**. For private URLs or custom headers, use the dialog directly.

## Linking to an import

Add `#import-from-url` to a database or table URL to open the dialog. The link can prefill both steps. Nothing is fetched until you click **Preview rows**.

```text
/data#import-from-url?url=https://moviescenemap.com/data/productions.csv&format=csv&table_name=films&pk=qid&name.name=title&type.year=integer&skip=source_work
/data/films#import-from-url?url=https://moviescenemap.com/data/productions.csv&name.name=title&upsert=1
```

Use the original source column names for `pk`, `name.COLUMN`, `type.COLUMN` (`text`, `integer` or `float`) and `skip`. Repeat `skip` to omit several columns. On a table page, `name.COLUMN` maps to an existing column. For JSON, use `format=json&json_key=features` to select an array.

Use `unpack=customer&pk=customer.id&name.customer.id=customer_id` to extract the keys of `customer` and use its `id` as the primary key named `customer_id`. Repeat `unpack` for multiple objects. To also keep the original, add `type.customer=text` for a new table or `name.customer=customer` for an existing one.

Use `metadata.source_url=https://example.org/datasets/trees&metadata.source=City+Trees` to link to a dataset page. You can also prefill `metadata.title`, `metadata.description`, `metadata.license`, `metadata.license_url`, `metadata.about` and `metadata.about_url`. Existing table metadata takes priority over link suggestions.

The progress bar uses bytes downloaded when the full response includes a usable `Content-Length`. Add `expected_rows=25000` to the fragment to supply a fallback row count. The import continues to the end of the file even if the count is off.

Prefilled links keep the supplied download URL until you change it. The dialog keeps pasted URLs and custom headers out of the address bar. Avoid sharing signed URLs. If you generate links in code, use `URLSearchParams` to encode the values.

## Permissions and security

Only grant `import-from-url` to trusted users. Even a preview makes a request from your server. The root user has access by default. Imports require `insert-row`, plus `create-table` for new tables or `view-table` for existing ones. Upserts also require `update-row`. Editing metadata on an existing table requires `alter-table`.

The plugin manages staging tables without requiring `create-table`. Only the importing actor can browse their staging table through Datasette's table pages and API. Anyone with `execute-sql` can query the whole database, including staging tables.

The plugin accepts HTTP and HTTPS URLs on their default ports and rejects private IP literals. On a server it also checks the resolved IP addresses. In Datasette Lite the browser handles DNS and the plugin cannot inspect the resolved addresses. Anyone who can read the destination table can see the imported data, even if the source required authentication.

## Development

Run the tests from a checkout with `uv run pytest`. To include the browser and Agent tests, run the following commands.

```bash
uv run --with playwright playwright install chromium
uv run --with playwright --with datasette-agent python -m pytest
```
