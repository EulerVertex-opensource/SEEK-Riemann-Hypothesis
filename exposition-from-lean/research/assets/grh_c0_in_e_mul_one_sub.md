---
type: lemma
title: "Product of the quadratic integer and its complement in the cyclotomic extension"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_c0_in_e, grh_parameters_2, grh_parameters_e, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.c₀InE_mul_one_sub"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "288-289"
  statement_hash: "f9e075d18323"
  proof_hash: "c28ca72f3223"
---

## Statement

For every [parameter record](../definitions/grh_parameters_2.md) $`P=(N_0,d)`$ with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$, and for every $`s\in\mathbb N`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E(P,s)`$ be the [cyclotomic field](../definitions/grh_parameters_e.md) of order $`N_1(P,s)`$ over $`K`$, where $`N_1(P,s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ is $`N_0`$ times the [tower degree](../definitions/grh_tower_deg.md). Write $`\iota\colon\mathcal O_K\to\mathcal O_{E(P,s)}`$ for the canonical map and $`\iota(c_0)`$ for the [image](../definitions/grh_c0_in_e.md) of $`c_0=(1+i\sqrt d)/2\in\mathcal O_K`$. Then in $`\mathcal O_{E(P,s)}`$,

```math
\iota(c_0)(1-\iota(c_0))=\left\lfloor\frac{d+1}{4}\right\rfloor,
```

where the natural-number quotient on the right is computed before it is cast into the ring of integers.

## Proof

The conditions on $`P`$ give $`d\equiv 7\pmod 8`$, hence $`d\equiv 3\pmod 4`$. Thus the algebraic integer $`c_0=(1+i\sqrt d)/2`$ lies in $`\mathcal O_K`$, and the product of $`c_0`$ with its complement gives $`c_0(1-c_0)=\lfloor(d+1)/4\rfloor`$ in $`\mathcal O_K`$, with the quotient cast into that ring. Apply the algebra map $`\iota`$ to this equality. The map preserves multiplication, subtraction, the unit, and natural-number casts, so the resulting equality is the claimed one.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L288-L289)

```lean
lemma c₀InE_mul_one_sub P s : c₀InE P s * (1 - P.c₀InE s) = ↑((P.d + 1) / 4) := by
  simpa using congr(algebraMap _ (𝓞 _) $(c₀_mul_one_sub P.d))
```
