---
type: lemma
title: "A jump multiplicity of a finitely generated representation vanishes exactly when there are no nonzero Hodge–Tate maps"
status: draft
source:
  kind: note
depends_on: [grh_mem_span_same_weight]
uses_definitions: [grh_the_prime, grh_over_gp, grh_jump, grh_hodge_tate_maps]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "jump_eq_zero_iff"
  module: "Lib.PadicHodge.Crystalline.Jumps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Jumps.lean"
  lines: "104-105"
---

## Statement

Let $`p`$ be the [fixed prime](../definitions/grh_the_prime.md) and let $`\Gamma`$ be a [group](../definitions/grh_over_gp.md) over $`G_p`$, with homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ of open image. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be a finitely generated $`R`$-module, let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$, let $`\gamma\colon R\to\mathbb C_p`$ be a $`\mathbb Z_p`$-algebra homomorphism, and let $`u\in\mathbb Z`$. Then the [jump multiplicity](../definitions/grh_jump.md) satisfies

```math
\mathrm{jump}(\rho,\gamma,u)=0\iff\text{every }f\in\mathrm{HT}_u(\rho,\gamma)\text{ is the zero map},
```

where $`\mathrm{HT}_u(\rho,\gamma)`$ is the [space of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md) of weight $`u`$.

## Proof

We use the [same-weight spanning lemma](grh_mem_span_same_weight.md). Its finite-generation hypothesis holds because $`T`$ is finitely generated over $`R`$; all its group, representation and scalar-homomorphism data are those of the statement.

Put $`H=\mathrm{HT}_u(\rho,\gamma)`$, a vector space over $`E=\overline{\mathbb Q}_p`$ by the [definition of Hodge–Tate maps](../definitions/grh_hodge_tate_maps.md). First we prove that $`H`$ is finite-dimensional over $`E`$, so that the convention for infinite-dimensional spaces in the [definition of the jump](../definitions/grh_jump.md) will not intervene.

Let $`V`$ be the space of all additive $`\gamma`$-semilinear maps $`T\to\mathbb C_p`$, with pointwise operations. It is a $`\mathbb C_p`$-vector space: scalar multiplication preserves semilinearity because $`\mathbb C_p`$ is commutative. Choose finite $`R`$-generators $`t_1,\ldots,t_m`$ of $`T`$. The evaluation map

```math
V\longrightarrow\mathbb C_p^m,\qquad F\longmapsto(F(t_1),\ldots,F(t_m))
```

is $`\mathbb C_p`$-linear and injective. Indeed, if all $`F(t_i)`$ vanish, then for $`x=\sum_i r_i t_i`$ additivity and semilinearity give $`F(x)=\sum_i\gamma(r_i)F(t_i)=0`$. Thus $`\dim_{\mathbb C_p}V\le m`$.

Choose a $`\mathbb C_p`$-linearly independent family $`f_1,\ldots,f_n`$ in $`H`$ of maximal length. Such a family exists: the empty family is permitted, and the possible lengths are nonnegative integers at most $`m`$. Every $`f\in H`$ lies in their $`\mathbb C_p`$-span. Otherwise adjoining $`f`$ would preserve independence: in a linear relation involving $`f`$, a nonzero coefficient of $`f`$ would express it in that span, and when that coefficient is zero independence of the $`f_i`$ forces all other coefficients to vanish. This contradicts maximality.

Apply the same-weight spanning lemma to the family $`(f_i)_{1\le i\le n}`$ with every weight equal to $`u`$. For any $`f\in H`$, its membership in their $`\mathbb C_p`$-span, just proved, is the remaining hypothesis. The lemma gives

```math
f\in\mathrm{span}_{E}\{f_1,\ldots,f_n\}.
```

The reverse inclusion holds because $`H`$ is an $`E`$-subspace containing the $`f_i`$. Moreover the $`f_i`$ are $`E`$-linearly independent: an $`E`$-linear relation is also a $`\mathbb C_p`$-linear relation under the inclusion $`E\subseteq\mathbb C_p`$. They therefore form an $`E`$-basis of $`H`$, and $`\dim_E H=n<\infty`$. This argument includes $`n=0`$, when the displayed span is the zero space.

Consequently $`\mathrm{jump}(\rho,\gamma,u)=\dim_E H=n`$. If the jump is zero, then $`n=0`$ and the basis is empty, so $`H=\{0\}`$ and every $`f\in H`$ is the zero map. Conversely, if every $`f\in H`$ is zero, then $`H`$ is the zero vector space, whose empty basis has dimension zero; hence its jump is zero. These are the required two implications. $`\square`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Jumps.lean#L104-L105)

```lean
lemma jump_eq_zero_iff : jump ρ γ u = 0 ↔ ∀ f ∈ hodgeTateMaps ρ γ u, f = 0
```
