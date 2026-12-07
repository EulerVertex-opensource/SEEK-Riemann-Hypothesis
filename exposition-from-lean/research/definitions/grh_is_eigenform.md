---
type: definition
title: "Eigenform for a prescribed system of Hecke polynomials"
status: draft
source:
  kind: note
  location: "Appendix A, item A.289 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "IsEigenform"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "137-138"
---

## Statement

An eigenform for a system of polynomials is a nonzero function which, outside finitely many finite places, has the prescribed Hecke polynomial at every place of prime norm, with each such place distinct from its conjugate.

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`M`$ be any type, and put $`N=|n|`$. Let

```math
f:G_f(E,n)\to(M\to\mathbb C),\qquad P:\Sigma_f(E)\to\mathbb C[X].
```

Write $`w^\ast`$ for the conjugate finite place and $`q_w=\mathrm{N}(\mathfrak p_w)\in\mathbb N`$. Set

```math
K_w=K_f\cap\bigl(G_{f,\bullet}\bigr)(n,\{w\}).
```

Let $`\rho`$ be the right regular representation, so $`(\rho(g)f)(x)(m)=f(xg)(m)`$. Whenever $`w^\ast\ne w`$ (with witness $`h_w`$), write

```math
T_{w,j}^{h_w}=T_{\mathrm{split}}(\rho,h_w,j)
=T_{\mathrm{GL}}(\rho\circ\iota^{\mathrm{spl}}(h_w),j),
```

where $`T_{\mathrm{GL}}(\pi,j)`$ is the local Hecke operator of index $`j`$ for the general linear group acting via the representation $`\pi`$.
Then the predicate $`\mathrm{is\,eigenform}(f,P)`$ holds if and only if $`f\ne 0`$ and there exists a finite subset $`S\subseteq\Sigma_f(E)`$ such that for every finite place $`w\in\Sigma_f(E)\setminus S`$ whose absolute norm $`q_w`$ is prime, one has $`w^\ast\ne w`$ (say with witness $`h_w`$), $`\rho(k)f=f`$ for every $`k\in K_w`$, and there exists a sequence $`t:\mathbb N\to\mathbb C`$ satisfying $`T_{w,j}^{h_w}f=t(j)f`$ for every $`j\in\mathbb N`$ together with

```math
P(w)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t(j)X^{N-j}.
```

Here $`f\ne0`$ means that $`f`$ is not identically zero, scalar multiplication is pointwise, and $`q_w`$ is viewed in $`\mathbb C`$ in the polynomial formula. The polynomial sum includes both endpoints. Hence $`N-j\ge0`$ throughout the sum. The eigenvalue equations hold for every natural number $`j`$, including $`j>N`$. The finite exceptional set is chosen before the place $`w`$, while $`h_w`$ and the sequence $`t`$ may depend on $`w`$. No local condition is imposed at places whose norms are not prime.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L137-L138)

```lean
def IsEigenform (P : _ → _) := f ≠ 0 ∧ ∀ᶠ w in .cofinite, w.q.Prime → ∃ hw,
  HasHeckePolyAt f w hw (P w)
```
