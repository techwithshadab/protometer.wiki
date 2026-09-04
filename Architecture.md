# Architecture

## The protection boundary, stage by stage

Data is tokenized at ingestion and stays tokenized through the whole pipeline. Re-identification happens once, at the end, gated by role.

1. **Ingest and tokenize.** Discovery finds the sensitive spans, and Protegrity tokenizes them in place. Everything downstream sees tokens.
2. **Train.** The classifier trains on the protected ledger. It never needs the plaintext.
3. **Embed.** The vector store is built over protected narratives. No plaintext identifier is ever embedded.
4. **Retrieve.** Semantic search runs over tokens. Identity lookups collapse under protection while behavioural search survives, which is a deliberate and measured property.
5. **Reason.** The language model reasons entirely over pseudonymous tokens and writes its rationale in terms of tokens.
6. **Egress scan.** Every model response is scanned before a human sees it, so a leak is caught at the boundary rather than after.
7. **Role-gated re-identification.** Only at the last step, and only for the entitled role, do tokens become plaintext again.

## Two seams make it reusable

The AML measurement is specific to money laundering. The protection boundary is not. Two seams let the same pipeline serve a new domain as configuration rather than a fork.

### Domain configuration

`protometer.domains` holds the domain-coupling surface as a single `Domain` object selected by name: the schema field to entity map, the Semantic Guardrail prompt model, the prompt set, and the high-sensitivity fields. AML is the default and reproduces the shipped behaviour exactly. Healthcare and customer-support ship as first-class alternatives. Adding a domain is a registry entry plus three prompt files.

### Turn-based serving

`protometer.serving` composes the tested primitives into one protected turn: discover and tokenize inbound, reason over tokens, egress-scan, then role-gated re-identify. A chatbot reuses the measured guarantees instead of reimplementing them. Because tokens are stable, a value tokenized by one agent survives verbatim to the next, and only the final presentation re-identifies it. Each conversation is its own trace session.

## Repository layout

Every top-level directory has one job.

| Path | What it is |
|---|---|
| `src/protometer/` | The library. All pipeline logic: ingest, protect, retrieval, training, graph features, hybrid, guardrail, reidentify, llm, serving, observability. Imported by both the scripts and the UI. Nothing is re-implemented. |
| `scripts/` | CLI entry points. One thin command per claim; every number has a script that regenerates it. |
| `ui/` | The demo app. `ui/api/` is a FastAPI seam over the library, `ui/web/` is the single-page frontend. |
| `docs/` | Documentation: product, architecture, setup, results, diagrams. |
| `config/` | Model catalogue, prompts, settings. |
| `data/` | `corpus/` (synthetic, all PII generated), `eval/` (committed measurement artifacts), `protected/` (regenerated locally by ingest). |
| `docker/` | All Docker and compose files: the app, Postgres, the observability planes, and vendor overrides. |
| `tests/` | Invariant tests, each pinning a real failure mode that actually happened. |

Local-only and not part of the repository: `vendor-de/`, `vendor-sdk/`, and `vendor/` are git-ignored local clones of the upstream Protegrity Developer Edition images and SDK, fetched during setup and never committed.

## Design principle

The recurring failure mode in measurement systems is that a broken harness produces a convenient number. The project treats every flattering result as a defect until it is independently checked, and turns each finding into a structural fix and a regression test. That is why the test suite exists: each test pins a failure that actually occurred.

## Where to go next

- [Results and Findings](Results-and-Findings) for what the pipeline measured.
- [Observability](Observability) for how runs are tracked and traced.
