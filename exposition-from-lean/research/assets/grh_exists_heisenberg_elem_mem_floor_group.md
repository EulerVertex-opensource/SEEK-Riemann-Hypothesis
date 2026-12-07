---
type: lemma
title: "Heisenberg correction to the next floor subgroup"
status: draft
source:
  kind: note
depends_on: [grh_exists_col_eq_heisenberg_elem, grh_heisenberg_elem_mem_floor_unipotent, grh_mem_floor_group, grh_unipotent_below_le_unitri_group, grh_unitri_group_dual_row, grh_mem_unitri_group, grh_floor_group_apply]
uses_definitions: [grh_heisenberg_elem, grh_e_star, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_heisenbergElem_mem_floorGroup"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "161-167"
  statement_hash: "985e50164a0a"
  proof_hash: "9ef19d3ca861"
---

## Statement

Let $`A`$ be a commutative ring with involution $`r\mapsto\bar r`$ and a chosen element $`\tau`$ satisfying $`\tau+\bar\tau=1`$. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ for the middle index set and $`I=\{0,\ldots,\rho-1\}\sqcup M\sqcup\{0,\ldots,\rho-1\}`$ for the full basis index set. Denote the indices in the first and last blocks by $`i_b`$ and $`i_b^*`$, respectively. Let $`T`$ be an $`M\times M`$ matrix over $`A`$. Assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, with middle block $`T`$ and identity blocks pairing the first and last blocks, is Hermitian and invertible. Put $`G=U(J_T)=\{g\in\mathrm{GL}_I(A):g^{\mathrm H}J_Tg=J_T\}`$ and $`h(u,w)=\bar u^{\mathsf T}J_Tw`$.

The floor $`f`$ takes the value $`b`$ on $`i_b`$ and $`i_b^*`$, the value $`\rho`$ on $`z`$, and the value $`\rho+1`$ on $`\kappa`$. The level $`\lambda`$ takes the values $`b`$ on $`i_b`$, $`\rho`$ on $`M`$, and $`2\rho-b`$ on $`i_b^*`$. For $`\ell\in\mathbb N`$, let $`H_\ell`$ be the subgroup of $`G`$ fixing every coordinate vector $`e_j`$ with $`f(j)<\ell`$. Let $`Q_\ell`$ be the subgroup of $`G`$ consisting of matrices $`s`$ with $`s_{ij}=\delta_{ij}`$ whenever $`\lambda(j)\le\lambda(i)`$ and either $`\max\{f(j),\lambda(j)\}<\ell`$ or $`\rho+1<\ell`$.

Fix $`a\in\{0,\ldots,\rho-1\}`$ and $`g\in G`$. If $`g\in Q_{a+1}\cap H_a`$, then there exists a pair $`p=(v_0,\beta)`$, with $`v_0\colon\{j\in I:a+1\le f(j)\}\to A`$ and $`\bar\beta=-\beta`$, such that $`g^{-1}\nu_a(p)\in H_{a+1}`$. Here $`v`$ is the extension of $`v_0`$ by zero to $`I`$, $`x=e_{i_a}`$, and $`\nu_a(p)`$ is the [Heisenberg element](../definitions/grh_heisenberg_elem.md) acting by

```math
w\longmapsto w-h(v,w)x+h(x,w)\bigl(v-(\tau h(v,v)-\beta)x\bigr).
```

## Proof

By the [dual-row lemma](grh_unitri_group_dual_row.md), applied to $`g\in Q_{a+1}`$ with $`a< a+1`$, the entry $`g_{i_a^*,i_a^*}`$ is $`1`$, since $`i_a^*`$ is distinct from every $`i_b^*`$ with $`b< a`$. As $`g\in H_a`$ and $`f(i_a^*)=a`$, the [normalized-column lemma](grh_exists_col_eq_heisenberg_elem.md) applies with column $`i_a^*`$ and scalar $`1`$. It yields $`p`$ with $`ge_{i_a^*}=\nu_a(p)e_{i_a^*}`$.

For this floor $`a<\rho`$ and parameter $`p`$, [Heisenberg membership in the floor unipotent subgroup](grh_heisenberg_elem_mem_floor_unipotent.md) gives $`\nu_a(p)\in H_a\cap\mathcal N_{< a+1}`$. The [inclusion of the floor-truncated unipotent subgroup](grh_unipotent_below_le_unitri_group.md), applied with both indices equal to $`a+1`$, gives $`\mathcal N_{< a+1}\subseteq Q_{a+1}`$. Thus $`g`$ and $`\nu_a(p)`$ both lie in the subgroup $`Q_{a+1}\cap H_a`$, and so does $`k=g^{-1}\nu_a(p)`$. The column equality gives $`ke_{i_a^*}=e_{i_a^*}`$.

By the [entrywise criterion for the floor subgroup](grh_mem_floor_group.md), it remains to check that the columns of floor $`< a+1`$ agree with the identity. Those of floor $`< a`$ already do because $`k\in H_a`$. Since $`a<\rho`$, the only columns of floor $`a`$ are $`i_a^*`$, already checked, and $`i_a`$. For each row of level at least $`a`$, the [entrywise criterion for the unitriangular subgroup](grh_mem_unitri_group.md) applies to $`k\in Q_{a+1}`$ and column $`i_a`$, whose floor and level both equal $`a`$. Each row of level below $`a`$ is $`i_b`$ with $`b< a`$, so its floor is below both $`a`$ and $`\rho`$. The [identity-entry criterion for low-floor hyperbolic rows](grh_floor_group_apply.md) then applies to $`k\in H_a`$ and gives the remaining entries. Hence $`k\in H_{a+1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L161-L167)

```lean
/-- For a < ϱ and g in Q_{a+1} ∩ H_a, there is a Heisenberg element ν(v, β) of floor a such that
g⁻¹ν(v, β) lies in H_{a+1}. -/
lemma exists_heisenbergElem_mem_floorGroup (h : g ∈ unitriGroup (a + 1) ⊓ GT a) : ∃ p,
  g⁻¹ * heisenbergElem a p ∈ GT (a + 1) := (exists_col_eq_heisenbergElem (eStar a) 1 h.2 rfl
  (by grind [unitriGroup_dual_row h.1, one_apply_eq])).imp fun p f ↦ mem_floorGroup.2 fun i j _ ↦ by
  have := mul_mem (inv_mem h) ⟨unipotentBelow_le_unitriGroup
    (heisenbergElem_mem_floorUnipotent a p).2, (heisenbergElem_mem_floorUnipotent ..).1⟩
  by_cases j = eStar a; simpa [↓mulVec_mulVec, *] using congr((g⁻¹ *ᵥ $f) i).symm
  grind [level_le_or_exists_dual, mem_inf, Fin.ext_iff]
```
