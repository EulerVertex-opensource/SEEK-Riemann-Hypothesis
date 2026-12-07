---
type: definition
title: "Hecke polynomial as an operator at a split finite place"
status: draft
depends_on: [grh_hecke_poly_eval, grh_hecke_split, lib_spherical_hecke_operators_gln]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckePolyOp"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "170-170"
  statement_hash: "398f90e12687"
  proof_hash: "4b0beb539b47"
uses_definitions: []
---

## Statement

Let $`I`$ be a finite index set of cardinality $`d`$, let $`W`$ be a complex vector space, and let $`E`$ be a CM number field. Write $`\mathbb A_{E,f}`$ for its ring of finite adeles and $`G_f(E,I)`$ for the group of matrices $`g\in\mathrm{GL}_I(\mathbb A_{E,f})`$ satisfying $`g^\ast g=1`$, where $`\ast`$ is conjugate transpose for the CM involution. Let $`\pi`$ be a complex representation of $`G_f(E,I)`$ on $`W`$. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, where $`\bar w`$ is its complex conjugate. Write $`E_w`$ for the completion, $`\mathcal O_w`$ for its valuation ring, and $`q_w`$ for the absolute norm of $`w`$, equivalently the cardinality of its residue field.

Let $`\iota_w\colon\mathrm{GL}_I(E_w)\to G_f(E,I)`$ be the split-place embedding. For each $`g\in\mathrm{GL}_I(E_w)`$, the component of $`\iota_w(g)`$ at $`w`$ is $`g`$, the component at $`\bar w`$ is the transpose of $`g^{-1}`$ with entries transported to $`E_{\bar w}`$ by CM conjugation, and all other components are the identity. For $`0\le i\le d`$, set $`K_w=\mathrm{GL}_I(\mathcal O_w)`$ and let $`D_{w,i}=K_w\varpi^{(i)}K_w`$ be the [basic double coset of level](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`i`$, the $`K_w`$-double coset of the diagonal matrix with $`i`$ entries equal to the local uniformizer and the remaining entries equal to $`1`$. The endomorphism $`T_{w,i}`$ is the Hecke operator $`\sum_{q\in G/K_w}\mathbf 1_{D_{w,i}}(\tilde q)\,(\pi\circ\iota_w)(\tilde q)`$ for the representation $`\pi\circ\iota_w`$ of $`G=\mathrm{GL}_I(E_w)`$, the subgroup $`K_w`$, and the indicator $`\mathbf 1_{D_{w,i}}`$ with value $`1`$ on $`D_{w,i}`$ and $`0`$ elsewhere; here $`\tilde q`$ is a fixed representative of $`q`$. Thus $`T_{w,i}`$ is the [Hecke operator at the split place](grh_hecke_split.md) $`w`$.

We write $`\mathcal H_{\pi,w}\colon\mathbb C\to\mathrm{End}_{\mathbb C}(W)`$ for the Hecke polynomial as an operator. For every $`X\in\mathbb C`$ its value is

```math
\mathcal H_{\pi,w}(X)=\sum_{i=0}^{d}(-X)^i q_w^{\binom{i}{2}}\,T_{w,i}.
```

Here $`q_w`$ is viewed as a complex scalar, and each coefficient acts by scalar multiplication on the corresponding endomorphism. Both endpoints are included, so for $`d=0`$ the sum has just the $`i=0`$ term.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L170-L170)

```lean
/-- The Hecke polynomial at w as an operator on π: X ↦ ∑_{i=0}^{n} (−X)^i q^{binom(i,2)}
T_{w,i}, with q the norm of w. -/
noncomputable def heckePolyOp := heckePolyEval n w (heckeSplit π hw)
```
