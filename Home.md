# Protometer

**Protected-Pipeline Intelligence.** Protometer runs a real AI copilot entirely over tokenized data and never re-identifies anyone until a role-gated boundary at the very end. On top of that, it ships an instrument that measures what the protection actually costs the AI, stage by stage, with numbers a model-validation team would sign off on.

The question every enterprise asks before putting AI on sensitive data is simple: *if we tokenize it, will the AI still work, and what can still leak?* Protometer answers both with a working product and real measurements, not assertions.

## What is here

Two products sit on one Protegrity protection boundary:

1. **Protometer**, an internal investigation copilot that reasons over protected data across financial-crime, healthcare, and customer-support use cases.
2. **A public GraphRAG chatbot** (the Botox demo) that protects the visitor instead of the enterprise, and fails closed when protection is unavailable.

Both talk to the same tokenizer. The difference is the direction of the risk: one protects the enterprise's records, the other protects an anonymous visitor's data.

## Start here

| If you want to | Go to |
|---|---|
| Understand what it does and for whom | [What Protometer Does](What-Protometer-Does) |
| Get it running locally | [Getting Started](Getting-Started) |
| See how it is built | [Architecture](Architecture) |
| Read the measured results | [Results and Findings](Results-and-Findings) |
| Work across the four use cases | [Domains and Use Cases](Domains-and-Use-Cases) |
| Understand the observability planes | [Observability](Observability) |
| Read the limits we are honest about | [Honest Limitations](Honest-Limitations) |

## The one-line version

Run a working protected pipeline, learn exactly which kind of AI task protection costs you, and see the linkage risk that survives tokenization. The product, the governing instrument, and the honest residual together are what make this different from a demo.
