---
type: definition
title: "The ambient Witt-vector tensor module of a jump lattice"
status: draft
depends_on: [grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.Ambient"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "203-203"
  statement_hash: "dea4aff4c021"
  proof_hash: "09cb372cada3"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a [Kummer chart](grh_kummer_chart.md) $`k`$ for $`\Gamma`$, a [coefficient datum](grh_kummer_chart_coeffs.md) $`(O,\zeta)`$ for $`k`$, and a [jump lattice](grh_jump_lattice.md) $`L`$ over this datum. Let $`T`$ be the underlying finite free $`O`$-module of $`L`$, with its $`O`$-linear action $`\rho`$ of $`\Gamma`$. If $`\iota\colon\mathbb Z_p\to O`$ is the structure map of the coefficient datum, then $`a\in\mathbb Z_p`$ acts on $`T`$ by multiplication by $`\iota(a)`$. Thus each $`\rho(g)`$ acts on $`T`$ by the same map after restriction of scalars to $`\mathbb Z_p`$.

The ambient module of $`L`$ is the Witt vector tensor product of this representation,

```math
W(C^\flat)\otimes_{\mathbb Z_p} T,
```

and we denote it by this symbol. Let $`C=\mathbb C_p`$ be the completion of $`\overline{\mathbb Q}_p`$, and let $`\mathcal O_C`$ be its ring of integers. Its tilt is $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}(\mathcal O_C/p\mathcal O_C)`$. Write $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$ and let $`W(C^\flat)`$ be its ring of $`p`$-typical Witt vectors. The isometric action of $`G_p`$ on $`\overline{\mathbb Q}_p`$ extends continuously to $`C`$ and preserves $`\mathcal O_C`$. The induced [Galois action on the tilt](../library/fontaine_padic_galois_representations/assets/lib_continuity_galois_action_tilt.md) acts coordinatewise on the inverse limit and on a fraction by acting on its numerator and denominator. Applying the Witt-vector functor gives the action on $`W(C^\flat)`$ used below. It fixes $`\mathbb Z_p=W(\mathbb F_p)`$ and commutes with Witt-vector Frobenius. The $`W(C^\flat)`$-module structure is multiplication on the first factor. The associated diagonal action of $`\mathbb Z\times\Gamma`$ is given on pure tensors by

```math
(n,g)\cdot(w\otimes t)=\varphi^n\bigl(j(g)\cdot w\bigr)\otimes\rho(g)t,
```

where $`\varphi`$ is Witt-vector Frobenius and negative powers are iterates of its inverse.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L203-L203)

```lean
/-- The module W(C^♭)⊗L for the lattice underlying L. -/
abbrev Ambient := DiagTensor (.of (overZp L.ρ))
```
