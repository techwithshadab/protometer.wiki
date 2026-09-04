# What Protometer Does

## The problem

Enterprises want to put AI on their most sensitive data, and compliance will not allow it. The usual answer is to block the project. Protometer does not block it. It runs the AI on data that is tokenized from the moment it enters the pipeline, and it proves the protection holds at every stage.

## The core idea

Sensitive values are tokenized with Protegrity Developer Edition at ingestion and are never turned back into plaintext until a single, role-gated point at the very end. In between:

- The classifier trains on the protected ledger.
- The vector store never holds a plaintext identifier.
- The language model reasons entirely over pseudonymous tokens.
- Every model response is scanned before a human sees it.
- Re-identification happens only at the last step, and only for the role entitled to it.

A token is stable, so a value tokenized by one step survives verbatim to the next. No middle stage ever holds the real value.

## The second thing it does

A protected pipeline on its own was never the whole point. Versions of that already ship in Protegrity's own community solutions. The harder goal was to quantify what protecting an AI pipeline actually costs it, stage by stage, and to report it honestly.

So Protometer is also an instrument. Every claim it makes is regenerated from committed artifacts by a script in the repository. Nothing is hand-entered. When a number is fragile or sits within noise, it says so rather than quoting the flattering version.

## Who it is for

- **Model-validation and risk teams** who need to know what a protection choice costs before they approve it.
- **Compliance and privacy teams** who need the residual re-identification risk stated plainly, not hidden.
- **Engineering teams** who want a reusable protection boundary they can point at a new domain with configuration, not a fork.

## The two products, one boundary

Protometer proper is an internal tool: the enterprise owns the data and wants to use it safely. The public chatbot flips the direction: the untrusted data walks in off the open internet from anonymous visitors, and the same boundary protects them. Both run at the same time against one shared tokenizer.

## Where to go next

- [Getting Started](Getting-Started) to run it.
- [Architecture](Architecture) for how the boundary is built.
- [Domains and Use Cases](Domains-and-Use-Cases) for the four use cases.
