---
type: definition
title: "Sphericity outside a finite set with prescribed Hecke polynomials"
status: draft
depends_on: [grh_has_hecke_poly_at, lib_unitary_group_hermitian_adelic, grh_hecke_split, grh_hecke_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSphericalOff"
  module: "Lib.Weil.Unramified.SphericalHecke"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/SphericalHecke.lean"
  lines: "142-143"
  statement_hash: "02ff64c056f6"
  proof_hash: "fd918e00a4a9"
uses_definitions: [grh_fin_place]
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite indexing set of cardinality $`N`$, and $`M`$ an arbitrary set. Write $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$ and $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=1\}`$, where $`g^*`$ is conjugate transpose for the involution induced by CM conjugation. Let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. For a finite place $`w`$, write $`\bar w`$ for its conjugate and $`g_w`$ for the component of $`g`$ at $`w`$.

Given a finite subset $`S`$ of the set $`\Sigma_f`$ of finite places of $`E`$, a function $`f:G_f\to(M\to\mathbb C)`$, and an assignment $`P:\Sigma_f\to\mathbb C[X]`$, we say that $`f`$ is spherical outside $`S`$ with Hecke polynomials $`P`$ if all three conditions hold:

1. $`f`$ is nonzero as a function.
2. For every $`k\in K_0`$ with $`k_v=1`$ at every $`v\in S`$, that is, every $`k`$ in $`K_0\cap G_f^S`$ with $`G_f^S`$ the subgroup trivial at the places of $`S`$, one has $`f(xk)(m)=f(x)(m)`$ for all $`x\in G_f`$ and $`m\in M`$.
3. For every finite place $`w`$ with $`\bar w\ne w`$, if $`w\notin S`$ and $`\bar w\notin S`$, then $`f`$ [has Hecke polynomial](grh_has_hecke_poly_at.md) $`P(w)`$ at $`w`$, that is, both of the following hold:
   - $`f`$ is fixed under right translation by every element of $`K_0`$ whose components away from $`\{w,\bar w\}`$ are the identity.
   - There exists a sequence $`t:\mathbb N\to\mathbb C`$ such that, with $`q_w`$ the cardinality of the residue field at $`w`$,

     $`\displaystyle P(w)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t(j)X^{N-j},`$

     and $`T_{w,j}f=t(j)f`$ for every $`j\in\mathbb N`$. Here $`q_w`$ is viewed in $`\mathbb C`$, $`\binom{j}{2}=0`$ for $`j<2`$, and $`T_{w,j}=T^{\rho_{\mathrm{reg}}}_{w,j}`$ is the [Hecke operator at the split place](grh_hecke_split.md) $`w`$ on the right regular representation $`\rho_{\mathrm{reg}}`$, namely the [local Hecke operator](grh_hecke_gl.md) $`(\rho_{\mathrm{reg}}\circ\iota_w)(T_j)`$ at index $`j`$ of the representation pulled back along the split-place embedding $`\iota_w`$ from $`\mathrm{GL}_n(E_w)`$ to $`G_f`$, with $`E_w`$ the completion of $`E`$ at $`w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/SphericalHecke.lean#L142-L143)

```lean
/-- f is nonzero, fixed by the integral points trivial at S, and has Hecke polynomial P(w) at
every split w with w, w̄ ∉ S. -/
def IsSphericalOff (S : Finset _) f (P : FinPlace E → _) := f ≠ 0 ∧ (∀ k ∈ Kf .. ⊓ Gf.trivialOn n S,
  rightRegular ℂ _ (M → ℂ) k f = f) ∧ ∀ w hw, w ∉ S → star w ∉ S → HasHeckePolyAt f w hw (P w)
```
