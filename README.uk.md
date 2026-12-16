# cert-sentinel

[English](README.md) · [Українська](README.uk.md)

Монітор терміну дії TLS-сертифікатів, експортер метрик Prometheus (`/metrics`, `/healthz`) та відправник JSON-вебхуків на **Go**.

---

## Архітектура

- **Перевірка TLS (`pkg/checker`)**: Послідовно опитує цільові TLS-хости з `config.yaml` і визначає залишок днів до завершення дії сертифіката.
- **Сповіщення (`pkg/alerts`)**: Надсилає JSON-сповіщення на webhook при наближенні дати закінчення сертифіката.
- **Метрики (`pkg/metrics`)**: Надає `/metrics` і `/healthz` для збору Prometheus.

## Швидкий старт

```bash
cp config.example.yaml config.yaml
go run main.go -config=config.yaml -listen=:9109
```

### Docker

```bash
docker build -t cert-sentinel .
docker run -d -p 9109:9109 -v $(pwd)/config.yaml:/etc/cert-sentinel/config.yaml cert-sentinel
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
