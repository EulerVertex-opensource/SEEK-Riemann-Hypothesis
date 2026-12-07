---
type: lemma
title: "Derivatives of a smear fall on the test function"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_haar_u, grh_is_haar_measure_haar_u, lib_bochner_integral_basic]
uses_definitions: [grh_smooth_u, grh_haar_u, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "hasDerivAt_smear"
  module: "Lib.DiscreteSeries.CuspKernel.BumpConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/BumpConvolution.lean"
  lines: "40-61"
---

## Statement

Let $`n`$ be a finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ a sign vector, $`G=U(J_\varepsilon)`$ with its [Cayley-chart measure](../definitions/grh_haar_u.md) $`dy`$, and $`E`$ a complex normed space. Write $`C^\infty_c(G)`$ for the complex subspace of [smooth functions](../definitions/grh_smooth_u.md) $`\alpha\in C^\infty(G,\mathbb C)`$ with compact support in $`G`$. Here $`\mathrm{supp} f`$ is the closure in $`G`$ of $`\{g\in G:f(g)\ne 0\}`$. Let $`dR`$ be the complexified right-derivative action on $`C^\infty(G,\mathbb C)`$: for $`Y\in\mathfrak u(J_\varepsilon)=\{Y:Y^*J_\varepsilon+J_\varepsilon Y=0\}`$, $`(dR(Y)\alpha)(g)=\frac{d}{dt}\alpha(g\exp(tY))|_{t=0}`$, and for $`X=Y_1+iY_2`$ with $`Y_1,Y_2\in\mathfrak u(J_\varepsilon)`$, $`dR(X)=dR(Y_1)+i\,dR(Y_2)`$; it maps $`C^\infty_c(G)`$ into itself. For a continuous $`F\colon G\to E`$ and $`\alpha\in C^\infty_c(G)`$ put

```math
S_F(\alpha)(g)=\int_G\alpha(y^{-1})\,F(gy)\,dy\qquad(g\in G).
```

The Bochner integral is $`0`$ for a non-integrable integrand by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). If $`E`$ is incomplete, the integral is $`0`$ for every $`E`$-valued integrand.

Let $`\alpha\in C^\infty_c(G)`$, let $`\gamma\colon\mathbb R\to G`$, $`t\in\mathbb R`$ and $`X\in M_n(\mathbb C)`$, and suppose that the matrix curve $`s\mapsto\gamma(s)`$ has derivative $`\gamma(t)X`$ at $`s=t`$. Then $`s\mapsto S_F(\alpha)(\gamma(s))`$ has derivative $`S_F(dR(X)\alpha)(\gamma(t))`$ at $`s=t`$.

## Proof

Throughout, $`\|\cdot\|`$ on $`M_n(\mathbb C)`$ is the operator norm for the Euclidean norm on $`\mathbb C^n`$, which is submultiplicative. We write $`\mu`$ for the measure $`dy`$ and identify an element of $`G`$ with its matrix.

**Step 0: facts about $`G`$ and $`\mu`$.**

(a) *Topology.* $`G`$ carries the subspace topology from $`M_n(\mathbb C)`$. On $`G`$ inversion is $`g\mapsto J_\varepsilon g^*J_\varepsilon`$, which is continuous, so $`G`$ is a topological group. $`G`$ is closed in $`M_n(\mathbb C)`$: the relation $`g^*J_\varepsilon g=J_\varepsilon`$ is closed and forces $`|\det g|=1`$, so it already implies invertibility. Hence $`G`$ is locally compact, Hausdorff and second countable. In particular a continuous map from $`G`$ to a normed space has separable range and is strongly measurable for the Borel $`\sigma`$-algebra.

(b) *Left invariance.* For $`x\in G`$ apply [Haar measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md) with $`J=J'=J_\varepsilon`$ (a Hermitian involution), $`a=x`$, $`b=1`$ and scalar $`1`$. The bijection $`g\mapsto xg`$ of $`G`$ preserves $`\mu`$. It is a homeomorphism, hence a measurable equivalence. So for every function $`h\colon G\to E`$ we have $`\int_G h(xy)\,dy=\int_G h(y)\,dy`$, by change of variables for the totalized Bochner integral under a measure-preserving measurable equivalence.

(c) *Finite on compact sets.* The diagonal sign matrix satisfies $`J_\varepsilon^*=J_\varepsilon`$ and $`J_\varepsilon^2=I`$. With the subspace topology in (a) and the Borel measure given by the [definition of the measure](../definitions/grh_haar_u.md), part 1 of the [left Haar measure theorem](grh_is_haar_measure_haar_u.md) gives $`\mu(Q)<\infty`$ for every compact $`Q\subseteq G`$. A continuous function vanishing outside $`Q`$ is strongly measurable by (a) and has bounded norm on $`Q`$, so it has a finite norm integral.

**Step 1: change of variables.** Let $`\beta\in C^\infty_c(G)`$ and $`g\in G`$. Put $`h(z)=\beta(z^{-1}g)F(z)`$. Then $`h(gy)=\beta(y^{-1})F(gy)`$, and (b) with $`x=g`$ gives

```math
S_F(\beta)(g)=\int_G\beta(y^{-1})F(gy)\,dy=\int_G\beta(y^{-1}g)F(y)\,dy. \qquad\text{(1)}
```

**Step 2: the integrand and its derivative.** For $`s\in\mathbb R`$ and $`y\in G`$ put

```math
\Phi(s,y)=\alpha(y^{-1}\gamma(s))\,F(y),\qquad \Phi'(y)=\bigl(dR(X)\alpha\bigr)(y^{-1}\gamma(t))\,F(y).
```

By (1) with $`\beta=\alpha`$, $`S_F(\alpha)(\gamma(s))=\int_G\Phi(s,y)\,dy`$. As verified below, $`dR(X)\alpha\in C^\infty_c(G)`$, so (1) with $`\beta=dR(X)\alpha`$ gives $`S_F(dR(X)\alpha)(\gamma(t))=\int_G\Phi'(y)\,dy`$. So it suffices to show

```math
\frac{d}{ds}\Big|_{s=t}\int_G\Phi(s,y)\,dy=\int_G\Phi'(y)\,dy. \qquad\text{(2)}
```

*Claim A (chain rule along a curve).* Let $`f\in C^\infty(G,\mathbb C)`$, let $`\delta\colon\mathbb R\to G`$, and suppose the matrix curve $`s\mapsto\delta(s)`$ has derivative $`\delta(t)X`$ at $`s=t`$. Then $`s\mapsto f(\delta(s))`$ has derivative $`(dR(X)f)(\delta(t))`$ at $`s=t`$.

*Proof of Claim A.* Write $`J=J_\varepsilon`$; it is real diagonal with $`J^2=I`$ and $`J^*=J`$. By the [definition of smooth functions](../definitions/grh_smooth_u.md) choose $`A\colon M_n(\mathbb C)\to\mathbb C`$, $`C^\infty`$ over $`\mathbb R`$, with $`f(g)=A(g)`$ for $`g\in G`$. Write $`DA(g)`$ for its real derivative at $`g`$, an $`\mathbb R`$-linear map $`M_n(\mathbb C)\to\mathbb C`$.

(i) *$`X\in\mathfrak u(J)`$.* For all $`s`$, $`\delta(s)^*J\delta(s)=J`$. Conjugate transposition is $`\mathbb R`$-linear and continuous, so $`s\mapsto\delta(s)^*`$ has derivative $`(\delta(t)X)^*=X^*\delta(t)^*`$ at $`t`$. By the product rule, differentiating the constant $`\delta(s)^*J\delta(s)`$ at $`s=t`$ gives
```math
0=X^*\delta(t)^*J\delta(t)+\delta(t)^*J\delta(t)X=X^*J+JX .
```
So $`X\in\mathfrak u(J)`$. Hence $`X=X+i\cdot0`$ is the decomposition in the definition of $`dR`$, with $`Y_1=X`$ and $`Y_2=0`$, so $`dR(X)f`$ is the plain right derivative along $`X\in\mathfrak u(J)`$. (The decomposition is unique: if $`Y,iY\in\mathfrak u(J)`$ then $`Y^*J=-JY`$ and $`-iY^*J=-iJY`$, so $`JY=0`$ and $`Y=0`$.)

(ii) *The right derivative.* For $`Y\in\mathfrak u(J)`$ we have $`Y^*=-JYJ`$, so $`\exp(rY)^*=\exp(rY^*)=J\exp(-rY)J`$ and $`\exp(rY)^*J\exp(rY)=J\exp(-rY)\exp(rY)=J`$. Thus $`\exp(rY)\in G`$ for all real $`r`$. For $`g\in G`$ the matrix curve $`r\mapsto g\exp(rY)`$ lies in $`G`$ and has derivative $`gY`$ at $`r=0`$. By the chain rule for $`A`$, $`(dR(Y)f)(g)=\frac{d}{dr}A(g\exp(rY))|_{r=0}=DA(g)(gY)`$. With (i), $`(dR(X)f)(g)=DA(g)(gX)`$ for every $`g\in G`$.

(iii) *Conclusion.* Since $`\delta(s)\in G`$, $`f(\delta(s))=A(\delta(s))`$ for all $`s`$. $`A`$ is real-differentiable at $`\delta(t)`$ and the matrix curve $`\delta`$ has derivative $`\delta(t)X`$ at $`t`$. By the chain rule, $`s\mapsto A(\delta(s))`$ has derivative $`DA(\delta(t))(\delta(t)X)`$ at $`t`$. By (ii) with $`g=\delta(t)`$ this equals $`(dR(X)f)(\delta(t))`$. $`\square`$

*Smoothness and support of the right derivative.* For any $`X\in M_n(\mathbb C)`$, put $`J=J_\varepsilon`$ and $`T(X)=JX^*J`$. Since $`J=J^*=J^{-1}`$, $`T`$ is a conjugate-linear involution, and $`T(Y)=-Y`$ is equivalent to $`Y\in\mathfrak u(J)`$. Thus
```math
Y_1=\frac{X-T(X)}{2},\qquad Y_2=\frac{X+T(X)}{2i}
```
satisfy $`T(Y_j)=-Y_j`$ for $`j=1,2`$ and $`X=Y_1+iY_2`$. Let $`A`$ be a globally smooth extension of $`\alpha`$ to $`M_n(\mathbb C)`$. By Claim A(ii) in each of the directions $`Y_1,Y_2`$, the complexified derivative $`dR(X)\alpha`$ is the restriction of
```math
u\longmapsto DA(u)(uY_1)+i\,DA(u)(uY_2).
```
This function is smooth over $`\mathbb R`$ on the whole matrix space because $`u\mapsto DA(u)`$ is smooth, each $`u\mapsto uY_j`$ is linear, and evaluation is continuous bilinear.

If $`g\notin\mathrm{supp}\alpha`$, then $`\alpha`$ vanishes on a neighbourhood of $`g`$. Both curves $`r\mapsto g\exp(rY_j)`$ stay in that neighbourhood for small real $`r`$, so both directional derivatives vanish at $`g`$. Hence $`dR(X)\alpha`$ vanishes outside $`\mathrm{supp}\alpha`$. Its support is therefore a closed subset of the compact set $`\mathrm{supp}\alpha`$, proving $`dR(X)\alpha\in C^\infty_c(G)`$.

*Pointwise derivative.* Fix $`y\in G`$ and set $`\delta(s)=y^{-1}\gamma(s)\in G`$. As a matrix curve $`\delta`$ is $`y^{-1}`$ times the matrix curve $`\gamma`$, so it has derivative $`y^{-1}\gamma(t)X=\delta(t)X`$ at $`s=t`$. By Claim A, applied to $`f=\alpha\in C^\infty(G,\mathbb C)`$, the scalar function $`s\mapsto\alpha(\delta(s))`$ has derivative $`(dR(X)\alpha)(\delta(t))`$ at $`t`$. Multiplying by the fixed vector $`F(y)`$, $`s\mapsto\Phi(s,y)`$ has derivative $`\Phi'(y)`$ at $`s=t`$.

*Measurability and integrability.* Each $`\Phi(s,\cdot)`$ is continuous, since $`\alpha`$ (which has a smooth extension to $`M_n(\mathbb C)`$), inversion and $`F`$ are continuous. It vanishes outside the compact set $`\gamma(s)\,(\mathrm{supp}\alpha)^{-1}`$: indeed $`\alpha(y^{-1}\gamma(s))\ne0`$ forces $`y^{-1}\gamma(s)\in\mathrm{supp}\alpha`$, i.e. $`y\in\gamma(s)(\mathrm{supp}\alpha)^{-1}`$. By (a) and (c), $`\Phi(s,\cdot)`$ is strongly measurable and has a finite norm integral for every $`s`$. Also $`dR(X)\alpha\in C^\infty(G,\mathbb C)`$ is continuous, so $`\Phi'`$ is continuous and strongly measurable.

**Step 3: a domination near $`t`$.**

*Choice of constants.* By (a) choose a compact neighbourhood $`k`$ of $`\gamma(t)`$ in $`G`$. The matrix curve $`\gamma`$ is differentiable at $`t`$, hence continuous there, and $`G`$ has the subspace topology. So $`\gamma\colon\mathbb R\to G`$ is continuous at $`t`$, and $`\gamma(s)\in k`$ for $`s`$ near $`t`$. Differentiability also gives $`\|\gamma(s)-\gamma(t)-(s-t)\gamma(t)X\|\le|s-t|`$ for $`s`$ near $`t`$. Hence, with $`C=\|\gamma(t)X\|+1`$, there is $`\delta_0>0`$ such that for $`|s-t|<\delta_0`$

```math
\gamma(s)\in k\qquad\text{and}\qquad\|\gamma(s)-\gamma(t)\|\le C|s-t|. \qquad\text{(3)}
```

Let $`K=(\mathrm{supp}\alpha)\cdot k^{-1}`$. It is compact, as the image of the compact set $`\mathrm{supp}\alpha\times k`$ under the continuous map $`(a,b)\mapsto ab^{-1}`$. Likewise $`K\cdot k`$ and $`K^{-1}`$ are compact. Let $`A\colon M_n(\mathbb C)\to\mathbb C`$ be a $`C^\infty`$ extension of $`\alpha`$, which exists by the [definition of smooth functions](../definitions/grh_smooth_u.md). The compact set $`K\cdot k`$ lies in some closed ball $`\bar B`$ of $`M_n(\mathbb C)`$. Since $`A`$ is $`C^1`$, $`L=\sup_{\bar B}\|DA\|<\infty`$. By the mean value inequality on the convex set $`\bar B`$, $`|A(u)-A(v)|\le L\|u-v\|`$ for $`u,v\in\bar B`$.

*The bound.* Put

```math
b(y)=\mathbf 1_{K^{-1}}(y)\,\|F(y)\|\,L\,\|y^{-1}\|\,C\qquad(y\in G).
```

We claim that for $`|s-t|<\delta_0`$ and every $`y\in G`$

```math
\|\Phi(s,y)-\Phi(t,y)\|\le b(y)\,|s-t|. \qquad\text{(4)}
```

If $`y\in K^{-1}`$, then $`y^{-1}\in K`$. By (3) both $`y^{-1}\gamma(s)`$ and $`y^{-1}\gamma(t)`$ lie in $`K\cdot k\subseteq\bar B`$, so

```math
\|\Phi(s,y)-\Phi(t,y)\|=|A(y^{-1}\gamma(s))-A(y^{-1}\gamma(t))|\,\|F(y)\|\le L\,\|y^{-1}\|\,\|\gamma(s)-\gamma(t)\|\,\|F(y)\|,
```

and (3) bounds this by $`b(y)|s-t|`$. If $`y\notin K^{-1}`$, then $`y^{-1}\notin K`$. For any $`x\in k`$ we have $`\alpha(y^{-1}x)=0`$: otherwise $`y^{-1}x\in\mathrm{supp}\alpha`$ and $`y^{-1}=(y^{-1}x)x^{-1}\in K`$. Both $`\gamma(s)`$ and $`\gamma(t)`$ lie in $`k`$ by (3), so both values of $`\Phi`$ vanish and (4) holds trivially.

The function $`b`$ is integrable. The function $`y\mapsto\|F(y)\|L\|y^{-1}\|C`$ is continuous, hence bounded on the compact set $`K^{-1}`$. That set is closed, hence Borel, and has finite measure by (c). So $`b`$ is a bounded measurable function supported on a set of finite measure.

**Step 4: differentiation under the integral.** If $`E`$ is incomplete, the totalized Bochner integral takes the value zero for every $`E`$-valued integrand. In particular both $`S_F(\alpha)`$ and $`S_F(dR(X)\alpha)`$ are identically zero, so (2) holds by differentiation of the constant zero function.

Suppose $`E`$ is complete. Let $`(s_j)`$ be any sequence with $`s_j\to t`$, $`s_j\ne t`$ and $`|s_j-t|<\delta_0`$. Put $`q_j(y)=(\Phi(s_j,y)-\Phi(t,y))/(s_j-t)`$. By Step 2, each $`q_j`$ is strongly measurable with finite norm integral and $`q_j(y)\to\Phi'(y)`$ for every $`y`$. By (4), $`\|q_j(y)\|\le b(y)`$ with $`b`$ integrable. Thus parts 2–3 of [the basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md) give Bochner integrability of $`\Phi'`$ and, by linearity and dominated convergence,

```math
\frac{\int_G\Phi(s_j,y)\,dy-\int_G\Phi(t,y)\,dy}{s_j-t}=\int_G q_j\,dy\longrightarrow\int_G\Phi'(y)\,dy .
```

The sequence was arbitrary, so the difference quotients of $`s\mapsto\int_G\Phi(s,y)\,dy`$ at $`t`$ converge to $`\int_G\Phi'\,dy`$ by the sequential characterization of limits. This is (2). By Step 2, (2) is the claim: $`s\mapsto S_F(\alpha)(\gamma(s))`$ has derivative $`S_F(dR(X)\alpha)(\gamma(t))`$ at $`s=t`$. $`\blacksquare`$

## Formalization

```lean
/-- Derivatives of a convolution fall on the test function: if a curve γ in U(diag ε) has γ'(t)
= γ(t)X, then `smear` α along γ has derivative at t the value at γ(t) of
`smear` (Xα), Xα the right derivative. -/
lemma hasDerivAt_smear {γ : ℝ → USign ε} {t X} (h : HasDerivAt (γ · |>.1.1) ((γ t).1 * X) t) :
    HasDerivAt (smear F hF α <| γ ·) (smear F hF (bumpDeriv X α) (γ t)) t := by
```
