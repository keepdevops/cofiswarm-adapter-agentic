# cofiswarm-adapter-agentic

Go HTTP adapter that exposes an OpenAI-style `/v1/chat/completions` boundary for Cofiswarm’s agentic upstream; request validation works, forwarding to dispatch is still a stub.

## What it does

`cofiswarm-adapter-agentic` is a small Go process that:

- Loads a YAML config (listen address, adapter id, upstream type, and intended dispatch/slot-manager URLs).
- Serves HTTP with timeouts (`ReadHeaderTimeout` 5s, `ReadTimeout`/`WriteTimeout` 30s, `IdleTimeout` 120s).
- Exposes:
  - `GET /healthz` → plain `ok`
  - `GET /v1/info` → curated public JSON (`adapter`, `listen`, `upstream_type` only; no internal URLs)
  - `POST /v1/chat/completions` → validates an OpenAI-style chat payload (`model`, non-empty `messages` with roles `system`/`user`/`assistant`/`tool` and non-empty `content`), then returns a **stub** JSON response (`"stub": true`) instead of calling dispatch
- Optionally announces presence on the Cofiswarm observer bus (default off):
  - `COFISWARM_NATS_URL` → NATS service-component presence plus `.adapter.agentic.{info,health}` handlers
  - `COFISWARM_BRIDGE_URL` → broker-free carrier presence for the observer live roster
- Shuts down on `SIGINT`/`SIGTERM`: presence goodbye first, then a 5s HTTP drain

## Part of Cofiswarm

This repository is a self-supporting Go module in the larger Cofiswarm application (agentic / Type-3 adapter role). It depends on [`cofiswarm-observer-sdk`](https://github.com/keepdevops/cofiswarm-observer-sdk) for optional bus presence.

**Part of Cofiswarm:** [https://keepdevops.github.io/cofiswarm-desktop/](https://keepdevops.github.io/cofiswarm-desktop/)

Author: Bret Kuhne, Coficube LLC.

## Requirements

- Go **1.25** (see `go.mod`)
- Network access to download module dependencies on first build
- A readable adapter YAML at startup (process exits if the file is missing or invalid)

Optional (only if you enable presence): a reachable NATS server and/or observer bridge URL.

## Install / build

From the repo root:

```bash
make build
```

Produces `bin/cofiswarm-adapter-agentic`.

Alternatively:

```bash
go install ./cmd/cofiswarm-adapter-agentic
```

Lint and tests (includes `gofmt` check, `go vet`, unit tests, standalone layout assert, and a config-gate script):

```bash
make test
```

Or lint alone:

```bash
make lint
```

## Usage

Run with an explicit config path (recommended for local checks):

```bash
./bin/cofiswarm-adapter-agentic -config test/standalone/config/cofiswarm/adapter-agentic/adapter-agentic.yaml
```

With the sample config above, the process listens on `:8032`.

```bash
curl -sS http://127.0.0.1:8032/healthz
# ok

curl -sS http://127.0.0.1:8032/v1/info
# {"adapter":"adapter-agentic","listen":":8032","upstream_type":"agentic"}

curl -sS -X POST http://127.0.0.1:8032/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"gpt-x","messages":[{"role":"user","content":"hi"}]}'
# {"adapter":"adapter-agentic","bytes":61,"dispatch_url":"http://127.0.0.1:8010","messages":1,"model":"gpt-x","note":"forward to cofiswarm-dispatch in production","stub":true}
```

Invalid bodies return `400` (for example missing `model`); non-`POST` to `/v1/chat/completions` returns `405`.

Config path resolution when `-config` is omitted:

1. Default: `$XDG_CONFIG_HOME/cofiswarm/adapter-agentic/adapter-agentic.yaml` (or `~/.config/cofiswarm/...` if `XDG_CONFIG_HOME` is unset)
2. If `COFISWARM_ADAPTER_CONFIG` is set, that path replaces the default

`-config` always wins when provided.

## Configuration

Sample YAML (`test/standalone/config/cofiswarm/adapter-agentic/adapter-agentic.yaml`):

```yaml
adapter: adapter-agentic
listen: ":8032"
dispatch_url: http://127.0.0.1:8010
slot_manager_url: http://127.0.0.1:8013
upstream_type: agentic
```

| Field | Used today |
|-------|------------|
| `adapter` | Echoed in HTTP responses; public `/v1/info` |
| `listen` | HTTP listen address |
| `upstream_type` | Public `/v1/info` only |
| `dispatch_url` | Echoed in the stub chat response only — **not** called |
| `slot_manager_url` | Loaded / checked by the config-gate test script — **not** used at runtime |

Environment variables:

| Variable | Effect |
|----------|--------|
| `COFISWARM_ADAPTER_CONFIG` | Override default config path when `-config` is omitted |
| `XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_STATE_HOME` | Roots for XDG path helpers (`…/cofiswarm/…`); this binary only resolves config via `XDG_CONFIG_HOME` |
| `COFISWARM_NATS_URL` | Optional NATS URL for observer-bus presence (failures are logged; HTTP still serves) |
| `COFISWARM_BRIDGE_URL` | Optional observer bridge base URL for carrier presence |

## Status / limitations

- **`/v1/chat/completions` is a stub.** Valid requests get JSON with `"stub": true` and a note to forward to `cofiswarm-dispatch` in production. No HTTP call is made to `dispatch_url`.
- **`slot_manager_url` is unused** by the running process (present for layout/config-gate expectations and future wiring).
- **`spec/README.md`** describes routing agentic tool loops to dispatch; that behavior is **not implemented** in this tree.
- Optional NATS/bridge presence is code-wired and default-off; this README’s usage section was verified without a live NATS or bridge.
- No GitHub Actions workflow is present in the repo (removed previously); local `make test` is the verified check path.

Latest tagged release at documentation time: [v1.3.0](https://github.com/keepdevops/cofiswarm-adapter-agentic/releases/tag/v1.3.0).

## License

Apache License 2.0. See [`LICENSE`](LICENSE).

Copyright 2026 Bret Kuhne, Coficube LLC.
