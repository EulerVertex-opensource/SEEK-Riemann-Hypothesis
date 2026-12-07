---
type: lemma
title: "Nonzero forms in an isotypic space are Hecke eigenforms"
status: draft
source:
  kind: note
depends_on: [grh_is_split_of_q_prime, grh_has_hecke_poly_at_of_mem_eigenforms_at, grh_isotypic_mem_iff_eventually]
uses_definitions: [grh_stably_unram, grh_hecke_poly_at, grh_cm_type_2, grh_space_2, grh_hecke_eigenvalues, grh_has_hecke_poly_at, grh_hecke_split, grh_space_forms, grh_isotypic_2, grh_eigenforms_at, grh_hecke_poly_2, grh_weyl_index, grh_fin_place_q, grh_is_eigenform]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Isotypic.isEigenform"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "94-96"
  statement_hash: "40c5ce3733de"
  proof_hash: "b9949e44baad"
---

## Statement

Let $`E`$ be a field equipped with a CM type, let $`n`$ be a finite indexing type, let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,n)`$ with all signs $`1`$, and let $`\kappa`$ be a weight for $`E`$. Assume that $`E`$ is stably unramified, meaning that $`E`$ contains a primitive $`5040`$th root of unity. Let $`x`$ be an isotypic subspace of the weight-$`\kappa`$ forms on $`V`$ and let $`f\in\mathcal A_\kappa(V)`$. Suppose that $`f\in x`$ and $`f\ne0`$.

Write $`F\colon G_f(E,n)\to\mathbb C^{I_{n,\kappa_1}}`$ for the underlying function of $`f`$, where $`I_{n,\kappa_1}`$ is the Weyl index set for the first component $`\kappa_1`$ of $`\kappa`$. Let $`N=|n|`$ and write $`t_w:\mathbb N\to\mathbb C`$ for the chosen eigenvalue sequence of $`x`$ at each finite place $`w`$ of $`E`$. Put $`q_w=\mathrm{N}(\mathfrak p_w)`$ and

```math
P_w(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom j2}t_w(j)X^{N-j}\in\mathbb C[X].
```

Here $`q_w`$ is viewed in $`\mathbb C`$ in the coefficients, and $`N-j`$ is ordinary nonnegative subtraction because $`j\le N`$.

Then $`F`$ is an eigenform for the Hecke polynomials $`(P_w)_w`$. Explicitly, $`F\ne0`$, and there exists a finite set $`S`$ of finite places of $`E`$ such that, for every $`w\notin S`$, if $`q_w`$ is a prime natural number, then $`w`$ is split, meaning $`\overline w\ne w`$, and $`F`$ has Hecke polynomial $`P_w`$ at $`w`$. The latter means that $`F`$ belongs to the level space for the right regular representation of $`G_f(E,n)`$ fixed by the integral subgroup $`K_w`$ supported at $`w`$ and $`\bar w`$, and there exists a sequence $`a:\mathbb N\to\mathbb C`$ such that

```math
P_w(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom j2}a(j)X^{N-j},\qquad
T_{w,j}F=a(j)F\quad\text{for every }j\in\mathbb N,
```

where $`T_{w,j}`$ is the Hecke operator for the right regular representation at the split place $`w`$.

## Proof

By the description of Algebraic modular forms of weight $`\kappa`$ on a definite unitary space [↗](../definitions/grh_space_forms.md), the underlying-function map is the inclusion of $`\mathcal A_\kappa(V)`$ into the complex function space. This inclusion is injective and preserves zero. Thus $`F=0`$ would imply $`f=0`$, so $`F\ne0`$.

By [Isotypic membership from local Hecke eigenconditions at almost all split places](grh_isotypic_mem_iff_eventually.md), applied with the chosen system $`(t_w)_w`$, the hypothesis $`f\in x`$ gives a finite set $`S`$ of finite places such that $`f\in\mathcal A_\kappa(V)_{w,t_w}`$ for every $`w\notin S`$. Fix $`w\notin S`$ with $`q_w`$ prime.

By [Definition A.96](../definitions/grh_cm_type_2.md), the CM type ensures that $`E`$ is a CM number field. By [Definition A.111](../definitions/grh_stably_unram.md), stable unramifiedness supplies a primitive $`5040`$th root of unity in $`E`$. By [Definition A.106](../definitions/grh_fin_place_q.md), $`q_w`$ is the absolute norm of the ideal underlying $`w`$. Since $`q_w`$ is prime, [A finite place of prime absolute norm is split](grh_is_split_of_q_prime.md) gives $`\bar w\ne w`$. Let $`h_w`$ be a splitting witness.

The split branch of [Definition A.186](../definitions/grh_eigenforms_at.md) gives that $`f`$ is spherical at $`w`$ for $`R_{V,\kappa}`$ and satisfies the Hecke equations on the form space

```math
T_{\mathrm{split}}(R_{V,\kappa},h_w,j)f=t_w(j)f
\quad\text{for every }j\in\mathbb N.
```

Applying [Lemma A.187](grh_has_hecke_poly_at_of_mem_eigenforms_at.md) to this local membership with witness $`h_w`$ gives

```math
\mathrm{has\,Hecke\,polynomial\,at}(F,w,h_w,P_{q_w,N,t_w}).
```

The defining sum for $`P_{q_w,N,t_w}`$ in [Definition A.287](../definitions/grh_hecke_poly_2.md) agrees with the sum for $`P_w`$ in the statement, so $`P_{q_w,N,t_w}=P_w`$. The same lemma supplies the sequence $`a=t_w`$ in the right regular representation. Thus $`F`$ is fixed by $`K_w`$ and $`T_{w,j}F=a(j)F`$ for every $`j\in\mathbb N`$, with $`P_w=P_{q_w,N,a}`$.

The splitting and Hecke-polynomial conditions hold at every place of prime norm outside the single finite set $`S`$. Together with $`F\ne0`$, this gives the required eigenform condition by [Definition A.289](../definitions/grh_is_eigenform.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L94-L96)

```lean
lemma Isotypic.isEigenform [StablyUnram E] (h : f ∈ x.1) (h0 : f ≠ 0) :
  IsEigenform f.1 x.heckePolyAt := ⟨by simpa, (mem_iff_eventually.1 h).mono fun _ h ↦
  (⟨isSplit_of_q_prime ·, hasHeckePolyAt_of_mem_eigenformsAt h _⟩)⟩
```
