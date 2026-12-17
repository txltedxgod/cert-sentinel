# cert-sentinel

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/cert-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/cert-sentinel/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

TLS certificate expiration monitor, Prometheus exporter (`/metrics`, `/healthz`), and JSON webhook alerter written in **Go**.

## Highlights

- **Focused Go codebase** — structured around `CONTRIBUTING.md`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    IN[Client / Targets] --> CORE[Core Go Packages]
    CORE --> OUT[Metrics / Output]
```

## Project layout

```text
CONTRIBUTING.md
Dockerfile
Makefile
SECURITY.md
config.example.yaml
go.mod
go.sum
main.go
pkg/ (alerts, checker, metrics)
```

## Quick start

```bash
go build ./...
```

### Docker

```bash
docker build -t cert-sentinel .
```

## Testing

```bash
go vet ./...
go test -v -race ./...
```

## License

[MIT](LICENSE)
