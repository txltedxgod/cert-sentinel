# cert-sentinel

[English](README.md) · [Українська](README.uk.md)

TLS certificate expiration monitor, Prometheus exporter (`/metrics`, `/healthz`), and JSON webhook alerter written in **Go**.

---

## Architecture

- **TLS Prober (`pkg/checker`)**: Sequentially probes configured TLS endpoints from `config.yaml` and records certificate expiry days.
- **Alert Dispatcher (`pkg/alerts`)**: Sends JSON webhook notifications when a certificate approaches expiration.
- **Metrics (`pkg/metrics`)**: Exposes `/metrics` and `/healthz` for Prometheus scraping.

## Quick Start

```bash
cp config.example.yaml config.yaml
go run main.go -config=config.yaml -listen=:9109
```

### Docker

```bash
docker build -t cert-sentinel .
docker run -d -p 9109:9109 -v $(pwd)/config.yaml:/etc/cert-sentinel/config.yaml cert-sentinel
```

## Testing

```bash
go vet ./...
go test -v -race ./...
```

## License

[MIT](LICENSE)
