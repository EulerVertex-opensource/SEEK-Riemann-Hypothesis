---
type: lemma
title: "Orthonormality of Green’s class functions and their skew of the constant function"
status: draft
source:
  kind: note
depends_on: [grh_is_cuspidal_green_cuspidal, grh_rank_inner_mul_of_is_cuspidal, grh_rank_inner_green_cuspidal_mul_mu]
uses_definitions: [grh_green_tau, grh_hall_skew, grh_theta_char_2, grh_hall_green_cuspidal, grh_brauer_lift]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "rankInner_greenTau"
  module: "Lib.LocalGL.Green.GreenTau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/GreenTau.lean"
  lines: "71-100"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field with a $`k`$-algebra structure, and let $`T`$ be a faithful multiplicative character of the algebraically closed field $`K`$. Let $`P\in k[X]`$ be monic and irreducible with $`P(0)\ne0`$, and put $`d=\deg P`$. For a polynomial $`S`$ write $`\tau_S`$ for [Green’s class function](../definitions/grh_green_tau.md) of $`S`$ (formed with $`T`$). For class functions $`F,H`$, the rank-$`d`$ pairing $`\langle F,H\rangle_d`$ is the average of $`\overline{F([g])}H([g])`$ over $`g\in\mathrm{GL}_d(k)`$, where $`[g]`$ is the similarity class of $`g`$. Then:

1. for every monic irreducible $`S\in k[X]`$ with $`S(0)\ne0`$, the rank-$`d`$ pairing satisfies $`\langle\tau_P,\tau_S\rangle_d=1`$ if $`S=P`$ and $`\langle\tau_P,\tau_S\rangle_d=0`$ otherwise;
2. if $`P(1)\ne0`$, the rank-$`d`$ [skew](../definitions/grh_hall_skew.md) of the constant function $`\mathbf 1`$ by $`\tau_P`$ is zero: $`(\tau_P)^{\perp}_d\mathbf 1=0`$.

## Proof

Write $`q=|k|`$, $`Q=q^d`$, $`\zeta=\exp(2\pi i/(Q-1))`$ and $`\langle F,H\rangle_d`$ for the average of $`\overline{F([g])}H([g])`$ over $`g\in\mathrm{GL}_d(k)`$. Let $`L`$ be a field with $`Q`$ elements, regarded as a $`k`$-algebra. Since $`K`$ is algebraically closed, there is a $`k`$-algebra map $`\phi\colon L\to K`$, and its image is the set of roots of $`X^Q-X`$ in $`K`$. Note $`d\ge1`$ because $`P`$ is irreducible.

**The characters $`\theta_x`$ on $`L^\times`$.** Let $`x\in K`$ be a root of a monic irreducible $`S\in k[X]`$ of degree $`d`$ with $`S(0)\ne0`$. Then $`x\in\phi(L^\times)`$, so $`x^{Q-1}=1`$ and $`T(x)`$ is a $`(Q-1)`$-st root of unity. Hence $`T(x)=\zeta^{a_x}`$ for some $`a_x\in\mathbb N`$, and the [character](../definitions/grh_theta_char_2.md) $`\theta_x`$ formed with $`Q`$ is $`T^{a_x}`$. Since $`T`$ is injective and multiplicative, it maps the cyclic group $`\phi(L^\times)`$ of order $`Q-1`$ isomorphically onto the group of $`(Q-1)`$-st roots of unity. Hence the characters of $`L^\times`$ are the $`T^a\circ\phi`$, and $`T^a\circ\phi=T^b\circ\phi`$ if and only if $`a\equiv b\pmod{Q-1}`$. Consequently, for roots $`x,y`$ of such polynomials and $`i\in\mathbb N`$,

```math
\theta_x\circ\phi=(\theta_y\circ\phi)^{q^i}\iff a_x\equiv q^ia_y\pmod{Q-1}\iff T(x)=T(y)^{q^i}=T(y^{q^i})\iff x=y^{q^i}.
```

By the definition of [Green's class function](../definitions/grh_green_tau.md), $`\tau_S=(-1)^d[C_{\theta_y}]_d`$, where $`y`$ is the chosen root of $`S`$ in $`K`$ (one exists because $`K`$ is algebraically closed) and $`C_\eta=(\beta_\eta\cdot\mu)*\mathbf 1`$ is [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md). Let $`x`$ be the chosen root of $`P`$, so $`\tau_P=(-1)^d[C_{\theta_x}]_d`$.

**A pairing formula.** Let $`B`$ be a class function. The function $`C_{\theta_x}`$ is [cuspidal](grh_is_cuspidal_green_cuspidal.md) and $`d\ne0`$, so by [the pairing with a Hall product](grh_rank_inner_mul_of_is_cuspidal.md),

```math
\langle C_{\theta_x},(B\cdot\mu)*\mathbf 1\rangle_d=\langle C_{\theta_x},B\cdot\mu\rangle_d\,\langle\mathbf 1,\mathbf 1\rangle_0+\langle\mathbf 1,B\cdot\mu\rangle_0\,\langle C_{\theta_x},\mathbf 1\rangle_d=\langle C_{\theta_x},B\cdot\mu\rangle_d+B(0)\,\langle C_{\theta_x},\mathbf 1\rangle_d,
```

where $`B(0)`$ is the value on the zero-dimensional class, at which $`\mu`$ is $`1`$. By [the pairing](grh_rank_inner_green_cuspidal_mul_mu.md) of $`C_\eta`$ with $`B\cdot\mu`$, with $`[L:k]=d`$,

```math
\langle C_{\theta_x},B\cdot\mu\rangle_d=\frac1{|L^\times|}\sum_{z\in L^\times}\overline{\theta_x(\phi(z))}\,B([M_z]),
```

where $`M_z`$ is multiplication by $`z`$ on $`L`$.

**Part 1.** If $`\deg S\ne d`$, then $`\tau_S`$ vanishes on classes of dimension $`d`$, so $`\langle\tau_P,\tau_S\rangle_d=0`$, and $`S\ne P`$. Let $`\deg S=d`$ and let $`y`$ be the chosen root of $`S`$. As $`(-1)^d`$ is real, $`\langle\tau_P,\tau_S\rangle_d=\langle C_{\theta_x},C_{\theta_y}\rangle_d`$. Apply the pairing formula with $`B=\beta_{\theta_y}`$, the [Brauer lift](../definitions/grh_brauer_lift.md). The characteristic polynomial of the zero-dimensional class has no roots, so $`B(0)=0`$. The characteristic polynomial of $`M_z`$ is $`\prod_{i< d}(X-z^{q^i})`$, so $`\beta_{\theta_y}([M_z])=\sum_{i< d}\theta_y(\phi(z))^{q^i}`$. Orthogonality of the characters of the finite group $`L^\times`$ gives

```math
\langle\tau_P,\tau_S\rangle_d=\sum_{i< d}\frac1{|L^\times|}\sum_{z\in L^\times}\overline{\theta_x(\phi(z))}\,\theta_y(\phi(z))^{q^i}=\#\{i< d:\ x=y^{q^i}\},
```

by the equivalence above. The roots of $`S`$ in $`K`$ are $`y,y^q,\dots,y^{q^{d-1}}`$, and they are distinct. If $`S=P`$, then $`x`$ is exactly one of them and the count is $`1`$. If $`S\ne P`$, then $`P`$ and $`S`$ are distinct monic irreducible polynomials, so they have no common root and the count is $`0`$.

**Part 2.** For every class $`a`$, the rank-$`d`$ [skew](../definitions/grh_hall_skew.md) is $`(\tau_P)^\perp_d\mathbf 1(a)=\langle\tau_P,\mathbf 1\rangle_d`$, because the block average of the constant function $`\mathbf 1`$ is $`1`$. Moreover, $`\langle\tau_P,\mathbf 1\rangle_d=(-1)^d\langle C_{\theta_x},\mathbf 1\rangle_d`$. Apply the pairing formula with $`B=\mathbf 1`$. Since $`\mu`$ is the inverse of $`\mathbf 1`$, the function $`\mu*\mathbf 1`$ is the unit of $`\mathrm{Hall}(k)`$ and vanishes in dimension $`d\ge1`$, so the left side is $`0`$. Therefore

```math
\langle C_{\theta_x},\mathbf 1\rangle_d=-\langle C_{\theta_x},\mu\rangle_d=-\frac1{|L^\times|}\sum_{z\in L^\times}\overline{\theta_x(\phi(z))}.
```

This vanishes unless $`\theta_x\circ\phi=T^{a_x}\circ\phi`$ is trivial on $`L^\times`$, that is, unless $`a_x\equiv0\pmod{Q-1}`$. That would mean $`T(x)=1=T(1)`$, hence $`x=1`$ by injectivity of $`T`$, which is excluded by $`P(1)\ne0`$. Hence $`(\tau_P)^\perp_d\mathbf 1=0`$.

## Formalization

```lean
lemma rankInner_greenTau (hm : P.Monic) : (∀ S, Irreducible S → S.Monic → S.coeff 0 ≠ 0 →
  rankInner P.natDegree (greenTau T P) (greenTau T S) = ite (P = S) 1 0) ∧
  (P.eval 1 ≠ 0 → skew P.natDegree (greenTau T P) constOne = 0) :=
```
