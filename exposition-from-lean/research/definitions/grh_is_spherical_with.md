---
type: definition
title: "Spherical vector with a prescribed Hecke polynomial action"
status: draft
depends_on: [grh_hecke_poly_op, lib_unitary_group_hermitian_adelic, grh_supported_on, grh_hecke_split, grh_hecke_gl]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsSphericalWith"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "174-174"
  statement_hash: "c56255f60d27"
  proof_hash: "3fc9b0d4cfd9"
uses_definitions: []
---

## Statement

A vector is spherical with respect to a function $`p`$ if it is fixed by the subgroup defining sphericality at $`w`$ and every value of the Hecke polynomial operator acts on it by the corresponding scalar $`p(X)`$.

Let $`n`$ be a finite set, $`E`$ a CM number field, $`W`$ a complex vector space, and $`\pi`$ a complex linear representation of the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(E,n)`$ on $`W`$. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, where $`\bar w`$ is the conjugate place. For an arbitrary function $`p:\mathbb C\to\mathbb C`$ and a vector $`y\in W`$, we say that $`y`$ is spherical at $`w`$ with Hecke eigenvalues $`p`$ if
```math
y\text{ is spherical at }w\text{ with Hecke eigenvalues }p
\iff
\bigl(\forall k\in K_w,\ \pi(k)y=y\bigr)
\ \land\
\bigl(\forall X\in\mathbb C,\ \mathcal H_{\pi,w}(X)y=p(X)y\bigr),
```
where the subgroup and operator are
```math
K_w:=K_0\cap G_{f,\{w\}},
```
```math
\mathcal H_{\pi,w}(X):=
\sum_{i=0}^{|n|}(-X)^i q_w^{\binom{i}{2}}\,
T^{\pi}_{w,i},
\qquad
T^{\pi}_{w,i}
:=(\pi\circ\iota_w)(T_i).
```
Here $`K_w`$ is the integral subgroup supported at $`w`$ and $`\bar w`$, $`K_0`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of $`G_f(E,n)`$, $`G_{f,\{w\}}`$ is the [subgroup of elements supported](grh_supported_on.md) on $`\{w\}`$ and its conjugate, $`\mathcal H_{\pi,w}`$ is the [Hecke polynomial operator](grh_hecke_poly_op.md), $`T^{\pi}_{w,i}`$ is the [Hecke operator at the split place](grh_hecke_split.md) $`w`$, given by the [local Hecke operator](grh_hecke_gl.md) of $`\pi\circ\iota_w`$ with $`\iota_w`$ the split-place embedding, $`q_w`$ is the norm of $`w`$ viewed in $`\mathbb C`$, and the sum is inclusive of $`i=0`$ and $`i=|n|`$. The fixed-vector condition is exactly membership in the space $`W^{K_w}`$ of vectors spherical at $`w`$, the level space of $`K_w`$ for the trivial character. No nonzero condition on $`y`$ and no polynomial or regularity condition on $`p`$ is imposed; in particular, $`y=0`$ satisfies the definition for every $`p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L174-L174)

```lean
def IsSphericalWith (p : _ → ℂ) y := y ∈ sphericalAt π w ∧ ∀ T, heckePolyOp π hw T y = p T • y
```
