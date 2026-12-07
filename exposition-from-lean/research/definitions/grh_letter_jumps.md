---
type: definition
title: "Jump set of a Kummer chart letter"
status: draft
depends_on: [lib_fontaine_theta, grh_letter_teich]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.letterJumps"
  module: "New.Lift.ExponentTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentTheorems.lean"
  lines: "44-45"
  statement_hash: "40cb0fb2658c"
  proof_hash: "f95d88b1d97c"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$. Let $`O`$ be a commutative $`\mathbb Z_p`$-algebra that is a discrete valuation ring of characteristic zero, finite and free over $`\mathbb Z_p`$, with finite quotients by nonzero ideals.

Write $`f`$ for the residue degree of $`k`$, and let $`\mathbb F_{p^f}^\times`$ be the multiplicative group of the subfield $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$ of the tilt of the ring of integers $`\mathcal O_C`$ of $`\mathbb C_p`$; its elements are the letters of $`k`$. Put $`q=|\mathbb F_{p^f}^\times|=p^f-1`$. Choose $`\zeta\in O`$ satisfying $`\zeta^q=1`$, and let $`U`$ assign a finite subset of $`\mathbb Z`$ to each $`\mathbb Z_p`$-algebra homomorphism $`g:O\to\mathbb C_p`$.

For $`i\in\mathbb F_{p^f}^\times`$, let $`[i]`$ be its [Teichmüller lift](grh_letter_teich.md), viewed in the chart subalgebra $`S`$ of $`A_{\inf}=W(\mathcal O^\flat)`$. Let $`\theta:A_{\inf}\to\mathcal O_C`$ be [Fontaine's map](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md) and $`\iota:\mathcal O_C\hookrightarrow\mathbb C_p`$ the inclusion. We write $`U_i`$ for the jump set of $`i`$, the finite subset of $`\mathbb Z`$ defined by

```math
U_i
=\{0\}\cup
\bigcup_{\substack{g\in\mathrm{Hom}_{\mathbb Z_p\text{-alg}}(O,\mathbb C_p)\\g(\zeta)=\iota(\theta([i]))}} U(g).
```

The indexing family of algebra homomorphisms is finite. If no homomorphism satisfies the displayed equality, the jump set is $`\{0\}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentTheorems.lean#L44-L45)

```lean
/-- For a letter i, the union of {0} and the finite sets U(g) over the Z_p-algebra maps g: O →
C_p with g(ζ) = θ(ω(i)). -/
noncomputable def KummerChart.letterJumps (U : (O →ₐ[ℤ_[p]] ℂ_[p]) → Finset ℤ) i :=
  insert 0 (Finset.biUnion {g | g ζ = ↑(theta (k.letterTeich i))} U)
```
