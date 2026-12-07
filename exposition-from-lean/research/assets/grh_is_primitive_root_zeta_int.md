---
type: lemma
title: "The chosen cyclotomic root remains primitive in the ring of integers"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_root_zeta]
uses_definitions: [grh_zeta_int, grh_parameters_n1, grh_parameters_e, grh_parameters_zeta, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.isPrimitiveRoot_zetaInt"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "264-265"
  statement_hash: "4b2fee243483"
  proof_hash: "8c4f4aee8004"
---

## Statement

For every parameter record $`P`$ consisting of $`N_0,d\in\mathbb N`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$, and for every $`s\in\mathbb N`$, put $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ at $`s=0`$. Let $`E=E(P,s)`$ [↗](../definitions/grh_parameters_e.md) be the cyclotomic field of order $`N_1`$ over $`K=\mathbb Q(i\sqrt d)`$, and let $`\zeta=\zeta(P,s)`$ [↗](../definitions/grh_parameters_zeta.md) be its chosen primitive $`N_1`$-th root of unity. Then its integral representative, the element $`\zeta\in\mathcal O_E`$ [↗](../definitions/grh_zeta_int.md), is a primitive $`N_1`$-th root of unity in the multiplicative monoid of $`\mathcal O_E`$.

## Proof

Fix $`P`$ and $`s`$. Since $`N_0\ne0`$ and the [tower degree](../definitions/grh_tower_deg.md) $`3^{\lfloor\log_3s\rfloor+5}2^s`$ is nonzero, $`N_1>0`$. Since $`\zeta`$ [is a primitive](grh_is_primitive_root_zeta.md) $`N_1`$-th root of unity in $`E`$, we have $`\zeta^{N_1}=1`$, and $`N_1\mid m`$ whenever $`m\in\mathbb N`$ satisfies $`\zeta^m=1`$. Since $`N_1>0`$, the polynomial $`X^{N_1}-1\in\mathbb Z[X]`$ is monic and vanishes at $`\zeta`$. Thus $`\zeta`$ is integral over $`\mathbb Z`$. Write $`u`$ for the integral representative $`\zeta\in\mathcal O_E`$, that is, $`\zeta`$ regarded as an element of $`\mathcal O_E`$. The inclusion $`\iota\colon\mathcal O_E\hookrightarrow E`$ sends $`u`$ to $`\zeta`$. It preserves powers and $`1`$, so $`\iota(u^{N_1})=\zeta^{N_1}=1=\iota(1)`$. Injectivity gives $`u^{N_1}=1`$. For any $`m\in\mathbb N`$ with $`u^m=1`$, applying $`\iota`$ gives $`\zeta^m=1`$, hence $`N_1\mid m`$. These are the two conditions for $`u`$ to be a primitive $`N_1`$-th root of unity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L264-L265)

```lean
lemma isPrimitiveRoot_zetaInt : IsPrimitiveRoot (P.zetaInt s) (P.N₁ s) :=
  isPrimitiveRoot_zeta.toInteger_isPrimitiveRoot
```
