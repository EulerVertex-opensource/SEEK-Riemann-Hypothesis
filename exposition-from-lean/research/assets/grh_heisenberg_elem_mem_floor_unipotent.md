---
type: lemma
title: "The Heisenberg element at floor a belongs to the floor unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_floor_group]
uses_definitions: [grh_heisenberg_elem, grh_floor_unipotent, grh_floor_of, grh_split_gram, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heisenbergElem_mem_floorUnipotent"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "133-134"
  statement_hash: "8a7fb950f246"
  proof_hash: "165d20ced1d4"
---

## Statement

Let $`A`$ be a commutative ring with involution $`t\mapsto\bar t`$. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set and $`k_0\in\kappa`$. Fix $`\tau\in A`$ with $`\tau+\bar\tau=1`$. The middle index set is $`\kappa\sqcup\{z\}`$, and the full index set $`B`$ consists of this middle set and two disjoint copies $`E_b,F_b`$ of the indices $`b\in\mathbb N`$ with $`b<\varrho`$. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ has $`\mathrm{fl}(E_b)=\mathrm{fl}(F_b)=b`$, $`\mathrm{fl}(z)=\varrho`$, and $`\mathrm{fl}(i)=\varrho+1`$ for $`i\in\kappa`$.

Let $`T`$ be a square matrix over $`A`$ on the middle index set, and let $`a\in\{0,\dots,\varrho-1\}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$, with identity blocks pairing $`E_b`$ and $`F_b`$ in both directions, and with all other blocks zero. Assume that $`J_T`$ is Hermitian and invertible. For every $`p=(w,\beta)`$ with $`w\colon\{i\in B:a+1\le \mathrm{fl}(i)\}\to A`$ and $`\bar\beta=-\beta`$, let $`v`$ be the extension of $`w`$ by zero to $`B`$. Put $`x=e_{E_a}`$, the coordinate vector at $`E_a`$, and $`c=\tau v^*J_Tv-\beta`$, where $`*`$ denotes conjugate transpose. The [Heisenberg element](../definitions/grh_heisenberg_elem.md) $`\nu_a(p)`$ is the element of $`U(J_T)=\{g\in\mathrm{GL}_B(A):g^*J_Tg=J_T\}`$ represented by the matrix

```math
M=1_B-x(v^*J_T)+(v-cx)(x^*J_T).
```

Then $`\nu_a(p)`$ lies in the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) $`\mathcal N_a=H_a\cap\mathcal N_{< a+1}`$. Here $`H_a`$ consists of the elements of $`U(J_T)`$ whose columns with $`\mathrm{fl}(j)< a`$ agree with the corresponding identity columns. The subgroup $`\mathcal N_{< a+1}`$ consists of the elements $`g\in U(J_T)`$ with $`g_{ij}=\delta_{ij}`$ whenever $`\lambda(j)\le\lambda(i)`$. The level $`\lambda(i)`$ is $`\varrho`$ if $`a+1\le \mathrm{fl}(i)`$ and is the [level](../definitions/grh_fi_level.md) $`d(i)`$ otherwise. The levels $`d`$ are $`b`$ on $`E_b`$, $`\varrho`$ on the middle indices, and $`2\varrho-b`$ on $`F_b`$.

## Proof

Write $`r=v^*J_T`$. The matrix formula gives $`M_{ij}-\delta_{ij}=-x_ir_j+(v_i-cx_i)\delta_{j,F_a}`$, and $`r_j=\overline{v_{j'}}=0`$ whenever $`\mathrm{fl}(j)\le a`$, where $`j'`$ is the opposite index, because $`v`$ vanishes in floors at most $`a`$. So $`M-1_B`$ is supported on the entries $`(E_a,j)`$ with $`\mathrm{fl}(j)\ge a+1`$ and $`(i,F_a)`$ with $`i=E_a`$ or $`\mathrm{fl}(i)\ge a+1`$; none lies in a column of floor below $`a`$, giving $`\nu_a(p)\in H_a`$, and each has $`\lambda(i)<\lambda(j)`$ (levels $`a<\varrho<2\varrho-a`$), giving $`\nu_a(p)\in\mathcal N_{< a+1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L133-L134)

```lean
/-- Every Heisenberg element ν(v, β) of floor a < ϱ lies in the group 𝒩_a = H_a ∩ 𝒩_{<a+1}. -/
lemma heisenbergElem_mem_floorUnipotent : heisenbergElem (T := T) a p ∈ floorUnipotent a := by
  constructor <;> simp [mem_floorGroup, mem_unipotentBelow, heisenbergElem] <;> grind [star_zero]
```
