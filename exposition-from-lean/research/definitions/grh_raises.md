---
type: definition
title: "Additive submonoid of kernel data satisfying a Weyl gauge bound"
status: draft
depends_on: [grh_weyl_gauge, grh_weyl_index, grh_kernel_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Kernel.raises"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "100-102"
  statement_hash: "63317551d994"
  proof_hash: "2c35248d2dc5"
uses_definitions: [grh_parameters_e, grh_parameters_n1]
---

## Statement

Let $`P`$ be a parameter record with natural numbers $`N_0,q`$, where $`18480\mid N_0`$, $`q`$ is prime, $`N_0\mid 2(q+1)`$, and $`N_0\nmid(q+1)`$. For $`s\in\mathbb N`$, take the [cyclotomic field](grh_parameters_e.md) $`E=E(P,s)=\mathbb Q(i\sqrt q)(\zeta)`$, where $`\zeta`$ is a primitive root of unity of [order](grh_parameters_n1.md) $`N_1(P,s)`$. This order is $`N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ for $`s\ge1`$ and $`243N_0`$ for $`s=0`$. Use the CM type whose embeddings extend the given inclusion of $`\mathbb Q(i\sqrt q)`$ into $`\mathbb C`$. Write $`I`$ for the infinite places of $`E`$. Let $`n,n'`$ be finite index sets, let $`\kappa:I\to(\mathbb N\to\mathbb N)`$ and $`e,e_a:I\to\mathbb Z`$, let $`K\le G_f(E,n)`$, and let $`S`$ be a complex module. Here $`G_f(E,m)`$ is the group of invertible matrices indexed by $`m`$ over the finite adeles of $`E`$ satisfying $`x^*x=1`$. Fix a prime $`p`$ and a ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$ as the chosen $`p`$-adic place.

For $`m=n,n'`$, let $`W_m`$ be the space of complex-valued functions on the [Weyl index set](grh_weyl_index.md) $`I_{m,\kappa}`$, the set of families of chosen standard fillings at the infinite places. Take an [abstract theta kernel](grh_kernel_2.md) $`k`$ for $`(n,n',\kappa,e,e_a,K,S)`$. Write $`\omega_k`$ for its representation of $`G_f(E,n)\times G_f(E,n')`$ on $`S`$ and $`J_k:S\to\mathrm{Hom}_{\mathbb C}(W_n,W_{n'})`$ for its complex-linear jet-matrix map.

For $`x\in G_f(E,m)`$, $`u\in W_m`$, and $`t:I\to\mathbb Z`$, write $`\lVert u\rVert^{t}_{\iota_p,x}`$ for the [Weyl gauge](grh_weyl_gauge.md) of weight $`(\kappa,t)`$; the index set $`m`$ is the one of $`x`$. At each $`\tau\in I`$, map $`x^{-1}`$ entrywise to $`\mathbb C_p`$ using the finite-adele extension of $`z\mapsto\iota_p(\Phi_\tau(\overline z))`$, where $`\Phi_\tau`$ is the chosen CM embedding. Apply the Weyl representation of weight $`(\kappa,t)`$ of the resulting family of matrices to the coordinate vector $`\iota_p\circ u`$. This representation uses the Schur matrix multiplied by the product of the placewise determinant powers with exponents $`t(\tau)`$. The gauge is the supremum norm of the resulting vector, given by its largest coordinate $`p`$-adic absolute value and equal to zero for an empty coordinate set.

For $`d\in G_f(E,n)`$, $`d'\in G_f(E,n')`$, and $`c\in\mathbb R`$, we write $`S^{\le c}_k(d,d')`$ for the additive submonoid of $`S`$ consisting of the $`\Phi\in S`$ such that for every $`g\in G_f(E,n)`$, every $`h\in G_f(E,n')`$, and every $`\xi\in W_n`$,

```math
\bigl\lVert J_k(\omega_k(g,h)\Phi)(\xi)\bigr\rVert^{e_a}_{\iota_p,hd'}
\le \max\{c,0\}\,\lVert\xi\rVert^{e}_{\iota_p,gd}.
```

The additive submonoid contains $`0`$ and uses the addition of $`S`$. For fixed $`g,h,\xi`$, the vector on the left depends linearly on $`\Phi`$. Its gauge vanishes at zero, and the ultrametric inequality bounds the gauge at a sum by the maximum of the two gauges. The factor $`\max\{c,0\}`$ makes the right-hand side nonnegative for every real $`c`$, and for $`c\le 0`$ the condition requires the output gauge to vanish.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L100-L102)

```lean
/-- The additive monoid of data Φ such that, for all g, h, ξ, the gauge of ker(ω(g,h)Φ)ξ at hd'
is at most max(c,0) times the gauge of ξ at gd. -/
def _root_.Kernel.raises d d' c := show AddSubmonoid S by
  use! {Φ | ∀ g h ξ, weylGauge _ ea (h * d') (k.jetMatrix (k.ω (g, h) Φ) ξ) ≤ max c 0 * weylGauge κ
    e (g * d) ξ} <;> simp_all [weylGauge, (IsUltrametricDist.norm_add_le_max ..).trans, mul_nonneg]
```
