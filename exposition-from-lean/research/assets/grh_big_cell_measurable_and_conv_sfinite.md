---
type: lemma
title: "Measurable parameter integrals, continuous Bruhat maps and s-finite convolutions"
status: draft
source:
  kind: note
depends_on: [grh_measurable_floor_weyl, grh_heisenberg_elem_mul_vec]
uses_definitions: [grh_shape_2, grh_split_gram, grh_place_2, grh_formalization_conventions, grh_orbit_point, grh_heisenberg_measure, grh_floor_of, grh_weyl_elem, grh_heisenberg_elem, grh_desc_conv, grh_asc_conv, grh_is_herm_unit]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "measurable_integral"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "37-382"
---

## Statement

**Setting.** Part 1 concerns arbitrary measurable spaces. For parts 2–7 let $`A`$ be a commutative ring with involution, equipped with a measure-space structure. Fix a [shape](../definitions/grh_shape_2.md) $`(\varrho,\kappa,k_0)`$ and a matrix $`T`$ on the middle coordinates $`\kappa\sqcup\{z\}`$. Write $`I`$ for the full coordinate index set, $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) obtained by adjoining $`\varrho`$ hyperbolic planes, and $`G=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$. Parts 2–5 assume a topology and [place structure](../definitions/grh_place_2.md) on $`A`$. Parts 3–5 also assume $`J_T`$ is Hermitian and invertible. A measure is s-finite if it is a countable sum of finite measures.

1. Let $`X,Y`$ be measurable spaces, $`\mu`$ an s-finite measure on $`Y`$, and $`V`$ a second-countable real normed vector space with its Borel $`\sigma`$-algebra. If $`(x,y)\mapsto f(x,y)`$ is measurable from $`X\times Y`$ to $`V`$, then

   $`\displaystyle x\longmapsto\int_Y f(x,y)\,d\mu(y)`$

   is measurable. This is the total Bochner integral, defined as zero when $`V`$ is incomplete and, in the complete case, on [nonintegrable sections](../definitions/grh_formalization_conventions.md) (item 16).

2. For each $`0\le b\le\varrho`$, the [orbit map](../definitions/grh_orbit_point.md) $`G\to A^I`$, $`g\mapsto g^{-1}f_b`$, is continuous. Here $`(f_0,\ldots,f_\varrho)=(e_1,\ldots,e_\varrho,z)`$ is the coordinate frame.

3. For every $`l\in\mathbb N`$ the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) $`\eta_l`$ on $`G`$ is s-finite. For $`l<\varrho`$ this is the image of product volume on $`V_{l+1}\times A^-`$ under the Heisenberg map of part 5. Here $`A^-=\{\beta\in A:\beta^*=-\beta\}`$ has the place's skew Haar measure, and $`V_{l+1}`$ is the coordinate space on indices of [floor](../definitions/grh_floor_of.md) at least $`l+1`$. For $`l\ge\varrho`$ the measure is $`\delta_{1_G}`$.

4. The full [Weyl element](../definitions/grh_weyl_elem.md) depends continuously on its unit parameters. Its domain is $`(A^\times)^{\mathbb N}`$ with the product topology and its codomain is $`G`$. For an input $`p\colon\mathbb N\to A^\times`$, write $`p_a=p(a)`$. For $`0\le a<\varrho`$, it sends $`e_{a+1}`$ to $`p_a e_{a+1}^*`$ and $`e_{a+1}^*`$ to $`(p_a^*)^{-1}e_{a+1}`$, and it fixes the middle coordinates.

5. For each $`0\le a<\varrho`$ the [Heisenberg element](../definitions/grh_heisenberg_elem.md) defines a continuous map $`(v,\beta)\mapsto\nu_a(v,\beta)`$ from $`V_{a+1}\times A^-`$ to $`G`$. Explicitly, extend $`v`$ by zero to $`A^I`$, let $`\tau+\tau^*=1`$ be the place's chosen trace-one element, and write $`\langle v,w\rangle_T=v^*J_Tw`$. With $`d`$ the coordinate of $`w`$ at $`e_{a+1}^*`$, the action is

   $`\displaystyle \nu_a(v,\beta)w=w+d v+\bigl((\beta-\tau\langle v,v\rangle_T)d-\langle v,w\rangle_T\bigr)e_{a+1}.`$

6. Let $`(\sigma_l)_{l\in\mathbb N}`$ be any family of s-finite measures on $`G`$. For every $`a,i\in\mathbb N`$ the [descending convolution](../definitions/grh_desc_conv.md) of $`i`$ factors, $`\sigma_{a+i-1}*\cdots *\sigma_a`$, is s-finite. The empty convolution is $`\delta_{1_G}`$ and $`*`$ denotes convolution as in the [descending convolution](../definitions/grh_desc_conv.md) definition: given the product measure $`P`$ on $`G\times G`$, if $`P=0`$ the convolution is $`0`$; if $`P\neq 0`$ and ordered group multiplication agrees $`P`$-almost everywhere with a measurable map, it is the pushforward of $`P`$ by any such measurable version; otherwise it is a Dirac measure at a point of $`G`$ chosen by classical choice.

7. For the same family and every $`j\in\mathbb N`$, the [ascending convolution](../definitions/grh_asc_conv.md) $`\sigma_0*\cdots *\sigma_{j-1}`$ is s-finite, again with $`\delta_{1_G}`$ at length zero.

For the single-floor Weyl map on all of $`A`$, including nonunits, use [measurability of the floor Weyl element](grh_measurable_floor_weyl.md).

## Proof

1. If $`V`$ is incomplete, the total Bochner integral is identically $`0`$ on $`X`$, hence measurable. Assume now that $`V`$ is complete.

   First we establish scalar section measurability for the s-finite measure $`\mu`$. Write $`\mu=\sum_{k=0}^\infty\mu_k`$ as a countable sum of finite measures on $`Y`$. Fix a finite measure $`\nu`$ on $`Y`$ and let $`\mathcal D`$ be the collection of measurable sets $`E\subseteq X\times Y`$ for which $`x\mapsto\nu(E_x)`$ is measurable from $`X`$ to $`[0,\infty]`$, where $`E_x=\{y\in Y:(x,y)\in E\}`$. For a measurable rectangle $`E=A\times B`$ we have $`\nu(E_x)=\nu(B)\mathbf 1_A(x)`$, which is measurable; in particular $`X\times Y\in\mathcal D`$. Since $`\nu`$ is finite, if $`E_1,E_2\in\mathcal D`$ with $`E_1\subseteq E_2`$ then $`\nu((E_2\setminus E_1)_x)=\nu((E_2)_x)-\nu((E_1)_x)`$ is measurable as a difference of finite nonnegative measurable functions, and if $`(E_m)_{m\ge 0}`$ is an increasing sequence in $`\mathcal D`$ then $`\nu\bigl((\bigcup_m E_m)_x\bigr)=\sup_m\nu((E_m)_x)`$ is measurable. Thus $`\mathcal D`$ is a Dynkin $`\lambda`$-system containing the $`\pi`$-system of measurable rectangles, so by the $`\pi`$-$`\lambda`$ theorem $`\mathcal D`$ contains the product $`\sigma`$-algebra on $`X\times Y`$. Summing over $`k`$ shows that for every measurable $`E\subseteq X\times Y`$, the map $`x\mapsto\mu(E_x)=\sum_{k=0}^\infty\mu_k(E_x)`$ is measurable from $`X`$ to $`[0,\infty]`$. For any nonnegative measurable function $`g:X\times Y\to[0,\infty]`$, approximating $`g`$ pointwise from below by an increasing sequence of nonnegative finite-valued measurable simple functions $`g_m=\sum_{r=1}^{N_m}c_{m,r}\mathbf 1_{E_{m,r}}`$ and applying the monotone convergence theorem to each section $`y\mapsto g(x,y)`$ gives

   $`\displaystyle \int_Y g(x,y)\,d\mu(y)=\sup_m\sum_{r=1}^{N_m}c_{m,r}\,\mu((E_{m,r})_x),`$

   which is measurable from $`X`$ to $`[0,\infty]`$.

   Next, because $`V`$ is second-countable and nonempty ($`0\in V`$), it is separable; fix a sequence $`(v_m)_{m=0}^\infty`$ in $`V`$ with $`v_0=0`$ whose range is dense in $`V`$. For each $`n\in\mathbb N`$, define $`q_n:V\to\{v_0,\ldots,v_n\}`$ by sending $`v\in V`$ to $`v_j`$, where $`j\in\{0,\ldots,n\}`$ is the least index minimizing $`\|v-v_j\|`$. The sets

   $`\displaystyle A_{n,j}=\bigl\{v\in V:\|v-v_j\|<\|v-v_i\|\text{ for all }i< j\text{ and }\|v-v_j\|\le\|v-v_i\|\text{ for all }j< i\le n\bigr\}`$

   ($`0\le j\le n`$) form a Borel partition of $`V`$ on which $`q_n=v_j`$, so $`q_n`$ is Borel measurable. Since $`v_0=0`$ belongs to $`\{v_0,\ldots,v_n\}`$, minimality yields $`\|v-q_n(v)\|\le\|v-0\|=\|v\|`$ and hence $`\|q_n(v)\|\le\|q_n(v)-v\|+\|v\|\le 2\|v\|`$. By density of $`\{v_m\}`$, $`q_n(v)\to v`$ as $`n\to\infty`$ for every $`v\in V`$. Put $`s_n=q_n\circ f:X\times Y\to V`$ and $`E_{n,j}=f^{-1}(A_{n,j})\subseteq X\times Y`$. The sets $`E_{n,j}`$ ($`0\le j\le n`$) form a measurable partition of $`X\times Y`$ on which $`s_n=v_j`$; thus each $`s_n`$ is measurable and finite-valued, $`\|s_n(x,y)\|\le 2\|f(x,y)\|`$, and $`s_n(x,y)\to f(x,y)`$ pointwise on $`X\times Y`$. In particular, for every $`x\in X`$ the section $`y\mapsto f(x,y)`$ is the pointwise limit of the measurable finite-valued functions $`y\mapsto s_n(x,y)`$, hence strongly measurable, so it is Bochner integrable with respect to $`\mu`$ if and only if $`\int_Y\|f(x,y)\|\,d\mu(y)<\infty`$.

   Since the norm is continuous on $`V`$, $`(x,y)\mapsto\|f(x,y)\|`$ is measurable from $`X\times Y`$ to $`[0,\infty]`$, so by the scalar section formula above the integrable-section set

   $`\displaystyle I=\left\{x\in X:\int_Y\|f(x,y)\|\,d\mu(y)<\infty\right\}`$

   is measurable in $`X`$. Set $`J_n=\{j\in\{0,\ldots,n\}:v_j\neq 0\}`$, so that $`s_n=\sum_{j\in J_n}\mathbf 1_{E_{n,j}}\,v_j`$, and let $`\phi:[0,\infty]\to[0,\infty)`$ be the Borel measurable map sending every finite $`t\in[0,\infty)`$ to $`t`$ and $`\infty`$ to $`0`$. Define $`F_n:X\to V`$ by

   $`\displaystyle F_n(x)=\mathbf 1_I(x)\sum_{j\in J_n}\phi\bigl(\mu((E_{n,j})_x)\bigr)\,v_j.`$

   Each function $`x\mapsto\phi(\mu((E_{n,j})_x))`$ is measurable from $`X`$ to $`\mathbb R`$, and $`\mathbf 1_I`$ is measurable. Because $`V`$ is second-countable, the Borel $`\sigma`$-algebras on $`V\times V`$ and $`\mathbb R\times V`$ coincide with the respective product $`\sigma`$-algebras, so continuous vector addition and real scalar multiplication are jointly Borel measurable; hence every $`F_n:X\to V`$ is measurable.

   Let $`F(x)=\int_Y f(x,y)\,d\mu(y)`$ denote the total Bochner integral. If $`x\notin I`$, then $`y\mapsto f(x,y)`$ is not integrable, so $`F(x)=0=F_n(x)`$ for every $`n`$. If $`x\in I`$, then for every $`j\in J_n`$ we have $`\|v_j\|>0`$ and $`\|v_j\|\mathbf 1_{(E_{n,j})_x}(y)\le\|s_n(x,y)\|\le 2\|f(x,y)\|`$, whence

   $`\displaystyle \mu((E_{n,j})_x)\le\frac{2}{\|v_j\|}\int_Y\|f(x,y)\|\,d\mu(y)<\infty.`$

   Therefore $`\phi(\mu((E_{n,j})_x))=\mu((E_{n,j})_x)`$, so $`y\mapsto s_n(x,y)`$ is an integrable simple function with Bochner integral $`\int_Y s_n(x,y)\,d\mu(y)=F_n(x)`$. Since $`s_n(x,y)\to f(x,y)`$ pointwise and $`\|s_n(x,y)\|\le 2\|f(x,y)\|`$ with $`y\mapsto 2\|f(x,y)\|`$ integrable on $`(Y,\mu)`$, the Bochner dominated convergence theorem gives $`F_n(x)\to F(x)`$ as $`n\to\infty`$. Thus $`F_n\to F`$ pointwise on all of $`X`$.

   Finally, for any nonempty closed set $`C\subseteq V`$, the distance $`d(v,C)=\inf_{w\in C}\|v-w\|`$ is continuous on $`V`$ and vanishes precisely on $`C`$, so

   $`\displaystyle F^{-1}(C)=\bigcap_{k=1}^\infty\bigcup_{N=0}^\infty\bigcap_{n=N}^\infty\bigl\{x\in X:d(F_n(x),C)<1/k\bigr\}`$

   is measurable (and $`F^{-1}(\emptyset)=\emptyset`$ is measurable). Since the closed sets generate the Borel $`\sigma`$-algebra of $`V`$, $`F`$ is measurable.

2. Equip $`G\subseteq\mathrm{GL}_I(A)`$ with the subspace topology inherited from $`\mathrm{GL}_I(A)`$, whose topology is induced by the embedding $`g\mapsto(g,g^{-1})\in M_I(A)\times M_I(A)`$ (with the product topology on the matrix space $`M_I(A)=A^{I\times I}`$). In this topology, inversion $`g\mapsto g^{-1}`$ in $`G`$ and passage to the underlying matrix $`G\to M_I(A)`$ are continuous, and evaluation on the fixed coordinate vector $`f_b`$ reads off the $`f_b`$-column of $`g^{-1}`$, which is continuous into $`A^I`$.

3. For $`l\ge\varrho`$, $`\eta_l=\delta_{1_G}`$ is a finite measure, hence s-finite. Now assume $`l<\varrho`$. By the [place structure](../definitions/grh_place_2.md), $`A`$ is locally compact and Polish (in particular second-countable, hence $`\sigma`$-compact, and Hausdorff) with its Borel $`\sigma`$-algebra, and the involution is continuous. Therefore $`A^-=\{\beta\in A:\beta^*=-\beta\}`$ is closed in $`A`$, hence also locally compact, second-countable, and $`\sigma`$-compact. Being additive Haar measures on locally compact spaces, the measures on $`A`$ and $`A^-`$ are finite on compact sets and thus $`\sigma`$-finite. Consequently, the finite coordinate product measure $`\mu_l`$ on $`V_{l+1}`$ and the product $`\mu_l\otimes\mathrm{vol}_{A^-}`$ on $`V_{l+1}\times A^-`$ are $`\sigma`$-finite, hence s-finite (decomposing a countable cover of finite-measure sets into pairwise disjoint measurable sets yields a countable sum of finite measures). Moreover, by second countability, $`V_{l+1}\times A^-`$ carries its Borel $`\sigma`$-algebra, and by the closed embedding $`G\hookrightarrow M_I(A)`$ proved in part 4 (independently of part 3), the entry-generated $`\sigma`$-algebra on $`G`$ coincides with its Borel $`\sigma`$-algebra. By part 5 (likewise independent of part 3), $`\nu_l:V_{l+1}\times A^-\to G`$ is continuous and hence Borel measurable. Writing $`\mu_l\otimes\mathrm{vol}_{A^-}=\sum_{k=0}^\infty\lambda_k`$ with each $`\lambda_k`$ finite, we have $`\eta_l=(\nu_l)_*(\mu_l\otimes\mathrm{vol}_{A^-})=\sum_{k=0}^\infty(\nu_l)_*\lambda_k`$, where each $`(\nu_l)_*\lambda_k`$ has finite total mass $`\lambda_k(V_{l+1}\times A^-)<\infty`$. Thus $`\eta_l`$ is s-finite.

4. Since $`A`$ is a Hausdorff topological ring with continuous involution and $`J_T`$ is invertible, every $`g\in G`$ satisfies $`g^{-1}=J_T^{-1}g^*J_T`$, which depends continuously on the underlying matrix $`g\in M_I(A)`$. Moreover, any $`M\in M_I(A)`$ satisfying $`M^*J_TM=J_T`$ has $`\det(M^*)\det(J_T)\det(M)=\det(J_T)\in A^\times`$, so $`\det(M)\in A^\times`$ and $`M\in G`$; since $`M\mapsto M^*J_TM`$ is continuous and $`A`$ is Hausdorff, the image of $`G`$ in $`M_I(A)`$ is closed. Because the topology on $`G\subseteq\mathrm{GL}_I(A)`$ is induced by $`g\mapsto(g,g^{-1})=(g,J_T^{-1}g^*J_T)`$, the underlying-matrix map $`G\to M_I(A)`$ is a closed embedding, so continuity of a map into $`G`$ is equivalent to continuity of each matrix entry. For the full [Weyl element](../definitions/grh_weyl_elem.md), the positions of the nonzero entries are fixed, and each entry at a fixed index pair $`(i,j)\in I\times I`$ is either a constant ($`0`$ or $`1`$), or $`p_a`$ viewed in $`A`$, or $`(p_a^*)^{-1}=(p_a^{-1})^*`$ viewed in $`A`$ (where $`a<\varrho`$ is the floor of $`j`$). In the product topology on $`(A^\times)^{\mathbb N}`$ (where $`A^\times`$ carries the unit-group topology induced by $`u\mapsto(u,u^{-1})\in A\times A`$), the coordinate projections $`p\mapsto p_a`$, the maps $`u\mapsto u`$ and $`u\mapsto u^{-1}`$ into $`A`$, and the involution on $`A`$ are all continuous. Hence every entry is continuous, so the Weyl map is continuous into $`G`$.

5. Use the same closed embedding $`G\hookrightarrow M_I(A)`$ from part 4. The coordinate projections on $`V_{a+1}`$ and the inclusion $`A^-\hookrightarrow A`$ are continuous. Evaluating the [action formula](grh_heisenberg_elem_mul_vec.md) on each standard basis vector of $`A^I`$ expresses every matrix entry of $`\nu_a(v,\beta)`$ as a finite combination of additions, subtractions, multiplications, and involutions applied to these continuous coordinate functions and fixed elements of $`A`$ (entries of $`J_T`$ and $`\tau`$). Since $`A`$ is a topological ring with continuous involution, each matrix entry is continuous on $`V_{a+1}\times A^-`$, and thus $`(v,\beta)\mapsto\nu_a(v,\beta)`$ is continuous into $`G`$.

6. First we verify that the convolution $`\mu*\nu`$ of any two s-finite measures $`\mu,\nu`$ on $`G`$ is s-finite. Write $`\mu=\sum_{m=0}^\infty\mu_m`$ and $`\nu=\sum_{n=0}^\infty\nu_n`$ as countable sums of finite measures on $`G`$. By definition of the product measure $`P`$ on $`G\times G`$ for s-finite $`\nu`$, for every measurable $`D\subseteq G\times G`$ we have $`P(D)=\int_G\nu(D_x)\,d\mu(x)`$, where $`D_x=\{y\in G:(x,y)\in D\}`$ and $`x\mapsto\nu(D_x)`$ is measurable by the scalar section argument of part 1. Applying monotone convergence to pull the sum over $`n`$ outside the integral, and countable additivity of integration in the measure $`\mu=\sum_{m=0}^\infty\mu_m`$ (verified on indicators by definition, then on nonnegative finite-valued simple functions, and finally on nonnegative measurable functions by monotone convergence), gives

   $`\displaystyle P(D)=\sum_{m=0}^\infty\sum_{n=0}^\infty\int_G\nu_n(D_x)\,d\mu_m(x)=\sum_{m,n\in\mathbb N}(\mu_m\otimes\nu_n)(D).`$

   Each product measure $`\mu_m\otimes\nu_n`$ is finite, with total mass $`\mu_m(G)\nu_n(G)<\infty`$, so $`P=\sum_{m,n}(\mu_m\otimes\nu_n)`$ is a countable sum of finite measures, hence s-finite. Write $`P=\sum_{k=0}^\infty P_k`$ with each $`P_k`$ finite, and consider the three cases of the convolution convention:

   - If $`P=0`$, then $`\mu*\nu=0`$, which is finite and hence s-finite.
   - If $`P\neq 0`$ and multiplication agrees $`P`$-almost everywhere with a measurable map $`\tilde m:G\times G\to G`$, then for every measurable $`E\subseteq G`$ we have $`(\mu*\nu)(E)=P(\tilde m^{-1}(E))=\sum_{k=0}^\infty P_k(\tilde m^{-1}(E))=\sum_{k=0}^\infty(\tilde m_*P_k)(E)`$, expressing $`\mu*\nu`$ as a countable sum of finite measures (each with total mass $`P_k(G\times G)<\infty`$), so $`\mu*\nu`$ is s-finite.
   - Otherwise ($`P\neq 0`$ and multiplication has no measurable $`P`$-almost everywhere version), $`\mu*\nu`$ is a Dirac measure at a classically chosen point of $`G`$ (which is nonempty since $`1_G\in G`$); this point mass has total mass $`1<\infty`$ and is therefore finite, hence s-finite.

   Now induct on $`i`$ with arbitrary start $`a\in\mathbb N`$. At $`i=0`$, the empty convolution $`\delta_{1_G}`$ is finite and hence s-finite. At $`i+1`$, the defining recursion expresses $`\sigma_{a+i}*\cdots *\sigma_a`$ as $`(\sigma_{a+i}*\cdots *\sigma_{a+1})*\sigma_a`$. The left factor is s-finite by the induction hypothesis applied to $`a+1`$, and $`\sigma_a`$ is s-finite by assumption, so their convolution is s-finite by the closure property just proved.

7. Induct on $`j`$. At $`j=0`$, the empty convolution is the finite point mass $`\delta_{1_G}`$, hence s-finite. At $`j+1`$, the defining recursion expresses $`\sigma_0*\cdots *\sigma_j`$ as $`(\sigma_0*\cdots *\sigma_{j-1})*\sigma_j`$, where the left factor is s-finite by the induction hypothesis and $`\sigma_j`$ is s-finite by assumption; applying the closure property from part 6 (covering the zero, almost-everywhere measurable pushforward, and finite Dirac fallback branches) shows that the convolution is s-finite.

## Formalization

[Pinned Lean source, lines 37–39](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L37-L39)

```lean
@[fun_prop] lemma measurable_integral [SFinite μ] [MeasurableSpace V] [BorelSpace V]
    [SecondCountableTopology V] {f : X → Y → V} : Measurable ↿f → Measurable (∫ y, f · y ∂μ) :=
    (·.stronglyMeasurable.integral_prod_right.measurable)
```

[Pinned Lean source, lines 312–317](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L312-L317)

```lean
@[fun_prop] lemma continuous_orbitPoint : Continuous (orbitPoint b : T.G →
  _) := by fun_prop [orbitPoint]

variable [H : IsHermUnit T.splitGram] in
instance :
  SFinite (heisenbergMeasure l : Measure T.G) := by fun_cases heisenbergMeasure <;> infer_instance
```

[Pinned Lean source, lines 327–330](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L327-L330)

```lean
@[fun_prop] lemma continuous_weylElem [H : IsHermUnit T.splitGram] :
    Continuous (weylElem 𝔰.ϱ : _ → T.G) :=
  isClosedEmbedding_unitary_coe.continuous_iff.2
  (continuous_matrix fun _ _ ↦ by simp [weylElem, weylOn]; split_ifs <;> fun_prop)
```

[Pinned Lean source, lines 341–343](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L341-L343)

```lean
@[fun_prop] lemma continuous_heisenbergElem [H : IsHermUnit T.splitGram]
    {a} : Continuous (heisenbergElem (T := T) a) :=
  isClosedEmbedding_unitary_coe.continuous_iff.2 (by simp [heisenbergElem, eichlerMap]; fun_prop)
```

[Pinned Lean source, lines 380–382](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L380-L382)

```lean
instance (a i) : SFinite (descConv σ a i) := by fun_induction descConv <;> infer_instance

instance : SFinite (ascConv σ j) := by fun_induction ascConv <;> infer_instance
```
