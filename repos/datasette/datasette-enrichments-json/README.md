# datasette-enrichments-json

[![PyPI](https://img.shields.io/pypi/v/datasette-enrichments-json.svg)](https://pypi.org/project/datasette-enrichments-json/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-enrichments-json?include_prereleases&label=changelog)](https://github.com/datasette/datasette-enrichments-json/releases)
[![Tests](https://github.com/datasette/datasette-enrichments-json/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-enrichments-json/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-enrichments-json/blob/main/LICENSE)

Two [Datasette Enrichments](https://github.com/simonw/datasette-enrichments) for SQLite tables that contain JSON. **Unpack JSON** turns selected fields into typed columns. **Explode JSON arrays** puts each array item in its own row in a related table.

## Try it

From this checkout, create a sample database and start Datasette.

```bash
sqlite3 shop.db <<'SQL'
create table orders (id integer primary key, payload text);
insert into orders (payload) values
  ('{"shipping":{"city":"Montréal","days":2},"tags":["gift","priority"]}'),
  ('{"shipping":{"city":"Kyoto","days":4},"tags":["pickup"]}');
SQL
uv run --no-dev datasette shop.db --root
```

Use the sign-in link printed by Datasette. Open the [orders table](http://127.0.0.1:8001/shop/orders), optionally filter the rows and choose **Enrich selected data** in the table menu. Running either enrichment requires a writable database and the `enrichments` permission. To install this checkout in another Datasette environment, run `datasette install .`.

## Preview changes

With a preview-enabled version of Datasette Enrichments, both forms show results for up to five rows matching your filters. Editing the form runs the preview without creating columns, changing data or starting a job. The preview shows up to ten output rows and twelve columns. Errors refer to the original sample row numbers.

**Unpack JSON** shows the source keys and the values that would be written, before any conversion by an existing column's SQLite affinity. **Explode JSON arrays** shows ordered child rows and counts all the items in the sample, including items beyond the displayed rows. Empty arrays, missing paths and nulls produce no child rows. For the example above, previewing `/tags` gives three rows in `order_tags` from two orders.

## Unpack JSON

Choose `payload`. The form samples up to 100 selected rows and lists nested fields with example values, frequency, suggested names and types. Select `/shipping/city` and change its output name to `city`. Select `/shipping/days` and keep its suggested integer type. Click **Enrich data** to create and populate the two columns.

The checkboxes, names and types stay in sync with **Edit mappings as JSON**. Only selected paths appear in the editor. Delete a path to uncheck it. To include a path, supply a pair containing the destination column and SQLite type. You can also add paths that were missing from the sample.

```json
{
  "/shipping/city": ["city", "TEXT"],
  "/shipping/days": ["shipping_days", "INTEGER"],
  "/tags/0": ["first_tag", "TEXT"]
}
```

Paths use JSON Pointer syntax. The empty string selects the entire object. Use `~1` for a slash in a key and `~0` for a tilde. Discovery suggests up to 100 fields per column and descends up to eight levels into objects. You can select up to 100 paths in a job.

- `TEXT` stores strings directly and other values as compact JSON. Choose it for large integer identifiers.
- `INTEGER` accepts signed 64-bit integers and stores booleans as 1 or 0.
- `REAL` accepts numbers, rejecting integers that cannot be represented exactly.

Missing paths, SQL NULL and JSON null produce SQL NULL. Malformed JSON, non-object documents and incompatible types generate row errors without changing that row's output values. Existing columns require **Overwrite existing columns** and keep their SQLite affinity. The source, primary key and generated columns are protected. Review the selection before overwriting as missing paths clear the corresponding values.

With a version of Datasette Enrichments that supports dialogs, [open a prefilled form](http://127.0.0.1:8001/shop/orders#enrich/json-unpack?source_column=payload&paths=%7B%22%2Fshipping%2Fcity%22%3A%5B%22city%22%2C%22TEXT%22%5D%7D). The URL contains the selected mappings. Opening the link does not start a job.

## Explode JSON arrays

Choose `payload`, enter `/tags` as the JSON Pointer and use `order_tags` for the output table. For a column containing an array directly, leave the pointer blank. You can also [open the prefilled dialog](http://127.0.0.1:8001/shop/orders#enrich/json-array?source_column=payload&pointer=%2Ftags&output_table=order_tags).

| parent_id | position | type | value |
| --- | --- | --- | --- |
| 1 | 0 | string | gift |
| 1 | 1 | string | priority |
| 2 | 0 | string | pickup |

The table stores a `parent_` column for each key, a zero-based position, the JSON type and the value. Objects and arrays are stored as compact JSON. The parent columns reference the source primary key. Without a declared key, the plugin uses `parent_rowid`, which cannot have a foreign key constraint. Prefer an explicit primary key if you need stable references.

Running the same job again replaces items only for the selected parents. Empty arrays, missing paths and nulls clear a parent's items. Invalid JSON and values other than arrays or nulls log errors and preserve existing items. The plugin rejects output tables with a different source, pointer or schema.

## Development

Run `uv run pytest` for the backend tests. For the browser tests, install Chromium with `uv run --with playwright playwright install chromium` and run `uv run --with playwright pytest`. The dialog tests require a version of Datasette Enrichments with dialog support. To test a sibling checkout, use `PYTHONPATH=../datasette-enrichments uv run --with playwright python -m pytest`.
