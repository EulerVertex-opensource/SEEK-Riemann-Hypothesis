---
type: definition
title: "Determinant-twisted Weil representation of a pair of adelic unitary groups"
status: draft
depends_on: [grh_pair_weil, grh_space_2, grh_weil_data, grh_hom_signs, grh_is_vacuum_model, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_space_omega]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.twistedPairWeil"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "31-31"
  statement_hash: "665e36b76849"
  proof_hash: "ec451b57caf6"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota`$ and $`\iota'`$ be finite index sets, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$ be sign vectors. Fix [spaces](grh_space_2.md) $`V`$ over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$, and $`V'`$ with index set $`\iota'`$ and signs $`\varepsilon'`$. Each space consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$, with $`x^*J_{\mathbb A_E}x`$ equal to the diagonal sign matrix at every infinite place and the identity at the finite adeles. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal embedding entrywise and $`*`$ denotes conjugate transpose.

Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Let $`a`$ assign to every finite set $`n`$ a continuous circle-valued character $`a(n)`$ of the norm-one adeles $`U(1)(\mathbb A_E)`$, trivial on diagonally embedded norm-one elements of $`E`$.

Write $`G_\varepsilon=G(E,\varepsilon)`$ for the product of the unitary groups of $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the unitary group of the identity form over the finite adeles. Define $`G_{\varepsilon'}`$ in the same way. Put $`W=\mathrm{Hom}(V,V')`$. Its coordinates are indexed by $`\iota'\times\iota`$, with sign $`\varepsilon'(i')\varepsilon(i)`$ at $`(i',i)`$; this is the [product sign vector](grh_hom_signs.md) $`\varepsilon'\otimes\varepsilon`$. Its Gram matrix is $`J_{V'}\otimes J_V^{-T}`$ and its adelic frame is $`x_{V'}\otimes x_V^{-T}`$, where $`-T`$ denotes inverse transpose. The space $`\mathcal S(W)`$ is the complex Banach space given by the [vacuum model](grh_is_vacuum_model.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,\varepsilon'\otimes\varepsilon}`$, with the $`L^1`$ norm. Its integrable functions satisfy the reproducing equation

```math
c(x)=\int c(y)\,\beta(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y),
```

where $`\beta`$ is the bicharacter of $`\mathsf H_{\mathbb A,\varepsilon'\otimes\varepsilon}`$, $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](grh_vacuum_fn.md), and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md) for these coordinates.

We write $`\omega_{\mathbf a}`$ for the Weil representation with twists indexed by finite sets: $`\omega_{\mathbf a}=\omega_{a(\iota),a(\iota')}`$ is the [determinant-twisted Weil representation on the Hom space](grh_pair_weil.md) for $`V,V'`$ with character arguments $`a(\iota),a(\iota')`$, in that order. It is the monoid homomorphism from $`G_\varepsilon\times G_{\varepsilon'}`$ to the continuous complex-linear endomorphisms of $`\mathcal S(W)`$, with composition as multiplication, given by

```math
\omega_{\mathbf a}(g,h)=a(\iota)(\det h)\,a(\iota')(\det g)^{-1}\,\omega_W\bigl(X\mapsto hXg^{-1}\bigr).
```

Here $`\omega_W`$ is the [adelic Weil representation in the vacuum model](grh_space_omega.md) attached to $`W`$ and the fixed Weil datum, evaluated at the unitary transformation $`\rho_{\mathrm{Hom}}(g,h)\colon X\mapsto hXg^{-1}`$ of the adelic matrix coordinates of $`W`$ given by the action of the pair of unitary groups on the Hom space. The determinants belong to $`U(1)(\mathbb A_E)`$, and their character values act by complex scalar multiplication. The homomorphism sends the identity pair to the identity operator and sends products to compositions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L31-L31)

```lean
/-- The representation `pairWeil` of U(V) × U(V′) on 𝒮(Hom(V, V′)) with twist (a ι)(det h)·(a
ι′)(det g)⁻¹, where ι, ι′ index the bases of V, V′. -/
noncomputable abbrev Space.twistedPairWeil := pairWeil V V' (a ι) (a ι')
```
