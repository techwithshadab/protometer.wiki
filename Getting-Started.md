# Getting Started

## Fastest path: the demo UI

```
make shared-up && make docker-up
```

Then open http://localhost:8000. The shared tiers come up first, then the app and its Postgres, with the corpus loaded automatically.

Replay mode plus the healthcare and customer-support views work with no cloud dependency. For a Replay-only look you can skip `make shared-up` and just run `make docker-up`.

Live chat, the egress guardrail, and paid batch stages need the shared Protegrity tier that `make shared-up` starts.

## No cloud account? Live chat still works

When no cloud credentials are present, the UI runs live turns on an open-source model served locally by Ollama (default `llama3.2`, around 2 GB, laptop-friendly) instead of a hosted model. It is the same protected pipeline, tokenization still goes through Protegrity, and it costs nothing per turn.

One-time setup: install Ollama, then run `make setup-local-model`, or set `PROTOMETER_AUTO_PULL_MODEL=true` to pull the model on first use. The Live-mode banner in the UI shows which model is active.

Model selection is driven by environment variables:

- `PROTOMETER_UI_MODEL` forces a specific model.
- `PROTOMETER_LOCAL_MODEL` picks the local fallback.
- A hosted model wins automatically when cloud credentials exist.

## The second product

The Protegrity services and the observability platform are decoupled shared tiers, so the same boundary also runs a public GraphRAG chatbot side by side with Protometer against one tokenizer:

```
cd botox_demo
docker compose up -d --build
```

That chatbot protects the visitor and fails closed without Protegrity. Frontend on port 9001, backend on 9000, Neo4j browser on 9002 with Bolt on 9003.

## Running the full pipeline from the command line

Each claim in the project has a script that regenerates it. The high-level flow:

1. Bring up local stacks: discovery, then the guardrail that depends on it.
2. Add credentials (free at protegrity.com/developers/dev-edition-api).
3. Verify tokenization is deterministic before anything else.
4. Build the corpus, protect it at every scope, and build the vector indexes.
5. Walk the whole pipeline in one command: protection, training, retrieval, a rationale with provenance, the live egress guard, role-gated re-identification, and key rotation.
6. Estimate cost, then evaluate.
7. Optionally bring up observability.

The full step-by-step is in `docs/SETUP.md` in the repository.

## Ports at a glance

The project uses a banded port map so the two products and the shared tiers never collide:

| Band | What runs there |
|---|---|
| 5xxx | Observability (MLflow, Grafana, Prometheus, Pushgateway, Langfuse) |
| 6xxx | Shared Protegrity Developer Edition services |
| 8xxx | Protometer app |
| 9xxx | Public chatbot |

## Where to go next

- [Architecture](Architecture) for how it fits together.
- [Observability](Observability) for the dashboards and traces.
