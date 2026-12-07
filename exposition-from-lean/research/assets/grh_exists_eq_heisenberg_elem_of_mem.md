---
type: lemma
title: "Every element of a floor unipotent subgroup is a Heisenberg element"
status: draft
source:
  kind: note
depends_on: [grh_eq_one_of_mem_floor_group_inf, grh_exists_heisenberg_elem_mem_floor_group, grh_heisenberg_elem_mem_floor_unipotent, grh_unipotent_below_le_unitri_group]
uses_definitions: [grh_floor_unipotent, grh_heisenberg_elem, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_eq_heisenbergElem_of_mem"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "206-209"
  statement_hash: "95f290d08c9d"
  proof_hash: "d912adb675f8"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$. Let $`\mathfrak s`$ be a shape, consisting of $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Fix $`\tau\in A`$ with $`\tau+\bar\tau=1`$. Let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{z\}`$. Write $`I`$ for the full basis index set, obtained by adjoining the indices of $`e_1,\ldots,e_\varrho`$ and $`e_1^*,\ldots,e_\varrho^*`$ to $`\kappa\sqcup\{z\}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and hyperbolic blocks pairing $`e_j`$ with $`e_j^*`$. Set $`G=U(J_T)=\{M\in\mathrm{GL}_I(A):M^*J_TM=J_T\}`$, where $`M^*`$ denotes conjugate transpose.

Take $`a\in\{0,\ldots,\varrho-1\}`$ and $`g\in G`$, and assume that $`J_T`$ is Hermitian and invertible. For a natural number $`l`$, let $`H_l`$ be the subgroup of $`G`$ fixing each basis vector of floor less than $`l`$. Let $`\mathcal N_{< l}`$ be the subgroup of $`G`$ that is block upper unitriangular for the levels obtained by replacing the level of each index of floor at least $`l`$ by $`\varrho`$. The levels of $`e_{j+1}`$ and $`e_{j+1}^*`$ are $`j`$ and $`2\varrho-j`$, respectively, for $`0\le j<\varrho`$, and the middle indices have level $`\varrho`$. The floors of $`e_{j+1}`$ and $`e_{j+1}^*`$ are both $`j`$, the floor of $`z`$ is $`\varrho`$, and the indices in $`\kappa`$ have floor $`\varrho+1`$. The [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) is $`\mathcal N_a=H_a\cap\mathcal N_{< a+1}`$.

If $`g\in\mathcal N_a`$, there exist a function $`f:I_{\ge a+1}\to A`$, where $`I_{\ge a+1}=\{i\in I:\mathrm{fl}(i)\ge a+1\}`$ and $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md), and a scalar $`\beta\in A`$ with $`\bar\beta=-\beta`$ such that $`g=\nu_a(f,\beta)`$. Here $`\nu_a(f,\beta)`$ is the [Heisenberg element](../definitions/grh_heisenberg_elem.md), the unitary element defined as follows. Extend $`f`$ by zero to a column $`v\in A^I`$, set $`x=e_{a+1}`$ and $`\sigma=\tau h(v,v)-\beta`$, and write $`h(y,w)=y^*J_Tw`$. Then $`\nu_a(f,\beta)`$ acts on a column $`w`$ by

```math
w\longmapsto w+h(-v,w)x-h(x,w)(-v+\sigma x).
```

## Proof

Since $`\mathcal N_{< a+1}`$ lies in $`Q_{a+1}`$, we have $`g\in Q_{a+1}\cap H_a`$, and the [Heisenberg correction to the next floor subgroup](./grh_exists_heisenberg_elem_mem_floor_group.md) gives $`(f,\beta)`$ with $`d=g^{-1}\nu_a(f,\beta)\in H_{a+1}`$. As $`\nu_a(f,\beta)\in\mathcal N_a`$, also $`d\in\mathcal N_{< a+1}`$, and $`H_{a+1}\cap\mathcal N_{< a+1}=\{1\}`$ by the trivial intersection of the floor subgroup with the block unitriangular subgroup; hence $`g=\nu_a(f,\beta)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L206-L209)

```lean
/-- For a < ϱ, every element of 𝒩_a is a Heisenberg element ν(v, β) of floor a. -/
lemma exists_eq_heisenbergElem_of_mem (h : g ∈ floorUnipotent a) : ∃ p, g = heisenbergElem a p :=
  (exists_heisenbergElem_mem_floorGroup ⟨unipotentBelow_le_unitriGroup h.2, h.1⟩).imp fun p e
  ↦ inv_mul_eq_one.1 (eq_one_of_mem_floorGroup_inf ⟨e,
  (mul_mem (inv_mem h) (heisenbergElem_mem_floorUnipotent ..)).2⟩ (by simp))
```
