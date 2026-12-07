---
type: lemma
title: "Recovery of the Weil translate of the vacuum from the full finite-place projection"
status: draft
source:
  kind: note
depends_on: [grh_proj_on_vac_elem, grh_proj_on_omega]
uses_definitions: [grh_space_omega, grh_vac_elem, grh_fin_multiplier, grh_proj_on, grh_weil_data, grh_space_2, grh_fin_heis_op, grh_gl_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.omega_vacElem"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "210-211"
  statement_hash: "de99d82aeaa6"
  proof_hash: "dd5ee01fb1ee"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Write $`\varphi^\circ_V`$ for the [vacuum vector](../definitions/grh_vac_elem.md) in $`\mathcal S(V)`$ and $`\omega_V`$ for the [Weil representation](../definitions/grh_space_omega.md) on $`\mathcal S(V)`$. Let $`\Sigma_f`$ be the set of all finite places of $`E`$, and let $`P^{\Sigma_f}_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md) for $`\Sigma_f`$. This is the strong integral of $`y\mapsto\varrho_f(y)`$, the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) of $`V`$ at $`y`$, against the finite adelic Haar measure restricted to the standard lattice $`\widehat{\mathcal O}_E^{\,n}`$, of mass one. For every $`g\in G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$, write $`\Delta_f(g)`$ for the [finite multiplier](../definitions/grh_fin_multiplier.md) of $`g`$. Then the following equality holds in $`\mathcal S(V)`$:

```math
\omega_V(1,g)\varphi^\circ_V
=\Delta_f(g)\,\omega_V(1,g)\bigl(P^{\Sigma_f}_V(\omega_V(1,g^{-1})\varphi^\circ_V)\bigr).
```

## Proof

By the membership criterion for the subgroup supported on $`\Sigma_f`$, membership in this subgroup requires the local component to be the identity at each place $`w`$ for which both $`w`$ and its conjugate lie outside $`\Sigma_f`$. There are no such places, so $`g^{-1}`$ belongs to this subgroup. Also, the [projection fixes the vacuum vector](grh_proj_on_vac_elem.md), so $`P^{\Sigma_f}_V(\varphi^\circ_V)=\varphi^\circ_V`$.

Apply the [formula for the projected Weil action of a supported element](grh_proj_on_omega.md) with the finite adelic element $`g^{-1}`$ and the vector $`\varphi^\circ_V`$, using the support and fixed-vector properties just established. Since $`(g^{-1})^{-1}=g`$, it gives

```math
P^{\Sigma_f}_V\bigl(\omega_V(1,g^{-1})\varphi^\circ_V\bigr)=\Delta_f(g)^{-1}\varphi^\circ_V.
```

The scalar $`\Delta_f(g)`$ is nonzero. Indeed, $`\Delta_f(g)`$ is the [multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ of the underlying invertible matrix, and the defining formula for $`\Delta_{\mathrm{GL}}`$ is $`\upsilon(d)|d|^{-1/2}`$ for the determinant $`d`$ of the chosen invertible finite adelic matrix. That determinant is a finite idele, so its idele norm is positive, and the unitary character value $`\upsilon(d)`$ has modulus one.

Apply the complex-linear operator $`\omega_V(1,g)`$ to the projection identity and multiply by $`\Delta_f(g)`$. Linearity moves $`\Delta_f(g)^{-1}`$ outside the operator, and nonvanishing gives $`\Delta_f(g)\Delta_f(g)^{-1}=1`$. This yields the stated equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L210-L211)

```lean
lemma omega_vacElem : V.ω g V.vacElem =
  finMultiplier g • V.ω g (V.projOn univ (V.ω ↑g⁻¹ V.vacElem)) := by simp
```
