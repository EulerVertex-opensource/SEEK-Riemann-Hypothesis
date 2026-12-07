---
type: lemma
title: "Spherical vectors with prescribed split Hecke eigenvalues"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hecke_split, grh_is_spherical_with, grh_hecke_poly_eval, grh_supported_on, grh_hecke_poly_op]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "isSphericalWith_of_heckeSplit"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "220-221"
  statement_hash: "66233ea0eef9"
  proof_hash: "a640d4b93acf"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set with $`N=|n|`$, and let $`W`$ be a complex vector space. Let $`\pi`$ be a complex-linear representation of $`G_f(E,n)`$ on $`W`$, and let $`w`$ be a finite place of $`E`$ satisfying $`\bar w\ne w`$. Write $`q_w`$ for the absolute norm of the prime ideal underlying $`w`$, viewed in $`\mathbb C`$, and put
```math
T_i=T^{\pi}_{w,i}\qquad(i\in\mathbb N),
```
the [Hecke operators at the split place](../definitions/grh_hecke_split.md) $`w`$. Let $`y\in W`$ belong to the space $`W^{K_w}`$ of vectors spherical at $`w`$; equivalently, $`\pi(k)y=y`$ for every $`k\in K_w`$, where this subgroup is $`K_w=K_0\cap G_{f,\{w\}}`$, with $`G_{f,\{w\}}`$ the [subgroup of elements supported](../definitions/grh_supported_on.md) on $`\{w\}`$ and its conjugate.

For every sequence $`t:\mathbb N\to\mathbb C`$ such that
```math
\forall i\in\mathbb N,\qquad T_i(y)=t(i)y,
```
define
```math
p_t(X)=\sum_{i=0}^{N}(-X)^i q_w^{\binom{i}{2}}t(i)\qquad(X\in\mathbb C).
```
Then $`y`$ is [spherical](../definitions/grh_is_spherical_with.md) at $`w`$ with Hecke eigenvalues $`p_t`$: $`y\in W^{K_w}`$ and, for every $`X\in\mathbb C`$,
```math
\mathcal H_{\pi,w}(X)(y)=p_t(X)y.
```
Here $`\mathcal H_{\pi,w}`$ is the [Hecke polynomial operator](../definitions/grh_hecke_poly_op.md),
```math
\mathcal H_{\pi,w}(X)=\sum_{i=0}^{N}(-X)^i q_w^{\binom{i}{2}}T_i.
```
No nonzero condition on $`y`$ or nonemptiness condition on $`n`$ is imposed.

## Proof

The vector $`y`$ lies in $`W^{K_w}`$ by hypothesis, and with $`a_i=(-X)^iq_w^{\binom i2}`$ we have $`\mathcal H_{\pi,w}(X)(y)=\sum_{i=0}^Na_iT_i(y)=\sum_{i=0}^Na_it(i)y=p_t(X)y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L220-L221)

```lean
lemma isSphericalWith_of_heckeSplit (hy : y ∈ sphericalAt π w) {t} (h : ∀ i, heckeSplit π hw i y =
  t i • y) : IsSphericalWith π hw (heckePolyEval n w t) y := by simp_all [sum_smul]
```
