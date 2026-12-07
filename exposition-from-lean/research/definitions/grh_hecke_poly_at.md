---
type: definition
title: "Hecke polynomial of an isotypic space at a finite place"
status: draft
depends_on: [grh_hecke_poly_2, grh_hecke_eigenvalues, grh_space_2, grh_isotypic_2, grh_eigenforms_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Isotypic.heckePolyAt"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "64-64"
  statement_hash: "012eeeb63441"
  proof_hash: "a4d17cfb460d"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`\tau`$, with a chosen complex embedding $`\Phi_\tau`$ inducing $`\tau`$. Let $`n`$ be a finite index set and put $`N=|n|`$. Let $`V`$ be a [space](grh_space_2.md) with all signs equal to $`1`$. Its data are a matrix $`J\in\mathrm{Mat}_{n\times n}(E)`$ and a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`g^*J_{\mathbb A_E}g=I_n`$, where $`^*`$ is conjugate transpose and $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adelic embedding entrywise, using $`\Phi_\tau`$ at each infinite place. Let $`\kappa`$ be a weight, consisting of a function $`\mathbb N\to\mathbb N`$ and a determinant exponent in $`\mathbb Z`$ at each infinite place.

Let $`x`$ be an [isotypic space](grh_isotypic_2.md) for $`(V,\kappa)`$. Thus $`x`$ is a possibly zero complex subspace of the space $`\mathcal A_\kappa(V)`$ of algebraic modular forms for which there exists an eigenvalue system $`t`$ assigning a sequence $`t_u\colon\mathbb N\to\mathbb C`$ to every finite place $`u`$. For every form $`f`$ in the ambient space, membership $`f\in x`$ is equivalent to $`f\in\mathcal A_\kappa(V)_{u,t_u}`$, the [subspace of forms with Hecke eigenvalues](grh_eigenforms_at.md) $`t_u`$ at $`u`$, for all but finitely many finite places $`u`$. At a split place $`u`$, the latter condition means that $`f`$ is spherical at $`u`$ and $`T_{u,j}f=t_u(j)f`$ for every $`j\in\mathbb N`$. At a nonsplit place it admits every form. Write $`t_{x,u}`$ for the [chosen Hecke eigenvalues](grh_hecke_eigenvalues.md) of $`x`$ at $`u`$, the value at $`u`$ of the witness chosen for $`x`$.

For any finite place $`w`$, viewed as a nonzero prime ideal of $`\mathcal O_E`$, put $`q_w=|\mathcal O_E/w|`$. We write $`H_{x,w}(X)\in\mathbb C[X]`$ for the Hecke polynomial of $`x`$ at $`w`$, defined by

```math
H_{x,w}(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t_{x,w}(j)X^{N-j}.
```

Here $`q_w`$ is viewed as a complex number, $`\binom{j}{2}=0`$ for $`j=0,1`$, and $`N-j`$ is ordinary nonnegative subtraction on the indicated range. The formula applies at every finite place.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L64-L64)

```lean
/-- The Hecke polynomial at w, of degree the rank n, formed from the chosen eigenvalues of the
isotypic space x at w. -/
abbrev Isotypic.heckePolyAt w := heckePoly w.q (card n) (x.heckeEigenvalues w)
```
