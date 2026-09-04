# Honest Limitations

The project's own rule is that a flattering number is a defect until it is independently checked. In that spirit, here is what Protometer does not do, stated the way it would be stated to a model-validation team before they asked.

## The utility curve is a bounded null

On this corpus, the cost of tokenizing the amount field is a tight band that is inconclusive after correcting for multiple comparisons. At this corpus size, that is the finding. A different corpus draw produced a very different, amount-reliant model. Both are real, which is the whole reason the project builds a multi-seed instrument rather than quoting a single number. The single-seed value is reported with its seed sensitivity, not as a headline.

## Prompt-injection scanning is deliberately off

The available injection processor was measured and found to reject benign and malicious queries alike, so it is turned off rather than used to produce a misleading pass rate. The project neutralizes injection a different way, by making a successful attack worthless: the model only ever sees tokens, so there is nothing useful to exfiltrate.

## Graph structure stays exposed

The 52 percent linkage re-identification is a property of tokenization itself, not a bug in the implementation. Party ids are surrogate keys that are never protected, and graph structure is invariant under tokenization by construction. This is published rather than hidden, so an institution can plan around it.

## Some risk stays uncertified

In the healthcare de-identification, k-anonymity stays at 1 in places, meaning more generalization would be needed before the sample could be called certified. The report says so on the exact records where it is true, rather than reporting only the average-case improvement.

## Synthetic-data utility is directional

The synthetic-data score is reported as a direction, not a precise utility figure, because on this corpus the reference task sits near the chance floor. The retention ratio is read for direction only.

## Differential privacy is tier-gated

Differential privacy is honestly reported as tier-gated in Developer Edition, at the shareable-aggregate stage where it belongs, rather than presented as available end to end.

## Why this page exists

Publishing the limits is part of the product. The differentiator is not just that the pipeline works, but that the residual risk and the fragile results are on the table where a real reviewer can see them.

## Where to go next

- [Results and Findings](Results-and-Findings) for the numbers these caveats apply to.
- [Home](Home) to start over.
