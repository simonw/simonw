# datasette-agent-sandbox-sprites

[![PyPI](https://img.shields.io/pypi/v/datasette-agent-sandbox-sprites.svg)](https://pypi.org/project/datasette-agent-sandbox-sprites/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-agent-sandbox-sprites?include_prereleases&label=changelog)](https://github.com/datasette/datasette-agent-sandbox-sprites/releases)
[![Tests](https://github.com/datasette/datasette-agent-sandbox-sprites/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-agent-sandbox-sprites/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-agent-sandbox-sprites/blob/main/LICENSE)

Run Bash and Python in a [Fly Sprite](https://sprites.dev/) from [Datasette Agent](https://github.com/datasette/datasette-agent). Each conversation gets its own Sprite. You can clean a copy of selected tables, query live rows, bring back a SQLite database or download files.

## Installation

Use Python 3.11 or later. Install this plugin in the same environment as Datasette.

```sh
datasette install datasette-agent-sandbox-sprites
```

This also installs [datasette-agent-sandbox](https://pypi.org/project/datasette-agent-sandbox/), which provides the [12 sandbox tools](https://github.com/datasette/datasette-agent-sandbox#tools), approval dialogs and Datasette integration. This plugin implements the backend using the Sprites 2 API. If you're switching from `datasette-agent-sprites`, use a separate environment to avoid duplicate tools.

## Configure Sprites 2

To store secrets using the `/-/secrets` web form, generate a private encryption key once. The command below refuses to overwrite an existing key.

```sh
(umask 077; set -C; datasette secrets generate-encryption-key > "$HOME/.datasette-sandbox.key")
```

Keep this key private and use the same file each time you start Datasette. You need it to decrypt stored secrets.

```sh
datasette --root --internal internal.db -s 'plugins.datasette-secrets.encryption-key.$file' "$HOME/.datasette-sandbox.key"
```

Follow the one-time root link. At `/-/secrets`, set `SPRITES_API_KEY` to a raw Sprites 2 organization token from the [Fly dashboard](https://fly.io/dashboard).

If you supply all secrets through environment variables, set `DATASETTE_SECRETS_SPRITES_API_KEY` to the token and run `datasette --root --internal internal.db`. You can skip the encryption key and web form.

The token needs permission to create, inspect and delete Sprites, manage network policies, transfer files and execute commands including WebSocket exec. The tools appear once the token is configured.

[Configure a model that supports tools](https://github.com/datasette/datasette-agent#choosing-a-model) and try this prompt at `/-/agent`.

> Ask for internet access to example.org only. Fetch its home page, save it in the sandbox, turn internet access off and extract the page title using Python.

The first operation that needs a guest creates a Sprite and can incur charges. `sandbox_info()` alone creates nothing. Inspect and delete your Sprites at `/-/agent-sandboxes`.

## Internet controls

Every Sprite starts its conversation offline. Only the user can approve an increase in access. The tools work as follows.

| Tool call | Effect |
|---|---|
| `request_internet_access(hosts=["example.org", "api.example.org"])` | Request access to the two exact hostnames. Replace the previous rules with one allow rule per approved host. |
| `request_internet_access()` | Request unrestricted internet access. Approval removes the Sprite's network rules. |
| `disable_internet_access()` | Restore deny-all immediately without a prompt. |
| `sandbox_info()` | Show the current policy and available capabilities. |

The [versioned Sprites API](https://api.sprites.dev/openapi.json?version=beta-2026-12-01) uses default-deny when rules are present. The backend verifies policy changes by reading the rules back from Fly. Use exact ASCII DNS hostnames, including redirect destinations. Lists must be nonempty. Omit `hosts` only to request unrestricted access. Switching to or from unrestricted access can restart the Sprite and interrupt running processes.

The policy applies to all processes in that Sprite. The database upload and live `ds` tools return it to offline mode before sharing data. Re-enabling access later could expose data already on the guest. Use separate conversations for web scraping and private data cleaning.

## Optional configuration

The base plugin automatically selects this backend if it is the only one configured. Here is an example `datasette.yaml` for deployments with multiple plugins.

```yaml
plugins:
  datasette-agent-sandbox:
    backend: sprites
    max_database_mb: 256
    allow_inserts: false
  datasette-agent-sandbox-sprites:
    cwd: /tmp
```

The default working directory is `/tmp`. The provider supports SQLite snapshots of up to 1 GiB. The base plugin can lower that limit. `exec_with_datasette` can run for up to 300 seconds. To allow approved inserts into existing writable tables, set `allow_inserts: true` in the base plugin.

Use the default image or supply `image_url` in the Sprites plugin section. To provision from a checkpoint, use `template: {sprite: seed-name, checkpoint: checkpoint-id}` instead. Use a trusted image or checkpoint with Bash, Python 3, SQLite and GNU coreutils. Forks inherit the source network policy. Start with an offline template without public services. The plugin applies and checks the offline policy before exposing the guest to Agent tools.

Keep the internal database persistent. Each conversation has a separate Sprite and Datasette checks its original ID before reuse and deletion. A Sprite can outlive the server and incur charges while Datasette is stopped. While the server runs, idle Sprites expire after seven days. Delete unneeded Sprites before changing organizations or retiring a deployment.

## Development

Run the tests with [uv](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/datasette/datasette-agent-sandbox-sprites.git
cd datasette-agent-sandbox-sprites
uv run python -m pytest
```

The normal suite uses simulated HTTP and WebSocket responses. It makes no paid Fly calls. To run the shared backend checks with a **real, billable Sprite**, set the organization token in the environment and explicitly opt in.

```sh
SANDBOX_TEST_SPRITES=1 uv run python -m pytest tests/test_live.py
```

The integration test uses synthetic data and requests deletion on exit. Verify cleanup in the Fly dashboard if the test is interrupted.
