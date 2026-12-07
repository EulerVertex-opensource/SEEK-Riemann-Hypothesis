---
type: lemma
title: "Entrywise criterion for membership in the Bessel subgroup $U^0$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fi_level, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_besselU0_iff_apply"
  module: "Lib.DiscreteSeries.Bessel.RealMeasures"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/RealMeasures.lean"
  lines: "23-24"
  statement_hash: "8be65aa7270b"
  proof_hash: "adf4f90ddd48"
---

## Statement

Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. The basis index set is

```math
I=\{0,\ldots,\rho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\},
```

where $`z`$ labels the extra middle basis vector. Let $`F\subseteq I`$ be the set of first-block indices together with $`z`$. Let $`\mathrm{lev}:I\to\mathbb N`$ be the [level function](../definitions/grh_fi_level.md), assigning level $`a`$ to index $`a`$ in the first block, level $`\rho`$ to every middle index, and level $`2\rho-a`$ to index $`a`$ in the last block. The last subtraction is nonnegative for every index of that block.

Let $`G_1=\{g\in\mathrm{GL}_I(\mathbb C):g^*J_{T_1}g=J_{T_1}\}`$, where $`J_{T_1}`$ pairs corresponding indices of the two outer blocks by identity blocks and has middle block $`\mathrm{diag}(I_\kappa,-1)`$. Write $`\mathsf U^0`$ for the subgroup of the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) of $`G_1`$ that fixes every basis vector indexed by $`F`$. For every $`u\in G_1`$,

```math
u\in\mathsf U^0\quad\Longleftrightarrow\quad
\forall i,j\in I,\quad
\bigl(\mathrm{lev}(j)\le\mathrm{lev}(i)\ \lor\ j\in F\bigr)\ \Longrightarrow\ u_{ij}=\delta_{ij},
```

where $`\delta_{ij}`$ is the $`(i,j)`$ entry of the identity matrix.

## Proof

By definition $`\mathsf U^0`$ is the intersection of $`\mathsf U`$, whose elements are exactly those $`u\in G_1`$ with $`u_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, with the subgroup of elements fixing each frame vector, that is, with $`u_{ij}=\delta_{ij}`$ for all $`i`$ whenever $`j\in F`$. Combining the two conditions gives the criterion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/RealMeasures.lean#L23-L24)

```lean
lemma mem_besselU0_iff_apply {u : 𝔰.G₁} : u ∈ besselU0 ↔ ∀ i j, level j ≤ level i ∨ j ∈ Set.range
  𝔰.besselFrame → u.1.1 i j = (1 : Matrix ..) i j := by simp_rw [or_imp, forall_and]; rfl
```
