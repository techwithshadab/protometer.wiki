# Results and Findings

Every number here is regenerated from committed artifacts by a script in the repository. Nothing is hand-entered. Where a result is fragile, it is reported as fragile.

## 1. A deployable triage copilot works on protected data

The classifier ranks a 675-alert queue, and the language model writes a case-note rationale for the head of the queue that an analyst reviews. The clear and protected queues rank almost identically: precision at 50 is 0.48 in both cases, with 18 versus 19 distinct subjects in the head. Every model response is scanned before a human sees it, with zero blocked and surrogate-key false-positives correctly discounted.

This is the artifact a bank would actually deploy, and protection does not break it. The same boundary runs for healthcare and customer-support.

## 2. Retrieval survives or dies by what the query asks for

A token carries no embedding relationship to its plaintext. So protecting identities collapses identity search while leaving behavioural search intact.

- Identity-document recall falls from 26 out of 40 to 1 out of 40 under protection.
- Behavioural recall holds at 4 out of 5, then 5 out of 5.
- Fisher's exact test on the identity arm gives p around 4.2 times ten to the minus nine.

This is the most robust result in the project. It reproduces at that order of magnitude across independent corpora, and it is directly actionable: protect identities freely, knowing that identity-lookup retrieval will not work over protected text but behavioural retrieval will.

## 3. Protection is not the whole story, and the residual is quantified

The project's own adversarial suite re-identifies 52 percent of parties from one-hop transaction topology alone, without inverting a single token. A relabeled-graph control scores 0.04 percent, which shows the signal is real and not an artifact.

Graph structure is invariant under tokenization by construction. Party ids are surrogate keys that are never protected, so the same nodes and edges survive at every protection scope:

```
none     nodes=2463 edges=5445
direct   nodes=2463 edges=5445
all      nodes=2463 edges=5445
```

The takeaway for an institution: here is a working protected pipeline, here is exactly which kind of AI task protection costs you, and here is the linkage risk that survives. That combination is the differentiator.

## The utility-cost curve, reported honestly

The measurement thesis also asks what protection costs a trained classifier. On this corpus the answer is small and within noise. Identity-only scopes retain 100 percent of average precision, and tokenizing the amount field costs about 0.02 average precision, which is 1.7 seed standard deviations and not significant.

The important caveat: on this corpus the model barely used the amount field to begin with, leaning instead on graph-walk and temporal features. A different corpus draw produced an amount-reliant model where tokenizing the amount cost about 10 percent. Both are real. The single-seed value is not, and that is exactly why the project builds the instrument rather than quoting one number. The report shows the seed sensitivity rather than the flattering draw.

## Findings not documented elsewhere in the Protegrity ecosystem

The project surfaced several measured platform behaviours that are not written down in the ecosystem, such as burst-request handling, format sensitivity in tokenization, and element mappings. These live in the project's measured-behaviour reference rather than in code comments.

## Where to go next

- [Honest Limitations](Honest-Limitations) for what this does not do.
- [Domains and Use Cases](Domains-and-Use-Cases) for results beyond AML.
