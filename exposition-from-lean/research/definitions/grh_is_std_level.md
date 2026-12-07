---
type: definition
title: "Standard lattice level at an integral place"
status: draft
depends_on: [grh_level_2, grh_is_lattice_level, grh_ideal_zeta, grh_integral_place_r, grh_shape_n, grh_semilocal_field, grh_split_gram, grh_split_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel"
  module: "New.Filling.StandardLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StandardLevel.lean"
  lines: "86-88"
  statement_hash: "da2c969083e9"
  proof_hash: "0c3f15e05ccd"
uses_definitions: []
---

## Statement

Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$, and let $`m\in\mathbb N`$. Put $`n=\varrho+1`$, the [number of frame vectors](grh_shape_n.md), and $`k=|\kappa|`$. Let $`A`$ be a [semilocal field](grh_semilocal_field.md) with a ring involution, and fix an integral place $`P`$ on $`A`$. Write $`R`$ for its [compact open subring](grh_integral_place_r.md) and $`\mathrm{vol}_A`$ for the given additive Haar measure on $`A`$.

Let $`T`$ be a matrix over $`A`$ whose row and column index sets are both $`M=\kappa\sqcup\{z\}`$. Write $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$ for the index set of the whole space. Let $`J=J_T`$ be the [split Gram matrix](grh_split_gram.md) with middle block $`T`$, identity blocks pairing the two copies of $`\{0,\ldots,\varrho-1\}`$, and all other blocks zero. Assume $`J`$ is Hermitian and invertible over $`A`$. Write $`G=U(J)=\{x\in\mathrm{GL}_I(A):x^*Jx=J\}`$, where $`*`$ on matrices denotes conjugate transpose.

Fix a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m+1)`$. Its basis matrix $`B`$ has rows indexed by $`M`$ and columns indexed by $`\{0,1\}\sqcup\bigl(\{0,\ldots,m\}\sqcup\iota\sqcup\{0,\ldots,m\}\bigr)`$, two indices followed by the [split index set](grh_split_index.md) for $`m+1`$ and $`\iota`$. The basis conditions require $`B^*TB=\begin{pmatrix}0&1\\1&0\end{pmatrix}\oplus J_{m+1,I_\iota}`$, the Gram matrix of a hyperbolic plane plus the hyperbolic Gram matrix $`J_{m+1,I_\iota}`$: one distinguished hyperbolic pair, $`m+1`$ further hyperbolic pairs, and an orthonormal part indexed by $`\iota`$. They also require $`\mathrm{mod}_A(\det T)=1`$ and
```math
k+1=|\iota|+2(m+1)+2.
```

The other level data are measures $`\theta`$ and $`\mu_H`$ on $`G`$, a unit $`g\in A^\times`$, a set $`\mathcal B\subseteq A^I`$, a box $`B_{\mathrm{box}}\subseteq G`$, and a set of positions $`C_{\mathrm{pos}}\subseteq G`$. Both measures are countable sums of finite measures, and $`\mu_H`$ is nonzero. The measure $`\theta`$ is concentrated on the subgroup $`H_\varrho`$ fixing the basis below the floor $`\varrho`$, and its pushforward by $`x\mapsto x^{-1}e_z`$ is the basis's floor quadric measure $`\mathsf q_\varrho`$ at the last frame position, with the default parameter. Here $`e_z`$ is the coordinate vector at $`z`$. Write $`\mathsf H`$ and $`\mathsf U`$ for the Bessel middle and unipotent subgroups in $`G`$. The measure $`\mu_H`$ is concentrated on $`\mathsf H`$, satisfies $`\mu_H*\delta_s=\mu_H`$ for every $`s\in\mathsf H`$, and satisfies
```math
\mu_H\bigl(\{h\in G:\exists u\in\mathsf U,\ u(hx)\in B_{\mathrm{box}}\}\bigr)\le 1\qquad\text{for every }x\in G.
```
The underlying scalar of $`g`$ is fixed by the involution. The set $`\mathcal B`$ is open, contains zero, and has compact closure. The box $`B_{\mathrm{box}}`$ is compact and $`C_{\mathrm{pos}}`$ is measurable.

We say that $`F`$ is a standard level (at $`P`$) when the following conditions hold. First, $`F`$ is a [lattice level](grh_is_lattice_level.md) at $`P`$. This requires $`J`$ to be Hermitian and to lie in $`\mathrm{GL}_I(R)`$, all entries of $`B`$ to lie in $`R`$, and the scalar $`g`$ to lie in $`R`$ and satisfy $`\overline g=g`$. For $`a\in A^\times`$, let $`\Gamma_J(a)`$ be the principal congruence subgroup of $`x\in G\cap\mathrm{GL}_I(R)`$ for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. The box, ball, and positions satisfy
```math
\begin{aligned}
\mathrm{vol}_A(R^\times)&\le\theta(B_{\mathrm{box}}), & B_{\mathrm{box}}&=\Gamma_J(1), & \mu_H(B_{\mathrm{box}})&=1,\\
\mathcal B&=R^I\subseteq A^I, & C_{\mathrm{pos}}&=\{y^{-1}uy:y\in G,\ u\in\mathsf U\}\,\Gamma_J(g).
\end{aligned}
```
Here $`R^\times`$ is viewed as a subset of $`A`$, and the last product is pointwise set multiplication in $`G`$. The lattice-level conditions also require a vector $`u\in A^I`$ with
```math
u^*J=e_z^{\mathsf T},\qquad u_z=0,
```
where $`u^*`$ is the conjugate-transpose row of $`u`$.

Second, define the [ideal zeta sum](grh_ideal_zeta.md) for $`s\in\mathbb N`$ by
```math
\zeta_R(s)=\sum_{\substack{\mathfrak a\text{ an ideal of }R\\ [R:\mathfrak a]<\infty}}\bigl([R:\mathfrak a]^{-1}\bigr)^s\in[0,\infty].
```
The index $`[R:\mathfrak a]`$ is the cardinality of $`R/\mathfrak a`$. The sum ranges over the ideals whose quotient has nonzero cardinality, where an infinite quotient is given cardinality $`0`$; this excludes infinite quotients. The inequalities required of $`F`$ are
```math
\zeta_R(m)^n\le 1+(1/2)^n,\qquad m<9n,\qquad 13n\le |\iota|.
```
The zeta sum and its power use extended nonnegative real arithmetic. The number $`1+(1/2)^n`$ is computed in $`\mathbb R`$ and viewed in $`[0,\infty]`$, and the two rank inequalities use natural numbers. The zeta formula includes $`s=0`$, with each summand equal to $`1`$.

Third, there exists a measure $`\nu`$ on $`G`$ that is a left Haar measure and is also invariant under right translation.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StandardLevel.lean#L86-L88)

```lean
/-- A lattice level with m+1 further hyperbolic pairs, ζ_R(m)^(ϱ+1) ≤ 1 + 2^(−ϱ−1), m < 9(ϱ+1)
and 13(ϱ+1) ≤ |ι|, in a unimodular unitary group. -/
class IntegralPlace.IsStdLevel (F : Level ι T (m + 1)) extends P.IsLatticeLevel F where
  zeta_rank : idealZeta P.R m ^ 𝔰.n ≤ .ofReal (1 + 2⁻¹ ^ 𝔰.n) ∧ m < 9 * 𝔰.n ∧ 13 * 𝔰.n ≤ card ι
  unimodular : ∃ ν : Measure T.G, ν.IsHaarMeasure ∧ ν.IsMulRightInvariant
```
