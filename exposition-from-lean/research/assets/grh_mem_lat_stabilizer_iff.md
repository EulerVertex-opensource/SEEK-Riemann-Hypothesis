---
type: lemma
title: "Local characterization of the lattice stabilizer"
status: draft
source:
  kind: note
depends_on: [grh_mem_unitary_level_iff]
uses_definitions: [grh_shape_2, grh_filling_2, grh_filling_g_fin, grh_split_gram, grh_lat_middle, grh_is_integral_off, grh_lat_stabilizer]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.mem_latStabilizer_iff"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "96-97"
  statement_hash: "160501c454bc"
  proof_hash: "0601a710345f"
---

## Statement

Let $`E`$ be a field equipped with a CM type, let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md), and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$. For every finite set $`T`$ of finite places of $`E`$ stable under conjugation and every $`x\in G^{\mathrm{lat}}_f`$, the [finite adelic unitary group in the lattice basis](../definitions/grh_filling_g_fin.md), one has
```math
x\in K^{\mathrm{lat}}
\quad\Longleftrightarrow\quad
x\text{ is integral outside }T\ \land\ x_T\in\Gamma_{J_{A_T}}(1).
```
Here $`A_T=\prod_{w\in T}E_w`$, and for a coefficient ring $`R`$ we write $`J_R`$ for the [split Gram matrix](../definitions/grh_split_gram.md) whose middle block is the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,R}`$. The element $`x_T`$ is the restriction of $`x`$ to the places in $`T`$, obtained by evaluating the entries of $`x`$ at the places in $`T`$. That $`x`$ is integral outside $`T`$ means that the entries of both $`x`$ and $`x^{-1}`$ are integral at every finite place outside $`T`$. The lattice stabilizer $`K^{\mathrm{lat}}`$ consists of those elements whose underlying invertible matrices belong to $`\mathrm{GL}_I(\widehat{\mathcal O}_E)`$, with $`I`$ the matrix index set, the image of the general linear group over the integral finite adeles. Let $`O`$ be the integral subring of $`A_T`$; the level-one subgroup $`\Gamma_{J_{A_T}}(1)`$, the principal congruence subgroup taken with respect to the subring $`O`$, consists of unitary matrices whose matrices and inverses have entries in $`O`$. No nonemptiness assumption on $`T`$ is imposed.

## Proof

Write $`J_f=J_{\mathbb A_{E,f}}`$, and let $`\Gamma_{J_f}(1)`$ be the principal congruence subgroup taken with respect to $`\widehat{\mathcal O}_E`$. By the definition of $`K^{\mathrm{lat}}`$ and the fact that the unitary level-one subgroup consists of integral invertible matrices,
```math
K^{\mathrm{lat}}=\Gamma_{J_f}(1).
```
Indeed, both are the subgroup of $`G^{\mathrm{lat}}_f`$ obtained by restricting $`\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ to this unitary group.

Apply the [local criterion for membership in an adelic unitary level](grh_mem_unitary_level_iff.md) with the unit $`u=1`$. Its additional hypothesis is that the underlying element of $`u^{-1}`$ belongs to the ring $`\mathbb A_{E,f}^{\mathrm{int},T}`$ of finite adeles integral away from $`T`$. Since $`1^{-1}=1`$ and $`\mathbb A_{E,f}^{\mathrm{int},T}`$ is a subring, this hypothesis holds. The lemma therefore gives
```math
x\in\Gamma_{J_f}(1)
\quad\Longleftrightarrow\quad
x\text{ is integral outside }T\ \land\ x_T\in\Gamma_{J_{A_T}}\bigl(1_T\bigr),
```
where $`1_T`$ is the image of the unit $`1`$ under the evaluation at the places in $`T`$, $`a\mapsto a_T`$. This ring homomorphism preserves $`1`$, so its induced homomorphism on units sends the unit $`1`$ to $`1`$. Substituting this and the preceding subgroup identity gives the asserted equivalence. Finally, the entrywise characterization of the integral general linear group identifies membership in each integral general linear group with entrywise integrality of both the matrix and its inverse, justifying the stated interpretation of the two integrality conditions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalToLocal.lean#L96-L97)

```lean
lemma mem_latStabilizer_iff : x ∈ S.latStabilizer ↔ S.IsIntegralOff T x ∧ S.toPlaces T x ∈
  unitaryLevel O 1 _ := by simp [latStabilizer, ← unitaryLevel_one, mem_unitaryLevel_iff (T := T)]
```
