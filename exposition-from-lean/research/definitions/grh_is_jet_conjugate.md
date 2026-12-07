---
type: definition
title: "Conjugacy of Jet Series under Coefficient Mapping and Place Permutation"
status: draft
depends_on: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_jet_series, grh_std_form_2, grh_poly_vector, grh_space_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsJetConjugate"
  module: "Lib.Weil.Construction.ConjugateJetDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ConjugateJetDefs.lean"
  lines: "40-42"
  statement_hash: "08830b6fc08e"
  proof_hash: "1e5f18bcac44"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip it with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [space](grh_space_2.md) over $`E`$ with signs $`s`$. Its data are a matrix $`J`$ over $`E`$ and a matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Write $`P`$ for the set of infinite places of $`E`$. Let $`\sigma\colon\mathbb C\to\mathbb C`$ be a unital ring homomorphism, $`\pi`$ a permutation of $`P`$, $`t,t'\in\mathbb C`$ scalars, and $`f,f'\in\mathcal S(V)`$ vectors in the adelic Heisenberg model. We say that $`(f,t)`$ and $`(f',t')`$ are jet conjugate under $`(\sigma,\pi)`$ if the following two formal power series over $`\mathbb C`$ in variables indexed by $`P\times n`$ are equal:

```math
\sigma_*(T_{V,t} f)
=
r_*(T_{V,t'}f'),
\qquad r(p,i)=(\pi^{-1}(p),i).
```

The map $`\sigma_*`$ on the left applies $`\sigma`$ to each coefficient. The renaming $`r_*`$ on the right sends each variable $`z_{p,i}`$ to $`z_{\pi^{-1}(p),i}`$. For a finitely supported multi-index $`\alpha\colon P\times n\to\mathbb N`$, the [scaled jet series](grh_jet_series.md) used here is defined by

```math
[z^\alpha]T_{V,a} g
=\frac{a^{|\alpha|}}{\alpha!}\,\theta_V\bigl(I_V(v_\alpha)g\bigr),
\qquad |\alpha|=\sum_{(p,i)\in P\times n}\alpha(p,i),
\qquad \alpha!=\prod_{(p,i)\in P\times n}\alpha(p,i)!.
```

Here $`v_\alpha`$ is the Fock vector obtained by applying the [polynomial vector map](grh_poly_vector.md) $`v`$ to the monomial $`z^\alpha`$ with coefficient $`1`$, $`I_V`$ is the integrated Fock action on $`\mathcal S(V)`$, and $`\theta_V`$ is the [theta functional](grh_space_theta.md). The factorial product is interpreted in $`\mathbb C`$, and the degree-zero power is $`1`$, including when $`a=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ConjugateJetDefs.lean#L40-L42)

```lean
/-- The series T_t f with σ applied to its coefficients equals T_{t'} f' with the places of its
variables renamed by π⁻¹. -/
abbrev Space.IsJetConjugate [Field I] [CMType I] [WeilData I] {n : Type} [Fintype n] {s} {V :
  Space I n s} σ (π : Equiv.Perm _) t t' f f' := (V.jetSeries t f).map σ =
  (V.jetSeries t' f').rename (.map π.symm id)
```
