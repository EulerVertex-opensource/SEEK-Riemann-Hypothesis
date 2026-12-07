---
type: lemma
title: "The chosen cyclotomic element is a primitive root of unity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_zeta, grh_parameters_n1, grh_parameters_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.isPrimitiveRoot_zeta"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "180-181"
  statement_hash: "7a683c07f837"
  proof_hash: "864aadcabc18"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, set $`c=\lfloor\log_3 s\rfloor+5`$ and $`N_1=N_0\,3^c2^s`$. Here $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, let $`E=K(\zeta_{N_1})`$ be the cyclotomic field of order $`N_1`$ over $`K`$, and let $`\zeta=\zeta(P,s)`$ [↗](../definitions/grh_parameters_zeta.md) be the element of $`E`$ selected by the cyclotomic extension structure of $`E/K`$ at order $`N_1`$. Then $`\zeta`$ is a primitive $`N_1`$-th root of unity in $`E`$. Equivalently, $`\zeta^{N_1}=1`$, and for every $`m\in\mathbb N`$, $`\zeta^m=1`$ implies $`N_1\mid m`$.

## Proof

Fix $`P`$ and $`s`$. The divisibility $`N_0\mid 2(d+1)`$ forces $`N_0>0`$, since $`2(d+1)>0`$ and $`0`$ divides only $`0`$ in $`\mathbb N`$. Both powers in $`N_1=N_0\,3^c2^s`$ are positive, so $`N_1>0`$. The field $`E`$ [↗](../definitions/grh_parameters_e.md) is an $`N_1`$-th cyclotomic extension of $`K`$. For such an extension, the element selected by the cyclotomic extension structure at order $`N_1`$ is a primitive root of unity of that order. By definition, this selected element is $`\zeta`$. This gives the claimed power identity and divisibility property.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L180-L181)

```lean
/-- The chosen element ζ of E is a primitive root of unity of order N₁ = 3^c 2^s N₀, where 3^c
2^s = `towerDeg` s. -/
lemma Parameters.isPrimitiveRoot_zeta : IsPrimitiveRoot (P.ζ s) (P.N₁ s) :=
  IsCyclotomicExtension.zeta_spec ..
```
