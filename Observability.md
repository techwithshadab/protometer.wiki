# Observability

Protometer treats telemetry as optional but first-class. Every script degrades to a no-op when the observability tier is not running, so a run is never blocked on telemetry. When the tier is up, three planes answer three different questions.

## The three planes

| Plane | Question it answers | Default port |
|---|---|---|
| MLflow | Which run produced this score? Experiment comparison and the model registry. | 5001 |
| Grafana over Prometheus | How is a stage doing over time? Operational time-series. | 5002 (Prometheus on 5003) |
| Langfuse | What did this prompt cost and say, per generation? | 5006 |

All three live in one shared tier so the two products and their runs land in the same place, cleanly partitioned.

## Metrics

There are two kinds of metric, and they use the two idiomatic patterns:

- **Batch ingest** pushes to a Prometheus Pushgateway, because a batch job's series would be empty between runs. These are the `protometer_ingest_*` metrics: duration, discovery share, entities found and protected, cache hit rate, retries, no-ops, failures, and API latency percentiles per scope.
- **Live serving** exposes a scraped `/metrics` endpoint, because a long-running server is always up and its counters accumulate. These are the `protometer_serving_*` metrics for the copilot and `botox_serving_*` for the public chatbot: turn volume by outcome, latency, entities protected, reveals, egress blocks, out-of-scope withholds, errors by kind, and model token usage.

The `/metrics` route is served explicitly rather than mounted, so the single-page frontend does not shadow it.

## Dashboards

There is one Grafana dashboard per domain: AML, Healthcare, Customer Support, and Botox. Each is tagged so you can pull up the whole set with one filter. As you send a live turn, the entities-protected and turn-rate panels tick up in real time. The AML dashboard also carries the batch-ingest section, so both the live and batch views for a domain live in one place. Every panel is backed by a metric the code actually emits, so there are no empty panels.

## Traces

Langfuse holds per-generation traces, one project per domain, each with its own keys so a domain's traces never leak into another's project. The trace input is tokenized, so even the observability layer never sees a real value.

The instance runs Langfuse v4 in dual write mode, which writes both the new events tables and the legacy tables the trace view reads. Loopback-only, because prompts are stored at rest.

## Where to go next

- [Getting Started](Getting-Started) to bring the tier up.
- [Architecture](Architecture) for where telemetry sits in the pipeline.
