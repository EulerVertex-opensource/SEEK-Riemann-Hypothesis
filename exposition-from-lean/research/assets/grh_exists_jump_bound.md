---
type: lemma
title: "The Hodge–Tate jumps of a finitely generated representation are bounded"
status: draft
source:
  kind: note
depends_on: [grh_mem_span_same_weight, grh_jump_eq_zero_iff]
uses_definitions: [grh_the_prime, grh_over_gp, grh_jump, grh_hodge_tate_maps]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_jump_bound"
  module: "Lib.PadicHodge.Crystalline.Jumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Jumps.lean"
  lines: "109-112"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be a finitely generated $`R`$-module, let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$, and let $`\gamma\colon R\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism. Then there is $`a\in\mathbb N`$ such that for every $`k\in\mathbb Z`$ with $`\mathrm{jump}(\rho,\gamma,k)\ne0`$ one has $`-a\le k\le a`$. Here $`\mathrm{jump}(\rho,\gamma,k)`$ is the [jump multiplicity](../definitions/grh_jump.md), the $`\overline{\mathbb Q}_p`$-dimension of the [space of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) $`\mathrm{HT}_k(\rho,\gamma)`$, recorded as $`0`$ if that space is infinite-dimensional.

## Proof

**Notation.** Let $`V`$ be the set of $`\gamma`$-semilinear maps $`T\to\mathbb C_p`$, that is, additive maps $`F\colon T\to\mathbb C_p`$ with $`F(rx)=\gamma(r)F(x)`$ for all $`r\in R`$ and $`x\in T`$. With pointwise addition and the scalar multiplication $`(cF)(x)=c\,F(x)`$ for $`c\in\mathbb C_p`$, the set $`V`$ is a $`\mathbb C_p`$-vector space: $`cF`$ is additive, and $`(cF)(rx)=c\,\gamma(r)F(x)=\gamma(r)\,(cF)(x)`$ because $`\mathbb C_p`$ is commutative. Restricting scalars to $`\overline{\mathbb Q}_p\subseteq\mathbb C_p`$ makes $`V`$ a $`\overline{\mathbb Q}_p`$-vector space, and by the definition of the [space of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) each $`\mathrm{HT}_k(\rho,\gamma)`$, $`k\in\mathbb Z`$, is a $`\overline{\mathbb Q}_p`$-subspace of $`V`$. Put

```math
S=\bigcup_{k\in\mathbb Z}\mathrm{HT}_k(\rho,\gamma)\subseteq V .
```

**Claim 1.** $`V`$ is finite-dimensional over $`\mathbb C_p`$.

*Proof.* Since $`T`$ is finitely generated over $`R`$, choose generators $`t_1,\dots,t_m`$. The evaluation map $`E\colon V\to\mathbb C_p^m`$, $`E(F)=(F(t_1),\dots,F(t_m))`$, is $`\mathbb C_p`$-linear because the operations on $`V`$ are pointwise. It is injective: if $`F(t_l)=0`$ for all $`l`$, then every $`x\in T`$ can be written $`x=\sum_{l=1}^m r_lt_l`$ with $`r_l\in R`$, and additivity together with semilinearity give $`F(x)=\sum_{l=1}^m\gamma(r_l)F(t_l)=0`$. Hence $`\dim_{\mathbb C_p}V\le m`$. $`\square`$

**Claim 2.** There are $`n\in\mathbb N`$, elements $`f_1,\dots,f_n\in S`$ and integers $`k_1,\dots,k_n`$ such that $`f_i\in\mathrm{HT}_{k_i}(\rho,\gamma)`$ for each $`i`$ and $`S\subseteq\mathrm{span}_{\mathbb C_p}\{f_1,\dots,f_n\}`$.

*Proof.* Consider the finite families of elements of $`S`$ that are linearly independent over $`\mathbb C_p`$. The empty family is one of them, and by Claim 1 each has length at most $`\dim_{\mathbb C_p}V\le m`$. Hence there is such a family $`f_1,\dots,f_n`$ of maximal length $`n`$. Let $`s\in S`$. If $`s`$ were not in $`W=\mathrm{span}_{\mathbb C_p}\{f_1,\dots,f_n\}`$, then $`f_1,\dots,f_n,s`$ would be linearly independent: in a relation $`c_1f_1+\dots+c_nf_n+cs=0`$ we must have $`c=0`$, since otherwise $`s=-c^{-1}\sum_ic_if_i\in W`$; then all $`c_i=0`$ by the independence of the $`f_i`$. This longer independent family of elements of $`S`$ contradicts the maximality of $`n`$. So $`S\subseteq W`$. Finally, each $`f_i`$ lies in $`S`$, so we may choose $`k_i\in\mathbb Z`$ with $`f_i\in\mathrm{HT}_{k_i}(\rho,\gamma)`$. $`\square`$

**Choice of the bound.** With the data of Claim 2, set

```math
a=\max\bigl(\{0\}\cup\{|k_i|:1\le i\le n\}\bigr)\in\mathbb N ,
```

so that $`-a\le k_i\le a`$ for every $`i`$.

**Claim 3.** If $`\mathrm{jump}(\rho,\gamma,k)\ne0`$, then $`\mathrm{HT}_k(\rho,\gamma)`$ contains a nonzero map.

*Proof.* If every element of $`\mathrm{HT}_k(\rho,\gamma)`$ were the zero map, this space would be the zero $`\overline{\mathbb Q}_p`$-vector space, which is finite-dimensional of dimension $`0`$. By the definition of the [jump multiplicity](../definitions/grh_jump.md) (the dimension when finite), $`\mathrm{jump}(\rho,\gamma,k)=0`$. $`\square`$

**Conclusion.** Let $`k\in\mathbb Z`$ with $`\mathrm{jump}(\rho,\gamma,k)\ne0`$. By Claim 3 there is a nonzero $`f\in\mathrm{HT}_k(\rho,\gamma)`$. Then $`f\in S`$, so by Claim 2

```math
f\in\mathrm{span}_{\mathbb C_p}\{f_1,\dots,f_n\}.
```

Apply [the same-weight spanning lemma](grh_mem_span_same_weight.md) with index set $`\iota=\{1,\dots,n\}`$, weights $`i\mapsto k_i`$, the family $`(f_i)_{i\in\iota}`$ (which satisfies $`f_i\in\mathrm{HT}_{k_i}(\rho,\gamma)`$), $`u=k`$ and $`\varphi=f`$; its hypotheses are exactly that $`T`$ is finitely generated, $`f\in\mathrm{HT}_k(\rho,\gamma)`$ and the displayed membership. It gives

```math
f\in\mathrm{span}_{\overline{\mathbb Q}_p}\{f_i:1\le i\le n,\ k_i=k\}.
```

Suppose $`k<-a`$ or $`k>a`$. Since $`-a\le k_i\le a`$ for every $`i`$, no index satisfies $`k_i=k`$, so the spanning set above is empty and its span is $`\{0\}`$. Then $`f=0`$, contradicting the choice of $`f`$. Therefore $`-a\le k\le a`$. As $`a\in\mathbb N`$ was chosen independently of $`k`$, this proves the statement. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Jumps.lean#L109-L112)

```lean
lemma exists_jump_bound : ∃ a : ℕ, ∀ k, jump ρ γ k ≠ 0 → -a ≤ k ∧ k ≤ a
```
