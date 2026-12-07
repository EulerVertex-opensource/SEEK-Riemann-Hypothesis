---
type: lemma
title: "Entrywise alternative for left multiplication by the Bessel unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_apply_inr_of_mem_bessel_u, grh_floor_group_apply]
uses_definitions: [grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselH_apply_eq_or"
  module: "Lib.Adelic.Poincare.BesselSubgroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/BesselSubgroup.lean"
  lines: "65-66"
  statement_hash: "eb68890dbe12"
  proof_hash: "5f580daebe46"
---

## Statement

Let $`R`$ be a commutative ring with involution. Fix a shape $`\mathfrak s=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$ and let $`I`$ be the disjoint union of the indices $`e_a`$ for $`a\in\{0,\ldots,\rho-1\}`$, the middle indices $`M`$, and the indices $`e_a^*`$ for $`a\in\{0,\ldots,\rho-1\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`R`$. In this block order put
```math
J=\begin{pmatrix}0&0&I_\rho\\0&T&0\\I_\rho&0&0\end{pmatrix},
\qquad G(T)=\{g\in\mathrm{GL}_I(R):g^\dagger Jg=J\},
```
where $`g^\dagger`$ denotes conjugate transpose. The [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ of $`G(T)`$ consists of the matrices that are block upper triangular with identity diagonal blocks for the levels $`a`$ on $`e_a`$, $`\rho`$ on $`M`$, and $`2\rho-a`$ on $`e_a^*`$. The Bessel middle subgroup $`\mathsf H`$ consists of the elements of $`G(T)`$ that fix the coordinate vectors indexed by every $`e_a`$, every $`e_a^*`$, and $`z`$.

Let $`h,u\in G(T)`$ and assume $`u\in\mathsf U`$ and $`h\in\mathsf H`$. Then for every $`i,j\in I`$, the underlying matrix entries satisfy
```math
h_{ij}=(uh)_{ij}\quad\text{or}\quad h_{ij}=\delta_{ij},
```
where $`\delta_{ij}`$ is the $`(i,j)`$ entry of the identity matrix over $`R`$.

## Proof

If $`j\notin\kappa`$, column $`j`$ of $`h`$ is the fixed coordinate vector, so $`h_{ij}=\delta_{ij}`$. For $`j\in\kappa`$, unitarity of $`h`$ and $`he_b=e_b`$, $`he_b^*=e_b^*`$ give $`\langle e_b,he_j\rangle_J=\langle he_b,he_j\rangle_J=\langle e_b,e_j\rangle_J=0`$ and likewise for $`e_b^*`$, and since $`J`$ pairs $`e_b`$ with $`e_b^*`$, the entries of column $`j`$ in all rows $`e_a`$ and $`e_a^*`$ vanish, so again $`h_{ij}=\delta_{ij}`$ for such rows. Finally, for $`i\in M`$ and $`j\in\kappa`$, row $`i`$ of $`u\in\mathsf U`$ agrees with the identity row outside the columns $`e_a^*`$, where $`h_{e_a^*j}=0`$, so $`(uh)_{ij}=h_{ij}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/BesselSubgroup.lean#L65-L66)

```lean
lemma besselH_apply_eq_or (hu : u ∈ besselU) (hh : h ∈ besselH) : ∀ i j, h.1 i j = (u * h).1 i j ∨
  h.1 i j = (1 : Matrix ..) i j := by simp [floorGroup_apply hh, apply_inr_of_mem_besselU hu]
```
