---
type: definition
title: "Green’s class function associated with a polynomial"
status: draft
depends_on: [grh_hall_green_cuspidal, grh_theta_char_2, grh_moebius, grh_brauer_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "greenTau"
  module: "Lib.LocalGL.Green.FrobeniusOrbits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/FrobeniusOrbits.lean"
  lines: "38-39"
  statement_hash: "f32cd0752427"
  proof_hash: "d85c8268bd2b"
uses_definitions: []
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field equipped with a $`k`$-algebra structure, let $`T`$ be a multiplicative character of $`K`$ with values in $`\mathbb C`$, and let $`P\in k[X]`$. A multiplicative character here is a character on $`K^\times`$ extended by zero at $`0`$. Put $`d=\deg P`$, with the convention $`\deg 0=0`$, and put $`Q=|k|^d`$.

Let $`x=\varepsilon_{y\in K}[P_K(y)=0]`$, where $`P_K`$ is obtained from $`P`$ by mapping its coefficients to $`K`$. Define

```math
\zeta=\exp\!\left(\frac{2\pi i}{\max(Q-1,0)}\right),\qquad
 a=\varepsilon_{m\in\mathbb N}[T(x)=\zeta^m],\qquad
 \theta_x=T^a.
```

Each $`\varepsilon`$ selects a witness if one exists and an unspecified element of its domain otherwise. The denominator is formed by truncated natural subtraction and then viewed in $`\mathbb C`$. Complex division by zero is zero, so $`\zeta=1`$ when $`Q=1`$. The power $`T^a`$ is taken in the monoid of multiplicative characters, so $`\theta_x(0)=0`$ even when $`a=0`$; this is the [multiplicative character from a chosen exponent](grh_theta_char_2.md).

We write $`\tau_P`$ for the function, depending also on $`T`$, that takes complex values on similarity classes $`[g]`$ of all endomorphisms $`g\colon V\to V`$ of finite-dimensional $`k`$-vector spaces, including dimension zero, defined as follows. Let $`\mathbf 1`$ be the class function with value $`1`$ in every dimension. For class functions $`F,H`$, the induction product is

```math
(F*H)([g])=\sum_{\substack{W\le V\\g(W)\subseteq W}}F([g|_W])\,H([g_{V/W}]),
```

where $`g_{V/W}`$ is the induced endomorphism on $`V/W`$. Let $`\mu`$ be the [Möbius function for the induction product](grh_moebius.md), the inverse of $`\mathbf 1`$ under $`*`$, whose identity is the function equal to $`1`$ in dimension zero and $`0`$ elsewhere. For each endomorphism $`h`$, let $`\beta_{\theta_x}([h])`$ be the sum of $`\theta_x(\lambda)`$ over the roots $`\lambda`$ in $`K`$ of the characteristic polynomial of $`h`$ after mapping its coefficients to $`K`$, counted with multiplicity; this is the [Brauer lift](grh_brauer_lift.md) of $`\theta_x`$. Then

```math
\tau_P([g])=
\begin{cases}
(-1)^d\bigl((\beta_{\theta_x}\cdot\mu)*\mathbf 1\bigr)([g]),&\dim_k V=d,\\
0,&\dim_k V\ne d,
\end{cases}
```

where $`\beta_{\theta_x}\cdot\mu`$ denotes pointwise multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/FrobeniusOrbits.lean#L38-L39)

```lean
/-- Green's class function τ_P: (−1)^d times the rank d part of C_{θ_x}, where d = deg P, x is a
chosen root of P in K, and θ_x is taken for Q = |k|^d. -/
def greenTau := (-1 : ℂ) ^ P.natDegree • (Hall.greenCuspidal k
  (thetaChar T (.card k ^ P.natDegree) (epsilon (P.aeval · = 0)))).rankPart P.natDegree
```
