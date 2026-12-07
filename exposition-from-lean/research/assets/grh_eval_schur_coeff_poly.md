---
type: lemma
title: "Evaluation of the Schur coefficient polynomial"
status: draft
source:
  kind: note
depends_on: [grh_map_schur]
uses_definitions: [grh_weyl_index, grh_schur_coeff_poly, grh_schur_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eval_schurCoeffPoly"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "102-104"
  statement_hash: "bf1d290d9c13"
  proof_hash: "847b0e6337a6"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and write $`\Phi`$ for its set of infinite places. Let $`n,n'`$ be finite index sets, let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, and let $`\bar e,e\colon\Phi\to\mathbb Z`$. Assume $`|n|<|n'|`$ and, for every $`\tau\in\Phi`$, assume that $`\kappa_\tau(h)=0`$ for every natural number $`h`$ with $`|n|< h<|n'|`$ and that $`e(\tau)=\bar e(\tau)+\kappa_\tau(|n|)`$, with the natural number on the right viewed as an integer.

Write $`I_m=I_{m,\kappa}`$ for $`m=n,n'`$, the [index set of families of chosen standard fillings](../definitions/grh_weyl_index.md). An element of $`I_m`$ chooses at each $`\tau`$ a filling from the chosen standard set with rows indexed by $`m`$ and $`\kappa_\tau(h)`$ columns of height $`h`$ for each $`h<|m|`$. Write $`S_\kappa`$ for the [Schur matrix](../definitions/grh_schur_2.md) construction. Put $`J=\Phi\times(n'\times n)`$ and let $`\mathcal X_\tau`$ be the $`n'\times n`$ matrix with entries $`X_{\tau,b,a}`$ in $`\mathbb C[X_j\mid j\in J]`$.

For every $`z\colon J\to\mathbb C`$, $`A\colon I_{n'}\to\mathbb C`$, and $`\xi\colon I_n\to\mathbb C`$, set $`Z_\tau(b,a)=z(\tau,(b,a))`$. Let $`P_{A,\xi}=A^{\mathsf T}S_\kappa(\mathcal X)\xi`$ be the [Schur coefficient polynomial](../definitions/grh_schur_coeff_poly.md), with the entries of $`A`$ and $`\xi`$ embedded as constant polynomials. Then

```math
\mathrm{ev}_z(P_{A,\xi})=A^{\mathsf T}S_\kappa(Z)\xi.
```

Here $`\mathrm{ev}_z`$ sends $`X_j`$ to $`z(j)`$, and the pairing on the right is bilinear over $`\mathbb C`$.

## Proof

The hypotheses on $`\kappa`$ say that $`n'`$ fits $`n`$, so the Schur matrix construction commutes entrywise with the ring homomorphism $`\mathrm{ev}_z`$, which therefore sends $`S_\kappa(\mathcal X)`$ to $`S_\kappa(Z)`$. Since $`\mathrm{ev}_z`$ also fixes constants and preserves sums and products, it sends $`P_{A,\xi}`$ to $`A^{\mathsf T}S_\kappa(Z)\xi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L102-L104)

```lean
lemma eval_schurCoeffPoly z (A : WeylIndex n' κ → ℂ) (ξ : WeylIndex n κ → ℂ) :
  eval z (schurCoeffPoly A ξ) = A ⬝ᵥ schur κ (fun τ ↦
  of (z ⟨τ, ·, ·⟩)) *ᵥ ξ := by simp [schurCoeffPoly, entrywise, map_schur hκ.1]
```
