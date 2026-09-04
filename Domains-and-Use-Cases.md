# Domains and Use Cases

The protection boundary is domain-agnostic. Each domain runs a demo that uses the Protegrity capability best suited to it.

## Financial crime (AML)

The default and most fully measured domain. An investigation copilot ranks an alert queue and writes a case-note rationale over tokenized data, with role-gated re-identification at the end. This is where the retrieval asymmetry and the graph-linkage residual were measured.

Roles: investigator, analyst, auditor. Each sees a different level of re-identified detail on the same protected record.

## Healthcare (HIPAA de-identification)

Framed as the Privacy Rule's two standards on a patient dataset:

- **Safe Harbor**: remove or tokenize the direct identifiers.
- **Expert Determination**: measure re-identification risk before and after k-anonymization.

Measured result: marketer risk drops from 0.96 to 0.47, reported honestly, including the cases where k-anonymity stays at 1 and more generalization would be needed. The report does not hide the places where the sample is not certified.

Roles: clinician, billing, researcher. A billing user sees name and medical record number to do their job; the rest stays masked.

## Customer support (role-differentiated detokenization)

The dual-gate pattern. The same protected reply detokenizes to a masked view for a front-line support agent and a full view for a supervisor. This gate is enforced by the application, layered on top of Protegrity policy, so the demo shows the contrast directly.

Roles: support agent, supervisor.

## The public chatbot (protect the visitor)

A public GraphRAG chatbot that answers only from official site content. Anyone can type, including their own personal data, and every answer is grounded and free of the visitor's personal information. Detection is Protegrity Discovery and tokenization is Protegrity Data Protection. If either is down, the bot refuses every turn and fails closed. A safety check for urgent symptoms runs before tokenization, on the raw text, so safety never depends on the plumbing.

This flips the direction of the other three: here the untrusted data is an anonymous visitor's, and the boundary protects them rather than the enterprise.

## The protection-technique frontier

One script measures four Protegrity capabilities on a single corpus:

- **Tokenization**, scored by all three re-identification risk models.
- **k-anonymity generalization**.
- **Synthetic data**, scored by train-on-synthetic, test-on-real, and reported as directional because on this corpus the reference task sits near the chance floor.
- **Differential privacy**, reported honestly as tier-gated in Developer Edition, at the shareable-aggregate stage where it belongs.

There is also a year-in-clear date variant that keeps the year and tokenizes the month and day, measured to recover the small date-tokenization utility cost while still hiding the exact date.

## Adding a domain

A new domain is a registry entry in the domain configuration plus three prompt files. The serving layer and the protection primitives do not change.

## Where to go next

- [Architecture](Architecture) for the two seams that make this work.
- [Results and Findings](Results-and-Findings) for the AML numbers.
