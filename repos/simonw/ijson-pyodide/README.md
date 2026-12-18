# ijson-pyodide

[![PyPI](https://img.shields.io/pypi/v/ijson-pyodide.svg)](https://pypi.org/project/ijson-pyodide/)
[![Changelog](https://img.shields.io/github/v/release/simonw/ijson-pyodide?include_prereleases&label=changelog)](https://github.com/simonw/ijson-pyodide/releases)
[![Tests](https://github.com/simonw/ijson-pyodide/actions/workflows/publish.yml/badge.svg)](https://github.com/simonw/ijson-pyodide/actions/workflows/publish.yml)
[![License](https://img.shields.io/badge/license-BSD--3--Clause%20%26%20ISC-blue.svg)](https://github.com/simonw/ijson-pyodide/blob/main/LICENSE.txt)

[ijson](https://github.com/ICRAR/ijson) is a streaming JSON parser. Each wheel bundles its `yajl2_c` extension and [YAJL](https://github.com/rtobar/yajl) in a single WebAssembly module for [Pyodide](https://pyodide.org/).

## Install in Pyodide

With `micropip` loaded in Pyodide, install [`ijson-pyodide` from PyPI](https://pypi.org/project/ijson-pyodide/) and import it as `ijson`.

```python
import micropip

await micropip.install("ijson-pyodide")

import ijson

assert ijson.backend_name == "yajl2_c"
data = b'{"rows":[{"id":1},{"id":2}]}'
print(list(ijson.items(data, "rows.item.id")))  # [1, 2]
```

For native Python, install [`ijson`](https://pypi.org/project/ijson/). Both distributions provide the same `ijson` module. If your project supports both runtimes, use environment markers in `pyproject.toml` to select the right package.

```toml
dependencies = [
    "ijson; sys_platform != 'emscripten'",
    "ijson-pyodide; sys_platform == 'emscripten'",
]
```

## Supported runtimes

Each wheel targets a specific Python version and [PyEmscripten ABI](https://pyodide.org/en/stable/development/abi.html). The 3.6.0 release targets Python 3.14. The 3.6.0.post1 builds cover all three targets below.

| Python | Tested Pyodide version | PyEmscripten ABI | Emscripten compiler |
| --- | --- | --- | --- |
| 3.13 | 0.29.5 | `2025_0` | 4.0.9 |
| 3.14 | 314.0.8 | `2026_0` | 5.0.3 |
| 3.15 | 315.0.0a3 (preview) | `2026_5` | 6.0.5 |

To try an unreleased build, download the artifact for your Python version (for example, `wheel-3.13`) from a [successful GitHub Actions run](https://github.com/simonw/ijson-pyodide/actions/workflows/publish.yml), unzip it and serve the `.whl` file alongside your app. Pass its full URL to `micropip.install()` in place of the package name. For a wheel in the Pyodide filesystem, use a URL beginning with `emfs:/` and the full filename.

## Build and test

Use uv, CMake 3.24 or newer, Make, Node.js 24 and the Emscripten compiler for your target. On macOS or Linux, set the two variables to a matching pair from the table above. Run these commands from the repository root.

```sh
PYTHON=3.14
EMSCRIPTEN_VERSION=5.0.3
git clone --depth 1 --branch "$EMSCRIPTEN_VERSION" https://github.com/emscripten-core/emsdk.git ".emsdk/$PYTHON"
uv run --no-project --python "$PYTHON" ".emsdk/$PYTHON/emsdk.py" install "$EMSCRIPTEN_VERSION"
uv run --no-project --python "$PYTHON" ".emsdk/$PYTHON/emsdk.py" activate "$EMSCRIPTEN_VERSION"
source ".emsdk/$PYTHON/emsdk_env.sh"
```

Build the wheel in `dist/` and test it in a fresh Pyodide runtime.

```sh
uv build --wheel --python "$PYTHON"
npm ci --ignore-scripts
npm test
```

CMake verifies the SHA-256 hashes of the ijson source distribution, its pinned YAJL revision and the Pyodide build archive. Hatchling packages the upstream Python files and compiled extension with the original license notices in `LICENSE.txt`.

`npm test` installs each wheel in `dist/` with `micropip` in the matching Pyodide runtime from its build archive. It checks that ijson selects `yajl2_c` by default and runs ijson's own pytest suite inside WebAssembly. The runner excludes tests that require OS threads or subprocesses.
