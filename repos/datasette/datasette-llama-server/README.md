# datasette-llama-server

[![PyPI](https://img.shields.io/pypi/v/datasette-llama-server.svg)](https://pypi.org/project/datasette-llama-server/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-llama-server?include_prereleases&label=changelog)](https://github.com/datasette/datasette-llama-server/releases)
[![Tests](https://github.com/datasette/datasette-llama-server/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-llama-server/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-llama-server/blob/main/LICENSE)

Run local models with llama.cpp's `llama-server` inside Datasette, so that [Datasette Agent](https://github.com/datasette/datasette-agent) can use them.

The plugin runs `llama-server` as a subprocess in [router mode](https://github.com/ggml-org/llama.cpp/tree/master/tools/server#using-multiple-models), where one server can download, load and unload many models. It adds a page at `/-/llama-server` where an operator can install GGUF models from Hugging Face, see the models already downloaded, and choose which ones are enabled: offered to Datasette Agent and anything else that uses [LLM](https://llm.datasette.io/).

## Installation

Install this plugin in the same environment as Datasette:
```bash
datasette install datasette-llama-server
```
The plugin runs on macOS and Linux. Windows is not supported.

### Getting llama-server

This plugin does not include llama-server itself. On a Mac with Apple Silicon the easiest way to get it is the [datasette-llama-server-mac](https://github.com/datasette/datasette-llama-server-mac) companion package, which bundles the binary:
```bash
datasette install datasette-llama-server-mac
```
You can also install llama.cpp yourself, for example with Homebrew:
```bash
brew install llama.cpp
```
Other ways to install llama.cpp are described in [its documentation](https://github.com/ggml-org/llama.cpp#quick-start). New models often need a recent llama.cpp: if a model fails to load, the page and the prompt error say why, and an older build is the usual cause.

The plugin looks for the binary in this order:

1. The `path` option in the plugin configuration, if set.
2. The `datasette-llama-server-mac` companion package, if it is installed.
3. `llama-server` on your `PATH`.

If none of those finds it, the management page says so and explains how to fix it.

## Configuration

All options are optional. Set them in `datasette.yaml`:

```yaml
plugins:
  datasette-llama-server:
    path: /opt/homebrew/bin/llama-server
    port: 8091
    args: ["--models-max", "1"]
    autostart: false
    sleep_idle_seconds: 900
    stop_idle_seconds: 1800
```

- `path`: the `llama-server` binary to run. When set, the plugin uses exactly this file and reports an error if it is missing, rather than falling back to other locations.
- `port`: a fixed port for llama-server to listen on. By default the plugin picks a free port each time it starts the server.
- `args`: extra command-line arguments for llama-server, as a list. The default is `["--models-max", "2"]`, which keeps at most two models in memory at a time and unloads the least recently used one when a third is needed. Setting `args` replaces that default.
- `autostart`: `true` to start llama-server as soon as Datasette starts. The default is `false`: llama-server starts the first time a prompt is sent to one of its models, or when someone opens the management page. People who only browse data never pay for the extra process.
- `sleep_idle_seconds`: a model that has not been used for this many seconds is unloaded from memory (llama-server's `--sleep-idle-seconds`) and loads again on the next prompt. The default is `900` (15 minutes). `0` or `null` keeps models loaded. If your `args` already set `--sleep-idle-seconds`, that value is used instead.
- `stop_idle_seconds`: stop llama-server altogether once it has been idle for this many seconds: no prompt running, nothing downloading or loading, and the management page not open. The next prompt starts it again. The default is `1800` (30 minutes). `0` or `null` keeps it running.
- `base_url`: use a llama-server that is already running somewhere else instead of launching one, for example `http://127.0.0.1:8080`. In this mode the plugin never starts or stops a process; it connects to that server. `path`, `port`, `args` and `autostart` are ignored.
- `api_key`: the API key for the server at `base_url`, if it was started with `--api-key`. Use Datasette's secret handling (`api_key: {"$env": "LLAMA_API_KEY"}`) rather than putting the key in the file.

If the server at `base_url` was started with a single model instead of in router mode, the page cannot install, load, unload or delete models. It still lists the model and lets you enable it in Datasette.

### Keeping the enabled models across restarts

The list of enabled models is stored in Datasette's [internal database](https://docs.datasette.io/en/latest/internals.html#the-internal-database). By default that database lives in memory, so the list is lost when Datasette restarts. Pass `--internal` to keep it on disk:
```bash
datasette serve data.db --internal internal.db
```

## Permissions

Everything this plugin does requires the `manage-llama-server` permission, which is denied by default. The root user has it, so you can try the plugin with:
```bash
datasette data.db --root
```
and open the link it prints.

To grant it to other actors, add a `permissions` block to `datasette.yaml`:
```yaml
permissions:
  manage-llama-server:
    id: alice
```

Actors with the permission see a "Local model server" link in Datasette's menu. Everyone else gets a 403 from the page and from its JSON API.

Using a model that has been enabled does not need this permission: that is controlled by datasette-llm's settings and by the permissions of the plugin using the model, such as Datasette Agent.

## Using the management page

Open `/-/llama-server`. The page needs a running server to list and install models, so if llama-server is stopped it starts it once when the page loads. If it fails to start, the page shows the error and the server log, with a button to try again.

The page shows:

- **Server**: the state of llama-server, its build, where the binary was found, any error, and a collapsible log. A button restarts it.
- **Free disk space** on the volume that holds the Hugging Face cache. llama-server stores models in the standard Hugging Face hub cache, the same place as other Hugging Face tools: `HF_HUB_CACHE` if set, otherwise `HF_HOME/hub`, otherwise `~/.cache/huggingface/hub`.
- **Installed models**: every model llama-server can see in that cache, with its status, download progress, size on disk, context length and whether it accepts images. From here you can load and unload models, pause and resume downloads, delete models, and enable or disable each one in Datasette with its "Enabled in Datasette" switch. Deleting a model removes its files from the shared Hugging Face cache, so other tools using that cache lose it too.
- **Install from Hugging Face**: search Hugging Face for GGUF models, pick a quantization, and install it. Search runs in your browser against Hugging Face's public API. Results are limited to models whose chat template supports tool calls, because Datasette Agent needs tool calling. The page warns you before you start a download that is larger than the free disk space. Gated models need an `HF_TOKEN` environment variable set where Datasette runs. You can also type a model name directly as `user/repo` or `user/repo:QUANT`; without a quantization llama-server picks `Q4_K_M`, or the first file if there is no `Q4_K_M`.

## Monitoring

The management page has a live dashboard for a running server: generation speed in tokens per second over the last five minutes, how many requests are running and waiting, GPU load (on macOS), the memory used by each loaded model, and for each model its context use, prompt count and average speed. A button asks the plugin to stop llama-server as soon as nothing is running or downloading. The readings are only collected while the page is open: sampling starts when the page asks for it and stops about 20 seconds after the page is closed. Collecting them never loads or wakes a model. The plugin starts llama-server with `--metrics` so these readings are available.

## Using the models with Datasette Agent

Enabled models are registered with [LLM](https://llm.datasette.io/) with ids starting `llama-server/`, for example `llama-server/unsloth/Qwen3.5-4B-GGUF:Q4_K_M`. [datasette-llm](https://github.com/datasette/datasette-llm) offers them to Datasette Agent and to every other plugin that uses it.

The first prompt after Datasette starts takes longer, because llama-server and then the model have to load. A 4B model takes around half a minute the first time. With the default `--models-max 2`, two models can stay loaded; using a third unloads the least recently used one.

## Security

- llama-server listens only on `127.0.0.1`, on a port nobody else is told about.
- Each time the plugin starts it, llama-server gets a new random API key, passed through the `LLAMA_API_KEY` environment variable so it never appears in the process list. Every request other than the health check needs that key.
- llama-server's own web UI is disabled (`--no-ui`).
- The plugin stops llama-server, and the model processes it started, when Datasette shuts down. It never stops llama-server processes it did not start.
- If Datasette is killed without a chance to shut down (for example with `kill -9`), a small watchdog process notices that Datasette has gone and stops llama-server and its model processes. The watchdog detects this through a pipe that only Datasette holds open, so if some other process forked from Datasette is still running and holding that pipe, llama-server keeps running until that process exits too.
- The `manage-llama-server` permission lets someone download files of many gigabytes from Hugging Face onto the server's disk and run them. Grant it only to people you would trust with that.
- The management page's API accepts only JSON POST requests and relies on Datasette's cross-site request protection.

## Development

To set up this plugin locally, first check out the code. You can confirm it is available like this:
```bash
cd datasette-llama-server
# Confirm the plugin is visible
uv run datasette plugins
```
To run the tests:
```bash
uv run pytest
```
The tests never start a real llama-server or download a model. They use a fake `llama-server` executable (`tests/fake_llama_server_script.py`) that imitates the router API and is controlled through a JSON state file; see the `fake_llama_server` fixture in `tests/conftest.py`.

To try the page without a real server, point `path` at a copy of that fake. To try it for real, install llama.cpp and run:
```bash
uv run datasette data.db --root --internal internal.db
```
The page's JavaScript is a single file with no build step, `datasette_llama_server/static/llama-server.js`. Datasette fixes static asset URLs when it starts, so restart it after changing the file.
