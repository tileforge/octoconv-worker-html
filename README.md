# 🐙 OctoConv HTML Worker

Print an HTML file to PDF using headless Chromium. Control paper size, margins,
orientation and background printing for each job.

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/readme/hero-mobile.svg">
    <img src="assets/readme/hero.svg" width="100%"
         alt="An HTML invoice becomes a printable PDF.">
  </picture>
</p>

[Quick start](#quick-start) · [Formats](#formats-and-options) · [PNG previews](#png-previews) ·
[Worker setup](docs/worker.md) · [Manifest](schema/manifest-html-convert.json)

## Quick start

**Run the worker** on a Linux host or VM with Landlock.
From the root of a fresh [OctoConv Standalone](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md) checkout, run

```sh
./octoconv install --profiles html
```

**Existing installation.** Changing profiles can restart Core. During a
maintenance window, stop new submissions, [pause active roles](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md#pause-for-maintenance)
and wait for running jobs to finish. Add `html` to `COMPOSE_PROFILES`
in `deploy/standalone/.env`, keeping the profiles already enabled.
From `deploy/standalone`, run `(unset COMPOSE_PROFILES && docker compose up -d --build)`
so the shell does not override the saved list. Check worker sessions
and resume only the roles you paused.

**Print an invoice.** Save this as `invoice.html`.

```html
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<style>h1 { background: #c3f2ea; padding: 1rem }</style>
</head>
<body>
<h1>Invoice</h1>
<p>Amount due €42.00</p>
</body>
</html>
```

From the input directory, use Bash, curl and a
[client key](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md#client-access).

```bash
# Use curl 7.76 or later for --fail-with-body.
# Use a trusted host. Before entering a key, check that Core owns the
# loopback port with docker compose ps core in deploy/standalone.
# Set API_PORT to the published port if it differs from 8090.
API="http://127.0.0.1:${API_PORT:-8090}"
read -rs -p 'OctoConv API key ' OCTOCONV_API_KEY
printf 'Authorization: ApiKey %s\n' "$OCTOCONV_API_KEY" |
  curl -q --noproxy 127.0.0.1 -sS --fail-with-body "$API/v1/jobs" -H @- \
  -F operation=convert -F target=pdf \
  -F 'opts={"page_size":"a4","margin_mm":12,"print_background":true}' \
  -F file=@invoice.html
```

Enter the `job_id` from the response to [check the job](https://github.com/tileforge/octoconv/blob/main/docs/API.md).

```bash
read -r -p 'Job ID ' JOB_ID
printf 'Authorization: ApiKey %s\n' "$OCTOCONV_API_KEY" |
  curl -q --noproxy 127.0.0.1 -sS --fail-with-body "$API/v1/jobs/$JOB_ID" -H @-
```

Repeat the status request while the job is `queued` or `active`. If it
fails, check `error_code`. When the status is `done`, open `download_url`
to get an A4 PDF with 12 mm margins, a shaded invoice heading and €42.00 due.
Verify signed downloads with the [installation CA](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md#client-access). Send the API key only to Core.

## Formats and options

Send one HTML file with `operation=convert` and `target=pdf`. Chromium
renders offline with scripts disabled. Embed styles and images in the file.

| Option | Accepted values | Default |
|---|---|---|
| `page_size` | `a4`, `a3`, `a5`, `letter`, `legal` | `a4` |
| `margin_mm` | Integer from 0 to 50 | Browser default |
| `landscape` | Boolean | `false` |
| `print_background` | Boolean | `false` |

An explicit margin of `0` sets all margins to zero. Omit the field to keep
the default.

## PNG previews

Enable [`html-render`](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md#enable-png-previews)
for a 1280 × 1280 PNG. Check `operations.render.html` in `GET /v1/formats`.
Send the same HTML file with `operation=render` and `target=png`, omitting
`opts`. The [render manifest](schema/manifest-html-render.json) uses a
separate worker. Chromium prints the page and `pdftoppm` rasterizes it.

## Run a worker

> [!WARNING]
> Give this worker a private, writable `/tmp`. Its startup check and job
> cleanup can delete unrelated files in a shared temporary directory.
> Keep credentials and the manifest outside `/tmp`.

[Setup and runtime limits](docs/worker.md) cover local builds, manual mTLS
configuration and the engine dependencies. For a worker on another machine,
follow [remote enrollment](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/REMOTE.md) with role `html`.

## Optional resource metrics

Set `OCTOCONV_WORKER_METRICS=1` inside a dedicated container with a private
cgroup v2 namespace to report CPU usage, memory and process uptime to Core.
100% CPU represents one logical CPU. Set `OCTOCONV_WORKER_VERSION` to an
optional build identifier. Unsupported counters are omitted. By default
the worker sends the original protocol v2 heartbeat.

## Development

From the repository root with [mise](https://mise.jdx.dev/), run

```sh
mise install
mise run build
mise run lint
mise run test
```

The worker binary goes into `bin/`. The tasks use Go's existing build,
vet and test commands.

Without mise, use Go 1.27.3 or later.

```bash
go build ./...
go vet ./...
go test ./...
```

## License

This repository does not specify a project license.
