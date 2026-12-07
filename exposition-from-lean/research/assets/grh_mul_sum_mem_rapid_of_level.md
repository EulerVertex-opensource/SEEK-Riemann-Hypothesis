---
type: lemma
title: "Finite linear combinations preserve rapid decay and level invariance after multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rapid_of_level, grh_principal_level, grh_rapid_functions]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "mul_sum_mem_rapidOfLevel"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "95-97"
  statement_hash: "bfa45fc246d4"
  proof_hash: "112a5ec4bfd1"
---

## Statement

Let $`E`$ be a field equipped with a [CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, and let $`s:n\to\mathbb Z^\times`$. Let $`V`$ be an [adelic Gram point](../definitions/grh_space_2.md) for the standard form determined by $`E`$, $`n`$, and $`s`$, and let $`a\in\mathcal O_E`$, the ring of integers of $`E`$. Write $`X=G(E,s)=G_\infty(E,s)\times G_f(E,n)`$ for the [product of unitary groups](../definitions/grh_g.md) with Gram matrix $`\mathrm{diag}(s)`$ at the infinite places and $`I_n`$ at the finite adeles. Set
```math
R(V,a)=R^{\mathrm{lev}}(V,a)
=\mathcal A^{\mathrm{rd}}(V)\cap\mathrm{Inv}_{K^{\mathrm{pr}}(n,a)}(R_f),
```
where $`\mathcal A^{\mathrm{rd}}(V)`$ denotes the underlying complex subspace of the [subrepresentation of rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md) for $`V`$, and $`\mathrm{Inv}_{K^{\mathrm{pr}}(n,a)}(R_f)`$ is the subspace fixed by the [principal congruence subgroup](../definitions/grh_principal_level.md) $`K^{\mathrm{pr}}(n,a)`$ under the finite right regular representation $`R_f`$. Thus $`R(V,a)`$ is the [space of rapidly decreasing automorphic functions invariant under the principal congruence subgroup](../definitions/grh_rapid_of_level.md), a complex subspace of the space of functions $`X\to\mathbb C`$.

Let $`\iota`$ be any finite index set, $`F:X\to\mathbb C`$, $`f:\iota\to(X\to\mathbb C)`$, and $`c:\iota\to\mathbb C`$. If, for every $`i\in\iota`$, the pointwise product $`Ff_i`$ belongs to $`R(V,a)`$, then
```math
\left(x\longmapsto F(x)\sum_{i\in\iota}c_i f_i(x)\right)\in R(V,a).
```
The sum ranges over all of $`\iota`$, including the possibility that $`\iota`$ is empty. No nonzero condition is imposed on $`a`$.

## Proof

Set $`g_i(x)=F(x)f_i(x)`$. By hypothesis, $`g_i\in R(V,a)`$ for every $`i`$. As an intersection of complex subspaces, $`R(V,a)`$ is closed under complex scalar multiplication and finite sums. Taking the linear combination over the entire finite index set gives
```math
h:=\sum_{i\in\iota}c_i g_i\in R(V,a).
```
Scalar multiplication and addition of functions are pointwise. Hence, for every $`x\in X`$, distributivity and commutativity of multiplication in $`\mathbb C`$ give
```math
h(x)=\sum_{i\in\iota}c_i\bigl(F(x)f_i(x)\bigr)
=\sum_{i\in\iota}F(x)\bigl(c_i f_i(x)\bigr)
=F(x)\sum_{i\in\iota}c_i f_i(x).
```
The first equality evaluates the products pointwise, the second interchanges the two left factors in each summand, and the third factors out the common factor. Thus the claimed function equals $`h`$ and belongs to $`R(V,a)`$. If the index set is empty, both functions are zero, which belongs to $`R(V,a)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L95-L97)

```lean
lemma mul_sum_mem_rapidOfLevel (h : ∀ i, F * f i ∈ rapidOfLevel V a) :
  F * (∑ i, c i * f i ·) ∈ rapidOfLevel V a := by
  simpa [Pi.mul_def, mul_sum, mul_left_comm, sum_fn] using Submodule.sum_smul_mem _ c fun i _ ↦ h i
```
