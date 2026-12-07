---
type: lemma
title: "Unfolding an orbit sum over the image of a stabilizer"
status: draft
source:
  kind: note
depends_on: [lib_quotient_integral_formula, grh_integral_tsum_block]
uses_definitions: [grh_subgroup_qms]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "integral_tsum_orbit"
  module: "Lib.Adelic.QuotientMeasure.CocompactIntegrable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean"
  lines: "132-136"
  statement_hash: "66e3bfdaaacd"
  proof_hash: "b8e7c1842d00"
---

## Statement

Let $`\Lambda`$ be a group and let $`G`$ be a second-countable, locally compact Hausdorff topological group equipped with its Borel measurable structure. Let $`Y`$ be a countable set with a left action of $`\Lambda`$. Let $`i\colon\Lambda\to G`$ be an injective group homomorphism, let $`\Gamma,S\le G`$ with $`\Gamma`$ discrete in the induced topology, and assume $`i(\Lambda)=\Gamma`$. Let $`\mu`$ be a Haar measure on $`G`$, let $`D\subseteq Y`$, and let $`k\colon Y\times G\to\mathbb C`$. Assume that $`x\mapsto k(z,x)`$ is measurable for every $`z\in Y`$ and that

```math
k(\gamma\cdot z,i(\gamma)x)=k(z,x)
\qquad(\gamma\in\Lambda,\ z\in Y,\ x\in G).
```

For a subgroup $`N\le G`$, write $`\beta_N\mu`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) on $`G`$ obtained by weighting $`\mu`$ by the chosen cutoff for the left action of $`N`$ with counting measure.

Let $`y\in Y`$ satisfy $`i(\mathrm{Stab}_\Lambda(y))=S`$ and assume that, for every $`z\in Y`$, $`z\in D`$ if and only if $`y\in\Lambda\cdot z`$. Then $`k(y,sx)=k(y,x)`$ for every $`s\in S`$ and $`x\in G`$. Furthermore, if

```math
\int_G \sum_{z\in Y}\lVert k(z,x)\rVert\,d(\beta_\Gamma\mu)(x)<\infty
\qquad\text{or}\qquad
k(y,\cdot)\in L^1(G,\beta_S\mu),
```

then $`k(y,\cdot)\in L^1(G,\beta_S\mu)`$ and both identities hold:

```math
\int_G \left(\sum_{z\in D}k(z,x)\right)\,d(\beta_\Gamma\mu)(x)
=\int_G k(y,x)\,d(\beta_S\mu)(x),
```

```math
\sum_{z\in D}\left(\int_G k(z,x)\,d(\beta_\Gamma\mu)(x)\right)
=\int_G k(y,x)\,d(\beta_S\mu)(x).
```

Here $`L^1`$ means integrability of the given function. The norm sum and its integral are taken in the extended nonnegative reals. Complex sums and Bochner integrals use the conventions with value zero for a nonsummable family or a nonintegrable integrand, respectively.

## Proof

We derive this from [the block form of the unfolding identity](grh_integral_tsum_block.md), applied with the one-point block $`C=\{y\}`$. That result contains the passage from the [quotient integral formula](../library/deitmar_harmonic_analysis/assets/lib_quotient_integral_formula.md) to cutoff-weighted measures, and the orbit $`D`$ in the abstract $`\Lambda`$-set $`Y`$ plays the role of the cosets.

First, for $`s\in S`$ write $`s=i(\gamma)`$ with $`\gamma\in\mathrm{Stab}_\Lambda(y)`$. Then $`k(y,sx)=k(\gamma\cdot y,i(\gamma)x)=k(y,x)`$.

Next we check the hypotheses of the block result. We have $`S=i(\mathrm{Stab}_\Lambda(y))\le i(\Lambda)=\Gamma`$. For $`\gamma\in\Lambda`$, $`\gamma\cdot y\in C`$ means $`\gamma\in\mathrm{Stab}_\Lambda(y)`$, which by injectivity of $`i`$ is equivalent to $`i(\gamma)\in S`$. For $`z\in Y`$, there is $`\gamma`$ with $`\gamma\cdot z\in C`$ exactly when $`y\in\Lambda\cdot z`$, that is, when $`z\in D`$. The measurability and invariance of $`k`$ are assumed.

Finally, the integrability hypotheses match. If $`\int_G\sum_{z\in Y}\lVert k(z,x)\rVert\,d(\beta_\Gamma\mu)(x)<\infty`$, then the smaller integral with the sum over $`D\subseteq Y`$ is finite. If $`k(y,\cdot)\in L^1(G,\beta_S\mu)`$, then $`\int_G\sum_{z\in C}|k(z,x)|\,d(\beta_S\mu)(x)=\int_G|k(y,x)|\,d(\beta_S\mu)(x)<\infty`$. In either case the block result applies. Since $`\sum_{z\in C}k(z,x)=k(y,x)`$, its conclusions are the integrability of $`k(y,\cdot)`$ for $`\beta_S\mu`$ and the two stated identities.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/CocompactIntegrable.lean#L132-L136)

```lean
/-- Unfolding over the orbit D of y, for Λ ≅ Γ discrete, S the stabiliser's image, k measurable,
equivariant. If ∫_{Γ\G} Σ_{z∈Y} |k_z| < ∞ or k_y is integrable on S\G, then it is, and
∫_{S\G} k_y = ∫_{Γ\G} Σ_{z∈D} k_z, also termwise. -/
lemma integral_tsum_orbit {y} (hy : (stabilizer Λ y).map i = S) (hD : ∀ z, z ∈ D ↔ y ∈ orbit Λ z) :
  S.FixesLeft (k y) ∧ (∫⁻ x, tsum (‖k · x‖ₑ) ∂Γ.qms μ < ∞ ∨ Integrable (k y) (S.qms μ) → Integrable
    (k y) (S.qms μ) ∧ ∫ x, ∑' z : D, k z x ∂Γ.qms μ = (S.qms μ)[k y] ∧ ∑' z : D, (Γ.qms μ)[k z] =
    (S.qms μ)[k y]) := ⟨by subst hy; simp_all; grind, (by convert (integral_tsum_block hi (C := {y})
  (h := ·) ..) <;> aesop_cat) ∘ Or.imp (by grw [← ·, ← tsum_comp_le_tsum_of_injective]; simp) (·.2)⟩
```
