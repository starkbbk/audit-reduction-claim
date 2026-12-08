---
name: audit-reduction-claim
description: Verify a claim such as “82% fewer crashes,” “cut incidents in half,” or “30% lower rate” against a source table. Rebuild the relative reduction, check which outcome and benchmark it describes, and write a defensible sentence for a memo, report, or presentation.
---

# Audit a percentage reduction claim

Start from the claim and the supplied source rows or table. Identify the population, outcome, time period, geography, comparison group, and unit. Choose an exact matching row and give the source row number or keys so someone can find it. If the source is missing, identify the smallest missing input. If several rows are plausible, explain which part of the claim is ambiguous. A crash involving a road user and a crash in which that road user was injured are different outcomes. Preserve the source definition.

## Rebuild the comparison

1. Confirm whether the claim compares counts or rates. For rates, use consistent exposure units and use each group's denominator. When aggregating counts and exposure, sum them within each group before dividing.
2. Compute `100 × (1 − measured rate / benchmark rate)` for a rate reduction. Use a benchmark count only when it is explicitly the expected count for the same exposure. Retain source precision until the final display. Report an undefined relative change when the benchmark is zero.
3. Show the input numbers, result, and what the number means. Use “lower” for a reduction and “higher” for an increase. Keep absolute changes in percentage points distinct from relative changes in percent.
4. When there are several relevant benchmarks, keep the measured population fixed and compute each comparison separately. Show their point estimates and any source confidence intervals. On a change scale where negative means improvement, flip the signs and reverse the endpoints to express the interval on a reduction scale. Identify any interval that includes zero. Separate the range of point estimates across benchmarks from statistical intervals within each benchmark. If the source provides no interval, state that uncertainty was not quantified in the source.

## Write the audit

- **Verdict** — say whether the headline is supported, depends on the comparison, is unsupported, or cannot be verified.
- **Rebuild** — show the source locator, inputs and calculation. A small table helps when the benchmark changes.
- **Safe wording** — give one ready-to-use sentence that names the outcome, comparison, and scope. If a relevant interval includes zero, say in that sentence that the estimated rate was lower or higher and that the data still allow no difference. A favorable benchmark alone cannot settle the broader claim. Keep uncertainty that changes the verdict inside the sentence a reader will quote.
- **Limits** — state the main reason the result might change and any inference the evidence cannot establish. Rate comparisons alone describe an association. Use a causal verb only if supported by the study design.
