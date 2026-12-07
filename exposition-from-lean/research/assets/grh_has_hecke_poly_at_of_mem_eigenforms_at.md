---
type: lemma
title: "Hecke polynomial of a spherical simultaneous eigenform"
status: draft
source:
  kind: note
depends_on: [grh_has_hecke_poly_at_iff, grh_map_hecke_split]
uses_definitions: [grh_eigenforms_at, grh_has_hecke_poly_at, grh_hecke_poly_2, grh_cm_type_2, grh_space_2, grh_hecke_split, grh_hecke_gl, grh_spherical_at]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "hasHeckePolyAt_of_mem_eigenformsAt"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "81-82"
  statement_hash: "323d8b5ccb02"
  proof_hash: "1956dd0ffeef"
---

## Statement

Let $`E`$ be a field equipped with a CM type, let $`n`$ be a finite index set, let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,n)`$ with all signs equal to $`1`$, and let $`\kappa`$ be a weight for $`E`$. Let $`f\in\mathcal A_\kappa(V)`$, let $`w`$ be a finite place of $`E`$, and let $`t:\mathbb N\to\mathbb C`$. Suppose

```math
f\in\mathcal A_\kappa(V)_{w,t}.
```

Then, for every splitting witness $`h_w`$ for $`\bar w\ne w`$, the underlying function $`F`$ satisfies

```math
\mathrm{has\,Hecke\,polynomial\,at}(F,w,h_w,P),\qquad
P(X)=\sum_{j=0}^{N}(-1)^j q^{\binom j2}t(j)X^{N-j},
```

where $`N=|n|`$ and $`q=q_w`$ is the absolute norm of the prime ideal underlying $`w`$, viewed in $`\mathbb C`$ in the coefficients.

Write $`P_{q,N,s}`$ for the Hecke polynomial attached to $`q`$, $`N`$, and $`s`$. Explicitly, this conclusion says that $`F`$ is fixed under right translation by the integral subgroup $`K_w`$ supported at $`w`$ and $`\bar w`$ and that there exists a sequence $`s:\mathbb N\to\mathbb C`$ such that $`P=P_{q,N,s}`$ and

```math
T_{\mathrm{split}}(\rho_{\mathrm{reg}},h_w,j)(F)=s(j)F
\quad\text{for every }j\in\mathbb N.
```

The sequence $`s=t`$ is a witness. No nonzero condition on $`f`$ is imposed.

## Proof

We use the piecewise definition of $`\mathcal A_\kappa(V)_{w,t}`$ in [Definition A.186](../definitions/grh_eigenforms_at.md). If $`\bar w=w`$, there is no splitting witness and the conclusion is vacuous. Otherwise fix a splitting witness $`h_w`$ and write $`\pi=R_{V,\kappa}`$ for the right-translation representation on $`\mathcal A_\kappa(V)`$. The adelic subgroup $`K_w`$ of [Definition A.288](../definitions/grh_has_hecke_poly_at.md) is the subgroup $`K_{0,w}`$ in the eigenform definition. Both consist of elements of the integral subgroup $`K_0=K_f`$ with identity components outside $`\{w,\bar w\}`$. This is the subgroup that defines spherical vectors at $`w`$ in [Definition A.286](../definitions/grh_spherical_at.md).

For every $`j\in\mathbb N`$, the operator $`T_{w,j}`$ in the split branch is $`T_{\mathrm{split}}(\pi,h_w,j)`$ of [Definition A.285](../definitions/grh_hecke_split.md). In both operators the split embedding sends $`g`$ to $`g^{(w)}\bigl((g^{-1})^{(w)}\bigr)^*`$, independently of the splitting witness. The local indicators agree. With the multiplicative valuation $`v`$ normalized by $`v(\varpi)=\exp(-1)`$, integrality of the entries of $`g`$ means that each has valuation at most $`1`$, and integrality of the entries of $`\varpi g^{-1}`$ means that each entry of $`g^{-1}`$ has valuation at most $`\exp(1)`$. The determinant condition $`\mathrm{ord}_w(\det g)=j`$ is equivalent to $`v(\det g)=\exp(-j)`$. The two sums use the same coset representatives for the same local group $`\mathrm{GL}_n(E_w)`$ and integral subgroup $`\mathrm{GL}_n(\mathcal O_w)`$, as in [Local Hecke operator for the general linear group](../definitions/grh_hecke_gl.md). The split branch of the hypothesis therefore gives

```math
\pi(k)f=f\quad(k\in K_w),\qquad
T_{\mathrm{split}}(\pi,h_w,j)f=t(j)f\quad(j\in\mathbb N).
```

Let $`L`$ be the inclusion of forms into the ambient function space and set $`F=L(f)`$. The form space is a complex linear subspace with pointwise operations, so $`L`$ is complex-linear. For every $`k,g\in G_f(E,n)`$,

```math
L(\pi(k)f)(g)=F(gk)=(\rho_{\mathrm{reg}}(k)F)(g).
```

Consequently, $`\rho_{\mathrm{reg}}(k)F=F`$ for every $`k\in K_w`$. The displayed equivariance holds on the whole group and hence on the subgroup supported at $`\{w\}`$ required by the lemma [Semilinear maps commute with the split Hecke action on a vector](grh_map_hecke_split.md). Applying that lemma with $`\sigma=\mathrm{id}_{\mathbb C}`$ and using the complex linearity of $`L`$ gives, for every $`j\in\mathbb N`$,

```math
T_{\mathrm{split}}(\rho_{\mathrm{reg}},h_w,j)F
=L\bigl(T_{\mathrm{split}}(\pi,h_w,j)f\bigr)=t(j)F.
```

Take $`s=t`$. By [Definition A.287](../definitions/grh_hecke_poly_2.md), with $`N=|n|`$ and $`q=q_w`$,

```math
P_{q,N,t}(X)=\sum_{j=0}^{N}(-1)^j q^{\binom j2}t(j)X^{N-j}=P(X).
```

Every exponent $`N-j`$ in the sum is nonnegative. When $`N=0`$, the sum is the constant $`t(0)`$, and the transfer still gives the Hecke equations for every $`j\in\mathbb N`$. The fixed-vector condition, those equations, and $`P=P_{q,N,s}`$ give $`\mathrm{has\,Hecke\,polynomial\,at}(F,w,h_w,P)`$ by [Definition A.288](../definitions/grh_has_hecke_poly_at.md). The argument also applies to $`f=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L81-L82)

```lean
lemma hasHeckePolyAt_of_mem_eigenformsAt (h : f ∈ eigenformsAt V κ w t) hw : HasHeckePolyAt f.1 w hw
  (heckePoly w.q (card n) t) := by simp_all [hasHeckePolyAt_iff, eigenformsAt]; lia
```
