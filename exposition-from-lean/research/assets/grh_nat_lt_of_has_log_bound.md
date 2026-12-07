---
type: lemma
title: "Natural-number strict comparison from logarithmic upper and lower bounds"
status: draft
source:
  kind: note
depends_on: [grh_lt_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_upper, grh_has_log_lower]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.nat_lt_of_hasLogBound"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "123-123"
  statement_hash: "182e7a8af829"
  proof_hash: "1d042cb2a932"
---

## Statement

Fix parameters $`P`$ and data $`D`$ admissible over those parameters. Let $`A,B\in\mathbb{N}`$ and $`l,l'\in\mathbb{R}`$. Assume that $`D`$ has a log upper bound for $`A`$ with exponent $`l`$, that is, $`|A|\le e^{l}`$. Assume that $`D`$ has a log lower bound for $`B`$ with exponent $`l'`$, that is, $`e^{l'}\le B`$. Assume $`l<l'`$, which is supplied by default from the scale conditions of $`D`$. Then $`A<B`$ in $`\mathbb{N}`$. The statement has no auxiliary real $`G`$, no bound for $`G`$, and no Boolean $`u`$ as hypotheses.

## Proof

Let $`A_{\mathbb R}`$ and $`B_{\mathbb R}`$ be the images of $`A`$ and $`B`$ in $`\mathbb R`$. The logarithmic upper and lower bounds give $`|A_{\mathbb R}|\le e^l`$ and $`e^{l'}\le B_{\mathbb R}`$. Apply the lemma [Strict comparison of reals from an upper and a lower logarithmic bound](grh_lt_of_has_log_bound.md) with $`F=A_{\mathbb R}`$, $`G=B_{\mathbb R}`$, and the assumed $`l<l'`$. This gives $`A_{\mathbb R}<B_{\mathbb R}`$, with the chain

```math
A_{\mathbb R}=|A_{\mathbb R}|\le e^l<e^{l'}\le B_{\mathbb R}.
```

If $`B\le A`$ in $`\mathbb N`$, then $`A=B+k`$ for some $`k\in\mathbb N`$. Taking real images gives $`A_{\mathbb R}=B_{\mathbb R}+k_{\mathbb R}\ge B_{\mathbb R}`$, since the real image $`k_{\mathbb R}`$ of $`k`$ is nonnegative. This contradicts $`A_{\mathbb R}<B_{\mathbb R}`$, so $`A<B`$ in $`\mathbb N`$. This is the order-reflection direction for the inclusion of $`\mathbb N`$ into $`\mathbb R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L123-L123)

```lean
lemma nat_lt_of_hasLogBound : A < B := cast_lt.1 (D.lt_of_hasLogBound e)
```
