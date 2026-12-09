# datasette-llama-server-mac

llama.cpp's `llama-server` for macOS, packaged as a Python wheel for [datasette-llama-server](https://github.com/datasette/datasette-llama-server).

## Installation

Install it in the same environment as Datasette:
```bash
datasette install datasette-llama-server-mac
```
This also installs `datasette-llama-server`. The plugin finds the bundled binary automatically, so there is no need to install llama.cpp separately.

## Running llama-server directly

You can run the bundled `llama-server` without Datasette. Everything after the module name is passed to it unchanged:
```bash
python -m datasette_llama_server_mac.server --port 8080 -hf unsloth/Qwen3.5-4B-GGUF
```
To see the options llama-server accepts:
```bash
python -m datasette_llama_server_mac.server --help
```

## What is inside

The `llama-server` executable and the libraries it loads, unmodified, from llama.cpp 1.1.1 (build [`b12977`](https://github.com/ggml-org/llama.cpp/releases/tag/b12977)). The package version is the llama.cpp version with an alpha suffix, for example `1.1.1a0`.

## Supported platforms

macOS 14 or later on Apple Silicon. Intel Macs, Linux and Windows are not supported: on those, install llama-server another way and see the datasette-llama-server README.

## Development

Build the wheel with `build_wheels.py`, which downloads the pinned release archive, checks its SHA-256 digest and writes the wheel to `dist/`:
```bash
uv run build_wheels.py
```
`uv build` and `pip wheel` are disabled for this project, because they would produce a wheel without the binary.

To move to a newer llama.cpp release, update the constants at the top of `build_wheels.py`.

Run the tests with:
```bash
uv run pytest
```

## Licenses

This package is licensed under the Apache License 2.0. The bundled llama.cpp binaries are licensed under the MIT License, which is included in the wheel.
