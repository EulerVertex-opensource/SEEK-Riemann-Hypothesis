---
type: lemma
title: "A Hodge–Tate map in the span of Hodge–Tate maps lies in the algebraic span of those of the same weight"
status: draft
source:
  kind: note
depends_on: [lib_tate_cp_galois_invariants]
uses_definitions: [grh_the_prime, grh_over_gp, grh_hodge_tate_maps]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "hodgeTateMaps.mem_span_same_weight"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "51-62"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be a finitely generated $`R`$-module, let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$, and let $`\gamma\colon R\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism. Write $`V`$ for the set of $`\gamma`$-semilinear maps $`T\to\mathbb C_p`$, that is, additive maps $`F`$ with $`F(rx)=\gamma(r)F(x)`$ for all $`r\in R`$ and $`x\in T`$; it is a $`\mathbb C_p`$-vector space under pointwise operations, and hence also a $`\overline{\mathbb Q}_p`$-vector space. For $`w\in\mathbb Z`$, let $`\mathrm{HT}_w(\rho,\gamma)\subseteq V`$ be the [space of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) of weight $`w`$.

Let $`\iota`$ be an arbitrary index set, let $`k\colon\iota\to\mathbb Z`$, and let $`(f_i)_{i\in\iota}`$ be a family in $`V`$ with $`f_i\in\mathrm{HT}_{k(i)}(\rho,\gamma)`$ for every $`i\in\iota`$. Let $`u\in\mathbb Z`$ and $`\varphi\in V`$ satisfy $`\varphi\in\mathrm{HT}_u(\rho,\gamma)`$ and $`\varphi\in\mathrm{span}_{\mathbb C_p}\{f_i:i\in\iota\}`$. Then

```math
\varphi\in\mathrm{span}_{\overline{\mathbb Q}_p}\{f_i:i\in\iota,\ k(i)=u\}.
```

## Proof

Write $`C=\mathbb C_p`$ and $`\overline{\mathbb Q}_p\subset C`$ for the fixed algebraic closure. If $`\varphi=0`$, it belongs to the asserted span. Assume henceforth that $`\varphi\ne0`$.

Span membership gives a finite subfamily of the $`f_i`$ whose $`C`$-span contains $`\varphi`$. Extract a basis of its span consisting of members of that subfamily. Thus there are distinct indices $`i_1,\ldots,i_r`$ such that $`f_{i_1},\ldots,f_{i_r}`$ are $`C`$-linearly independent and

```math
\varphi=\sum_{a=1}^r c_a f_{i_a},\qquad c_a\in C.
```

Here $`r\ge1`$, and we put $`k_a=k(i_a)`$.

Choose $`R`$-module generators $`x_1,\ldots,x_N`$ of $`T`$. Evaluation on these generators defines an injective $`C`$-linear map

```math
E:V\longrightarrow C^N,\qquad F\longmapsto(F(x_1),\ldots,F(x_N)).
```

Indeed, if $`F`$ vanishes on every $`x_\ell`$, its additivity and $`\gamma`$-semilinearity imply that it vanishes on every $`R`$-linear combination of the generators, hence on $`T`$. Consequently the columns of the $`N\times r`$ matrix $`A`$ with entries $`A_{\ell a}=f_{i_a}(x_\ell)`$ are linearly independent. Some $`r\times r`$ minor has nonzero determinant. For every $`\sigma\in G_p`$, applying the extended field automorphism $`\sigma`$ of $`C`$ to this determinant shows that the same minor of $`\sigma(A)`$ is nonzero. Thus the columns of $`\sigma(A)`$ are also independent.

Use the [defining Hodge–Tate identities](../definitions/grh_hodge_tate_maps.md) for $`\varphi`$ and for each $`f_{i_a}`$, evaluated at each $`x_\ell`$. Intersecting the finitely many resulting neighborhoods gives a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that whenever $`g\in\Gamma`$ and $`j(g)\in U`$,

```math
\begin{aligned}
\varphi(\rho(g)x_\ell)&=\chi(g)^{-u}\,j(g)(\varphi(x_\ell)),\\
f_{i_a}(\rho(g)x_\ell)&=\chi(g)^{-k_a}\,j(g)(f_{i_a}(x_\ell))
\end{aligned}
```

for all $`a,\ell`$. The [open-image hypothesis](../definitions/grh_over_gp.md) implies that $`j(\Gamma)\cap U`$ is a neighborhood of $`1`$. Since $`G_p`$ is profinite, choose an open subgroup $`H\subseteq j(\Gamma)\cap U`$. By the Galois correspondence, $`H=G_K`$ for a finite extension $`K/\mathbb Q_p`$ inside $`\overline{\mathbb Q}_p`$.

Fix $`\sigma\in H`$, and choose $`g\in\Gamma`$ with $`j(g)=\sigma`$. Let $`\chi_p:G_p\to\mathbb Z_p^\times`$ be the cyclotomic character, so $`\chi(g)=\chi_p(\sigma)`$. Evaluate the expansion of $`\varphi`$ at $`\rho(g)x_\ell`$ and use the preceding identities. Since Galois automorphisms preserve sums and products, this gives

```math
\sum_{a=1}^r c_a\chi_p(\sigma)^{-k_a}\sigma(A_{\ell a})
=\chi_p(\sigma)^{-u}\sum_{a=1}^r\sigma(c_a)\sigma(A_{\ell a})
\qquad(1\le\ell\le N).
```

The independence of the columns of $`\sigma(A)`$ implies equality of their coefficients. Multiplying by $`\chi_p(\sigma)^u`$ yields

```math
\sigma(c_a)=\chi_p(\sigma)^{u-k_a}c_a
\qquad(\sigma\in H,\ 1\le a\le r).
```

Equivalently, $`c_a`$ is invariant under $`G_K`$ in the twist $`C(k_a-u)`$, whose action is $`\sigma\cdot z=\chi_p(\sigma)^{k_a-u}\sigma(z)`$. The [Galois-invariants theorem for Tate twists](../library/tate_p_divisible_groups/assets/lib_tate_cp_galois_invariants.md), applied to the finite extension $`K`$, now gives

```math
c_a=0\quad\text{if }k_a\ne u,
\qquad c_a\in K\subseteq\overline{\mathbb Q}_p\quad\text{if }k_a=u.
```

The original expansion of $`\varphi`$ therefore uses only maps from the given family of weight $`u`$ and coefficients in $`\overline{\mathbb Q}_p`$. This is exactly the required conclusion. No finiteness assumption on $`\iota`$, or continuity assumption on $`\rho`$, was used: all intersections were over finitely many chosen maps and module generators.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L51-L62)

```lean
lemma hodgeTateMaps.mem_span_same_weight {k : ι → ℤ} {f} (hf : ∀ i,
  f i ∈ hodgeTateMaps ρ γ (k i)) {u φ} (hφ : φ ∈ hodgeTateMaps ρ γ u) (h
  : φ ∈ span ℂ_[p] (range f)) : φ ∈ span (PadicAlgCl p) (f '' {i | k i = u})
```
