---
type: lemma
title: "Sphericity and Hecke eigenvalues under the algebraic-form correspondence"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data, grh_is_spherical_with, grh_to_alg_form, grh_alg_form, grh_is_hc_param_2, grh_space_form, grh_type_kernel, grh_weyl_index, grh_hecke_poly_op, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isSphericalWith_toAlgForm_iff"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "105-108"
  statement_hash: "91b1e4e310cc"
  proof_hash: "fda2302dea2b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`V_E^\infty`$ for its set of infinite places. Let $`n`$ be a finite index set of cardinality $`N`$. Take $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, $`e:V_E^\infty\to\mathbb Z`$, $`l:V_E^\infty\to(n\to\mathbb Z)`$, and $`s:n\to\mathbb Z^\times`$. Let $`V`$ be a standard space for $`(E,n,s)`$, so all its signs are $`1`$ and its adelic point is the identity.

Assume that $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$. This means that for every $`\tau\in V_E^\infty`$ the map $`l_\tau`$ is injective and, for each $`i\in n`$, there exists $`r\in\mathbb N`$ with $`r< N`$ such that

```math
l_\tau(i)=2\left(e_\tau+\sum_{r< j< N}\kappa_\tau(j)\right)+N-1-2r,
```

with the arithmetic on the right taken in $`\mathbb Z`$. Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`y\in\mathcal A(V,e_{l,s})`$, the space of [automorphic forms](../definitions/grh_space_form.md) of type $`e_{l,s}`$, where $`e_{l,s}`$ is the [type kernel](../definitions/grh_type_kernel.md), the product of the local discrete-series kernels at the infinite places. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, and let $`p:\mathbb C\to\mathbb C`$ be any function.

Write $`G_f=G_f(E,n)`$ for the finite adelic unitary group and $`W_{\kappa}=\mathbb C^{I_{n,\kappa}}`$, with $`I_{n,\kappa}`$ the [Weyl index set](../definitions/grh_weyl_index.md). Let $`\phi_y:G_f\to W_\kappa`$ be the underlying function of the [algebraic form attached](../definitions/grh_to_alg_form.md) to $`y`$, of weight $`(\kappa,e)`$. Then $`\phi_y`$ is [spherical](../definitions/grh_is_spherical_with.md) at $`w`$ with Hecke eigenvalues $`p`$ for the right regular representation on all functions $`G_f\to W_\kappa`$ if and only if $`y`$ is spherical at $`w`$ with Hecke eigenvalues $`p`$ for the finite right-translation representation on $`\mathcal A(V,e_{l,s})`$.

For either representation $`\sigma`$, this condition on a vector $`v`$ means that $`\sigma(k)v=v`$ for all $`k\in K_w`$, where $`K_w`$ is the subgroup of the standard lattice stabilizer $`K_f`$ consisting of elements with identity components outside $`\{w,\bar w\}`$, and that $`\mathcal H_{\sigma,w}(T)v=p(T)v`$ for every $`T\in\mathbb C`$, where $`\mathcal H_{\sigma,w}`$ is the [Hecke polynomial operator](../definitions/grh_hecke_poly_op.md).

## Proof

The map $`y\mapsto\phi_y`$ is injective, complex-linear and intertwines the finite right translation on $`\mathcal A(V,e_{l,s})`$ with $`\rho_{\mathrm{reg}}`$, since it intertwines it with right translation on algebraic forms. Hence it matches the $`K_w`$-fixed conditions, and, the Hecke polynomial operators at $`w`$ being built from the group action at elements supported at $`w`$, it matches the eigenvalue equations $`\mathcal H_{\sigma,w}(T)v=p(T)v`$ as well.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L105-L108)

```lean
/-- For V standard and l twice the Harish-Chandra parameter of (κ, e), a form y of type e_l is
spherical at w with Hecke polynomial p if and only if its algebraic form, as a function on
G_f, is. -/
lemma _root_.isSphericalWith_toAlgForm_iff [WeilData E] {y w p} {u : _ ≠ w} : IsSphericalWith
  (rightRegular ..) u p (V.toAlgForm h y).1 ↔ IsSphericalWith (V.formRep _) u p y := by
  simp [IsSphericalWith, ← (V.toAlgForm h).apply_eq_iff_eq, Subtype.ext_iff]; congr!
  exact (map_heckePolyOp ((AlgForm ..).subtype ∘ₗ (V.toAlgForm h).1) _ (by simp)).symm
```
