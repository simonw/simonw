# re2-pyodide

[![PyPI](https://img.shields.io/pypi/v/re2-pyodide.svg)](https://pypi.org/project/re2-pyodide/)
[![Changelog](https://img.shields.io/github/v/release/simonw/re2-pyodide?include_prereleases&label=changelog)](https://github.com/simonw/re2-pyodide/releases)
[![Tests](https://github.com/simonw/re2-pyodide/actions/workflows/publish.yml/badge.svg)](https://github.com/simonw/re2-pyodide/actions/workflows/publish.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/simonw/re2-pyodide/blob/main/LICENSE)

[Google RE2](https://github.com/google/re2) and the [google-re2](https://pypi.org/project/google-re2/) Python bindings compiled to WebAssembly for [Pyodide](https://pyodide.org/). The wheel bundles RE2 and Abseil and uses the original Python API.

## Install in Pyodide

With `micropip` loaded in Pyodide, install the distribution as `re2-pyodide` and import it as `re2`.

```python
import micropip

await micropip.install("re2-pyodide")

import re2

match = re2.search(r"(?P<name>\p{L}+)-(\d+)", "🌐café-42")
assert match.group("name") == "café"
assert match.span() == (1, 8)
```
This release targets Python 3.14 with the `pyemscripten_2026_0_wasm32` platform tag and is tested on Pyodide 314.0.8. For native Python use `google-re2`. Both distributions provide the same `re2` module. If your project supports both runtimes, select the distribution using [environment markers](https://packaging.python.org/en/latest/specifications/dependency-specifiers/#environment-markers).

```toml
dependencies = [
    "google-re2; sys_platform != 'emscripten'",
    "re2-pyodide; sys_platform == 'emscripten'",
]
```

RE2 supports [its own regular expression syntax](https://github.com/google/re2/wiki/Syntax). For example, lookaround and backreferences in patterns raise `re2.error`.

## Build and test

Use [uv](https://docs.astral.sh/uv/), CMake 3.24 or newer, Make, Node.js 24 and [Emscripten](https://emscripten.org/docs/getting_started/downloads.html) 5.0.3. To set up the compiler on macOS or Linux, run these commands in the repository.

```sh
git clone --depth 1 --branch 5.0.3 https://github.com/emscripten-core/emsdk.git .emsdk
uv run --no-project --python 3.14 .emsdk/emsdk.py install 5.0.3
uv run --no-project --python 3.14 .emsdk/emsdk.py activate 5.0.3
source .emsdk/emsdk_env.sh
```

With the compiler active, build the wheel and run the tests.

```sh
uv build --wheel --python 3.14
npm ci --ignore-scripts
npm test
```

CMake downloads the pinned RE2 source, Python bindings, Abseil, pybind11 and Pyodide headers and verifies their SHA-256 hashes. It links the native code into one WebAssembly side module. Hatchling packages that module with the upstream `re2/__init__.py` and [license notices](https://github.com/simonw/re2-pyodide/tree/main/licenses). The wheel is in `dist/`.

The tests use Node.js to start a fresh Pyodide runtime, install the wheel with `micropip`, and run both the WebAssembly checks and Google's upstream Python tests. Some upstream cases intentionally log invalid regular expressions. To choose among multiple local builds, run `node tests/verify.mjs` with the path to a single wheel.
