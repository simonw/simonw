# datasette-auth-atproto

[![PyPI](https://img.shields.io/pypi/v/datasette-auth-atproto.svg)](https://pypi.org/project/datasette-auth-atproto/)
[![Changelog](https://img.shields.io/github/v/release/datasette/datasette-auth-atproto?include_prereleases&label=changelog)](https://github.com/datasette/datasette-auth-atproto/releases)
[![Tests](https://github.com/datasette/datasette-auth-atproto/actions/workflows/test.yml/badge.svg)](https://github.com/datasette/datasette-auth-atproto/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/datasette/datasette-auth-atproto/blob/main/LICENSE)

Sign in to Datasette with Bluesky and the Atmosphere ecosystem

## Installation

This plugin works with Datasette 0.65.x and Datasette 1.0a48 or later. Install it in the same environment as Datasette.
```bash
datasette install datasette-auth-atproto
```
## Usage

Once installed, a **Sign in with Bluesky** option appears in the Datasette menu, linking to `/-/atproto`.

Users enter their handle, such as `alice.bsky.social`, or a DID. They are then sent to their own account's authorization server to approve the sign in. This works with Bluesky and any other [AT Protocol](https://atproto.com/) PDS, including self-hosted ones.

After signing in from the menu, users are returned to the page they were on. The menu link carries a signed `next` value for this, so a plain `?next=` added to a sign in URL is ignored and users go to the Datasette homepage instead.

After signing in, the user gets a Datasette [actor](https://docs.datasette.io/en/stable/authentication.html#actors) like this:

```json
{
  "id": "did:plc:ewvi7nxzyoun6zhxrhs64oiz",
  "did": "did:plc:ewvi7nxzyoun6zhxrhs64oiz",
  "handle": "alice.bsky.social",
  "display": "alice.bsky.social"
}
```
The `id` is the account's permanent DID. Handles can change, so use the DID when writing [permission rules](https://docs.datasette.io/en/stable/authentication.html#access-permissions-in-metadata).

To restrict access to your account, sign in to Datasette and open `/-/actor.json`. Copy the value of `actor.id` and replace `<your-account-DID>` below before enabling this rule.

```yaml
allow:
  id: "<your-account-DID>"
```
`handle` is only set if the handle was verified bidirectionally at sign in. Otherwise it is `null` and `display` falls back to the DID.

The plugin only requests the `atproto` scope, so it is used purely for authentication. Access tokens are discarded once the account has been verified.

### Running in production

The plugin acts as an [AT Protocol OAuth](https://atproto.com/specs/oauth) public client. Its client metadata document, whose URL is also its `client_id`, is served at:

    https://your-datasette.example.com/oauth-client-metadata.json

If Datasette uses a [base_url](https://docs.datasette.io/en/stable/settings.html#base-url) prefix the document is served at `/<base_url>/-/atproto/client-metadata.json` instead, and that URL is the `client_id`. `/-/atproto/client-metadata.json` also works at the domain root, returning the same document.

Authorization servers fetch this URL, so Datasette must be reachable over **HTTPS** on the default port 443. AT Protocol authorization servers reject client URLs that include a port, so a site served at something like `https://example.com:8443/` cannot be used, and sign in shows an error explaining this. Sign in also shows an error if Datasette sees a plain `http://` URL for any host other than `localhost` or `127.0.0.1`. If Datasette runs behind a proxy that terminates TLS, use the [force_https_urls](https://docs.datasette.io/en/stable/settings.html#force-https-urls) setting so the generated URLs start with `https://`:

```bash
datasette --setting force_https_urls 1
```
A reverse proxy must forward the public `Host` header (for nginx, `proxy_set_header Host $host;`). If Datasette sees requests for `127.0.0.1` or `localhost` that came through a proxy, or that use `force_https_urls`, sign in shows an error rather than falling back to local development mode.

### The authorization screen

Bluesky's authorization server shows an untrusted client by its `client_id`. With the `/oauth-client-metadata.json` URL at the domain root it shows just the host name, such as `your-datasette.example.com`; with a `base_url` prefix it shows the full URL. The `client_name`, which comes from the instance `title` in metadata (falling back to "Datasette"), and the `logo_uri` are only shown by authorization servers that trust the client.

You can link to your terms of service and privacy policy, and provide a logo, with these optional plugin settings:

```yaml
plugins:
  datasette-auth-atproto:
    tos_uri: https://your-datasette.example.com/terms
    policy_uri: https://your-datasette.example.com/privacy
    logo_uri: https://your-datasette.example.com/logo.png
```
These go in `datasette.yaml` on Datasette 1.0, or `metadata.yaml` on Datasette 0.65. When `tos_uri` and `policy_uri` are set, Bluesky turns the words "terms of service" and "privacy policy" on the authorization screen into links. Each value must be an `https://` URL; any other value is left out of the client metadata.

### Local development

When Datasette is accessed over `http://` on `localhost` or `127.0.0.1`, the plugin uses the special AT Protocol [localhost client](https://atproto.com/specs/oauth#localhost-client-development). This needs no public URL:

```bash
datasette data.db -p 8001
# Then visit http://127.0.0.1:8001/-/atproto
```
Requests to `http://localhost:8001/-/atproto` are redirected to `127.0.0.1`, because loopback redirect URIs must use an IP address.

Requests that carry reverse proxy headers such as `X-Forwarded-For` or `Forwarded` never use local development mode.

### How it works

1. The handle is resolved to a DID through DNS `_atproto` TXT records or `https://<handle>/.well-known/atproto-did`. The DID document is fetched from `plc.directory` or `did:web`, and must list the handle.
2. The authorization server is discovered from the account's PDS, and its metadata is validated.
3. A pushed authorization request (PAR) is sent with PKCE and a DPoP proof. The PKCE verifier, the per-login DPoP key and other flow state are kept in a signed, HTTP-only `ds_atproto_<state prefix>` cookie that lasts 10 minutes. Each sign in attempt gets its own cookie, so signing in from two tabs at once works.
4. The callback checks `state` and `iss`, then exchanges the code using DPoP. It confirms that the returned `sub` is the expected DID and that this DID's PDS really is served by the same authorization server.

Handles, DID documents and server metadata are controlled by whoever runs the account, so every outbound request the plugin makes must use `https://`, may only connect to public IP addresses (including after following a redirect), and has its response size and duration capped. Proxy environment variables such as `HTTPS_PROXY` are not used for these requests.

## Development

To set up this plugin locally, first checkout the code. You can confirm it is available like this:
```bash
cd datasette-auth-atproto
# Confirm the plugin is visible
uv run datasette plugins
```
To run the tests:
```bash
uv run pytest
```
