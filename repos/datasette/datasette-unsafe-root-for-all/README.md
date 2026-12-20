# datasette-unsafe-root-for-all

[![PyPI](https://img.shields.io/pypi/v/datasette-unsafe-root-for-all.svg)](https://pypi.org/project/datasette-unsafe-root-for-all/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-unsafe-root-for-all?include_prereleases&label=changelog)](https://github.com/datasette/datasette-unsafe-root-for-all/releases)
[![Tests](https://github.com/datasette/datasette-unsafe-root-for-all/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-unsafe-root-for-all/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-unsafe-root-for-all/blob/main/LICENSE)

> [!WARNING]
> **Everyone is root.** This plugin treats every request as coming from Datasette's `root` user, including anonymous requests. Only use it where everyone who can reach Datasette should have full access.

## Installation

This plugin requires Python 3.11 or later and Datasette 1.0a40 or later. Install it from [PyPI](https://pypi.org/project/datasette-unsafe-root-for-all/) in the same environment as Datasette.

```bash
datasette install datasette-unsafe-root-for-all
```

The plugin takes effect when Datasette starts.

## Usage

This plugin treats every request as coming from an actor `{"id": "root"}`. This is not enough to grant root access to every request though - Datasette also requires the `--root` option to activate the permission code that allows all actions for root.

That means you need to run Datasette like this, even with the plugin installed:

```bash
datasette --root data.db
```

## Development

Run the tests from the repository root with `uv`.

```bash
uv run pytest
```
