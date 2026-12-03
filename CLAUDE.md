# Flashcastr Grafana Stack

Monitoring and observability stack for the Flashcastr microservices pipeline.

**Not deployed.** The Railway `Grafana`, `Prometheus` and `Loki` services and their volumes were deleted on 2026-12-03, and `grafana.flashcastr.app` no longer resolves. The pipeline services no longer set `LOKI_URL`. This repo is kept so the stack and its six dashboards can be brought back; everything below describes how it ran.

## Architecture

```
flashcastr.services (4 services)
    ├── metrics ──> Prometheus (:9090) ──> Grafana (:3000)
    └── logs    ──> Loki (:3100)      ──> Grafana
```

## Stack

- **Prometheus** — metrics scraping (4 service targets via env vars)
- **Loki 3.4** — log aggregation (TSDB schema, filesystem storage)
- **Grafana 11.5.2** — dashboards and visualization

## Dashboards (6 total)

All in `grafana/dashboards/`, auto-provisioned:

| File | Purpose |
|------|---------|
| `overview.json` | Home — service health, memory, RED metrics |
| `api.json` | GraphQL requests, durations, cache hits/misses |
| `flash-engine.json` | Flash fetching pipeline |
| `image-engine.json` | IPFS pinning, circuit breaker |
| `neynar-engine.json` | Farcaster casting metrics |
| `logs.json` | Loki log viewer with service/level filters |

## Datasource UIDs

| Datasource | UID | Default |
|------------|-----|---------|
| Loki | `grafana_lokiq` | Yes |
| Prometheus | `grafana_prometheus` | No |

## Commands

```bash
docker-compose up -d    # Start full stack locally
# Prometheus: http://localhost:9090
# Loki:       http://localhost:3100
# Grafana:    http://localhost:3000 (admin/admin)
```

## Environment Variables

Prometheus scrape targets (set in docker-compose or Railway):
- `FLASHCASTR_API_TARGET`
- `FLASH_ENGINE_TARGET`
- `IMAGE_ENGINE_TARGET`
- `NEYNAR_ENGINE_TARGET`

## Key Files

| File | Purpose |
|------|---------|
| `prometheus/prom.yml` | Scrape config with env var placeholders |
| `prometheus/dockerfile` | sed-based env substitution at runtime |
| `loki/loki.yml` | TSDB schema, in-memory ring, filesystem storage |
| `grafana/grafana.ini` | Sets overview.json as home dashboard |
| `grafana/datasources/datasources.yml` | Prometheus, Loki datasource definitions |
