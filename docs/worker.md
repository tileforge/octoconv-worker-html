# Run the HTML worker

[Overview](../README.md) · [Standalone](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md) · [Remote enrollment](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/REMOTE.md)

## Installation

In an [OctoConv Standalone](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md) checkout, add `html` to
`COMPOSE_PROFILES` in `deploy/standalone/.env`. Keep any existing profiles.
Run `docker compose up -d --build` from `deploy/standalone`. The stack configures
the worker certificate and manifest. Use a Linux host or VM with Landlock.

For a remote instance, select `html` in `REMOTE_WORKERS` and use
`octoconv worker token create --type html` on the issuer. Follow the linked
enrollment guide for fingerprint verification, key renewal and revocation.

The [Standalone Compose file](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/compose.yaml) contains the HTML image build.
The [manifest](../schema/manifest-html-convert.json) declares `octoconv.convert.html`
version 1. Core must approve it before the worker can receive jobs.

## Runtime requirements

> [!WARNING]
> Give each worker a private, writable `/tmp`, for example in a dedicated
> container. The sandbox check at startup and each conversion clear entries
> outside the active job directory. Sharing `/tmp` can delete unrelated files
> before the first job arrives. Never mount the host's `/tmp` into the worker.

Keep the certificate, key, CA and manifest outside `/tmp`, including their
resolved symlink targets. Setting `TMPDIR` alone cannot isolate Chromium's
use of `/tmp`.

`chromium-headless-shell` must be on `PATH`. Render also needs `pdftoppm` on
`PATH`. The process applies the measured Landlock ruleset and refuses to start
when Landlock is unavailable. `HTML_SANDBOX_DISABLED=true` is the only switch that
runs the engine without that ruleset. Startup renders inside the job directory and
then points the engine at a file outside every grant. A PDF of that file must omit
the planted marker. Chromium 156 exits with `net::ERR_ACCESS_DENIED` and writes no
PDF. A missing binary or a helper that fails to start the engine cannot prove
isolation.

## Preview support

The separate [render manifest](../schema/manifest-html-render.json) describes
`octoconv.render.html` for HTML to PNG.
Chromium prints the page and `pdftoppm` rasterizes it.
The Standalone `html` profile provisions conversion only. Check Core support
before registering a renderer. The protocol renderer uses a 1280-pixel square.
Direct converter tests can set `size` from 256 to 2048.

## Manual configuration

Use direct file access (`WORKER_FILE_ACCESS=direct` on Core). Provide
signed HTTPS links that work without redirects. File downloads and uploads
carry no session or attempt token, so a gateway that requires those tokens
cannot serve this worker.

The worker needs a writable job directory under `TMPDIR` or, by default,
`/tmp`. Keep `/tmp` private even when you set `TMPDIR`.

Only sandboxed startup requires the worker account to create a test
directory in `/var/tmp`. This check runs before the connection to Core.

Run these commands only in the isolated worker environment described above,
with its own `/tmp`. Build from this repository with Go 1.27.3 or later.
Use one approved worker UUID and one matching manifest per process.
Mount credentials read-only. The certificate's worker UUID must match
the approved identity, and the manifest must match the approved bytes.

```bash
go build -o ./bin/html-worker ./cmd/html-worker
export HTML_PROTOCOL_CORE_URL='https://workers.example.org:8443'
export HTML_PROTOCOL_CLIENT_CERT=/identity/public.crt
export HTML_PROTOCOL_CLIENT_KEY=/identity/private.key
export HTML_PROTOCOL_CLIENT_CA=/identity/ca.crt
export HTML_PROTOCOL_WORKER_ID="$(cat /identity/worker.id)"
export HTML_PROTOCOL_MANIFEST_PATH=schema/manifest-html-convert.json
./bin/html-worker
```

Replace the example Core hostname with your installation's DNS name.
Leave `HTML_WORKER_CONCURRENCY` unset or set it to `1`.
The worker refuses to start with `DATABASE_URL` or `REDIS_ADDR` set.
It pulls one job at a time over [Worker Protocol v2](https://github.com/tileforge/octoconv/blob/main/docs/WORKER-PROTOCOL.md).
The route prefix remains `/worker/v1/`.

## Automatic previews

With a compatible Core, include a multipart field named `preview` when
submitting a conversion. For example, `{"enabled":true,"sizes":[128,512,1280],"format":"webp"}`
requests three square stills from the original input. The feature is off
by default. The conversion worker uses its local renderer and the same
job directory. No separate render profile is required for these files.
Read `outputs` by role. Missing previews do not replace the primary result.

Automatic previews look for content on at most the first eight pages.
Explicit render requests keep their existing page selection.
