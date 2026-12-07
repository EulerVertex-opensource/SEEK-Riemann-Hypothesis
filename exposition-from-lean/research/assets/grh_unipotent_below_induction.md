---
type: lemma
title: "Induction on the unipotent subgroups below each floor"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_zero, grh_exists_floor_group_mul_unipotent_below, grh_unipotent_below_le_unitri_group]
uses_definitions: [grh_split_gram, grh_floor_of, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unipotentBelow_induction"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "199-203"
  statement_hash: "731d7ca6ed1a"
  proof_hash: "eee07b8ac246"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$ and a chosen element $`\tau\in A`$ satisfying $`\tau+\bar\tau=1`$. Fix a shape $`(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$. With the full index set arranged in blocks $`(e_i)_{0\le i<\varrho}`$, $`I_{\mathrm{mid}}`$, and $`(e_i^*)_{0\le i<\varrho}`$, let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md)

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix}.
```

Assume $`J_T`$ is Hermitian and invertible. Let $`G=U(J_T)`$ be the group of invertible matrices $`g`$ over $`A`$ on the full index set satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ denotes conjugate transpose. Write $`\mathrm{fl}(x)`$ and $`\mathrm{lev}(x)`$ for the [floor](../definitions/grh_floor_of.md) and [level](../definitions/grh_fi_level.md) of an index $`x`$. The pairs $`(\mathrm{fl}(x),\mathrm{lev}(x))`$ are $`(i,i)`$ for $`e_i`$, $`(i,2\varrho-i)`$ for $`e_i^*`$, $`(\varrho,\varrho)`$ for $`z`$, and $`(\varrho+1,\varrho)`$ for each index of $`\kappa`$.

For each $`j\in\mathbb N`$, let $`H_j`$ be the subgroup of $`G`$ whose columns indexed by $`x`$ with $`\mathrm{fl}(x)< j`$ agree with the corresponding identity columns. Put $`\mathrm{lev}_j(x)=\mathrm{lev}(x)`$ if $`\mathrm{fl}(x)< j`$ and $`\mathrm{lev}_j(x)=\varrho`$ otherwise. Let $`\mathcal N_{< j}`$ be the subgroup of $`G`$ consisting of matrices $`g`$ with $`g_{xy}=\delta_{xy}`$ whenever $`\mathrm{lev}_j(x)\ge\mathrm{lev}_j(y)`$, and set $`\mathcal N_j=H_j\cap\mathcal N_{< j+1}`$.

Let $`C`$ be a predicate on $`\mathbb N\times G`$. Assume $`C(0,1)`$ and suppose that for every $`j\in\mathbb N`$, every $`\gamma\in\mathcal N_j`$, and every $`\nu\in G`$, the implication $`C(j,\nu)\Rightarrow C(j+1,\gamma\nu)`$ holds. Then for every $`j\in\mathbb N`$ and every $`s\in\mathcal N_{< j}`$, one has $`C(j,s)`$.

## Proof

First show that $`\mathcal N_{< j}\subseteq\mathcal N_{< j+1}`$ for every $`j`$. For $`j\le\varrho`$, let $`c_j`$ be the map on natural numbers that sends every value in $`[j,2\varrho-j]`$ to $`\varrho`$ and fixes every other value. It is nondecreasing because $`\varrho`$ lies in the interval. We have $`\mathrm{lev}_j=c_j\circ\mathrm{lev}_{j+1}`$. Indeed, hyperbolic indices of floor $`i< j`$ retain their levels $`i`$ or $`2\varrho-i`$ at both stages, and those levels are outside the interval. Any hyperbolic index of floor $`j`$ has level $`j`$ or $`2\varrho-j`$ at stage $`j+1`$ and level $`\varrho`$ at stage $`j`$. All remaining indices have level $`\varrho`$ at both stages. For $`j>\varrho`$, the two level functions agree because all hyperbolic indices already retain their levels and all middle indices have level $`\varrho`$. In either case, $`\mathrm{lev}_{j+1}(x)\ge\mathrm{lev}_{j+1}(y)`$ implies $`\mathrm{lev}_j(x)\ge\mathrm{lev}_j(y)`$. Thus every identity-entry condition defining $`\mathcal N_{< j+1}`$ is satisfied by every element of $`\mathcal N_{< j}`$.

Proceed by induction on $`j`$. Since every floor is nonnegative, $`\mathrm{lev}_0`$ is constant. The defining conditions for $`\mathcal N_{<0}`$ force each entry to equal the corresponding identity entry, so the base case follows from $`C(0,1)`$.

Suppose $`C(j,\nu)`$ holds for every $`\nu\in\mathcal N_{< j}`$ and take $`s\in\mathcal N_{< j+1}`$. The [inclusion of the floor-truncated unipotent subgroup in the frame unitriangular subgroups](grh_unipotent_below_le_unitri_group.md), with source index $`j+1`$ and target index $`j`$, puts $`s`$ in $`Q_j`$, the subgroup unitriangular on the first $`j`$ frame vectors. The [factorization into a floor subgroup and a unipotent subgroup](grh_exists_floor_group_mul_unipotent_below.md) at index $`j`$ then gives $`\gamma\in H_j`$ and $`\nu\in\mathcal N_{< j}`$ with $`s=\gamma\nu`$. By the inclusion just proved, $`\nu\in\mathcal N_{< j+1}`$. Since this subgroup contains both $`s`$ and $`\nu`$, it contains $`s\nu^{-1}=\gamma`$. Hence $`\gamma\in H_j\cap\mathcal N_{< j+1}=\mathcal N_j`$. The induction hypothesis gives $`C(j,\nu)`$, and the assumed implication gives $`C(j+1,\gamma\nu)`$. Substituting $`s=\gamma\nu`$ yields $`C(j+1,s)`$, completing the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L199-L203)

```lean
/-- Induction on the groups 𝒩_{<j}, for a hermitian invertible Gram matrix: if C 0 1 holds, and
C j ν implies C (j+1) (γν) for all γ in 𝒩_j, then C j s holds for every s in 𝒩_{<j}. -/
lemma unipotentBelow_induction {C : ℕ → T.G → Prop} (o : C 0 1) (h : ∀ j, ∀ γ ∈ floorUnipotent j,
  ∀ ν, C j ν → C (j + 1) (γ * ν)) j : ∀ s ∈ unipotentBelow j, C j s :=
  j.rec (fun _ k ↦ by simpa [eq_one_of_mem_floorGroup_inf ⟨floorGroup_zero.ge ⟨⟩, k⟩]) fun j i _ k ↦
  (exists_floorGroup_mul_unipotentBelow (unipotentBelow_le_unitriGroup k)).elim fun _ ⟨a, _, b, e⟩ ↦
  e ▸ h j _ ⟨a, (mul_mem_cancel_right (by grind : _ ∈ unipotentBelow _)).1 (e ▸ k)⟩ _ (i _ b)
```
