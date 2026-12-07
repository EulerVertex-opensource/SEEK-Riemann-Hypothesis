---
type: lemma
title: "Contraction of the Schur Jet Matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_fischer_pairing, grh_schur_jet, grh_schur_coeff_poly, grh_weyl_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "dotProduct_schurJet_mulVec"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "91-92"
  statement_hash: "5178bab0ef1d"
  proof_hash: "8caf5eadd056"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`n,n'`$ be finite index sets. Write $`\Phi`$ for the set of infinite places of $`E`$ and $`\Sigma=\Phi\times(n'\times n)`$ for the variable index set. Fix any $`\kappa:\Phi\to\mathbb N\to\mathbb N`$. Put $`I=I_{n',\kappa}`$ and $`J=I_{n,\kappa}`$, the [index sets of families of chosen standard fillings](../definitions/grh_weyl_index.md). For a row set $`m`$, this index set consists of families choosing at each place $`\tau`$ a filling from the chosen standard tableau set for rows $`m`$, heights below $`|m|`$, and column multiplicities $`\kappa(\tau)`$. For every $`A:I\to\mathbb C`$, every $`\xi:J\to\mathbb C`$, and every formal power series $`F\in\mathbb C[[X_\sigma\mid\sigma\in\Sigma]]`$, one has

```math
A\cdot\bigl(\mathcal J_{\kappa}(F)\,\xi\bigr)
=\bigl(A^{\mathsf T}S_\kappa(\mathcal X)\,\xi\bigr)(\partial)F\big\rvert_0.
```

Here $`\mathcal J_\kappa`$ is the [Schur jet matrix](../definitions/grh_schur_jet.md), $`A^{\mathsf T}S_\kappa(\mathcal X)\,\xi`$ is the [Schur coefficient polynomial](../definitions/grh_schur_coeff_poly.md) in the variable matrices $`\mathcal X`$, and $`P(\partial)F\rvert_0`$ is the [jet](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) of $`F`$ along the polynomial $`P`$. The dot product is the bilinear sum of coordinate products, with no complex conjugation.

## Proof

The jet $`P\mapsto P(\partial)F\rvert_0`$ is complex-linear in $`P`$, and the entries of $`\mathcal J_\kappa(F)`$ are the jets of the entries of $`S_\kappa(\mathcal X)`$. Expanding $`A^{\mathsf T}S_\kappa(\mathcal X)\,\xi`$ as a finite linear combination $`\sum_{i,j}A(i)\xi(j)S_\kappa(\mathcal X)_{ij}`$ and applying the jet gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L91-L92)

```lean
lemma dotProduct_schurJet_mulVec F : A ⬝ᵥ schurJet κ F *ᵥ ξ = jet ℂ (schurCoeffPoly A ξ) F := by
  simp [schurCoeffPoly, schurJet, entrywise, C_mul', mul_comm]
```
