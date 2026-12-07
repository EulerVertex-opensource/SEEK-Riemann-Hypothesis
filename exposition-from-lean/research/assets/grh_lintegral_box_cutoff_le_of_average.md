---
type: lemma
title: "An averaging bound for the box-cutoff Bessel integral"
status: draft
source:
  kind: note
depends_on: [grh_exists_cutoff_class_unip, grh_lintegral_class_cutoff_mul_prod, grh_mul_mem_boxed_points_iff, grh_is_box_partition_epsilon, grh_rat_to_inf_mem_bessel_u0, grh_mem_bessel_u0_iff_apply, grh_mem_bessel_u0_iff_unipotent_of, grh_bessel_s_le_normalizer_bessel_u0, grh_is_unimodular_haar_of_free_entries, grh_is_unimodular_haar_bessel_haar0, grh_is_haar_measure_haar_u, grh_compact_dual_haar_measure, grh_continuous_bessel_size]
uses_definitions: [grh_filling_is_admissible, grh_class_unip0, grh_rat_to_inf, grh_boxed_points, grh_box_cutoff, grh_unip_covolume, grh_bessel_coord, grh_bessel_haar0, grh_class_cutoff, grh_class_unip, grh_filling_2, grh_haar_u, grh_filling_classes, grh_box_size, grh_bessel_size, grh_is_box_partition, grh_is_cut_pair, grh_is_bessel_function, grh_bessel_u, grh_orbit_measure, grh_bessel_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.lintegral_boxCutoff_le_of_average"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "145-169"
  statement_hash: "fdea8b2df574"
  proof_hash: "146057c41472"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place, and assume that $`E`$ contains a primitive root of unity of order $`5040`$. Let $`\mathfrak{s}`$ be a shape, let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak{s}`$ over $`E`$, and write $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`G_1`$ be the complex unitary group for the form with $`\varrho`$ hyperbolic planes, the identity form on $`X_0`$, and norm $`-1`$ on the basis vector $`z`$. Write $`G_\infty=\prod_{v\in V_E^\infty}G_1`$ and equip it with the product $`dy`$ of the local [Cayley-chart measures](../definitions/grh_haar_u.md) $`d\mu_{J_1}`$ for this form. Let $`\mathsf U^0`$ be the frame-fixing Bessel unipotent subgroup of $`G_1`$, consisting of the block-unitriangular elements that fix the frame $`(e_1,\ldots,e_\varrho,z)`$, and put $`\mathsf U^0_\infty=\prod_{v\in V_E^\infty}\mathsf U^0`$.

Let $`X`$ be a measurable space. Fix a [class](../definitions/grh_filling_classes.md) $`c\in\mathcal C_S`$ and an s-finite measure $`m`$ on $`X`$, meaning a countable sum of finite measures. Suppose that $`s:X\to G_\infty`$ is measurable and that $`s(x)\in\mathsf U^0_\infty`$ for every $`x\in X`$. Let $`F:G_\infty\to[0,\infty]`$ be measurable and satisfy $`F(k_\infty y)=F(y)`$ for every $`k`$ in the [frame-fixing subgroup](../definitions/grh_class_unip0.md) $`\mathsf U^0_c(g)`$ of the class unipotent group and every $`y\in G_\infty`$, where $`k\mapsto k_\infty`$ is the [homomorphism](../definitions/grh_rat_to_inf.md) from the rational unitary group to the rescaled archimedean factors.

Put $`D=G_\infty^{\mathrm{box}}`$, the set of [boxed points](../definitions/grh_boxed_points.md). Thus $`y\in D`$ if, at every infinite place $`v`$, all the vectors $`y_v^{-1}e_1,\ldots,y_v^{-1}e_\varrho,y_v^{-1}z`$ have Euclidean norm at most the [box size](../definitions/grh_box_size.md) $`b^{2n^2}`$, where $`n=\varrho+1`$ and $`b`$ is the real scale of $`S`$, and the [Bessel size](../definitions/grh_bessel_size.md) satisfies $`\lVert y_v\rVert_{\mathsf S}\le b^{6(\varrho+1)+2}`$. Let $`m^*`$ be the outer measure induced by $`m`$, defined on arbitrary subsets $`T\subseteq X`$ by $`m^*(T)=\inf\{m(M):T\subseteq M,\ M\subseteq X\text{ measurable}\}`$. Let $`B\subseteq X`$ be an arbitrary (not necessarily measurable) subset satisfying $`1\le m^*(B)`$, and let $`m_B`$ be the restricted measure on $`X`$ defined on measurable sets $`A\subseteq X`$ by $`m_B(A)=m^*(A\cap B)`$. Suppose that $`C\in[0,\infty]`$ satisfies, for every $`u\in\mathsf U^0_\infty`$ and every $`y\in D`$,

```math
\int_B F(u\,s(x)\,y)\,dm(x)\le C,
```

where the integral over $`B`$ denotes the extended nonnegative integral against $`m_B`$. Let $`\beta_c`$ be the [class cutoff](../definitions/grh_class_cutoff.md) and let the [boxed cutoff](../definitions/grh_box_cutoff.md) $`\beta_c^0`$ equal $`\beta_c`$ on $`D`$ and zero elsewhere. For each $`v`$, let $`W_v`$ be the cut Bessel function of the local Bessel system $`S_v`$ and let $`I_v`$ be its Euclidean coordinate index set. Then

```math
\int_{G_\infty}\beta_c^0(y)\left(\prod_{v\in V_E^\infty}\|W_v(y_v)\|^2\right)F(y)\,dy
\le C\left(\max\{d_{\mathrm{unip}}(S),0\}\,\#I_S\right),
```

where $`d_{\mathrm{unip}}(S)`$ is the [unipotent covolume](../definitions/grh_unip_covolume.md) and $`I_S=\prod_{v\in V_E^\infty}I_v`$ is the set of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md). All integrals and products in the inequality are taken in the extended nonnegative reals, with $`0\cdot\infty=0`$. The maximum is viewed in $`[0,\infty]`$.

## Proof

Write $`L=\mathsf U^0_\infty`$, let $`\eta`$ be the product of the local measures $`du^0_{\mathfrak s}`$, the [pushforward of coordinate volume](../definitions/grh_bessel_haar0.md), on $`L`$, and write $`\Gamma_0=\mathsf U^0_c(g)`$. Write $`\nu=du^0_{\mathfrak s}`$. By the [entrywise criterion](grh_mem_bessel_u0_iff_apply.md), the entries on and below the level diagonal and in the frame columns agree with the identity. The complex free entries in row $`e_i`$ are those in the $`X_0`$ columns and the $`e_j^*`$ columns for $`j>i`$. In the [matrix parametrization](grh_mem_bessel_u0_iff_unipotent_of.md), the former recover the complex matrix parameter $`A`$. Once $`A`$ is known, adding back $`AA^*/2`$ to the block with rows $`e_i`$ and columns $`e_j^*`$ recovers the upper triangle and imaginary diagonal of the skew-Hermitian parameter. These determine the real matrix parameter $`B_{\mathrm{mat}}`$, since each off-diagonal pair of real parameters gives the real and imaginary parts of one upper entry by an orthogonal change of coordinates, and the diagonal parameters are read off directly. Hence the free-entry map is injective and carries $`\nu`$ to product Lebesgue measure, since the shift depending on $`A`$ preserves Lebesgue measure on each fiber. Also $`\mathsf U^0\le\mathsf U`$ by definition, and the [Bessel subgroup normalizes](grh_bessel_s_le_normalizer_bessel_u0.md) $`\mathsf U^0`$ for this split Hermitian form over $`\mathbb C`$. These are the hypotheses of the [free-entry criterion for unimodular Haar measure](grh_is_unimodular_haar_of_free_entries.md). Parts 1–4 of the resulting [local Haar and cutoff theorem](grh_is_unimodular_haar_bessel_haar0.md) give left, right and inversion invariance of $`\nu`$, its $`\sigma`$-finiteness, and a cutoff for the left action of $`\mathsf U^0`$ on $`G_1`$. In particular, the finite product $`\eta`$ is left and right invariant and $`\sigma`$-finite. By the definition of $`\beta_c`$, write $`\beta_c=p\omega`$, where $`p`$ is the chosen cutoff from the [counting-measure cutoff for the archimedean image of a class unipotent subgroup](grh_exists_cutoff_class_unip.md) for $`\Gamma_0`$ viewed as a subgroup of the [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_c(g)`$, and $`\omega`$ is the chosen box partition. In particular, $`p`$ is measurable and

```math
\sum_{k\in\Gamma_0}p(k_\infty z)=1\qquad(z\in G_\infty).
```

The subgroup $`\Gamma_0`$ is countable because it is a subgroup of the rational matrix group over the number field $`E`$. Since [Hilbert's epsilon selects a box-partition weight](grh_is_box_partition_epsilon.md), $`\omega`$ is a [box partition](../definitions/grh_is_box_partition.md) for $`c`$, so by definition $`\omega`$ is measurable and $`\omega(uy)=\omega(y)`$ for $`u\in L`$. By the [invariance of boxed points under left multiplication by the frame-fixing unipotent subgroup](grh_mul_mem_boxed_points_iff.md), $`uy\in D`$ if and only if $`y\in D`$. Finally, put $`w_v(g)=\|W_v(g)\|^2`$ and $`P(y)=\prod_v w_v(y_v)`$. Each $`w_v`$ is measurable by continuity. By the [cut-pair conditions](../definitions/grh_is_cut_pair.md), $`W_v`$ is a [Bessel function](../definitions/grh_is_bessel_function.md), so its transformation law applies. Under left translation by an element of the [Bessel unipotent group](../definitions/grh_bessel_u.md) $`\mathsf U`$, it multiplies $`W_v(g)`$ by a scalar of modulus one. Thus $`w_v`$ is invariant under the full local Bessel unipotent group, and in particular $`P(uy)=P(y)`$ for $`u\in L`$.

Fix $`y\in G_\infty`$. For $`t\in L`$, set

```math
J_y(t)=\int_L p(uy)F(uty)\,d\eta(u).
```

Right invariance gives $`J_y(1)=\int_L p(uty)F(uty)\,d\eta(u)`$. Insert the sum of the translates of $`p`$ at $`uy`$, which equals one. Interchanging the integral with the sum of the countable family of nonnegative measurable functions gives

```math
J_y(1)=\sum_{k\in\Gamma_0}\int_L p(uty)F(uty)p(k_\infty uy)\,d\eta(u).
```

For each $`k`$, the fact that [archimedean specialization preserves the frame-fixing Bessel subgroup](grh_rat_to_inf_mem_bessel_u0.md) and the definition of $`\Gamma_0`$ give $`k_\infty\in L`$. Make the change of variable $`a=k_\infty u`$ using left invariance of $`\eta`$. The assumption on $`F`$ gives $`F(k_\infty^{-1}aty)=F(aty)`$. Moving the sum inside the integral again yields

```math
J_y(1)=\int_L p(ay)F(aty)\left(\sum_{k\in\Gamma_0}p(k_\infty^{-1}aty)\right)\,d\eta(a)=J_y(t).
```

The last sum equals one by reindexing by inversion in $`\Gamma_0`$ and applying the normalization at $`aty`$.

We first verify that $`m_B`$ is a well-defined s-finite measure on $`X`$ with total mass $`m_B(X)=m^*(B)`$. Clearly $`m_B(\varnothing)=m^*(\varnothing)=0`$. Let $`(A_n)_{n\ge0}`$ be pairwise disjoint measurable subsets of $`X`$ with union $`A=\bigcup_{n=0}^\infty A_n`$. For any measurable set $`E\supseteq A\cap B`$, the sets $`E\cap A_n`$ are pairwise disjoint measurable supersets of $`A_n\cap B`$ contained in $`E`$, so

```math
\sum_{n=0}^\infty m^*(A_n\cap B)\le\sum_{n=0}^\infty m(E\cap A_n)=m(E\cap A)\le m(E).
```

Taking the infimum over all measurable $`E\supseteq A\cap B`$ gives $`\sum_{n=0}^\infty m_B(A_n)\le m_B(A)`$. Conversely, if $`\sum_{n=0}^\infty m_B(A_n)<\infty`$, then for every $`\varepsilon>0`$ we may pick measurable sets $`E_n\supseteq A_n\cap B`$ with $`m(E_n)\le m^*(A_n\cap B)+\varepsilon\cdot 2^{-n-1}`$; then $`E=\bigcup_{n=0}^\infty E_n`$ is measurable and contains $`A\cap B`$, so

```math
m_B(A)\le m(E)\le\sum_{n=0}^\infty m(E_n)\le\sum_{n=0}^\infty m_B(A_n)+\varepsilon.
```

Letting $`\varepsilon\to0^+`$ yields $`m_B(A)\le\sum_{n=0}^\infty m_B(A_n)`$ (which is trivial when the sum is $`\infty`$). Thus $`m_B`$ is countably additive, so it is a measure on $`X`$, and $`m_B(X)=m^*(X\cap B)=m^*(B)`$.

Next, since $`m`$ is s-finite, write $`m=\sum_{i=0}^\infty m_i`$ where each $`m_i`$ is a finite measure on $`X`$, and let $`m_i^*`$ be the outer measure induced by $`m_i`$. We claim that $`m^*(T)=\sum_{i=0}^\infty m_i^*(T)`$ for every subset $`T\subseteq X`$. For any measurable $`E\supseteq T`$, we have $`\sum_{i=0}^\infty m_i^*(T)\le\sum_{i=0}^\infty m_i(E)=m(E)`$; taking the infimum over $`E`$ gives $`\sum_{i=0}^\infty m_i^*(T)\le m^*(T)`$. For the reverse inequality, if $`\sum_{i=0}^\infty m_i^*(T)=\infty`$ the bound is trivial. Otherwise, each $`m_i^*(T)\le m_i(X)<\infty`$, so given $`\varepsilon>0`$ we may choose for each $`i\ge0`$ a measurable set $`E_i\supseteq T`$ with $`m_i(E_i)\le m_i^*(T)+\varepsilon\cdot 2^{-i-1}`$. Then $`E=\bigcap_{i=0}^\infty E_i`$ is measurable and satisfies $`T\subseteq E\subseteq E_i`$ for every $`i`$, whence

```math
m^*(T)\le m(E)=\sum_{i=0}^\infty m_i(E)\le\sum_{i=0}^\infty m_i(E_i)\le\sum_{i=0}^\infty m_i^*(T)+\varepsilon.
```

Letting $`\varepsilon\to0^+`$ gives $`m^*(T)\le\sum_{i=0}^\infty m_i^*(T)`$, proving the claim. Evaluating at $`T=A\cap B`$ for measurable $`A\subseteq X`$ shows that $`m_B=\sum_{i=0}^\infty (m_i)_B`$, where each $`(m_i)_B`$ is a finite measure on $`X`$ since $`(m_i)_B(X)=m_i^*(B)\le m_i(X)<\infty`$. Consequently $`m_B`$ is s-finite, and for every nonnegative measurable function $`g:X\to[0,\infty]`$ we have $`\int_X g\,dm_B=\sum_{i=0}^\infty\int_X g\,d(m_i)_B`$: this holds for measurable indicator functions by $`m_B=\sum_{i=0}^\infty(m_i)_B`$, hence for nonnegative measurable simple functions by linearity, and therefore for general $`g`$ by monotone convergence applied to an increasing sequence of nonnegative measurable simple functions converging pointwise to $`g`$.

Now take $`y\in D`$. Since $`G_1`$ is a closed subgroup of a finite-dimensional complex matrix space, it is second-countable, and hence so are the finite product $`G_\infty`$ and its closed subgroup $`L`$. Thus the Borel $`\sigma`$-algebra of $`G_\infty\times G_\infty`$ coincides with the product of the Borel $`\sigma`$-algebras, so continuous group multiplication on $`G_\infty`$ is measurable for the product $`\sigma`$-algebra. Together with measurability of $`p`$, $`F`$, and $`s`$ and continuity of the inclusion $`L\hookrightarrow G_\infty`$, this implies that $`H(u,x)=p(uy)F(u\,s(x)\,y)`$ is jointly measurable on $`L\times X`$. Since each $`(m_i)_B`$ is finite and $`\eta`$ is $`\sigma`$-finite, ordinary Tonelli's theorem applies to each pair $`((m_i)_B,\eta)`$: the inner integrals are measurable in the remaining variable and

```math
\int_X\left(\int_L H(u,x)\,d\eta(u)\right)d(m_i)_B(x)
=\int_L\left(\int_X H(u,x)\,d(m_i)_B(x)\right)d\eta(u).
```

Summing over $`i\ge0`$ and interchanging the countable sum of nonnegative measurable functions with the $`\eta`$-integral by monotone convergence yields

```math
\int_B J_y(s(x))\,dm(x)
=\int_X\left(\int_L H(u,x)\,d\eta(u)\right)dm_B(x)
=\int_L\left(\int_X H(u,x)\,dm_B(x)\right)d\eta(u)
=\int_L p(uy)\left(\int_B F(u\,s(x)\,y)\,dm(x)\right)d\eta(u),
```

where the last equality pulls the constant $`p(uy)\in[0,\infty]`$ out of the $`m_B`$-integral. Since $`m_B(X)=m^*(B)\ge1`$ and $`J_y(s(x))=J_y(1)`$ for every $`x\in X`$ (as $`s(x)\in L`$), integrating the constant $`J_y(1)`$ against $`m_B`$ and applying the assumed bound at each $`u\in L`$ give

```math
\begin{aligned}
J_y(1)&\le m^*(B)J_y(1)\\
&=\int_B J_y(s(x))\,dm(x)\\
&=\int_L p(uy)\left(\int_B F(u\,s(x)\,y)\,dm(x)\right)d\eta(u)\\
&\le C\int_L p(uy)\,d\eta(u).
\end{aligned}
```

Every step uses nonnegative integration in $`[0,\infty]`$ with $`0\cdot\infty=0`$, so all inequalities and equalities remain valid when any quantities are $`0`$ or $`\infty`$.

Let $`Q_0`$ be the product, over $`v\in V_E^\infty`$, of the local [orbit measures](../definitions/grh_orbit_measure.md) formed with $`du^0_{\mathfrak s}`$ and the local measure on $`G_1`$. Write $`\mu=\mu_{J_1}`$. The Gram matrix exchanges the hyperbolic basis vectors in pairs and acts by signs on the middle block, so it is a Hermitian involution. Hence $`\mu`$ is [left Haar](grh_is_haar_measure_haar_u.md) and $`\sigma`$-finite [by part 6 of the Cayley-chart measure theorem](grh_compact_dual_haar_measure.md). Let $`q`$ be the chosen local cutoff supplied by part 4 of the [local Haar and cutoff theorem](grh_is_unimodular_haar_bessel_haar0.md), so the local orbit measure is $`q\mu`$. For a nonnegative measurable $`f`$, Tonelli and the change of variables $`z=ug`$ in $`\mu`$ give

```math
\int_{G_1}\int_{\mathsf U^0} f(ug)\,d\nu(u)\,q(g)\,d\mu(g)
=\int_{G_1} f(z)\left(\int_{\mathsf U^0}q(u^{-1}z)\,d\nu(u)\right)d\mu(z)
=\int_{G_1} f(z)\,d\mu(z).
```

The inner integral on the right equals one by inversion invariance of $`\nu`$ and cutoff normalization. For each $`g`$, normalization also gives $`q(ug)<\infty`$ for $`\nu`$-almost every $`u`$. Applying the displayed identity to the indicator of $`\{q=\infty\}`$ shows that $`\mu(\{q=\infty\})=0`$, so $`q`$ is finite $`\mu`$-almost everywhere. Intersecting a countable finite-$`\mu`$-measure cover of $`G_1`$ with the measurable sets $`\{q\le n\}`$ ($`n\ge1`$) and adjoining the $`\mu`$-null set $`\{q=\infty\}`$ (which also has $`q\mu`$-measure zero) shows that $`q\mu`$ is $`\sigma`$-finite. Taking the finite product of the local measure-preserving maps $`(g,u)\mapsto ug`$ and regrouping the factors gives the map $`(y,u)\mapsto uy`$ sending $`Q_0\otimes\eta`$ to $`dy`$, with $`Q_0`$ also $`\sigma`$-finite. The boxed integrand is measurable because $`p,\omega,P,F`$ are measurable and $`D`$ is a finite intersection of closed sublevel sets by [continuity of the frame vectors and Bessel size, parts 1 and 3](grh_continuous_bessel_size.md). Thus integration against $`dy`$ can be performed by integrating first over $`u\in L`$ and then over $`y`$ against $`Q_0`$. For $`y\in D`$, the inner integral of $`\beta_c^0(uy)P(uy)F(uy)`$ equals $`\omega(y)P(y)J_y(1)`$ by the invariances above. The bound on $`J_y(1)`$ gives

```math
\int_L\beta_c^0(uy)P(uy)F(uy)\,d\eta(u)
\le C\int_L\beta_c(uy)P(uy)\,d\eta(u).
```

For $`y\notin D`$, the left side is zero because the entire $`L`$-orbit of $`y`$ lies outside $`D`$, so the same inequality holds. Integrating against $`Q_0`$, pulling out $`C`$, and applying the measure-preserving identity to the right side bounds the desired integral by $`C\int_{G_\infty}\beta_c(y)P(y)\,dy`$.

Write $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md), the local orbit measure for the full Bessel unipotent group. Since each $`w_v`$ is measurable and invariant under that full group, the [factorization of the class-cutoff integral for left-unipotent-invariant weights](grh_lintegral_class_cutoff_mul_prod.md) gives

```math
\begin{aligned}
\int_{G_\infty}\beta_c(y)P(y)\,dy
&=\max(d_{\mathrm{unip}}(S),0)\prod_v\int_{G_1}w_v(g)\,d\dot g_{\mathfrak s}(g)\\
&\le\max(d_{\mathrm{unip}}(S),0)\prod_v\#I_v\\
&=\max(d_{\mathrm{unip}}(S),0)\,\#I_S.
\end{aligned}
```

The inequality is, at each place, the [cut-pair condition](../definitions/grh_is_cut_pair.md) bounding the integral of $`\|W_{\mathrm{cut}}\|_e^2`$ against $`d\dot g_{\mathfrak s}`$ by $`\#I_v`$. The last equality is the cardinality of a finite product of coordinate sets. Multiplying by $`C`$ proves the stated bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L145-L169)

```lean
/-- Averaging: let s map (X, m) measurably to 𝖴⁰_∞, B ⊆ X with m(B) ≥ 1, F ≥ 0 be measurable and
left 𝖴⁰_c(g)-invariant, ∫_B F(u·s(x)·y)dm ≤ C for u ∈ 𝖴⁰_∞, y ∈ `Filling.boxedPoints`. Then
∫β⁰_c∏_v‖W_v‖²F ≤ C·ν·#`Filling.BesselCoord`, for W_v cut, β⁰ = `Filling.boxCutoff`. -/
lemma lintegral_boxCutoff_le_of_average [S.IsAdmissible] c (m : Measure X) [SFinite m] {s : X → _ →
  _} (ms : Measurable s) (hs : ∀ x v, s x v ∈ besselU0) {F} (mF : Measurable F) (hF :
  ∀ u ∈ S.classUnip₀ c, ∀ y, F (S.ratToInf u * y) = F y) B (hm : 1 ≤ m
  B) {C} (h : ∀ u, (∀ v, u v ∈ besselU0) → ∀ y ∈ S.boxedPoints, ∫⁻ x in B, F (u * s x * y) ∂m ≤
  C) : ∫⁻ y, S.boxCutoff c y * (∏ v, ‖(S.besselSys v).W .cut (y v)‖ₑ ^ 2) * F y ≤
  C * (.ofReal S.unipCovolume * Fintype.card S.BesselCoord) := by
  cases (S.exists_cutoff_classUnip _).choose_spec
  grw [Fintype.card_pi, Nat.cast_prod, ← (S.besselSys _).tail.lintegral_sq_cut_le,
    ← lintegral_classCutoff_mul_prod _ _ c]
  simp (disch := fun_prop) [lintegral_prod, ↓← lintegral_const_mul,
    ← (measurePreserving_pi_orbitMeasure 𝔰.besselHaar₀).lintegral_comp]
  gcongr 1; by_cases x ∈ S.boxedPoints
  any_goals simp +contextual [← ofReal_norm, norm_smul, ((S.besselSys _).tail.isBesselFunction _).2,
    boxCutoff, classCutoff, mul_mem_boxedPoints_iff, *, (isBoxPartition_epsilon c).2, mem_sup_left,
    Subgroup.mem_inf.1 (_ : besselU0).2, ← mul_assoc, mul_right_comm _ _ (F _)]
  set p := Exists.choose _
  have e t := ((Equiv.inv _).tsum_eq _).trans congr(∑' k : (S.classUnip₀ c).subgroupOf (S.classUnip
    c), $(lintegral_mul_left_eq_self (μ := .pi fun _ ↦ 𝔰.besselHaar₀) (fun u ↦ (p * F) (((u *
    t) · |>.1) * x) * p (S.ratToInf k * (u · |>.1) * x)) (⟨_, ratToInf_mem_besselU0 k⁻¹.2.2 ·⟩)))
  simp (disch := first | fun_prop | simp [← mem_subgroupOf]) [mul_assoc, ← Pi.mul_def
    (S.ratToInf _), *, ← lintegral_tsum, ↓lintegral_mul_const, -lintegral_const_mul] at e ⊢
  grw [← mul_one (lintegral ..), hm, ← setLIntegral_const, funext fun x ↦
    (lintegral_mul_right_eq_self _ (⟨_, hs x ·⟩)).symm.trans (e _).symm, lintegral_lintegral_swap]
  gcongr; rw [lintegral_mul_const]; bound
  repeat fun_prop
```
