---
type: lemma
title: "Integral of a power of the content index over a scaled lattice"
status: draft
source:
  kind: note
depends_on: [lib_tonelli_nonnegative]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_ideal_zeta, grh_is_valuation_pair, grh_place_2, grh_is_adelic]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.lintegral_contentIndex_pow_le"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "216-230"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution $`a\mapsto\bar a`$ and an [integral place](../definitions/grh_integral_place.md) structure, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$, modulus $`\mathrm{mod}_A`$ and additive Haar measure $`\mathrm{vol}`$ on $`A`$ (product measure on $`A^L`$ for finite $`L`$). For a finite index set $`L`$, $`i\in L`$ and $`p\in A^L`$, define the content index

```math
\mathrm{ci}_i(p)=\begin{cases}\mathrm{vol}\{c\in A:\ cp_l\in R\ \text{for all } l\in L\}&\text{if }p_i\in A^\times,\\ \infty&\text{otherwise,}\end{cases}
```

with values in $`[0,\infty]`$. Let $`\mu\in\mathbb N`$ and assume that the [ideal zeta sum](../definitions/grh_ideal_zeta.md) satisfies $`\zeta_R(\mu)\le2`$. Let $`\iota,n,\kappa`$ be finite index sets, $`\sigma\colon n\sqcup\kappa\to\iota`$ a bijection, $`i\in\kappa`$, $`V\in\mathrm{GL}_\iota(R)`$ (so $`V`$ and $`V^{-1}`$ have entries in $`R`$), $`\beta\in A^\times`$, and $`s,k,d\in\mathbb N`$ with

```math
|n|+k=d,\qquad |\kappa|=s+k,\qquad \mu\le k.
```

For $`w\in A^\iota`$ let $`p(w)\in A^\kappa`$ be given by $`p(w)_l=(V^*w)_{\sigma(l)}`$ for $`l\in\kappa`$, where $`V^*`$ is the conjugate transpose. Then

```math
\int_{\{w\in A^\iota:\ \beta w_l\in R\ \forall l\in\iota\}}\mathrm{ci}_i\bigl(p(w)\bigr)^s\,dw\ \le\ \zeta_R(\mu)\,\mathrm{mod}_A(\beta)^{-d},
```

where the integral is the nonnegative Lebesgue integral and the zeroth power is $`1`$ everywhere.

## Proof

Write $`\mathrm{md}=\mathrm{mod}_A`$ and $`R=O`$. Let $`f(w)=\mathrm{ci}_i(p(w))^s`$ be the integrand, and let

```math
s_\beta=\{w\in A^\iota:\ \beta w_l\in R\ \forall l\in\iota\}
```

be the domain of integration. Since $`\sigma`$ is a bijection, $`|\iota|=|n|+|\kappa|`$. All arithmetic below takes place in $`[0,\infty]`$ with $`0\cdot\infty=0`$.

**Standing facts.** They come from the [semilocal field](../definitions/grh_semilocal_field.md) and [integral place](../definitions/grh_integral_place.md) structures, through the underlying [place structure](../definitions/grh_place_2.md).

- *(F1)* $`\mathrm{md}`$ is a multiplicative monoid homomorphism to $`[0,\infty]`$, so $`\mathrm{md}(1)=1`$. For a unit $`u`$ this gives $`\mathrm{md}(u)\mathrm{md}(u^{-1})=1`$. Hence $`\mathrm{md}(u)\in(0,\infty)`$ and $`\mathrm{md}(u^{-1})=\mathrm{md}(u)^{-1}`$. In particular $`\mathrm{md}(uv)^{-1}=\mathrm{md}(u)^{-1}\mathrm{md}(v)^{-1}`$ for units $`u,v`$, all factors being finite and positive.
- *(F2)* For a finite set $`L`$ and an $`L\times L`$ matrix $`M`$ with $`\det M\in A^\times`$, the map $`x\mapsto Mx`$ pushes $`\mathrm{vol}^L`$ forward to $`\mathrm{md}(\det M)^{-1}\mathrm{vol}^L`$. For a $`1\times1`$ matrix $`(u)`$ with $`u`$ a unit, this says that multiplication by $`u`$ pushes $`\mathrm{vol}`$ forward to $`\mathrm{md}(u)^{-1}\mathrm{vol}`$. Since $`R`$ is open and $`\mathrm{vol}(R)=1`$, it follows that

  $`\displaystyle \mathrm{vol}\{x\in A:\ ux\in R\}=\mathrm{md}(u)^{-1}\qquad(u\in A^\times).`$

- *(F3)* $`A`$ is a locally compact Polish group, so it is $`\sigma`$-compact, and the Haar measure $`\mathrm{vol}`$ is finite on compact sets; hence $`\mathrm{vol}`$ is $`\sigma`$-finite. The product measure on $`A^L`$ gives every box of measurable sets the volume $`\prod_l\mathrm{vol}(E_l)`$. In particular $`\mathrm{vol}(R^L)=1`$. Polish spaces are second countable, so the Borel $`\sigma`$-algebra of $`A^\iota\times A`$ is the product of the Borel $`\sigma`$-algebras.
- *(F4)* $`R`$ is [adelic](../definitions/grh_is_adelic.md). So $`R`$ is open and compact and stable under the involution, and $`R\subseteq A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md): for all $`a,b\in A`$ there is $`e\in R`$ with $`e^2=e`$ and $`Ra+Rb\subseteq R(a-e(a-b))`$. The set of non-units of $`A`$ is $`\mathrm{vol}`$-null: it lies in a measurable set $`N\subseteq A`$ with $`\mathrm{vol}(N)=0`$.

**Claim 1 (content).** Let $`L`$ be a finite set, $`q\in A^L`$ and $`i_0\in L`$ with $`q_{i_0}\in A^\times`$. Then there is $`t\in A^\times`$ such that for every $`c\in A`$,

```math
\bigl(\forall l\in L:\ cq_l\in R\bigr)\iff tc\in R .
```

*Proof.* First, for $`a,b\in A`$ the submodule $`Ra+Rb`$ is cyclic. Take $`e`$ as in (F4) and put $`g=a-e(a-b)=(1-e)a+eb`$. Then $`Ra+Rb\subseteq Rg`$ by (F4), and $`Rg\subseteq Ra+Rb`$ because $`1-e,e\in R`$. So $`Ra+Rb=Rg`$. By induction on the number of generators, the submodule $`M=\sum_{l\in L}Rq_l`$ equals $`Rg`$ for some $`g\in A`$; here $`L\ne\varnothing`$ because $`i_0\in L`$. Since $`q_{i_0}\in M`$, we have $`q_{i_0}=rg`$ with $`r\in R`$. As $`A`$ is commutative and $`rg`$ is a unit, $`g`$ is a unit. Put $`t=g`$.

If $`cq_l\in R`$ for all $`l`$, then $`c\sum_lr_lq_l=\sum_lr_l(cq_l)\in R`$, so $`cM\subseteq R`$. Conversely, $`cM\subseteq R`$ gives $`cq_l\in R`$ for every $`l`$. So the left side is equivalent to $`cM\subseteq R`$, that is, to $`cRg\subseteq R`$. Since $`1\in R`$ and $`R`$ is closed under multiplication, this holds if and only if $`cg\in R`$, that is, $`tc\in R`$. $`\square`$

**Claim 2 (principal ideals).** Let $`u\in A^\times`$ with $`u\in R`$ and put $`I=uR`$. Then:

- $`I`$ is an ideal of $`R`$, and as a subset of $`A`$ it is $`I=\{x\in A:\ u^{-1}x\in R\}`$, an open set;
- $`R/I`$ is finite, with $`[R:I]=|R/I|=\mathrm{md}(u)^{-1}`$.

In particular $`1\le[R:I]<\infty`$.

*Proof.* $`I`$ is an ideal of $`R`$, since $`r'(ur)=u(r'r)`$, and $`I\subseteq R`$ because $`u\in R`$. Moreover $`x=ur`$ with $`r\in R`$ if and only if $`u^{-1}x\in R`$. Multiplication by $`u^{-1}`$ is continuous and $`R`$ is open, so $`I`$ is open. Thus $`I`$ is an open additive subgroup of $`R`$, and its cosets $`r+I`$ ($`r\in R`$) are open and cover the compact set $`R`$. Finitely many cosets therefore cover $`R`$, and distinct cosets are disjoint, so $`N_I:=|R/I|`$ is finite and at least $`1`$. Writing $`R`$ as the disjoint union of $`N_I`$ translates of $`I`$ and using translation invariance of Haar measure gives $`1=\mathrm{vol}(R)=N_I\mathrm{vol}(I)`$. By (F2) for $`u^{-1}`$ and by (F1), $`\mathrm{vol}(I)=\mathrm{vol}\{x:u^{-1}x\in R\}=\mathrm{md}(u^{-1})^{-1}=\mathrm{md}(u)`$. Hence $`N_I\mathrm{md}(u)=1`$, so $`N_I=\mathrm{md}(u)^{-1}`$. $`\square`$

**Claim 3 (the matrix $`V^*`$).** The matrix $`V^*`$ and its inverse have entries in $`R`$, so $`V^*(R^\iota)=R^\iota`$. The map $`x\mapsto V^*x`$ preserves $`\mathrm{vol}`$ on $`A^\iota`$: $`\mathrm{vol}(\{x:V^*x\in E\})=\mathrm{vol}(E)`$ for every measurable $`E\subseteq A^\iota`$.

*Proof.* $`V\in\mathrm{GL}_\iota(R)`$, so $`V`$ and $`V^{-1}`$ have entries in $`R`$. Since $`R`$ is stable under the involution (F4), $`V^*`$ and $`W:=(V^{-1})^*`$ have entries in $`R`$. Moreover $`WV^*=(VV^{-1})^*=1`$ and $`V^*W=(V^{-1}V)^*=1`$, so $`V^*`$ is invertible with inverse $`W`$, and $`\det V^*`$ is a unit. If $`x\in R^\iota`$, then $`V^*x\in R^\iota`$. If $`V^*x\in R^\iota`$, then $`x=W(V^*x)\in R^\iota`$. So $`\{x:V^*x\in R^\iota\}=R^\iota`$. By (F2), $`x\mapsto V^*x`$ pushes $`\mathrm{vol}`$ forward to $`c\mathrm{vol}`$ with $`c=\mathrm{md}(\det V^*)^{-1}`$. Evaluating on the open set $`R^\iota`$ and using (F3) gives $`1=\mathrm{vol}(R^\iota)=c\mathrm{vol}(R^\iota)=c`$. $`\square`$

**Claim 4 (summation over ideals).** Assume $`\zeta_R(\mu)<\infty`$ ([ideal zeta sum](../definitions/grh_ideal_zeta.md)), and let $`\mathcal J`$ be the set of ideals of $`R`$ of finite nonzero index. Let $`(X,\rho)`$ be a measure space, $`G\colon X\to[0,\infty]`$ measurable, $`s\subseteq X`$ and $`Z\subseteq X`$ measurable with $`\rho(Z)=0`$, and $`B\in[0,\infty]`$. For each $`I\in\mathcal J`$ let $`S(I)\subseteq X`$ be measurable. Suppose that every $`x\in s\setminus Z`$ admits $`I\in\mathcal J`$ with

```math
x\in S(I)\qquad\text{and}\qquad[R:I]^\mu\,G(x)\,\rho(S(I))\le B.
```

Then $`\int_sG\,d\rho\le\zeta_R(\mu)\,B`$.

*Proof.* $`\mathcal J`$ is countable. Each term $`[R:I]^{-\mu}`$ of $`\zeta_R(\mu)`$ is a positive real number, since $`[R:I]`$ is a finite positive integer. If $`\mathcal J`$ were uncountable, then for some $`m\ge1`$ infinitely many terms would be at least $`1/m`$, and $`\zeta_R(\mu)`$ would be infinite.

For $`I\in\mathcal J`$ put $`T_I=\{x\in s\cap S(I):\ [R:I]^\mu G(x)\rho(S(I))\le B\}`$, a measurable set. By hypothesis $`s\setminus Z\subseteq\bigcup_{I\in\mathcal J}T_I`$, a countable union. As $`E\mapsto\int_EG\,d\rho`$ is a measure,

```math
\int_sG\,d\rho=\int_{s\setminus Z}G\,d\rho\le\sum_{I\in\mathcal J}\int_{T_I}G\,d\rho .
```

Fix $`I`$. Put $`a=[R:I]^\mu\in[1,\infty)`$, $`b=\rho(S(I))`$, and $`m_I=\sup_{x\in T_I}G(x)`$, with $`m_I=0`$ if $`T_I=\varnothing`$. Then $`\int_{T_I}G\le m_I\rho(T_I)\le m_Ib`$. In $`[0,\infty]`$, multiplication by a constant commutes with suprema of arbitrary families, the empty family included. Hence

```math
a\,m_I\,b=\sup_{x\in T_I}a\,G(x)\,b\le B .
```

So $`a\int_{T_I}G\le B`$, and since $`a`$ is finite and positive, $`\int_{T_I}G\le[R:I]^{-\mu}B`$. Summing over $`I`$ gives $`\int_sG\le\sum_I[R:I]^{-\mu}B=\zeta_R(\mu)B`$. $`\square`$

**Claim 5 (a measurable version of the integrand).** Let $`E=\{(w,c)\in A^\iota\times A:\ c\,p(w)_l\in R\ \forall l\in\kappa\}`$ and $`G(w)=\mathrm{vol}(E_w)^s`$, where $`E_w=\{c:(w,c)\in E\}`$. Let $`j_0=\sigma(i)`$ and

```math
Z=\{w\in A^\iota:\ (V^*w)_{j_0}\in N\},
```

with $`N`$ as in (F4). Then $`G`$ is measurable, $`Z`$ is measurable with $`\mathrm{vol}(Z)=0`$, and $`f=G`$ outside $`Z`$. Consequently $`\int_{s_\beta}f=\int_{s_\beta}G`$.

*Proof.* The map $`(w,c)\mapsto c\,(V^*w)_{\sigma(l)}`$ is continuous because $`A`$ is a topological ring, and $`R`$ is open. So $`E`$ is a finite intersection of open sets, hence open and Borel. By (F3), $`E`$ lies in the product $`\sigma`$-algebra and $`\mathrm{vol}`$ is $`\sigma`$-finite on both factors. By the [Tonelli theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) applied to $`\Phi=\mathbf 1_E`$, the function $`w\mapsto\int_A\mathbf 1_E(w,c)\,dc=\mathrm{vol}(E_w)`$ is measurable. The map $`x\mapsto x^s`$ on $`[0,\infty]`$ is measurable (it is the constant $`1`$ when $`s=0`$), so $`G`$ is measurable.

The set $`C=\{y\in A^\iota:y_{j_0}\in N\}`$ is a box with factor $`N`$ at $`j_0`$ and $`A`$ elsewhere. By (F3), $`\mathrm{vol}(C)=\mathrm{vol}(N)\prod_{l\ne j_0}\mathrm{vol}(A)=0`$, and $`Z=\{w:V^*w\in C\}`$ is measurable with $`\mathrm{vol}(Z)=\mathrm{vol}(C)=0`$ by Claim 3. If $`w\notin Z`$, then $`p(w)_i=(V^*w)_{\sigma(i)}\notin N`$, so $`p(w)_i`$ is a unit. By the definition of $`\mathrm{ci}_i`$ this gives $`\mathrm{ci}_i(p(w))=\mathrm{vol}(E_w)`$, hence $`f(w)=G(w)`$. The nonnegative integral does not change when the integrand is modified on a null set, so $`\int_{s_\beta}f=\int_{s_\beta}G`$. $`\square`$

**Assembly.** The hypothesis $`\zeta_R(\mu)\le2`$ gives $`\zeta_R(\mu)<\infty`$. For $`I\in\mathcal J`$ and $`l\in\iota`$ put

```math
E_l(I)=\begin{cases}\{y\in A:\ \beta y\in R\}&\text{if }l=\sigma(a),\ a\in n,\\ \{y\in A:\ \beta y\in I\}&\text{if }l=\sigma(j),\ j\in\kappa.\end{cases}
```

Let $`S(I)=\{w\in A^\iota:\ (V^*w)_l\in E_l(I)\ \forall l\in\iota\}`$ if $`I`$ is a Borel subset of $`A`$, and $`S(I)=\varnothing`$ otherwise. In the first case $`S(I)`$ is measurable, as the preimage of a box of measurable sets under the continuous map $`V^*`$. The set $`s_\beta`$ is open, hence measurable. With $`Z`$ and $`G`$ as in Claim 5, we verify the hypothesis of Claim 4 for $`X=A^\iota`$, $`\rho=\mathrm{vol}`$, $`s=s_\beta`$ and $`B=\mathrm{md}(\beta)^{-d}`$.

Let $`w\in s_\beta\setminus Z`$ and $`q=p(w)\in A^\kappa`$. By Claim 5, $`q_i`$ is a unit. Claim 1 with $`L=\kappa`$ and $`i_0=i`$ gives $`t\in A^\times`$ such that $`(\forall j:\ cq_j\in R)\iff tc\in R`$ for all $`c\in A`$.

1. *Integrality of $`\beta V^*w`$.* Since $`\beta w\in R^\iota`$ and $`V^*`$ has entries in $`R`$ (Claim 3), $`\beta\,(V^*w)_l=(V^*(\beta w))_l\in R`$ for all $`l\in\iota`$. In particular $`\beta q_j\in R`$ for all $`j\in\kappa`$, so Claim 1 with $`c=\beta`$ gives $`u:=t\beta\in R`$. Also $`u`$ is a unit. Claim 1 with $`c=t^{-1}`$ gives $`t^{-1}q_j\in R`$ for all $`j`$, because $`tt^{-1}=1\in R`$.
2. *The ideal.* Let $`I=uR`$. By Claim 2, $`I\in\mathcal J`$ and $`I`$ is open, hence Borel. Further $`[R:I]=\mathrm{md}(t\beta)^{-1}=\mathrm{md}(t)^{-1}\mathrm{md}(\beta)^{-1}`$ by (F1), and $`[R:I]\ge1`$. As subsets of $`A`$, $`I=\{x:u^{-1}x\in R\}`$. So for $`y\in A`$: $`\beta y\in I\iff t^{-1}y\in R`$.
3. *$`w\in S(I)`$.* For $`l=\sigma(a)`$ with $`a\in n`$, step 1 gives $`\beta(V^*w)_l\in R`$. For $`l=\sigma(j)`$ with $`j\in\kappa`$, $`(V^*w)_l=q_j`$ and $`t^{-1}q_j\in R`$ by step 1, so $`\beta q_j\in I`$ by step 2.
4. *Volumes.* By (F2), $`\mathrm{vol}E_{\sigma(a)}(I)=\mathrm{md}(\beta)^{-1}`$. By step 2, (F2) for $`t^{-1}`$ and (F1), $`\mathrm{vol}E_{\sigma(j)}(I)=\mathrm{vol}\{y:t^{-1}y\in R\}=\mathrm{md}(t)`$. By Claim 3, (F3) and reindexing the product over $`\iota`$ through $`\sigma`$,

   $`\displaystyle \mathrm{vol}(S(I))=\prod_{l\in\iota}\mathrm{vol}E_l(I)=\mathrm{md}(\beta)^{-|n|}\mathrm{md}(t)^{|\kappa|}=\mathrm{md}(\beta)^{-|n|}\mathrm{md}(t)^{s+k}.`$

   Also $`G(w)=f(w)=\mathrm{vol}\{c:tc\in R\}^s=\mathrm{md}(t)^{-s}`$, by Claim 5, the choice of $`t`$ and (F2).
5. *The bound.* All quantities are finite positive reals by (F1). Since $`[R:I]\ge1`$ and $`\mu\le k`$, we have $`[R:I]^\mu\le[R:I]^k`$. Hence

```math
[R:I]^\mu\,G(w)\,\mathrm{vol}(S(I))\le\mathrm{md}(t)^{-k}\mathrm{md}(\beta)^{-k}\cdot\mathrm{md}(t)^{-s}\cdot\mathrm{md}(\beta)^{-|n|}\mathrm{md}(t)^{s+k}=\mathrm{md}(\beta)^{-(|n|+k)}=\mathrm{md}(\beta)^{-d},
```

using $`|\kappa|=s+k`$ and $`|n|+k=d`$.

So the hypothesis of Claim 4 holds, and Claims 4 and 5 give

```math
\int_{s_\beta}\mathrm{ci}_i\bigl(p(w)\bigr)^s\,dw=\int_{s_\beta}G\,dw\le\zeta_R(\mu)\,\mathrm{md}(\beta)^{-d}.
```

$`\blacksquare`$

## Formalization

```lean
lemma IntegralPlace.lintegral_contentIndex_pow_le (hμ : idealZeta P.R μ ≤ 2) {n k d} [Fintype n]
  (σ : n ⊕ κ ≃ ι) i {V} (β : Aˣ) (hV : V ∈ intGL ι R) (hd : card n + k = d ∧ card κ = s + k ∧ μ ≤
  k) : ∫⁻ w in {w | ∀ i, β.1 * w i ∈ R}, contentIndex i (fun j ↦ (V.1ᴴ *ᵥ w) (σ (inr j))) ^ s ≤
  idealZeta P.R μ * (P.md β)⁻¹ ^ d
```
