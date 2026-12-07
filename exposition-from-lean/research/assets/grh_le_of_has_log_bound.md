---
type: lemma
title: "Log-scale upper and lower bounds with l < l' give F ≤ G"
status: draft
source:
  kind: note
depends_on: [grh_lt_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.le_of_hasLogBound"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "121-121"
  statement_hash: "e7d85e8100cc"
  proof_hash: "5e9409ca17f8"
---

## Statement

**Setting.** Fix a parameter structure $`P`$ and an admissible datum $`D`$ over $`P`$. Let $`F,G,l,l'\in\mathbb R`$. For a Boolean $`u`$, a logarithmic bound of type $`u`$ for $`F`$ with exponent $`l`$ is the assertion $`|F|\le e^{l}`$ if $`u`$ is true and $`e^{l}\le F`$ if $`u`$ is false. The logarithmic upper bound is the case $`u`$ true and the logarithmic lower bound is the case $`u`$ false. Thus

```math
F\text{ has logarithmic upper bound }l \iff |F|\le e^{l},\qquad G\text{ has logarithmic lower bound }l' \iff e^{l'}\le G.
```

**Hypotheses of the lemma.** For the datum $`D`$, the lemma has these hypotheses:

- $`F`$ has the logarithmic upper bound $`l`$, i.e. $`|F|\le e^{l}`$ (hypothesis from line 92);
- $`G`$ has the logarithmic lower bound $`l'`$, i.e. $`e^{l'}\le G`$ (hypothesis from line 108);
- $`l < l'`$. The scale inequalities of $`D`$ can supply this hypothesis when it is not assumed separately.

The variables $`A, B \in \mathbb N`$ and their bounds (a logarithmic upper bound $`l`$ for $`A`$ and a logarithmic lower bound $`l'`$ for $`B`$) are not mentioned in the conclusion and are not needed. The generic logarithmic bound of type $`u`$ for $`F`$ with exponent $`l`$ and the logarithmic bound of type $`u`$ for $`G`$ with exponent $`l'`$ from line 47 are likewise not used.

**Claim.** Under these hypotheses,

```math
F\le G.
```

## Proof

**Strict comparison.** The upper and lower bounds and $`l<l'`$ give

```math
F<G.
```

Indeed, the hypotheses give the chain

```math
F\le |F|\le e^{l}<e^{l'}\le G.
```

The first comparison uses $`F\le |F|`$. The middle strict comparison uses strict monotonicity of $`\exp`$.

In particular,

```math
F\le G.
```

$`\qquad\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L121-L121)

```lean
protected lemma le_of_hasLogBound : F ≤ G := (D.lt_of_hasLogBound e).le
```
