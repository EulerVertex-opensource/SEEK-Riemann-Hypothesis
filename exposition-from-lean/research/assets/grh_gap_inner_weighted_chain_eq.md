---
type: lemma
title: "Gram form of the weighted chains of a triangle"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_triangle, grh_weighted_chain, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTriangle.inner_weightedChain_eq"
  module: "New.Exchange.TriangleNorms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleNorms.lean"
  lines: "54-66"
---

## Statement

Let $`I`$ be a type, $`m\in\mathbb N`$, $`(F(i,n))_{i,n\in\mathbb N}`$ and $`V`$ complex inner product spaces (inner products conjugate-linear in the first variable), $`w\colon I\times\mathbb N\to\mathbb N`$ with $`w(t,n)\ne0`$ for all $`t,n`$, $`M`$ a predicate on $`\mathbb N\times\mathbb C^I`$, $`G`$ a proposition, $`a(t,i,n)\colon F(i,n)\to F(i,n+1)`$ and $`d(t,i,n)\colon F(i,n+1)\to F(i+1,n)`$ complex-linear maps and $`j_i\colon V\to F(i,0)`$ linear isometries, such that $`(a,d,j)`$ is a [weighted triangle](../definitions/grh_is_triangle.md) for $`m`$, $`w`$, $`M`$ and $`G`$. Assume that $`G`$ holds. Let $`U`$ be a complex vector space, $`s\colon U\to V`$ a map and $`S(t,i)\in\mathrm{End}_{\mathbb C}(U)`$ for $`t\in I`$, $`i\in\mathbb N`$, such that for every $`i< m`$, every $`t`$ and all $`x\in V`$, $`y\in U`$,

```math
w(t,0)\,\bigl\langle a(t,i,0)(j_ix),\,a(t,i,0)(j_i(s(y)))\bigr\rangle=\bigl\langle x,\,s(S(t,i)y)\bigr\rangle .
```

Then for all $`n,i\in\mathbb N`$ with $`i+n=m`$ there is $`\kappa\in\mathbb C^I`$ with $`M(n^2,\kappa)`$ such that for every $`t\in I`$ there is $`T\in\mathrm{End}_{\mathbb C}(U)`$ with $`\det T=\prod_{i\le k< m}\det S(t,k)`$ and, for all $`x\in V`$ and $`y\in U`$,

```math
\bigl\langle C_{t,i,n}(j_ix),\,C_{t,i,n}(j_i(s(y)))\bigr\rangle=\kappa(t)\,\frac{w(t,0)\,w(t,1)^n}{w(t,n)}\,\bigl\langle x,\,s(Ty)\bigr\rangle,
```

where $`C_{t,i,n}`$ is the [weighted chain](../definitions/grh_weighted_chain.md) of row $`i`$ and $`\det`$ follows item 15 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Fix the [weighted triangle](../definitions/grh_is_triangle.md) $`(a,d,j)`$. Throughout, $`t\in I`$ is arbitrary, we abbreviate $`w_k=w(t,k)`$, which is a nonzero real number, and we write $`C_{i,n}=C_{t,i,n}`$ for the [weighted chain](../definitions/grh_weighted_chain.md), so that $`C_{i,0}=\mathrm{id}`$ and $`C_{i,n+1}=w_n\,a_{t,i,n}C_{i,n}`$. Since the inner product is linear in the second variable, an identity $`\langle z,u\rangle=c\langle z,u'\rangle`$ for all $`z`$ means $`u=cu'`$. We first prove two auxiliary statements.

**Claim 1 (descent).** Let $`i+n< m`$. There are $`\beta,\kappa\colon I\to\mathbb C`$ such that for every $`t`$ and $`y\in F(i,0)`$

```math
C_{i+1,n}\bigl(d_{t,i,0}a_{t,i,0}y\bigr)=\frac{w_{n+1}}{w_1w_0\overline{\beta(t)}}\,d_{t,i,n}\bigl(C_{i,n+1}y\bigr),
```

with complex division as in item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and such that, if $`G`$ holds, $`M(n,\kappa\beta)`$ holds and for every $`t`$, $`y\in V`$ and $`z\in F(i,n+1)`$

```math
\bigl\langle z,a_{t,i,n}C_{i,n}(j_iy)\bigr\rangle=\kappa(t)\bigl\langle d_{t,i,n}z,C_{i+1,n}(j_{i+1}y)\bigr\rangle .
```

*Proof.* Induction on $`n`$. For $`n=0`$ take $`\beta=\kappa=1`$: the first identity reads $`d_{t,i,0}a_{t,i,0}y=w_0^{-1}d_{t,i,0}(w_0a_{t,i,0}y)`$, $`M(0,1)`$ is the unit cost, and the second identity is the adjunction in the length-one condition (note $`i< m`$). For the step, let $`i+n+1< m`$, take $`\beta,\kappa`$ from the induction hypothesis (valid since $`i+n< m`$) and take $`\beta'`$ from the square law at $`(i,n)`$. If $`G`$ holds, take $`\kappa'`$ from the conditional part of that law. If $`G`$ is false, take $`\kappa'`$ to be the constant function $`1`$. The first part of the square law says $`a_{t,i+1,n}d_{t,i,n}=\frac{w_{n+2}}{w_n\overline{\beta'(t)}}\,d_{t,i,n+1}a_{t,i,n+1}`$ on $`F(i,n+1)`$. Put $`\beta''=\beta\beta'`$ and $`\kappa''=\kappa\kappa'`$. Then

```math
C_{i+1,n+1}(d_{t,i,0}a_{t,i,0}y)=w_na_{t,i+1,n}\frac{w_{n+1}}{w_1w_0\overline{\beta(t)}}d_{t,i,n}C_{i,n+1}y=\frac{w_{n+1}w_{n+2}}{w_1w_0\overline{\beta''(t)}}\,d_{t,i,n+1}a_{t,i,n+1}C_{i,n+1}y,
```

and $`w_{n+1}a_{t,i,n+1}C_{i,n+1}=C_{i,n+2}`$ gives the first identity at $`n+1`$. Assume $`G`$. From $`M(0,\kappa')`$ and $`M(1,\beta')`$ we get $`M(1,\kappa'\beta')`$, and with $`M(n,\kappa\beta)`$ we get $`M(n+1,\kappa''\beta'')`$ by multiplicativity of costs. Given $`z\in F(i,n+2)`$, let $`x\in F(i,n+1)`$ be the element supplied by the second part of the square law, so that $`\langle a_{t,i,n+1}u,z\rangle=\langle u,x\rangle`$ for all $`u`$. Then, using the induction hypothesis with $`z`$ replaced by $`x`$,

```math
\bigl\langle z,a_{t,i,n+1}C_{i,n+1}j_iy\bigr\rangle=\bigl\langle x,C_{i,n+1}j_iy\bigr\rangle=w_n\bigl\langle x,a_{t,i,n}C_{i,n}j_iy\bigr\rangle=w_n\kappa(t)\bigl\langle d_{t,i,n}x,C_{i+1,n}j_{i+1}y\bigr\rangle,
```

and the square law turns the last expression into $`w_n\kappa(t)\kappa'(t)\langle d_{t,i,n+1}z,a_{t,i+1,n}C_{i+1,n}j_{i+1}y\rangle=\kappa''(t)\langle d_{t,i,n+1}z,C_{i+1,n+1}j_{i+1}y\rangle`$.

**Claim 2 (injectivity).** If $`i+n\le m`$, $`y\in V`$ and $`C_{i,n}(j_iy)=0`$, then $`y=0`$.

*Proof.* Induction on $`n`$, for all $`i`$ at once. For $`n=0`$ this holds because $`j_i`$ is an isometry. Let $`i+n+1\le m`$ and $`C_{i,n+1}(j_iy)=0`$. The length-one condition ($`i< m`$) gives $`v\in V`$ with $`j_{i+1}v=d_{t,i,0}a_{t,i,0}j_iy`$ such that $`v=0`$ implies $`y=0`$. By Claim 1 at $`(i,n)`$, $`C_{i+1,n}(j_{i+1}v)`$ is a multiple of $`d_{t,i,n}C_{i,n+1}(j_iy)=0`$, so the induction hypothesis at $`(i+1,n)`$ gives $`v=0`$, hence $`y=0`$.

**Main induction.** We prove the statement by induction on $`n`$, for all $`i`$ with $`i+n=m`$. The identity has determinant $`1`$, and determinants multiply under composition. In finite dimension these are the ordinary determinant laws. In infinite dimension each determinant in these laws is $`1`$ by item 15. For $`n=0`$ we have $`i=m`$; take $`\kappa=1`$, which satisfies $`M(0,1)`$, and $`T=\mathrm{id}_U`$, whose determinant is the empty product. Since $`j_m`$ is an isometry, $`\langle j_mx,j_ms(y)\rangle=\langle x,s(y)\rangle`$, and the weight factor is $`w_0w_1^0/w_0=1`$.

For the step let $`i+n+1=m`$. The induction hypothesis at $`i+1`$ gives $`\kappa_1`$ with $`M(n^2,\kappa_1)`$ and, for each $`t`$, an endomorphism $`T_1`$ with $`\det T_1=\prod_{i+1\le k< m}\det S(t,k)`$ and

```math
\bigl\langle C_{i+1,n}j_{i+1}x',C_{i+1,n}j_{i+1}s(y)\bigr\rangle=\kappa_1(t)\frac{w_0w_1^n}{w_n}\langle x',s(T_1y)\rangle .
```

Let $`\beta,\kappa`$ be as in Claim 1 at $`(i,n)`$; since $`G`$ holds, $`M(n,\kappa\beta)`$. As $`n+n^2\le(n+1)^2`$, multiplicativity of costs gives $`M((n+1)^2,\kappa\beta\kappa_1)`$; we take this function as the coefficient $`\kappa_{\mathrm{step}}`$ and set $`T=S(t,i)T_1`$. By multiplicativity, $`\det T=\det S(t,i)\det T_1`$, which gives the required product by separating its $`k=i`$ factor since $`i< m`$.

Fix $`t`$, $`x\in V`$ and $`y\in U`$, and let $`v\in V`$ be the element of the length-one condition with $`j_{i+1}v=d_{t,i,0}a_{t,i,0}j_ix`$. If $`\beta(t)=0`$, the denominator in Claim 1 is zero, so by item 2 the scalar coefficient in its first identity is zero. Hence $`C_{i+1,n}(j_{i+1}v)=0`$, so $`v=0`$ by Claim 2 (as $`(i+1)+n\le m`$) and $`x=0`$; then both sides of the asserted identity vanish. Otherwise the first identity of Claim 1 gives $`d_{t,i,n}C_{i,n+1}j_ix=\gamma\,C_{i+1,n}j_{i+1}v`$ with $`\gamma=w_0w_1\overline{\beta(t)}/w_{n+1}`$. Using $`C_{i,n+1}=w_na_{t,i,n}C_{i,n}`$, the second identity of Claim 1 with $`z=C_{i,n+1}j_ix`$, and the induction hypothesis,

```math
\begin{aligned}
\bigl\langle C_{i,n+1}j_ix,C_{i,n+1}j_is(y)\bigr\rangle
&=w_n\kappa(t)\bigl\langle\gamma\,C_{i+1,n}j_{i+1}v,C_{i+1,n}j_{i+1}s(y)\bigr\rangle\\
&=\kappa(t)\beta(t)\kappa_1(t)\frac{w_0^2w_1^{n+1}}{w_{n+1}}\langle v,s(T_1y)\rangle .
\end{aligned}
```

Finally, since $`j_{i+1}`$ is an isometry, by the adjunction in the length-one condition with $`z=a_{t,i,0}j_ix`$, and by the hypothesis on $`S`$ (with $`T_1y`$ in place of $`y`$, valid as $`i< m`$),

```math
\langle v,s(T_1y)\rangle=\bigl\langle d_{t,i,0}a_{t,i,0}j_ix,j_{i+1}s(T_1y)\bigr\rangle=\bigl\langle a_{t,i,0}j_ix,a_{t,i,0}j_is(T_1y)\bigr\rangle=\frac1{w_0}\bigl\langle x,s(S(t,i)T_1y)\bigr\rangle .
```

Combining the two displays gives $`\langle C_{i,n+1}j_ix,C_{i,n+1}j_is(y)\rangle=\kappa(t)\beta(t)\kappa_1(t)\frac{w_0w_1^{n+1}}{w_{n+1}}\langle x,s(Ty)\rangle`$, which is the assertion for $`n+1`$.

## Formalization

```lean
lemma IsTriangle.inner_weightedChain_eq (hG : G) {U} [AddCommGroup U] [Module ℂ U] {s : U → V} (S :
  I → ℕ → End ℂ U) (hS :
  ∀ i < m, ∀ t x y, w t 0 * ⟪a t i 0 (j i x), a t i 0 (j i (s y))⟫ = ⟪x, s (S t i y)⟫) : ∀ n i,
  i + n = m → ∃ κ, M (n * n) κ ∧ ∀ t, ∃ T : End ℂ U, T.det = ∏ k ∈ Ico i m, (S t k).det ∧ ∀ x y,
  ⟪weightedChain w a t i n (j i x), weightedChain w a t i n (j i (s y))⟫ = κ t * (w t 0 * w t 1 ^
  n / w t n) * ⟪x, s (T y)⟫ :=
```
