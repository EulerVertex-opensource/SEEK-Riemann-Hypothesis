---
type: lemma
title: "Removing finitely many Euler factors multiplies the Euler product by their product"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_euler_prod_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "eulerProd_erase"
  module: "Lib.ClassField.HeckeL.EulerProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/EulerProduct.lean"
  lines: "196-202"
---

## Statement

Let $`K`$ be a number field, let $`\Sigma_f`$ be its set of finite places, and for $`v\in\Sigma_f`$ let $`q_v`$ be its absolute norm. Let $`a\colon\Sigma_f\to\mathbb C`$ satisfy $`|a(v)|\le1`$ for every $`v`$. Let $`Q\subseteq\Sigma_f`$ be a finite set and define $`P\colon\mathbb C\to\mathbb C`$ by

```math
P(s)=\prod_{w\in Q}\bigl(1-a(w)\,q_w^{-s}\bigr),
```

with the complex power $`q_w^{-s}`$. Then:

1. the function $`t\mapsto P(t)`$ of a real variable $`t`$ is real-analytic at $`t=1`$;
2. $`P(1)\ne0`$;
3. for every real $`s>1`$,

   $`\displaystyle L(\mathbf 1_{\Sigma_f\setminus Q}\,a,\ s)=L(a,s)\,P(s),`$

   where $`L(b,\cdot)`$ is the [Euler product](../definitions/grh_euler_prod_2.md) of a coefficient family $`b`$, and $`\mathbf 1_{\Sigma_f\setminus Q}\,a`$ is the family equal to $`a(v)`$ for $`v\notin Q`$ and to $`0`$ for $`v\in Q`$.

## Proof

For every finite place $`v`$ one has $`q_v\ge2`$. Since the base $`q_v`$ is positive, its complex power is $`q_v^{-s}=\exp(-s\log q_v)`$, an entire function of $`s`$. Thus $`P`$ is entire, and its restriction to the real axis is real-analytic at $`1`$. Moreover,

```math
|a(v)q_v^{-1}|\le q_v^{-1}\le\tfrac12<1.
```

Every factor of $`P(1)`$ is therefore nonzero, so $`P(1)\ne0`$. These assertions also hold when $`Q`$ is empty, since then $`P=1`$.

We first justify using the convergent expression in the [definition of the Euler product](../definitions/grh_euler_prod_2.md). Write $`d_K=[K:\mathbb Q]`$. For every real $`\sigma>1`$,

```math
\sum_{v\in\Sigma_f}q_v^{-\sigma}
\le d_K\sum_{p\text{ rational prime}}p^{-\sigma}
\le d_K\sum_{n=2}^{\infty}n^{-\sigma}<\infty.
```

Indeed, above a rational prime $`p`$ there are at most $`d_K`$ prime ideals, since their positive ramification indices and residue degrees satisfy $`\sum_{v\mid p}e_vf_v=d_K`$, and each $`q_v=p^{f_v}\ge p`$.

Let $`b`$ be any coefficient family satisfying $`|b(v)|\le1`$. For real $`t\ge\sigma>1`$, the power series for the principal logarithm gives

```math
\log(1-b(v)q_v^{-t})
=-\sum_{k=1}^{\infty}\frac{b(v)^kq_v^{-kt}}{k},
\qquad
|\log(1-b(v)q_v^{-t})|
\le\frac{q_v^{-t}}{1-q_v^{-t}}
\le2q_v^{-\sigma}.
```

The logarithmic sum $`S_b(t)=\sum_v\log(1-b(v)q_v^{-t})`$ consequently converges absolutely and uniformly on $`[\sigma,\infty)`$. Its summands are continuous there, by the same power series, so $`S_b`$ is continuous. For any $`s>1`$ we may choose $`1<\sigma< s`$; hence $`\exp(-S_b)`$ is continuous at $`s`$. The extension by continuity from $`(1,\infty)`$ used in the definition therefore agrees at $`s`$ with this expression:

```math
L(b,s)=\exp(-S_b(s)).
```

Apply this to $`b=a`$ and to $`b=\mathbf1_{\Sigma_f\setminus Q}a`$, which both satisfy the same modulus bound. The logarithmic summand for the latter family is zero on $`Q`$ and equals that for $`a`$ off $`Q`$. Absolute convergence thus gives

```math
S_{\mathbf1_{\Sigma_f\setminus Q}a}(s)
=S_a(s)-\sum_{w\in Q}\log(1-a(w)q_w^{-s}).
```

All factors inside these finitely many logarithms are nonzero, because $`|a(w)q_w^{-s}|<1`$. Exponentiating and using $`\exp(\log z)=z`$ for $`z\ne0`$ yields

```math
L(\mathbf1_{\Sigma_f\setminus Q}a,s)
=\exp(-S_a(s))\prod_{w\in Q}(1-a(w)q_w^{-s})
=L(a,s)P(s),
```

as required.

## Formalization

```lean
lemma eulerProd_erase Q : let P s := ∏ w ∈ Q, (1 - a w * w.q ^ (-s))
  AnalyticAt ℝ (P ∘ ofReal) 1 ∧ P 1 ≠ 0 ∧ ∀ s > 1, eulerProd (indicator Qᶜ a) s = eulerProd a s * P
    s
```

With the section variables `(a : FinPlace K → ℂ)` and `(ha : ∀ v, ‖a v‖ ≤ 1)`, and `Q : Finset (FinPlace K)`.
