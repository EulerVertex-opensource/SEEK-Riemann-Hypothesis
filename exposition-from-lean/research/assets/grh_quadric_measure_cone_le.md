---
type: lemma
title: "Quadric mass of a scaled lattice cone on hyperbolic planes"
status: draft
source:
  kind: note
depends_on: [grh_is_disintegration_quadric_measure, grh_lintegral_content_index_pow_le, grh_map_skew_measure_mul_unit, lib_tonelli_nonnegative]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_ideal_zeta, grh_quadric_measure, grh_flat_chart, grh_place_2, grh_is_adelic, grh_is_valuation_pair, grh_is_disintegration]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.quadricMeasure_cone_le"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "234-258"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$ and modulus $`\mathrm{mod}_A`$. Let $`\mu\in\mathbb N`$ with $`\zeta_R(\mu)\le2`$, where $`\zeta_R`$ is the [ideal zeta sum](../definitions/grh_ideal_zeta.md). Let $`\iota`$ be a finite index set with $`\mu+1\le|\iota|`$, put $`K_\iota=\iota\sqcup\varnothing\sqcup\iota`$, and let $`H_\iota`$ be the hyperbolic Gram matrix on $`K_\iota`$ with empty middle block: it pairs the two copies of $`\iota`$ by identity blocks and has all other entries zero. Let $`\beta\in A^\times`$. Then the [quadric measure](../definitions/grh_quadric_measure.md) $`\delta_{H_\iota,0}`$ on $`A^{\{0,1\}\sqcup K_\iota}`$, at quadric parameter $`0`$, satisfies

```math
\delta_{H_\iota,0}\bigl(\{v\in A^{\{0,1\}\sqcup K_\iota}:\ \beta v_l\in R\ \text{for every coordinate } l\}\bigr)\ \le\ \zeta_R(\mu)\,\mathrm{mod}_A(\beta)^{-(2|\iota|+1)}.
```

## Proof

**Notation.** Write $`\mathrm{md}=\mathrm{mod}_A`$, $`\mathrm{vol}`$ for the additive Haar volume of $`A`$, and $`\mathrm{vol}^L`$ for the product volume on $`A^L`$ when $`L`$ is finite. Write $`\nu=\mathrm{vol}_{A^-}`$ for the Haar measure on the skew elements $`A^-=\{a:\bar a=-a\}`$, and $`\tau,\delta`$ for the trace-one element and the skew unit of the [place structure](../definitions/grh_place_2.md). Let $`U\subseteq A`$ be the set of units and $`N=|\iota|`$. All arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$.

The index set is $`K=K_\iota=\iota\sqcup\varnothing\sqcup\iota`$. For $`w\in A^K`$ write $`w=(w',w'')`$, where $`w'_j`$ is the coordinate at $`j`$ in the first copy of $`\iota`$ and $`w''_j`$ the coordinate at $`j`$ in the last copy. The middle block is empty, so $`A^K=A^\iota\times A^\iota`$. Put $`\mathcal V=A^{\{0,1\}\sqcup K}`$ and write $`v''\in A^\iota`$ for the last-copy coordinates of $`v\in\mathcal V`$. Let $`H=H_\iota`$. Then $`(Hw)_j=w''_j`$ in the first copy and $`(Hw)_j=w'_j`$ in the last copy, so

```math
q(w):=\sum_{k\in K}\overline{w_k}(Hw)_k=\sum_{j\in\iota}\bigl(\overline{w'_j}\,w''_j+\overline{w''_j}\,w'_j\bigr).
```

For $`x\in A^-`$ write $`\varphi_x=\varphi_{H,x}`$ for the [flat chart](../definitions/grh_flat_chart.md) and $`\delta_x=\delta_{H,x}`$ for the [quadric measure](../definitions/grh_quadric_measure.md). Thus

```math
\varphi_x((t,w),a)=\Bigl((\bar t)^{-1}_{\mathrm r}\,\tau\bigl(\delta^{-1}x-q(w)\bigr)+ta,\ t,\ w\Bigr),
```

and $`\delta_x`$ is the image of $`(\mathrm{vol}\otimes\mathrm{vol}^K)\otimes\nu`$ under $`\varphi_x`$. Let $`S=\{v\in\mathcal V:\beta v_l\in R\ \forall l\}`$. Since $`\mu+1\le N`$, we have $`N\ge1`$; fix $`i\in\iota`$. For $`p\in A^\iota`$ define the content index

```math
C(p)=\begin{cases}\mathrm{vol}\{c\in A:\ cp_j\in R\ \forall j\in\iota\}&\text{if }p_i\in U,\\ \infty&\text{otherwise.}\end{cases}
```

**Standing facts.** They come from the [semilocal field](../definitions/grh_semilocal_field.md), [place](../definitions/grh_place_2.md) and [integral place](../definitions/grh_integral_place.md) structures.

- (F1) $`\mathrm{md}`$ is a multiplicative monoid homomorphism into $`[0,\infty]`$ with $`\mathrm{md}(\bar y)=\mathrm{md}(y)`$. For a unit $`u`$, $`\mathrm{md}(u)\mathrm{md}(u^{-1})=\mathrm{md}(1)=1`$. Hence $`\mathrm{md}(u)\in(0,\infty)`$, $`\mathrm{md}(u^{-1})=\mathrm{md}(u)^{-1}`$ and $`\mathrm{md}(\bar u)=\mathrm{md}(u)`$.
- (F2) For $`u\in U`$, $`\mathrm{vol}\{c\in A:uc\in R\}=\mathrm{md}(u)^{-1}`$. Indeed, the place axiom for the $`1\times1`$ matrix $`(u)`$, whose determinant $`u`$ is a unit, says that $`c\mapsto uc`$ pushes $`\mathrm{vol}`$ forward to $`\mathrm{md}(u)^{-1}\mathrm{vol}`$. Evaluating on the open set $`R`$ gives $`\mathrm{md}(u)^{-1}\mathrm{vol}(R)=\mathrm{md}(u)^{-1}`$.
- (F3) $`R=O`$ is open, compact and stable under the involution, because it is [adelic](../definitions/grh_is_adelic.md). The [integral place](../definitions/grh_integral_place.md) requires $`\tau\in R`$, $`\delta^{-1}\in R`$ and $`\nu(A^-\cap R)=1`$. The non-units form a $`\mathrm{vol}`$-null set (place axiom).
- (F4) $`A`$ is locally compact and Polish, hence second countable and $`\sigma`$-compact, and so is the closed subgroup $`A^-`$. Haar measures are finite on compact sets, so $`\mathrm{vol}`$ and $`\nu`$ are $`\sigma`$-finite, and so are their finite products. The Borel $`\sigma`$-algebra of a finite product of these spaces is the product $`\sigma`$-algebra. A product measure gives a box $`\prod_lE_l`$ the mass $`\prod_l\mathrm{vol}(E_l)`$. Two $`\sigma`$-finite measures that agree on measurable boxes, which form a $`\pi`$-system generating the $`\sigma`$-algebra containing an increasing sequence of finite-measure boxes exhausting the space, coincide. In particular, regrouping coordinates $`A^{L\sqcup L'}=A^L\times A^{L'}`$ identifies $`\mathrm{vol}^{L\sqcup L'}`$ with $`\mathrm{vol}^L\otimes\mathrm{vol}^{L'}`$.
- (F5) *Translation invariance.* For $`s\in A^L`$, the image of $`\mathrm{vol}^L`$ under $`y\mapsto y-s`$ gives the box $`\prod_lE_l`$ the mass $`\prod_l\mathrm{vol}(E_l+s_l)=\prod_l\mathrm{vol}(E_l)`$, because $`\mathrm{vol}`$ is translation invariant. By (F4) it equals $`\mathrm{vol}^L`$. Hence $`\int F(y+s)\,dy=\int F(y)\,dy`$ for every measurable $`F\ge0`$ on $`A^L`$.

[Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) applies to all measures above by (F4). It is used below without further mention, together with the facts that sections and parameter integrals of jointly measurable nonnegative functions are measurable.

**Claim 1 (measurability).** (a) $`U`$ is Borel and the extended inverse $`y\mapsto y^{-1}_{\mathrm r}`$ is Borel measurable. (b) The map $`(x,(t,w),a)\mapsto\varphi_x((t,w),a)`$ from $`A^-\times(A\times A^K)\times A^-`$ to $`\mathcal V`$ is measurable. (c) $`C`$ is measurable. (d) $`S`$ is open, hence measurable.

*Proof.* (a) Let $`Z=\{(a,b)\in A\times A:ab=1\}`$, a closed set. Let $`O'\subseteq A`$ be open. Then $`A\times O'`$ is an open subset of the locally compact second countable space $`A\times A`$. So $`A\times O'`$ is itself locally compact and second countable, hence $`\sigma`$-compact. Its closed subset $`Z\cap(A\times O')`$ is therefore $`\sigma`$-compact, and so is its continuous image under the first projection, which is consequently Borel. Since inverses are unique, this image is $`\{a\in U:a^{-1}\in O'\}`$. Taking $`O'=A`$ shows that $`U`$ is Borel. For general $`O'`$, the preimage of $`O'`$ under the extended inverse is $`\{a\in U:a^{-1}\in O'\}`$, together with $`A\setminus U`$ if $`0\in O'`$. It is Borel, and open sets generate the Borel $`\sigma`$-algebra. (b) The coordinates of the chart are built from the continuous ring operations, the continuous involution, the continuous inclusion $`A^-\hookrightarrow A`$, the coordinate projections and the measurable map $`t\mapsto(\bar t)^{-1}_{\mathrm r}`$ from (a). (c) The set $`E=\{(p,c)\in A^\iota\times A:cp_j\in R\ \forall j\}`$ is open, since $`R`$ is open and multiplication is continuous. So $`p\mapsto\int_A\mathbf 1_E(p,c)\,dc=\mathrm{vol}\{c:cp_j\in R\ \forall j\}`$ is measurable by Tonelli. Moreover $`C`$ equals this function on the Borel set $`\{p:p_i\in U\}`$ and $`\infty`$ on its complement. (d) $`S`$ is the preimage of the open set $`R^{\{0,1\}\sqcup K}`$ under the continuous map $`v\mapsto\beta v`$. $`\square`$

**Claim 2 (content).** Let $`p\in A^\iota`$ with $`p_i\in U`$. There are $`t_c\in U`$ and $`r\in R^\iota`$ with $`\sum_jr_jp_j=t_c`$ and, for every $`c\in A`$,

```math
\bigl(\forall j\in\iota:\ cp_j\in R\bigr)\iff t_cc\in R .
```

Consequently $`C(p)=\mathrm{md}(t_c)^{-1}`$.

*Proof.* For $`a,b\in A`$, the [valuation-pair](../definitions/grh_is_valuation_pair.md) property of $`R`$ gives an idempotent $`e\in R`$ with $`Ra+Rb\subseteq Rg`$, where $`g=a-e(a-b)=(1-e)a+eb`$. Since $`1-e,e\in R`$, also $`g\in Ra+Rb`$, so $`Ra+Rb=Rg`$. By induction on the number of generators ($`\iota\ne\varnothing`$), the $`R`$-submodule $`M=\sum_jRp_j`$ of $`A`$ equals $`Rg`$ for some $`g\in A`$. Put $`t_c=g`$. Since $`g\in M`$, there is $`r\in R^\iota`$ with $`\sum_jr_jp_j=g`$. Since $`p_i\in M`$, $`p_i=r'g`$ with $`r'\in R`$, and then $`g\cdot r'p_i^{-1}=1`$, so $`g\in U`$. Now, $`cp_j\in R`$ for all $`j`$ holds if and only if $`cM\subseteq R`$: one direction because $`c\sum_jr''_jp_j=\sum_jr''_j(cp_j)`$ for $`r''\in R^\iota`$, the other because $`p_j\in M`$. Moreover $`cM=cRg\subseteq R`$ holds if and only if $`cg\in R`$, using $`1\in R`$ in one direction and $`RR\subseteq R`$ in the other. Finally $`C(p)=\mathrm{vol}\{c:t_cc\in R\}=\mathrm{md}(t_c)^{-1}`$ by (F2). $`\square`$

**Claim 3 (compensating set).** Let $`p,t_c`$ be as in Claim 2. Put $`u=(t_c\bar t_c)^{-1}`$ and $`B=\{x\in A^-:ux\in R\}`$. Then $`\nu(B)=\mathrm{md}(t_c)`$, so $`C(p)\,\nu(B)=1`$.

*Proof.* The involution is a ring automorphism of the commutative ring $`A`$. So $`\bar t_c\in U`$, $`u`$ is a unit, and $`\bar u=(\bar t_ct_c)^{-1}=u`$. By [the scaling of skew Haar measure under a self-adjoint unit](grh_map_skew_measure_mul_unit.md), the map $`f_u(x)=\tau ux-\overline{\tau ux}`$ on $`A^-`$ satisfies $`(f_u)_*\nu=(\mathrm{md}(u)^{1/2})^{-1}\nu`$. For $`x\in A^-`$, $`\overline{\tau ux}=\bar\tau u\bar x=-\bar\tau ux`$, so $`f_u(x)=(\tau+\bar\tau)ux=ux`$. Hence $`B=f_u^{-1}(A^-\cap R)`$, and by (F3)

```math
\nu(B)=(f_u)_*\nu(A^-\cap R)=(\mathrm{md}(u)^{1/2})^{-1}.
```

By (F1), $`\mathrm{md}(u)=\bigl(\mathrm{md}(t_c)\mathrm{md}(\bar t_c)\bigr)^{-1}=\mathrm{md}(t_c)^{-2}`$, a positive real number. So $`\mathrm{md}(u)^{1/2}=\mathrm{md}(t_c)^{-1}`$ and $`\nu(B)=\mathrm{md}(t_c)`$. With Claim 2, $`C(p)\nu(B)=\mathrm{md}(t_c)^{-1}\mathrm{md}(t_c)=1`$, both factors being finite and positive. $`\square`$

**Claim 4 (shift).** Let $`p,t_c,r,u,B`$ be as in Claims 2 and 3, let $`x\in B`$, and put $`s\in A^\iota`$, $`s_j=\tau\delta^{-1}x\,\bar t_c^{-1}\,\bar r_j`$. For all $`t\in A`$, $`w'\in A^\iota`$ and $`a\in A^-`$: if $`\varphi_0((t,(w',p)),a)\in S`$, then $`\varphi_x((t,(w'+s,p)),a)\in S`$.

*Proof.* Put $`w=(w',p)`$ and $`\tilde w=(w'+s,p)`$. From the formula for $`q`$,

```math
q(\tilde w)=q(w)+\sum_j\bigl(\overline{s_j}\,p_j+\overline{p_j}\,s_j\bigr).
```

Here $`\sum_j\overline{p_j}s_j=\tau\delta^{-1}x\,\bar t_c^{-1}\,\overline{\textstyle\sum_jr_jp_j}=\tau\delta^{-1}x\,\bar t_c^{-1}\bar t_c=\tau\delta^{-1}x`$, and $`\sum_j\overline{s_j}p_j`$ is its conjugate. Since $`\bar\delta=-\delta`$, we have $`\overline{\delta^{-1}}=-\delta^{-1}`$, and $`\bar x=-x`$. So $`\overline{\tau\delta^{-1}x}=\bar\tau\delta^{-1}x`$. Hence $`q(\tilde w)=q(w)+(\tau+\bar\tau)\delta^{-1}x=q(w)+\delta^{-1}x`$, that is, $`\delta^{-1}x-q(\tilde w)=\delta^{-1}\cdot0-q(w)`$. The first chart coordinate depends on $`w`$ and the skew parameter only through this difference. So, for every $`t`$, unit or not,

```math
\varphi_x((t,\tilde w),a)=(y_0,\,t,\,\tilde w)\qquad\text{where}\qquad\varphi_0((t,w),a)=(y_0,\,t,\,w).
```

Assume $`(y_0,t,w)\in S`$, so $`\beta y_0,\beta t\in R`$, $`\beta w'_j\in R`$ and $`\beta p_j\in R`$ for all $`j`$. It remains to show $`\beta(w'_j+s_j)\in R`$. By Claim 2 with $`c=\beta`$, the condition $`\beta p_j\in R`$ for all $`j`$ gives $`\beta t_c\in R`$. Since $`ux\,t_c=(t_c\bar t_c)^{-1}x\,t_c=x\,\bar t_c^{-1}`$,

```math
\beta s_j=\tau\cdot\delta^{-1}\cdot(ux)\cdot(\beta t_c)\cdot\bar r_j .
```

Here $`\tau,\delta^{-1}\in R`$ by (F3), $`ux\in R`$ because $`x\in B`$, and $`\bar r_j\in R`$ because $`R`$ is stable under the involution. So $`\beta s_j\in R`$, and $`\beta(w'_j+s_j)\in R`$. $`\square`$

**Step 5 (slices).** For $`x\in A^-`$ and $`p\in A^\iota`$ put

```math
G_x(p)=\int_A\int_{A^\iota}\int_{A^-}\mathbf 1_S\bigl(\varphi_x((t,(w',p)),a)\bigr)\,d\nu(a)\,dw'\,dt .
```

By Claim 1 the integrand is jointly measurable in $`(x,t,w',p,a)`$, so $`(x,p)\mapsto G_x(p)`$ is measurable. Since $`S`$ is measurable, $`\delta_0(S)=\int\mathbf 1_S\circ\varphi_0\,d((\mathrm{vol}\otimes\mathrm{vol}^K)\otimes\nu)`$. Identify $`\mathrm{vol}^K`$ with $`\mathrm{vol}^\iota\otimes\mathrm{vol}^\iota`$ in the coordinates $`(w',w'')`$ (F4) and apply Tonelli; this gives

```math
\delta_0(S)=\int_{A^\iota}G_0(p)\,dp .
```

Similarly, for each $`x\in A^-`$, the last-copy coordinates of $`\varphi_x((t,w),a)`$ are $`w''`$. So, with $`C`$ measurable (Claim 1(c)),

```math
\int_{\mathcal V}\mathbf 1_S(v)\,C(v'')\,d\delta_x(v)=\int_{A^\iota}C(p)\,G_x(p)\,dp .
```

**Step 6 (pointwise bound).** Let $`p\in A^\iota`$ with $`p_i\in U`$, and let $`t_c,r,B`$ be as in Claims 2 and 3. Fix $`x\in B`$ and $`s`$ as in Claim 4. For fixed $`t`$, put $`h_t(y)=\int_{A^-}\mathbf 1_S(\varphi_x((t,(y,p)),a))\,d\nu(a)`$, a measurable function of $`y\in A^\iota`$. Claim 4 gives $`\int_{A^-}\mathbf 1_S(\varphi_0((t,(w',p)),a))\,d\nu(a)\le h_t(w'+s)`$ for every $`w'`$. Integrate in $`w'`$, use (F5), and integrate in $`t`$:

```math
G_0(p)\le\int_A\int_{A^\iota}h_t(w'+s)\,dw'\,dt=\int_A\int_{A^\iota}h_t(w')\,dw'\,dt=G_x(p)\qquad(x\in B).
```

With Claim 3 this gives

```math
G_0(p)=C(p)\,\nu(B)\,G_0(p)=C(p)\int_BG_0(p)\,d\nu(x)\le C(p)\int_BG_x(p)\,d\nu(x)\le C(p)\int_{A^-}G_x(p)\,d\nu(x).
```

**Step 7 (integration and disintegration).** The set $`\{p\in A^\iota:p_i\notin U\}`$ is the box with factor $`A\setminus U`$ at $`i`$ and $`A`$ elsewhere. By (F3) and (F4) its mass is $`\mathrm{vol}(A\setminus U)\cdot\mathrm{vol}(A)^{N-1}=0`$. So Step 6 holds for almost every $`p`$. By Step 5 and Tonelli,

```math
\delta_0(S)=\int_{A^\iota}G_0(p)\,dp\le\int_{A^\iota}C(p)\int_{A^-}G_x(p)\,d\nu(x)\,dp=\int_{A^-}\int_{\mathcal V}\mathbf 1_S(v)\,C(v'')\,d\delta_x(v)\,d\nu(x).
```

The matrix $`H`$ has entries $`0`$ and $`1`$ and is symmetric, so $`H^*=H`$. By [the disintegration of volume along a Hermitian quadric](grh_is_disintegration_quadric_measure.md), applied to $`T=H`$ on the index set $`K`$ with the measurable function $`F(y,v)=\mathbf 1_S(v)C(v'')`$, which does not depend on $`y`$, the right-hand side equals $`\int_{\mathcal V}\mathbf 1_S(v)\,C(v'')\,dv`$. Hence

```math
\delta_0(S)\le\int_SC(v'')\,dv .
```

**Step 8 (conclusion).** Apply [the integral bound for the content index](grh_lintegral_content_index_pow_le.md) with the following data: its index set $`\{0,1\}\sqcup K`$ (the coordinates of $`\mathcal V`$); $`n=\{0,1\}\sqcup\iota`$ (the first copy); $`\kappa=\varnothing\sqcup\iota`$ (the empty middle block and the last copy); $`\sigma\colon n\sqcup\kappa\to\{0,1\}\sqcup K`$ the regrouping bijection; the index $`i`$ in the last copy, which lies in $`\kappa`$; $`V`$ the identity matrix, which lies in $`\mathrm{GL}(R)`$ since its entries and those of its inverse are $`0,1\in R`$; the given $`\beta`$; and $`s=1`$, $`k=N-1`$, $`d=2N+1`$. The hypotheses hold: $`\zeta_R(\mu)\le2`$; $`|n|+k=2+N+N-1=2N+1=d`$; $`|\kappa|=N=1+k`$; and $`\mu\le N-1=k`$ because $`\mu+1\le N`$. With $`V=1`$, the vector $`p(v)`$ of that lemma is $`v''`$ (identifying $`A^\kappa`$ with $`A^\iota`$), so its integrand $`\mathrm{ci}_i(p(v))^1`$ is $`C(v'')`$, and its domain of integration is $`S`$. Therefore

```math
\delta_{H_\iota,0}(S)\le\int_SC(v'')\,dv\le\zeta_R(\mu)\,\mathrm{md}(\beta)^{-(2N+1)}=\zeta_R(\mu)\,\mathrm{mod}_A(\beta)^{-(2|\iota|+1)},
```

which is the claim. $`\blacksquare`$

## Formalization

```lean
lemma IntegralPlace.quadricMeasure_cone_le (hμ : idealZeta P.R μ ≤ 2) (hd : μ + 1 ≤ card ι) (β :
  Aˣ) : quadricMeasure (hyperbolicGram ι (0 : Matrix _ Empty
  A)) 0 {v | ∀ i, β * v i ∈ R} ≤ idealZeta P.R μ * (P.md β)⁻¹ ^ (2 * card ι + 1)
```
