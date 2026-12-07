---
type: definition
title: "Cutoff-weighted measure for the Bessel left quotient"
status: draft
depends_on: [grh_orbit_measure, grh_bessel_haar, grh_shape_j1, grh_haar_u, grh_unipotent_params, grh_unipotent_of, grh_lift_unitri]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselQuotMeasure"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "244-244"
  statement_hash: "97daf9e19123"
  proof_hash: "dd481cebac90"
uses_definitions: []
---

## Statement

For each shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$, let $`I_{\mathrm{Bessel}}=F\sqcup(\kappa\sqcup\{z\})\sqcup F`$ with $`F=\{0,\ldots,\varrho-1\}`$. Let $`G_1=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb C):g^*J_{T_1}g=J_{T_1}\}`$ be the complex unitary group of the full Hermitian space, where $`g^*`$ denotes conjugate transpose. The [Gram matrix](grh_shape_j1.md) $`J_{T_1}`$ pairs the first and last blocks by identity matrices, has middle block $`\mathrm{diag}(I_\kappa,-1)`$, and has zero blocks elsewhere. Let $`\mathsf U`$ be the subgroup of $`G_1`$ that is block upper triangular with identity diagonal blocks in order of increasing level. The levels are $`i`$ on the first block, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on the last block, with $`0\le i<\varrho`$. The action of $`\mathsf U`$ on $`G_1`$ is left multiplication.

Let $`\mu=d\mu_{J_{T_1}}`$ be the [Cayley-chart measure](grh_haar_u.md) on $`G_1`$, its standard measure. Let $`\mathsf U^0`$ be the subgroup of $`\mathsf U`$ fixing each vector in the frame $`(e_1,\ldots,e_\varrho,z)`$, and let $`\nu_0`$ be the pushforward of Lebesgue measure on the [parameter space](grh_unipotent_params.md) $`\mathbb C^{\varrho\times\kappa}\times\mathbb R^{\varrho\times\varrho}`$ to $`\mathsf U^0`$ by the [unipotent isometry](grh_unipotent_of.md) $`(a,b)\mapsto u(a,b)`$. Put $`E=\mathbb C^{\{(a,b):0\le a< b<\varrho+1\}}`$ and equip it with Lebesgue measure $`dx`$. The [measure](grh_bessel_haar.md) $`\nu=du_{\mathfrak s}`$ on $`\mathsf U`$ is

```math
\nu=\bigl((x,y)\mapsto y\,\mathrm{lift}(x)\bigr)_*(dx\otimes\nu_0),
```

where $`\mathrm{lift}(x)`$ is the specified [lift](grh_lift_unitri.md) to $`\mathsf U`$ of the upper unitriangular matrix with strict upper entries $`x`$.

Let $`\beta:G_1\to[0,\infty]`$ be selected by Hilbert's $`\varepsilon`$ for the predicate that $`\beta`$ is measurable and

```math
\forall g\in G_1,\qquad \int_{\mathsf U} \beta(ug)\,d\nu(u)=1.
```

If the predicate has a witness, the selected function satisfies it. Otherwise $`\varepsilon`$ supplies an unspecified function. We write $`d\dot g_{\mathfrak s}`$ for the measure $`\beta\,d\mu`$, that is, $`\mu`$ weighted by the density $`\beta`$; this is the [orbit measure](grh_orbit_measure.md) $`\beta_\nu\mu`$ for the left action of $`\mathsf U`$. For every measurable set $`A\subseteq G_1`$, its value is

```math
\int_A d\dot g_{\mathfrak s}=\int_A\beta(g)\,d\mu(g).
```

Both integrals are nonnegative extended-real integrals.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L244-L244)

```lean
/-- The measure on G₁ that computes integrals over 𝖴\G₁: Haar measure weighted by a chosen
cutoff for the measure `Shape.besselHaar` on 𝖴. -/
abbrev besselQuotMeasure : Measure 𝔰.G₁ := orbitMeasure 𝔰.besselHaar volume
```
