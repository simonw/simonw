# datasette-mcp

[![PyPI](https://img.shields.io/pypi/v/datasette-mcp.svg)](https://pypi.org/project/datasette-mcp/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-mcp?include_prereleases&label=changelog)](https://github.com/datasette/datasette-mcp/releases)
[![Tests](https://github.com/datasette/datasette-mcp/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-mcp/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-mcp/blob/main/LICENSE)

Adds a /-/mcp MCP server to any Datasette instance

## Installation

Install this plugin in the same environment as Datasette.
```bash
datasette install datasette-mcp
```
## Usage

Start Datasette as normal, then configure an MCP client to connect to:

```
http://localhost:8001/-/mcp
```

The endpoint uses MCP Streamable HTTP and exposes three read-only tools by default:

- `list_databases` lists the databases available to the current Datasette actor.
- `get_database_schema` returns the complete SQL schema for a database, including tables, indexes, views, and triggers.
- `execute_sql` executes one read-only SQL statement and returns structured columns, column-keyed row objects, and a truncation indicator.

Datasette database visibility and `execute-sql` permissions are enforced for every tool call. SQL uses the same `validate_sql_select()` and read-only `Database.execute()` path as Datasette's custom SQL interface.

## Stored queries

Datasette [stored queries](https://docs.datasette.io/en/latest/sql_queries.html), including writable stored queries, can be exposed as MCP tools by enabling this plugin setting:

```yaml
plugins:
  datasette-mcp:
    stored_queries: true
```

The previous name for this setting, `canned_queries`, still works.

This adds three more tools:

- `list_stored_queries` lists the stored queries the current actor can view, one page at a time. Each entry includes the query's name, title, description, SQL (omitted if `hide_sql` is set), the parameters it accepts, whether it writes data and whether it is private to the current actor.
- `execute_stored_query` runs a read-only stored query with a dictionary of parameters and returns the same structured results as `execute_sql`.
- `execute_writable_stored_query` runs a writable stored query and returns its success message and number of affected rows. This tool is annotated as destructive, so MCP clients can ask for confirmation before running it.

`list_stored_queries` accepts these optional arguments:

- `database` lists only that database's queries.
- `search` returns queries whose name, title, description or SQL contains that text.
- `limit` sets the page size, from 1 to 1000. The default is 50.
- `cursor` fetches the next page, using the `next_cursor` value from the previous page. `next_cursor` is `null` on the last page.

Stored queries follow the same permission checks as Datasette's own query pages for the actor making the MCP request: the actor needs `view-database` and `view-query` permission, so private queries are only listed for and run by their owner. Untrusted stored queries also need `execute-sql`, or `execute-write-sql` plus the relevant table permissions for writes. Missing parameters default to empty strings, as they do in Datasette, and magic parameters such as `:_actor_id` are resolved from the MCP HTTP request.

## Registering additional MCP tools

Other Datasette plugins can add tools to this MCP server by implementing the `register_mcp_tools(datasette, mcp)` plugin hook. The `mcp` argument is the `MCPServer` for that Datasette instance, so implementations use the MCP Python SDK's normal `@mcp.tool()` decorator:

```python
from datasette import hookimpl


@hookimpl
def register_mcp_tools(datasette, mcp):
    @mcp.tool()
    async def database_count() -> int:
        """Return the number of user-facing databases."""
        return len(
            [name for name in datasette.databases if name != "_internal"]
        )
```

The hook itself is synchronous because tools are registered while the MCP server is being constructed. Tool functions can be synchronous or asynchronous and can use all of the input, output, context, and annotation features provided by the MCP Python SDK.

Datasette-mcp registers `list_databases`, `get_database_schema`, and `execute_sql` through this same hook.

## Development

To set up this plugin locally, first checkout the code. You can confirm it is available like this:
```bash
cd datasette-mcp
# Confirm the plugin is visible
uv run datasette plugins
```
To run the tests:
```bash
uv run pytest
```
