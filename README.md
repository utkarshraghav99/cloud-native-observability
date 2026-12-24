# Cloud-native observability

[![Verify](https://github.com/utkarshraghav99/cloud-native-observability/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/utkarshraghav99/cloud-native-observability/actions/workflows/verify.yml)  ·  [Utkarsh Raghav · DevOps portfolio](https://github.com/utkarshraghav99/aws-to-gcp-kubernetes-migration/blob/main/PORTFOLIO.md)

**Distinguish a reachable API returning errors from a service that has stopped responding.**

[Prometheus alert rules](rules.yml) · [Workflow](.github/workflows/verify.yml) · [Verified run](https://github.com/utkarshraghav99/cloud-native-observability/actions/runs/51507094541)

```mermaid
flowchart TD
A[Quote API] -->|Metrics| B[Prometheus]
B --> C[Grafana dashboard]
B --> D{Alert condition}
D -->|Scrape failed| E[QuoteApiDown]
D -->|Errors increased| F[QuoteFailures]
```

**Test coverage** — Docker Compose starts the API, Prometheus and Grafana. CI checks the quote, Grafana health and the Prometheus target.

Can a service be reachable while returning errors? This lab separates scrape availability from application failures. A Python quote API exposes counters. Prometheus samples every five seconds and evaluates two alerts. Grafana loads a three-panel dashboard automatically.

## Run the incident drill
From the project root in a Bash terminal with Python 3 and Docker Compose v2:

    python3 test_app.py
    docker compose up -d --build
    sleep 20
    curl localhost:8080/quote
    curl localhost:8080/fault
    curl localhost:8080/metrics

The synthetic 503 is deliberate. Expect two quotes and one failure on a fresh process. Open [Grafana](http://localhost:3000/d/quotes) (initial local login admin/admin) and [Prometheus alerts](http://localhost:9090/alerts). QuoteFailures should fire after subsequent scrapes while health stays at 1. Wait a minute for recovery. Now stop the service:

    docker compose stop api
    sleep 35
    docker compose start api

Look for QuoteApiDown during the pause. Counters reset on restart. If graphs are blank, check [targets](http://localhost:9090/targets) and run docker compose logs prometheus. Alerts stay in Prometheus. No external notifications are configured.

## Separate Kubernetes probe exercise
With kind and kubectl installed, use a disposable cluster:

    kind create cluster --name observe
    docker build -t quotes:lab .
    kind load docker-image quotes:lab --name observe
    kubectl --context kind-observe apply -f api.yaml
    kubectl --context kind-observe rollout status deployment/quotes --timeout=120s
    kubectl --context kind-observe get pods
    kind delete cluster --name observe
    docker compose down -v

Readiness controls traffic eligibility. Liveness controls restarts. The Compose dashboard monitors the Compose API only. Keep the fault route inside the lab.
