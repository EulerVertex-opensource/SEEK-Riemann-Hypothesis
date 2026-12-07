---
type: definition
title: "Local inner product over finite adelic vectors integral outside a set of places"
status: draft
depends_on: [grh_lattice_measure, grh_integral_box_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localInner"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "99-99"
  statement_hash: "9ee7659b2229"
  proof_hash: "05d1a8fbc494"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, which chooses a complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set and let $`S`$ be any subset of the finite places of $`E`$. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`\Lambda_{S^c}`$ be the integral box for the complement $`S^c`$ of $`S`$ in the finite places, the additive subgroup of $`(\mathbb A_{E,f})^n`$ consisting of vectors whose coordinates are integral at every finite place outside $`S`$. Let $`\mu_f`$ be the [additive Haar measure](grh_lattice_measure.md) on $`(\mathbb A_{E,f})^n`$ normalized by $`\mu_f(\widehat{\mathcal O}_E^{\,n})=1`$.

For arbitrary functions $`\Psi,\Psi'\colon (\mathbb A_{E,f})^n\to\mathbb C`$, we write $`\langle\Psi,\Psi'\rangle_S`$ for the local inner product, defined by

```math
\langle\Psi,\Psi'\rangle_S
=\int_{\Lambda_{S^c}} \overline{\Psi(x)}\,\Psi'(x)\,d\mu_f(x).
```

The bar denotes complex conjugation. The integral is the Bochner integral with respect to the restriction of $`\mu_f`$ to $`\Lambda_{S^c}`$. Its value is zero when the integrand is not integrable for that restricted measure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L99-L99)

```lean
/-- The inner product ∫ conj(Ψ) Ψ′ over the finite adelic vectors integral off S, for the Haar
measure giving Ô^n mass one. -/
def localInner (Ψ Ψ' : _ → ℂ) := ∫ x in integralBox n Sᶜ, conj (Ψ x) * Ψ' x ∂latticeMeasure E n
```
