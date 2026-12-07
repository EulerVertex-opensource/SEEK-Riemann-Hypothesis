---
type: lemma
title: "Invariance and near support of the weighted square sum of a pairing kernel"
status: draft
source:
  kind: note
depends_on: [grh_weighted_square_invariant_support, grh_lintegral_floor_measure_mul_right, grh_ae_floor_measure_mem, grh_exists_ne_zero_of_ae, grh_of_floor_group_mul, grh_measurable_weighted_square_sum]
uses_definitions: [grh_place_2, grh_shape_2, grh_split_gram, grh_level_2, grh_is_pairing_kernel, grh_weighted_square_sum, grh_is_near, grh_floor_of, grh_fi_level, grh_shape_n, grh_weighted_square, grh_floor_measure, grh_floor_weight, grh_upper_pairing, grh_floor_values, grh_volume_exponent, grh_e_star, grh_upper_measure]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.IsPairingKernel.weightedSquareSum_invariant_support"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "73-79"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`j\in\mathbb N`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$. For $`\ell\in\mathbb N`$ let $`Q_\ell\le G`$ be the subgroup unitriangular on the first $`\ell`$ frame vectors: the elements whose $`(r,c)`$ entry equals $`\delta_{rc}`$ whenever $`\mathrm{lev}(c)\le\mathrm{lev}(r)`$ and either $`\max\{\mathrm{fl}(c),\mathrm{lev}(c)\}<\ell`$ or $`\varrho+1<\ell`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md) and $`\mathrm{lev}`$ the [level](../definitions/grh_fi_level.md) of a basis index. Let $`x\in G`$ and write $`\mathsf b_j(g)=\mathsf b_j(k,x;g)`$ for the [weighted square sum](../definitions/grh_weighted_square_sum.md). Then:

1. $`\mathsf b_j(sg)=\mathsf b_j(g)`$ for every $`s\in Q_j`$ and every $`g\in G`$;
2. $`\mathsf b_j(g)=0`$ for every $`g\in G`$ that is not [near](../definitions/grh_is_near.md) at $`j`$.

## Proof

We use downward induction along the recursion that defines $`\mathsf b_l`$. Put $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)). Write $`\theta_l`$ for the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`l`$, $`\wp_l`$ for the [floor weight](../definitions/grh_floor_weight.md), and $`\mathrm{av}_{\ge r}k`$ for the [averaged kernel](../definitions/grh_upper_pairing.md). Write $`\mathsf A_l(h)=\wp_l(h,hx)\,|(\mathrm{av}_{\ge l+1}k)(h,hx)|^2`$ for the [weighted square](../definitions/grh_weighted_square.md) at the fixed position $`x`$. Write $`H_l\le G`$ for the subgroup of elements fixing every basis vector of [floor](../definitions/grh_floor_of.md) less than $`l`$. For $`l\in\mathbb N`$ and $`g\in G`$ put

```math
\varphi^{(l)}_g(\sigma)=\mathsf A_l(\sigma g)+\mathsf b_{l+1}(\sigma g)\in[0,\infty]\qquad(\sigma\in G).
```

By the [definition of the weighted square sum](../definitions/grh_weighted_square_sum.md), $`\mathsf b_l(g)=\int^-_G\varphi^{(l)}_g\,d\theta_l`$ for $`l< n`$, and $`\mathsf b_l(g)=0`$ for $`l\ge n`$.

**Step 0 (monotonicity in $`j`$).** Let $`l\ge j`$. Then $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(l,d)`$. Conditions 1, 2, 4 and 5 of the definition do not involve the index $`j`$. Condition 3 asks that $`dsd^{-1}=s`$ for all $`s\in H_l`$. An element of $`H_l`$ fixes every basis vector of floor less than $`l`$, in particular every basis vector of floor less than $`j\le l`$. So $`H_l\subseteq H_j`$, and condition 3 for $`(l,d)`$ follows from condition 3 for $`(j,d)`$.

**Step 1 (measurability of $`\varphi^{(l)}_g`$).** Fix $`l\in\mathbb N`$ with $`l\ge j`$, and fix $`g\in G`$. Multiplication on $`G`$ is measurable: $`G`$ is a topological group carrying its Borel $`\sigma`$-algebra, as recalled in Step 0(a) of the proof of [measurability of the weighted square sum](grh_measurable_weighted_square_sum.md). In particular the right translations $`h\mapsto hg`$ and $`h\mapsto hx`$ are measurable. A map into a product of measurable spaces is measurable when each of its components is. The pieces of $`\varphi^{(l)}_g`$ are handled as follows.

- $`h\mapsto\wp_l(h,hx)`$ is measurable. It is the composite of $`h\mapsto(h,x)`$ with the map $`(u,v)\mapsto\wp_l(u,uv)`$, which is measurable by Claim A below.
- $`h\mapsto(\mathrm{av}_{\ge l+1}k)(h,hx)`$ is measurable. By Claim B below, applied with $`r=l+1`$, the map $`(g',y)\mapsto(\mathrm{av}_{\ge l+1}k)(g',y)`$ is measurable on $`G\times G`$. Compose it with the measurable map $`h\mapsto(h,hx)`$.
- The map $`z\mapsto|z|^2`$ from $`\mathbb C`$ to $`[0,\infty]`$ is continuous, hence measurable. Multiplication and addition $`[0,\infty]^2\to[0,\infty]`$ are measurable (Mathlib instances `MeasurableMul₂` and `MeasurableAdd₂` on `ℝ≥0∞`). Hence $`\mathsf A_l`$ is measurable on $`G`$.
- $`h\mapsto\mathsf b_{l+1}(h)`$ is measurable. It is the composite of $`h\mapsto(x,h)`$ with the jointly measurable map $`(x',h)\mapsto\mathsf b_{l+1}(k,x';h)`$ of [measurability of the weighted square sum](grh_measurable_weighted_square_sum.md), applied with index $`l+1`$.

Composing with $`\sigma\mapsto\sigma g`$ shows that $`\varphi^{(l)}_g`$ is measurable. For measurable integrands the lower integral is the Lebesgue integral.

It remains to prove the two claims used above. Recall the topological facts behind them. The [place structure](../definitions/grh_place_2.md) makes $`A`$ a locally compact Polish topological ring with its Borel $`\sigma`$-algebra. So the matrix ring over $`A`$ on the finite index set $`I`$ of $`\mathfrak s`$ is Polish. The invertible matrices, with the units topology, embed into the product of two copies of this matrix ring, and $`G`$ carries the subspace topology. Hence $`G`$ is a second-countable topological group, with continuous matrix entries, multiplication and inversion, and it carries its Borel $`\sigma`$-algebra. For second-countable spaces the Borel $`\sigma`$-algebra of a finite product is the product $`\sigma`$-algebra (every open set of the product is a countable union of products of basic open sets; Mathlib instance `Prod.borelSpace`). So continuous maps out of products such as $`(G\times G)\times A`$ or $`(G\times G)\times G`$ are measurable for the product $`\sigma`$-algebra, and open subsets of these products are measurable for it.

**Claim A (the floor weight is jointly measurable).** For every $`l\in\mathbb N`$ the map $`G\times G\to[0,\infty]`$, $`(u,v)\mapsto\wp_l(u,uv)`$, is measurable for the product $`\sigma`$-algebra.

*Proof of Claim A.* Write $`\mathcal B\subseteq A^I`$ for the open neighbourhood of $`0`$ and $`g_F`$ for the self-adjoint unit of the level $`F`$, $`s_F`$ for the [volume exponent](../definitions/grh_volume_exponent.md), and $`e_a^*`$ for the [index](../definitions/grh_e_star.md) of $`a`$ in the last block. By the [definition of the floor weight](../definitions/grh_floor_weight.md),

```math
\wp_l(u,uv)=\prod_{\substack{a\in\{0,\dots,\varrho-1\}\\a< l}}\mathrm{vol}_A\bigl(\mathfrak g_a(u,uv)\bigr)^{s_F},
```

with $`\mathfrak g_a`$ the [floor values](../definitions/grh_floor_values.md). Multiplication $`[0,\infty]^2\to[0,\infty]`$ is measurable, so a finite product of measurable maps into $`[0,\infty]`$ is measurable. The map $`t\mapsto t^{s_F}`$ is continuous on $`[0,\infty]`$ because $`s_F\in\mathbb N`$, hence measurable. So it suffices to fix $`a\in\{0,\dots,\varrho-1\}`$ and show that $`(u,v)\mapsto\mathrm{vol}_A(\mathfrak g_a(u,uv))`$ is measurable.

(i) *The set $`U_a=\{((u,v),c)\in(G\times G)\times A:\ c\in\mathfrak g_a(u,uv)\}`$ is open.* Let $`((u_0,v_0),c_0)\in U_a`$. By the definition of $`\mathfrak g_a`$ there is $`w_0\in A^I`$ with $`w_0(e_a^*)=c_0`$, $`u_0^{-1}w_0\in\mathcal B`$, $`g_F^{-1}\bigl(u_0^{-1}w_0-(u_0v_0)^{-1}w_0\bigr)\in\mathcal B`$, and $`w_0(e_b^*)=0`$ for all $`b< a`$. For $`c\in A`$ let $`w_c\in A^I`$ be $`w_0`$ with its $`e_a^*`$ coordinate replaced by $`c`$; so $`w_{c_0}=w_0`$. Put

```math
O=\bigl\{((u,v),c):\ u^{-1}w_c\in\mathcal B\ \text{and}\ g_F^{-1}\bigl(u^{-1}w_c-(uv)^{-1}w_c\bigr)\in\mathcal B\bigr\}.
```

The map $`c\mapsto w_c`$ is continuous. Multiplication, inversion and the matrix entries are continuous on $`G`$, matrix-vector products and the scalar multiplication by $`g_F^{-1}`$ are polynomial in the entries, and $`A`$ is a topological ring. So the two maps $`((u,v),c)\mapsto u^{-1}w_c`$ and $`((u,v),c)\mapsto g_F^{-1}(u^{-1}w_c-(uv)^{-1}w_c)`$ are continuous. Since $`\mathcal B`$ is open, $`O`$ is open. It contains $`((u_0,v_0),c_0)`$ because $`w_{c_0}=w_0`$. It lies in $`U_a`$: for $`((u,v),c)\in O`$ the vector $`w_c`$ satisfies both membership conditions, $`w_c(e_a^*)=c`$, and $`w_c(e_b^*)=w_0(e_b^*)=0`$ for $`b< a`$ because $`e_b^*\ne e_a^*`$. So $`c\in\mathfrak g_a(u,uv)`$. Hence $`U_a`$ is a neighbourhood of each of its points, so it is open.

(ii) *Measurability.* By the topological facts recalled above, the open set $`U_a`$ is measurable for the product $`\sigma`$-algebra of $`(G\times G)\times A`$. The measure $`\mathrm{vol}_A`$ is an additive Haar measure on the locally compact second-countable group $`A`$, hence finite on compact sets; as $`A`$ is $`\sigma`$-compact, $`\mathrm{vol}_A`$ is $`\sigma`$-finite. For a measurable set $`E`$ in a product $`X\times Y`$ and a $`\sigma`$-finite measure $`\nu`$ on $`Y`$, the map $`p\mapsto\nu(\{c:(p,c)\in E\})`$ is measurable on $`X`$ (Folland, *Real Analysis*, 2nd ed., Theorem 2.36; Mathlib `measurable_measure_prodMk_left`). With $`E=U_a`$ and $`\nu=\mathrm{vol}_A`$, the section at $`p=(u,v)`$ is $`\mathfrak g_a(u,uv)`$. So $`(u,v)\mapsto\mathrm{vol}_A(\mathfrak g_a(u,uv))`$ is measurable. This proves Claim A. $`\square`$

**Claim B (the averaged kernel is jointly measurable).** For every $`r\in\mathbb N`$ the map $`G\times G\to\mathbb C`$, $`(g',y)\mapsto(\mathrm{av}_{\ge r}k)(g',y)=\int_G k(\sigma g',\sigma y)\,d\theta_{\ge r}(\sigma)`$, is measurable for the product $`\sigma`$-algebra. Here $`\theta_{\ge r}`$ is the [upper measure](../definitions/grh_upper_measure.md), and the Bochner integral is $`0`$ when the integrand is not integrable.

*Proof of Claim B.* Since $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$, condition 1 says that $`k\colon G\times G\to\mathbb C`$ is jointly measurable. The map $`((g',y),\sigma)\mapsto(\sigma g',\sigma y)`$ is continuous on $`(G\times G)\times G`$, hence measurable. So $`f((g',y),\sigma)=k(\sigma g',\sigma y)`$ is measurable on $`(G\times G)\times G`$.

The measure $`\theta_{\ge r}`$ is s-finite. Indeed, every floor measure $`\theta_l`$ is s-finite: for $`l=\varrho`$ and $`l=\varrho+1`$ it is one of the measures $`\theta,\mu_H`$ of the [level](../definitions/grh_level_2.md), which are s-finite by definition; for $`l>\varrho+1`$ it is a Dirac mass; for $`l<\varrho`$ it is the convolution of the Weyl law and the Heisenberg measure, which are pushforwards of measures with densities with respect to Haar measures on second-countable locally compact groups, hence s-finite. Pushforwards, products and convolutions (pushforwards of products) of s-finite measures are s-finite, so the iterated convolution $`\theta_{\ge r}`$ of floor measures and Dirac masses is s-finite.

Now apply the standard measurability of parametric Bochner integrals: if $`\nu`$ is an s-finite measure on $`Y`$ and $`f\colon X\times Y\to\mathbb C`$ is measurable, then $`p\mapsto\int_Y f(p,\sigma)\,d\nu(\sigma)`$ (set to $`0`$ where the integrand is not integrable) is measurable on $`X`$ (Mathlib `MeasureTheory.StronglyMeasurable.integral_prod_right`; a measurable map into the second-countable space $`\mathbb C`$ is strongly measurable, which is its hypothesis). In elementary terms: write $`\nu=\sum_i\nu_i`$ with finite $`\nu_i`$; by Tonelli, $`p\mapsto\int|f(p,\cdot)|\,d\nu`$ is measurable, so the set $`X_0`$ of parameters with integrable integrand is measurable; and on $`X_0`$ the integral is the combination of the four Tonelli integrals of the positive and negative parts of the real and imaginary parts of $`f`$, each measurable in $`p`$ and finite there. With $`X=G\times G`$, $`Y=G`$ and $`\nu=\theta_{\ge r}`$, this gives Claim B. $`\square`$

**Step 2 (induction claim and base case).** For $`l\in\mathbb N`$ let $`P(l)`$ be the conjunction of

- (i) $`\mathsf b_l(sg)=\mathsf b_l(g)`$ for all $`s\in Q_l`$ and $`g\in G`$, and
- (ii) $`\mathsf b_l(g)=0`$ for every $`g\in G`$ that is not near at $`l`$.

We prove $`P(l)`$ for every $`l\ge j`$ by induction on $`N=n-l`$ (truncated subtraction). The case $`l=j`$ is the statement. If $`N=0`$, then $`l\ge n`$, so $`\mathsf b_l\equiv0`$ and both (i) and (ii) hold trivially. Now let $`N\ge1`$, so $`j\le l< n`$, and assume $`P(l+1)`$, which is available because $`n-(l+1)=N-1`$ and $`l+1\ge j`$. By Step 0, $`k`$ is a pairing kernel for $`(l,d)`$. So [invariance and near support of the weighted square](grh_weighted_square_invariant_support.md), applied with index $`l`$ in place of $`j`$, gives:

- (a) $`\mathsf A_l(uh)=\mathsf A_l(h)`$ for all $`u\in Q_{l+1}`$ and $`h\in G`$;
- (b) $`\mathsf A_l(h)=0`$ whenever $`h`$ is not near at $`l+1`$.

**Step 3 (invariance, part (i) at $`l`$).** Fix $`g\in G`$. For $`u\in Q_{l+1}`$ and $`\sigma\in G`$, (a) and $`P(l+1)`$(i), both applied to $`h=\sigma g`$, give

```math
\varphi^{(l)}_g(u\sigma)=\mathsf A_l(u(\sigma g))+\mathsf b_{l+1}(u(\sigma g))=\mathsf A_l(\sigma g)+\mathsf b_{l+1}(\sigma g)=\varphi^{(l)}_g(\sigma).
```

So $`\varphi^{(l)}_g`$ is left invariant under $`Q_{l+1}=Q_{l+1}\cap G`$, and it is measurable by Step 1. Now let $`s\in Q_l`$. Apply [right translation invariance of floor integrals](grh_lintegral_floor_measure_mul_right.md) at floor $`l`$ with the subgroup $`S=G`$, which contains $`H_l`$, the function $`\varphi^{(l)}_g`$ and the element $`s\in Q_l\cap G`$. Since $`\sigma(sg)=(\sigma s)g`$,

```math
\mathsf b_l(sg)=\int_G\varphi^{(l)}_{sg}(\sigma)\,d\theta_l(\sigma)=\int_G\varphi^{(l)}_g(\sigma s)\,d\theta_l(\sigma)=\int_G\varphi^{(l)}_g(\sigma)\,d\theta_l(\sigma)=\mathsf b_l(g).
```

This is (i) at $`l`$.

**Step 4 (support, part (ii) at $`l`$).** Let $`g\in G`$ with $`\mathsf b_l(g)\ne0`$. We show that $`g`$ is near at $`l`$, which is the contrapositive of (ii). By [the floor measure being carried](grh_ae_floor_measure_mem.md) by $`H_l`$, $`\theta_l`$-almost every $`\sigma`$ lies in $`H_l`$. The lower integral $`\int^-\varphi^{(l)}_g\,d\theta_l=\mathsf b_l(g)`$ is nonzero. So [the existence of a nonzero point in an almost-everywhere set](grh_exists_ne_zero_of_ae.md), with $`\mu=\theta_l`$, $`p(\sigma)\colon\sigma\in H_l`$ and $`f=\varphi^{(l)}_g`$, gives $`\sigma\in H_l`$ with $`\mathsf A_l(\sigma g)+\mathsf b_{l+1}(\sigma g)\ne0`$. Hence one of the two summands is nonzero.

- If $`\mathsf A_l(\sigma g)\ne0`$, then $`\sigma g`$ is near at $`l+1`$ by (b).
- If $`\mathsf b_{l+1}(\sigma g)\ne0`$, then $`\sigma g`$ is near at $`l+1`$ by $`P(l+1)`$(ii).

In both cases $`\sigma g`$ is near at $`l+1`$ and $`\sigma\in H_l`$ with $`l\le l+1`$. By [descent of nearness along the floor group](grh_of_floor_group_mul.md), applied with $`i=l+1`$, floor index $`l`$ and $`x=\sigma`$, the element $`g`$ is near at $`l`$. This is (ii) at $`l`$.

This completes the induction. Taking $`l=j`$ gives both assertions of the statement. $`\blacksquare`$

## Formalization

```lean
lemma weightedSquareSum_invariant_support x : (unitriGroup j).FixesLeft
  (F.weightedSquareSum k x j) ∧ ∀ g, ¬F.IsNear j g → F.weightedSquareSum k x j g = 0 :=
```
