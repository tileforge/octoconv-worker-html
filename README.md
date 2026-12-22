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

[Quick start](#quick-start) · [Formats](#formats-and-options) · [Worker setup](docs/worker.md) · [Manifest](schema/manifest-html-convert.json)

## Formats and options

| Option | Accepted values | Default |
|---|---|---|
| `page_size` | `a4`, `a3`, `a5`, `letter`, `legal` | `a4` |
| `margin_mm` | Integer from 0 to 50 | Browser default |
| `landscape` | Boolean | `false` |
| `print_background` | Boolean | `false` |

An explicit margin of `0` sets all margins to zero. Omit the field to keep
the default. Supply a standalone HTML document with its styles inline.

## Quick start

In an [OctoConv Standalone](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md) checkout, add `html` to
`COMPOSE_PROFILES` in `deploy/standalone/.env`. Keep any existing profiles.
Run `docker compose up -d --build` from `deploy/standalone`. The stack configures
the worker certificate and manifest. Use a Linux host or VM with Landlock.

Save this as `invoice.html` before submitting the job.

```html
<!doctype html>
<meta charset="utf-8">
<style>h1 { background: #c3f2ea; padding: 1rem }</style>
<h1>Invoice</h1>
<p>Amount due €42.00</p>
```

From the input directory, submit the job with Bash and curl. Use a client
key from [Standalone](https://github.com/tileforge/octoconv/blob/main/deploy/standalone/README.md#client-access).

```bash
API=http://127.0.0.1:8090
read -rs -p 'OctoConv API key ' OCTOCONV_API_KEY
printf 'Authorization: ApiKey %s\n' "$OCTOCONV_API_KEY" |
  curl -q --noproxy 127.0.0.1 -fsS "$API/v1/jobs" -H @- \
  -F operation=convert -F target=pdf \
  -F 'opts={"page_size":"a4","margin_mm":12,"print_background":true}' \
  -F file=@invoice.html
```

Use the returned `job_id` to [check the job](https://github.com/tileforge/octoconv/blob/main/docs/API.md) with the same key.

**Expected result** — An A4 PDF with 12 mm margins. Once the job is `done`, follow the signed
download link using your installation's trusted CA.

## Run a worker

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
