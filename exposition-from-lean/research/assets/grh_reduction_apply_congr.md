---
type: lemma
title: "Equal matrix entries have equal reductions at each chosen place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_shape_2, grh_filling_2, grh_bessel_index, grh_filling_g_fin, grh_filling_reduction]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.reduction_apply_congr"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "16-17"
  statement_hash: "75e72385b878"
  proof_hash: "23373c3610fa"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md), and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak{s}`$. Write $`B=I_{\mathrm{Bessel}}`$ for the [Bessel index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$ and
```math
H=K^{\mathrm{lat}}=\mathrm{GL}_{B}(\widehat{\mathcal O}_E)\cap G^{\mathrm{lat}}_f
```
for the lattice stabilizer, viewed inside the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$, where $`\mathrm{GL}_B(\widehat{\mathcal O}_E)`$ is the integral general linear group. For every $`k\in H`$, every $`l\in H`$, every $`i\in\{0,1\}`$, every $`w\in \mathcal P_i`$ (the chosen places of $`S`$ over the $`i`$-th level prime), and every $`a,b\in B`$, suppose that the underlying finite-adelic matrix entries satisfy $`k_{ab}=l_{ab}`$. Then
```math
\bigl(\mathrm{red}(k)_{i,w}\bigr)_{ab}
=
\bigl(\mathrm{red}(l)_{i,w}\bigr)_{ab}
```
in the residue field $`k_w`$ of the underlying finite place $`w`$, where $`\mathrm{red}`$ is the reduction homomorphism of $`S`$.

## Proof

Fix $`k,l,i,w,a,b`$ and assume $`k_{ab}=l_{ab}`$. By the definition of $`K^{\mathrm{lat}}`$, both matrices belong to the integral general linear subgroup, so their entries lie in $`\widehat{\mathcal O}_E`$. Their equal underlying entries therefore determine the same element of this subring.

By definition, $`\mathrm{red}`$ first regards a stabilizer element as an element of that integral general linear subgroup and then applies the reduction homomorphism along the ring map $`\mathrm{red}_w`$ in the $`(i,w)`$ component. This applies the ring homomorphism $`\mathrm{red}_w`$ entrywise to the integral matrix. The reduction modulo $`w`$ evaluates an integral finite adele at $`w`$, regards the resulting integral local element as an element of the local integer ring, and takes its residue class.

Consequently, evaluating the equality $`k_{ab}=l_{ab}`$ at $`w`$ gives equal local values. These give equal elements of the local integer ring and hence equal residue classes. These residue classes are precisely the two displayed reduced matrix entries, proving the assertion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L16-L17)

```lean
lemma Filling.reduction_apply_congr {k} l i w {a b} (h : k.1.1 a b = l.1.1 a b) :
    S.reduction k i w a b = S.reduction l i w a b := congr(⟦⟨$h _, _⟩⟧)
```
