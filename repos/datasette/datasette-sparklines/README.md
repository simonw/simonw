# datasette-sparklines

[![PyPI](https://img.shields.io/pypi/v/datasette-sparklines.svg)](https://pypi.org/project/datasette-sparklines/)
[![Changelog](https://img.shields.io/github/v/release/simonw/datasette-sparklines?include_prereleases&label=changelog)](https://github.com/simonw/datasette-sparklines/releases)
[![Tests](https://github.com/simonw/datasette-sparklines/actions/workflows/test.yml/badge.svg)](https://github.com/simonw/datasette-sparklines/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/simonw/datasette-sparklines/blob/main/LICENSE)

Turn JSON arrays of numbers into little charts

## Installation

Install this plugin in the same environment as Datasette.
```bash
datasette install datasette-sparklines
```
## Usage

Any Datasette table cells containing a JSON array of integers or floating point numbers will be replaced with an inline chart.

## Development

To set up this plugin locally, first checkout the code. You can confirm it is available like this:
```bash
cd datasette-sparklines
# Confirm the plugin is visible
uv run datasette plugins
```
To run the tests:
```bash
uv run pytest
```
