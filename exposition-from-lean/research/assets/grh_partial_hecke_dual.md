---
type: lemma
title: "Inverse-transpose duality for partial Hecke operators"
status: draft
source:
  kind: note
depends_on: [grh_has_finite_cosets_partial_cosets, grh_mul_mem_partial_cosets_iff]
uses_definitions: [grh_partial_hecke, grh_partial_cosets, lib_spherical_hecke_operators_gln]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "partialHecke_dual"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "173-179"
  statement_hash: "578bf7ae2f74"
  proof_hash: "ef7a04ad4fa4"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a finite place of $`E`$, and write $`F=E_w`$ and $`\mathcal O=\mathcal O_w`$. Use the multiplicative valuation $`v`$ on $`F`$ with value group $`\{0\}\cup\{\exp(n):n\in\mathbb Z\}`$, where $`\exp(n)`$ denotes the value-group element indexed by $`n`$. Let $`V`$ be a complex vector space, let $`N,j\in\mathbb N`$, and let $`\rho`$ be a complex-linear representation of $`G=\mathrm{GL}_N(F)`$ on $`V`$. Put $`K_w=\mathrm{GL}_N(\mathcal O)`$ and let $`\alpha(g)=(g^{-1})^{\mathsf T}`$ be the inverse-transpose automorphism. Choose $`\varpi\in F^\times`$ satisfying $`v(\varpi)=\exp(-1)`$.

For $`r,s\in\mathbb N`$, let the [partial Hecke locus](../definitions/grh_partial_cosets.md) $`P^r_s`$ consist of those $`g\in G`$ for which all entries of $`g`$ have valuation at most $`1`$, all entries of $`g^{-1}`$ have valuation at most $`\exp(1)`$, the entries of $`g^{-1}`$ in columns with index less than $`r`$ have valuation at most $`1`$, and $`v(\det g)=\exp(-s)`$. Matrix indices range from $`0`$ to $`N-1`$. For a representation $`\sigma`$ of $`G`$ on $`V`$, write $`T^r_{s,\sigma}`$ for the [partial Hecke operator](../definitions/grh_partial_hecke.md) of $`\sigma`$, obtained by summing $`\sigma(g)`$ over the chosen representatives $`g`$ of cosets $`gK_w`$ that lie in $`P^r_s`$. This sum has finite support by the [finite coset support of the partial-coset indicator](grh_has_finite_cosets_partial_cosets.md).

Let $`m\in\mathbb N`$ and let $`x\in V`$ satisfy $`\rho(k)x=x`$ for every $`k\in K_w`$. For every $`i\in\mathbb N`$ satisfying $`m+(i+j)=N`$, let $`D=\mathrm{diag}(u)`$ be the diagonal matrix whose entry $`u_a`$ at index $`a`$ is $`1`$ if $`a< m`$ and $`\varpi^{-1}`$ otherwise. Then

```math
T^m_{j,\rho\circ\alpha}x=\rho(D)\bigl(T^m_{i,\rho}x\bigr).
```

## Proof

Set $`H=D^{-1}\alpha(g)=D^{-1}(g^{-1})^{\mathsf T}`$ for $`g\in G`$. We first show that $`g\in P^m_j`$ if and only if $`H\in P^m_i`$. Write $`A=g`$ and $`B=g^{-1}`$. Since $`v(\varpi)=\exp(-1)`$, for every $`a,b`$ we have

```math
v(H_{ab})=
\begin{cases}
v(B_{ba}),&a< m,\\
\exp(-1)v(B_{ba}),&a\ge m.
\end{cases}
```

Multiplication by $`\exp(-1)`$ is an order automorphism of the value group with zero, so the bound $`v(H_{ab})\le 1`$ for all $`a,b`$ is equivalent to the bounds $`v(B_{ba})\le 1`$ for $`a< m`$ and $`v(B_{ba})\le\exp(1)`$ for $`a\ge m`$. These are exactly the two entry conditions on $`B`$ in the definition of $`P^m_j`$, because $`1\le\exp(1)`$.

Also, $`H^{-1}=A^{\mathsf T}D`$, so

```math
v((H^{-1})_{ab})=
\begin{cases}
v(A_{ba}),&b< m,\\
\exp(1)v(A_{ba}),&b\ge m.
\end{cases}
```

In columns $`b< m`$, the two bounds required on $`H^{-1}`$ reduce to $`v(A_{ba})\le 1`$. In columns $`b\ge m`$, the bound $`v((H^{-1})_{ab})\le\exp(1)`$ is equivalent to $`v(A_{ba})\le 1`$. Thus the two entry conditions on $`H^{-1}`$ together are equivalent to integrality of every entry of $`g`$.

The hypothesis gives $`m\le N`$ and $`N-m=i+j`$. By multiplicativity of the determinant and its invariance under transpose, $`\det H=\varpi^{N-m}(\det g)^{-1}`$. Since $`\det g\ne 0`$, multiplicativity of $`v`$ gives

```math
v(\det H)=\exp(-(i+j))\,v(\det g)^{-1}.
```

Consequently $`v(\det H)=\exp(-i)`$ if and only if $`v(\det g)=\exp(-j)`$. This proves the membership equivalence, including empty index ranges, with the empty determinant equal to $`1`$.

Let $`f_s=\mathbf 1_{P^m_s}`$ and define $`f(g)=f_i(D^{-1}g)`$. The right-$`K_w`$ part of the [left parahoric and right integral invariance of partial Hecke cosets](grh_mul_mem_partial_cosets_iff.md) gives $`f_s(gk)=f_s(g)`$ for every $`k\in K_w`$. The same invariance holds for $`f`$, since $`D^{-1}(gk)=(D^{-1}g)k`$. The membership equivalence gives $`f_j=f\circ\alpha`$. The automorphism $`\alpha`$ is surjective and satisfies $`\alpha(g)\in K_w`$ exactly when $`g\in K_w`$, since inverse transpose preserves membership in the general linear subgroup over a subring. It therefore induces a bijection $`gK_w\mapsto\alpha(g)K_w`$. The summand $`f(g)\rho(g)x`$ is independent of the representative of $`gK_w`$, since $`f`$ is right-$`K_w`$-invariant and $`x`$ is $`K_w`$-fixed. Reindexing the finite sum along this bijection, as in the pullback of the Hecke action along a surjective group homomorphism, gives

```math
T^m_{j,\rho\circ\alpha}x=\sum_{gK_w\in G/K_w} f(g)\rho(g)x.
```

Left multiplication by $`D`$ also induces a bijection on $`G/K_w`$. Under $`gK_w=DhK_w`$, we may use $`Dh`$ as the representative, giving $`f(Dh)=f_i(h)`$ and $`\rho(Dh)x=\rho(D)\rho(h)x`$. The translated sum has finite support because $`f_i`$ does. Pulling the linear map $`\rho(D)`$ through this finite sum, as in the left translation of a Hecke function on a fixed vector, yields

```math
\sum_{gK_w\in G/K_w} f(g)\rho(g)x=\rho(D)\left(\sum_{hK_w\in G/K_w}f_i(h)\rho(h)x\right)=\rho(D)\bigl(T^m_{i,\rho}x\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L173-L179)

```lean
/-- Duality of lattices. Let T^r_j sum over the cosets in `partialCosets` r j, x be GL_N(𝒪_w)-fixed,
r + i + j = N. Then T^r_j for the representation g ↦ ρ((gᵀ)⁻¹) sends x to ρ(diag(1_r,
ϖ⁻¹1_{N−r})) T^r_i x, with T^r_i taken for ρ. -/
lemma partialHecke_dual i (e : m + (i + j) = N) : partialHecke (ρ.comp invTransposeGL.toMonoidHom) m
  j x = ρ (diagGL (if ·.1 < m then 1 else ϖ⁻¹)) (partialHecke ρ m i x) :=
  (heckeFun_comp _ (by simp [← mul_assoc]) hx hasFiniteCosets_partialCosets
  invTransposeGL.surjective invTransposeGL_mem_intGL (by tauto) fun g ↦ by
  subst e; have := g.det_ne_zero; simp [invTransposeGL, partialCosets, basicDoubleCoset, diagGL,
  apply_ite, *, prod_univ_add, field, ← g⁻¹.val_det_apply]; grind [le_of_lt, lt_mul_exp_iff_le
  one_ne_zero]).trans (apply_heckeFun hasFiniteCosets_partialCosets (by simp) hx _).2
```
