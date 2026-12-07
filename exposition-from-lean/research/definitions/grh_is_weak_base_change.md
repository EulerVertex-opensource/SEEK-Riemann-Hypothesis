---
type: definition
title: "Weak base change outside a finite set of places"
status: draft
depends_on: [lib_unitary_group_hermitian_adelic, grh_is_step_unramified_at, grh_is_matched_2, grh_has_hecke_poly_at, grh_hecke_split]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsWeakBaseChange"
  module: "Lib.GaloisRep.BaseChange.BaseChangeEigenchar"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean"
  lines: "120-123"
  statement_hash: "acdbea7c1e39"
  proof_hash: "2f9f6901a7dc"
uses_definitions: [grh_kf]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Let $`E'`$ be a field with an $`E`$-algebra structure and a CM type compatible with that of $`E`$. Compatibility means that an embedding $`E'\hookrightarrow\mathbb C`$ is the chosen embedding at the infinite place it induces if and only if its restriction to $`E`$ is the chosen embedding at the place below. Let $`n`$ be a finite index set, let $`M,M'`$ be arbitrary sets, and let $`\mu:(\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a multiplicative monoid homomorphism. For $`F=E,E'`$, write $`G_f(F,n)`$ for the [group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of invertible $`n`$-by-$`n`$ matrices over the finite adeles of $`F`$ satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose. Let

```math
f:G_f(E,n)\to(M\to\mathbb C),\qquad f':G_f(E',n)\to(M'\to\mathbb C),
```

and let $`Z`$ be a set of finite places of $`E`$. A finite place is a nonzero prime ideal of the ring of integers. Write $`\bar v`$ for the conjugate of a finite place $`v`$ and $`\bar Z=\{\bar v:v\in Z\}`$.

We say that $`f'`$ is a weak base change of $`f`$ for $`\mu`$ outside $`Z`$ if and only if $`Z`$ is finite and, for every finite place $`w`$ of $`E`$ outside $`Z\cup\bar Z`$ and every finite place $`u`$ of $`E'`$ lying above $`w`$, both of the following hold. Here lying above means that contraction of the prime ideal $`u`$ to $`\mathcal O_E`$ gives $`w`$.

1. If $`w`$ is [step-unramified](grh_is_step_unramified_at.md) for $`(E',\mu)`$, and $`f`$ is spherical at $`w`$, then $`f'`$ is spherical at $`u`$.
2. If $`w`$ is [matched](grh_is_matched_2.md) for $`(E',\mu)`$, then for every witness $`h_w`$ of $`\bar w\ne w`$ and every $`P\in\mathbb C[X]`$, if $`f`$ has Hecke polynomial $`P`$ at $`w`$ with witness $`h_w`$, there exists a witness $`h_u`$ of $`\bar u\ne u`$ such that $`f'`$ has Hecke polynomial $`P`$ at $`u`$ with witness $`h_u`$.

The condition that $`w`$ is step-unramified for $`(E',\mu)`$ means that for every finite place $`a`$ of $`E'`$ above $`w`$, there exists an element of $`\mathrm{Gal}(E'/E)`$ outside the inertia group at $`a`$, and $`\mu([\mathrm{N}_{E'_a/E_w}(x)]_w)=1`$ for every $`x\in(E'_a)^\times`$ of multiplicative valuation $`1`$. Here $`\mathrm{N}_{E'_a/E_w}`$ is the local norm into $`E_w^\times`$, defined by taking the $`w`$-component of the adelic norm of the idele supported at $`a`$. For $`y\in E_w^\times`$, $`[y]_w`$ is the finite idele with component $`y`$ at $`w`$ and $`1`$ at every other finite place.

The condition that $`w`$ is matched for $`(E',\mu)`$ means that $`\mu([x]_w)=1`$ for every $`x\in E_w^\times`$, and that for every finite place $`a`$ of $`E'`$ above $`w`$, $`q_a=q_w`$ and $`\sigma^{-1}(a)\ne a`$ for every nonidentity $`\sigma\in\mathrm{Gal}(E'/E)`$. Here $`q_v`$ denotes the size of the residue field at $`v`$.

For either CM number field $`L\in\{E,E'\}`$, since $`n`$ is a finite index set, let $`K_f(L,n)`$ be the [integral subgroup](grh_kf.md) of $`G_f(L,n)`$, consisting of the elements of $`G_f(L,n)`$ whose entries and inverse entries lie in the integral finite adeles $`\widehat{\mathcal O}_L`$ (that is, $`G_f(L,n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_L)`$ inside $`\mathrm{GL}_n(\mathbb A_{L,f})`$). The right regular action on the indicated functions on $`G_f(L,n)`$ is $`(\rho_{\mathrm{reg}}(g)F)(x)=F(xg)`$. A function on $`G_f(L,n)`$ is spherical at a finite place $`v`$ of $`L`$ if it is fixed under this action by every element of $`K_f(L,n)`$ whose components away from $`v`$ and $`\bar v`$ are $`1`$. Given a witness $`h_v`$ of $`\bar v\ne v`$, a function $`F`$ [has Hecke polynomial](grh_has_hecke_poly_at.md) $`P`$ at $`v`$ if it is spherical there and there exists a sequence $`(t_j)_{j\in\mathbb N}`$ of complex scalars such that

```math
P(X)=\sum_{j=0}^{N}(-1)^j q_v^{\binom{j}{2}}t_jX^{N-j},\qquad N=|n|,
```

and $`T_{v,j}F=t_jF`$ for every $`j\in\mathbb N`$. Here $`T_{v,j}`$ is the [Hecke operator at the split place](grh_hecke_split.md) $`v`$ for the right regular action and the witness $`h_v`$. The eigenvalue identities range over all natural numbers, and the polynomial sum ranges from $`0`$ through $`N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangeEigenchar.lean#L120-L123)

```lean
/-- Weak base change: Z is finite and, for u above w ∉ Z ∪ Z̄, sphericity passes from f to f' at
`IsStepUnramifiedAt` places, and Hecke polynomials at split `IsMatched` places. -/
def IsWeakBaseChange [Fintype n] μ {M M'} Z (f : Gf E n → M → ℂ) (f' : Gf E' n → M' → ℂ) :=
  Set.Finite Z ∧ ∀ w ∉ Z.conjClosure, ∀ u, .below E u = w → (IsStepUnramifiedAt E' μ w →
  f ∈ sphericalAt (rightRegular ℂ ..) w → f' ∈ sphericalAt (rightRegular ℂ ..)
  u) ∧ (IsMatched E' μ w → ∀ hw P, HasHeckePolyAt f w hw P → ∃ hu, HasHeckePolyAt f' u hu P)
```
