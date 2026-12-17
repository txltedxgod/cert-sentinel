# cert-sentinel

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/cert-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/cert-sentinel/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Монітор терміну дії TLS-сертифікатів, експортер метрик Prometheus (`/metrics`, `/healthz`) та відправник JSON-вебхуків на **Go**.

## Ключові особливості

- **Чітка структура на Go** — основні компоненти зосереджені в `CONTRIBUTING.md`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    IN[Клієнт / Цілі] --> CORE[Основні пакети Go]
    CORE --> OUT[Метрики / Вивід]
```

## Структура проєкту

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

## Швидкий старт

```bash
go build ./...
```

### Docker

```bash
docker build -t cert-sentinel .
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
