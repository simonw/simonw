# datasette-agent-sandbox

[![PyPI](https://img.shields.io/pypi/v/datasette-agent-sandbox.svg)](https://pypi.org/project/datasette-agent-sandbox/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-agent-sandbox?include_prereleases&label=changelog)](https://github.com/datasette/datasette-agent-sandbox/releases)
[![Tests](https://github.com/datasette/datasette-agent-sandbox/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-agent-sandbox/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-agent-sandbox/blob/main/LICENSE)

Give [Datasette Agent](https://github.com/datasette/datasette-agent) a Linux sandbox for each conversation. Use Bash and Python to clean a copy of selected tables, return a new SQLite database, generate downloadable files or read live rows with a temporary `ds` command.

## Installation

Use Python 3.11 or later. Install this plugin in the same environment as Datasette.

```sh
datasette install datasette-agent-sandbox
```

This installs Datasette Agent and adds the sandbox tools, approval dialogs, permissions and database transfers. You'll also need a backend to run commands. The tools only appear in Agent once a backend is configured.

## Try it with Fly Sprites 2

Install [datasette-agent-sandbox-sprites](https://pypi.org/project/datasette-agent-sandbox-sprites/) to run commands on [Fly Sprites 2](https://sprites.dev/). If you're starting from scratch, this one command installs both plugins.

```sh
datasette install datasette-agent-sandbox-sprites
```

To store secrets using the `/-/secrets` web form, generate a private encryption key once. The command below refuses to overwrite an existing key.

```sh
(umask 077; set -C; datasette secrets generate-encryption-key > "$HOME/.datasette-sandbox.key")
```

Keep this key private and use the same file each time you start Datasette. You need it to decrypt stored secrets.

```sh
datasette --root --internal internal.db -s 'plugins.datasette-secrets.encryption-key.$file' "$HOME/.datasette-sandbox.key"
```

Open the one-time sign-in link. At `/-/secrets`, set `SPRITES_API_KEY` to a Sprites 2 organization token from the [Fly dashboard](https://fly.io/dashboard).

If you supply all secrets through environment variables, set `DATASETTE_SECRETS_SPRITES_API_KEY` to the token and run `datasette --root --internal internal.db`. You can skip the encryption key and web form.

[Configure a model that supports tools](https://github.com/datasette/datasette-agent#choosing-a-model) and start a conversation at `/-/agent`. The first sandbox operation that needs a Sprite can incur charges.

> Use Python to make an SVG scatter plot of the first 100 prime numbers without external dependencies. Export it so I can see it.

## Configuration

If exactly one backend is configured, Datasette selects it. For multiple providers, choose one by key in `datasette.yaml`. An unavailable selection leaves the tools disabled. Use the provider's own plugin section for credentials, images and the working directory.

```yaml
plugins:
  datasette-agent-sandbox:
    backend: sprites
    allow_inserts: false
    max_database_mb: 256
```

The optional `max_database_mb` caps each SQLite transfer at the lower of this value and the provider limit. The optional `database_directory` makes returned databases persistent. Use one Datasette server process per internal database. Keep that database on disk for conversation state, exported files and remote cleanup.

Actors need a signed-in ID and both `datasette-agent` and `datasette-agent-sandbox` permissions. Grant access only to people trusted to run arbitrary code on your backend. Files, output and data shared with a sandbox may also be visible to the model. Consider which providers you trust with your data.

## Tools

| Tool | Behavior |
|---|---|
| `sandbox_info()` | Report the provider, limits, persistence and network policies without creating a guest. |
| `sandbox_bash(command, timeout?, working_directory?)` | Run a fresh Bash shell. Default timeout 120 seconds, maximum 300. Long output includes a tail and paths to captured logs. |
| `sandbox_read_file(path, offset?, limit?)` | Read up to 6 KB of UTF-8 by line. Use the returned `next_offset` for more. |
| `sandbox_write_file(path, content)` | Write UTF-8 text and create parent directories. |
| `sandbox_edit_file(path, old_string, new_string, replace_all?)` | Replace an exact match. By default require a single occurrence. |
| `sandbox_list_directory(path?)` | List up to 500 sorted entries. |
| `sandbox_export_file(path)` | Save an actor-only download in Datasette. Supported images appear inline. |
| `send_database_to_sandbox(database, tables)` | Approve a snapshot of selected tables and receive the path in the guest. |
| `mount_sandbox_database(path, name)` | Approve an import as a new private, immutable database and get its URL. |
| `exec_with_datasette(command, read_tables)` | Approve one offline Bash command with a temporary `ds` CLI on providers supporting the bridge. |
| `request_internet_access(hosts?)` | Ask the user to approve outbound access. Available options depend on the backend. |
| `disable_internet_access()` | Revoke outbound internet access on network-capable backends. |

Files persist while the guest exists. Each shell starts in the configured working directory unless overridden. The file tools have a 16 MiB limit. The SQLite tools use separate binary transfers.

### Internet access

A new sandbox starts offline. For a backend supporting all three policies, such as Sprites, the model can request a host list, replace that list, ask for unrestricted access or disable access.

```python
request_internet_access(hosts=["example.org", "api.example.org"])
request_internet_access()
disable_internet_access()
```

Each enable request needs fresh human approval. The approval names the hosts or explicitly asks for unrestricted access. A host list contains 1 to 64 distinct DNS names. Use ASCII hostnames, including any necessary redirect destinations. URLs, ports, wildcards, IP addresses, null and empty lists are rejected. Omitting `hosts` requests unrestricted internet access only if supported. Disabling access requires no approval and creates no guest.

Approvals apply to all processes in this conversation's sandbox until replaced or disabled. Sending a database or running the `ds` bridge switches the sandbox offline first. Data may remain on disk afterwards. **A later network approval could let code send that data to the approved destinations.** Use separate conversations for scraping and private data cleaning. This plugin does not track sensitive tables or control the model provider or other Agent tools. If a policy change fails, Datasette attempts to restore offline mode and records any unconfirmed reset for retry on cleanup or the next operation.

### Clean a copy

Add `-i procurement.db` to the Datasette startup command above to open an on-disk source.

> Send the payments and suppliers tables from procurement to the sandbox. Normalize supplier names using Python and keep their original spelling in another column. Create a SQLite file with the results, mount it as procurement_clean and show me the cleaned payments.

Sending requires `view-database` and `send-database-to-sandbox` on the source and `view-table` for every selected table. Specify a nonempty list of ordinary tables. The snapshot includes their indexes. Related tables must be named explicitly. Internal databases are excluded.

Mounting requires `mount-sandbox-database`, an absolute guest path and an unused database name. The host validates the snapshot, schema and integrity. Use ordinary tables and column indexes. Views, triggers, virtual tables, generated columns, CHECK constraints, nonliteral defaults, partial indexes and expression indexes are rejected. Mounts and live access are unavailable with `--crossdb`.

Mounted copies last until shutdown by default. Set `database_directory` to a private location outside publicly served paths to keep them. On startup the plugin validates saved files and manifests in its `.datasette-agent-sandbox/` subdirectory before reattaching them. Mounted databases survive guest deletion.

### Live rows

For one command the actor approves specific tables using entries like `{"database": "demo", "table": "items"}` in `read_tables`. The host checks `use-sandbox-api` for each database and `view-table` for each table. The temporary CLI sends requests through a bidirectional process stream. It requires no Datasette token in the guest or public callback URL.

```sh
ds tables
ds schema demo items
ds rows demo items --filter category books --all --nl
```

By default, live access is read-only. An administrator can set `allow_inserts: true` to expose a separate `insert_tables` argument, which requires `insert-row` permission and an existing writable table. Supply both table lists when enabled, using `[]` for unused access. With matching grants the following command copies rows.

```sh
ds rows demo items --all --nl | ds insert demo dest
```

Other code in the same sandbox may access the approved tables for the duration of that command. Limits include 20 table grants, 2,000 requests, 100,000 rows read, 10,000 rows inserted, 1 MiB per message and 64 MiB of replies. Successful insert batches commit immediately. After an interruption check the destination before retrying.

Database transfers, live access and network grants always require human approval. Automatic approval is disabled for these operations.

## Lifecycle

Visit `/-/agent-sandboxes` to review and delete your guests. A sandbox expires after seven days without conversation activity. While Datasette runs, cleanup checks for expired sandboxes and deleted conversations every minute. Use a new conversation if a guest expires or disappears. Only explicitly exported or mounted files are saved in Datasette. Clean up persistent guests before changing backends or retiring a deployment.

## Implement a backend

Return a list of provider instances from the `register_agent_sandbox_backends(datasette)` hook. A synchronous or asynchronous hook can return an empty list while configuration is missing. Construct providers without provisioning guests. The selected backend is cached per Datasette instance.

```python
from datasette import hookimpl
from .provider import MyBackend


@hookimpl
def register_agent_sandbox_backends(datasette):
    return [MyBackend(datasette)]
```

See [base.py](https://github.com/datasette/datasette-agent-sandbox/blob/main/datasette_agent_sandbox/base.py) for the protocols. A backend declares `key`, `persistent`, `max_database_mb`, `network_policies` and `supports_bridge`. It creates offline guests, checks the original identity before reuse and deletion, and handles shutdown. A guest provides Linux, Bash, Python 3 with SQLite, literal argument execution and verified binary uploads and downloads. Raise `SandboxGone` for a missing guest and `SandboxError` for other user-visible failures.

Every backend must support `offline`. Add `hosts` or `unrestricted` to the policy set independently. Implement `set_network_policy` with verification, and check the actual provider state in `network_matches`. For a hosts-only backend the tool requires a list. An offline-only backend receives neither networking tool. Backends offering the bridge must run a bidirectional helper concurrently with a separate command.

To exercise a real provider, use `await datasette_agent_sandbox.testing.check_backend(backend)` with a fresh disposable instance. This creates a real guest, exercises files, a SQLite round trip and optional live reads using synthetic data, then requests guest deletion and shuts down the backend. It can incur charges.

## Development

Run the provider-independent tests with [uv](https://docs.astral.sh/uv/). These tests do not need a backend or an API key.

```sh
git clone https://github.com/datasette/datasette-agent-sandbox.git
cd datasette-agent-sandbox
uv run python -m pytest
```
