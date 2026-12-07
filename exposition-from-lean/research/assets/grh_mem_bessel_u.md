---
type: lemma
title: "Entrywise criterion for membership in the Bessel unipotent subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fi_level, grh_split_gram, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_besselU"
  module: "Lib.General.LinearAlgebra.ColumnLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ColumnLattices.lean"
  lines: "70-71"
  statement_hash: "1a00852e991f"
  proof_hash: "0f65562c36df"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`\mu=\kappa\sqcup\{*\}`$ and $`I=\mathrm{Fin}(\rho)\sqcup(\mu\sqcup\mathrm{Fin}(\rho))`$, where $`\mathrm{Fin}(\rho)=\{r\in\mathbb N:r<\rho\}`$. Let $`\mathrm{lev}:I\to\mathbb N`$ be the [level function](../definitions/grh_fi_level.md), equal to $`r`$ on the first copy of $`\mathrm{Fin}(\rho)`$, $`\rho`$ on the middle block, and $`2\rho-r`$ on the last copy of $`\mathrm{Fin}(\rho)`$. The last formula uses natural-number subtraction, which is untruncated here since $`r<\rho`$. Let $`T`$ be any $`\mu\times\mu`$ matrix over $`A`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity pairings between the first and last blocks. Let $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ is the conjugate transpose, and let $`\mathsf U`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md) of $`U(J_T)`$, the restriction to $`U(J_T)`$ of the block upper unitriangular subgroup $`N_{\mathrm{lev}}(A)`$ for $`\mathrm{lev}`$. For every $`x\in U(J_T)`$, writing $`x_{ij}`$ for its underlying matrix entries, one has
```math
x\in \mathsf U\quad\Longleftrightarrow\quad\forall i,j\in I,\quad \mathrm{lev}(j)\le\mathrm{lev}(i)\ \Longrightarrow\ x_{ij}=\delta_{ij},
```
where $`\delta_{ij}`$ is the $`(i,j)`$ entry of the identity matrix over $`A`$.

## Proof

This unfolds the definitions: $`\mathsf U`$ is the preimage of $`N_{\mathrm{lev}}(A)`$ under the inclusion $`U(J_T)\hookrightarrow\mathrm{GL}_I(A)`$, and a matrix lies in $`N_{\mathrm{lev}}(A)`$ exactly when it agrees with the identity at every pair $`(i,j)`$ with $`\mathrm{lev}(i)\ge\mathrm{lev}(j)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ColumnLattices.lean#L70-L71)

```lean
lemma mem_besselU : x ∈ T.besselU ↔ ∀ i j, FI.level j ≤ FI.level i → x.1 i j =
  (1 : Matrix ..) i j := .rfl
```
