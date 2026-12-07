---
type: lemma
title: "Support and sliced Plancherel bound for the floor amplitude of a pairing kernel"
status: draft
source:
  kind: note
depends_on: [grh_ae_floor_measure_mem, grh_is_near_mul_iff, grh_conj_mem_unipotent_below, grh_unipotent_below_le_unitri_group, grh_orbit_point_mem_vecs_of_size, grh_has_fibre_bound_floor_quadric, grh_exists_factor_orbit_point, grh_upper_pairing_invariant, grh_measure_preserving_mul_vec_orbit_point, grh_gram_floor_basis, grh_mem_vecs_of_size_of_floor_basis_mul_vec, grh_measurable_set_vecs_of_size, grh_set_l_integral_le_of_has_fibre_bound, grh_upper_measure_eq_succ_mconv]
uses_definitions: [grh_place_2, grh_shape_n, grh_split_gram, grh_bessel_index, grh_level_2, grh_gauge, grh_has_mat_size, grh_is_pairing_kernel, grh_upper_pairing, grh_upper_measure, grh_floor_measure, grh_orbit_point, grh_vecs_of_size, grh_has_fibre_bound, grh_floor_basis, grh_floor_pairs, grh_quadric_measure, grh_is_near]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.amplitude_support_and_plancherel"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "141-188"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$ with modulus $`\mathrm{mod}_A`$, additive character $`\psi`$ and constant $`c`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)). Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, write $`G=U(J_T)`$ for its unitary group and $`I`$ for the [Bessel index set](../definitions/grh_bessel_index.md). Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$, with constant $`\Lambda`$ and size sets $`B_i`$ ($`i\in\mathbb N`$). Write $`\theta_b`$ for the [floor measures](../definitions/grh_floor_measure.md) of $`F`$, $`H_b`$ for the subgroup of $`G`$ fixing every basis vector of floor less than $`b`$, and $`\mathcal N_{< b}`$ for the block-unipotent subgroup below floor $`b`$, as in the definition of a [pairing kernel](../definitions/grh_is_pairing_kernel.md).

Let $`b\in\{0,\ldots,\varrho\}`$, $`j\in\mathbb N`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a pairing kernel for $`(b,d)`$. Let $`t,q,x,y\in G`$ with $`t\in H_b`$, $`t^{-1}q\in\mathcal N_{< b}`$, and such that the matrix $`qx`$ [has size](../definitions/grh_has_mat_size.md) $`j`$. Put

```math
f(\sigma)=(\mathrm{av}_{\ge b+1}k)(\sigma x,\sigma y)\qquad(\sigma\in G),
```

with $`\mathrm{av}_{\ge b+1}`$ the [average over the upper floors](../definitions/grh_upper_pairing.md), and write $`\sigma^{-1}f_b\in A^I`$ for the [moved frame vector](../definitions/grh_orbit_point.md). Then:

1. for $`\theta_b`$-almost every $`\sigma\in G`$, if $`f(\sigma)\ne0`$ then $`t\sigma^{-1}f_b`$ lies in the set $`B_{j+6}^I`$ of [vectors of size](../definitions/grh_vecs_of_size.md) $`j+6`$;
2. for every $`\xi\in A^\times`$, every $`y'\in A^I`$, every measure $`\nu`$ on $`A^I`$, every $`i\in\mathbb N`$ and every $`M\in[0,\infty]`$, if $`\nu`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`M`$ at floor $`b`$ and size $`i`$ for $`\Gamma`$, then

```math
\int_{B_i^I}\left|\int_G\psi\Bigl(\xi\sum_{a\in I}\overline{(v+y')_a}\,\bigl(J_T\,t\sigma^{-1}f_b\bigr)_a\Bigr)f(\sigma)\,d\theta_b(\sigma)\right|^2d\nu(v)\le M\Bigl(\Lambda^{99n(j+12)}\Bigl(\bigl(\tfrac{c}{\mathrm{mod}_A(\xi)}\bigr)^{|\iota|}\int_G|f(\sigma)|^2\,d\theta_b(\sigma)\Bigr)\Bigr).
```

The inner integral is a Bochner integral, with value zero when its integrand is not integrable; the outer integrals are nonnegative lower integrals, and the inequality is in $`[0,\infty]`$.

## Proof

Throughout, $`\langle a,a'\rangle=\sum_i\overline{a_i}\,a'_i`$ for vectors over $`A`$ indexed by the same finite set, and $`J=J_T`$. The place structure gives $`|\psi|=1`$ and $`\psi(a+a')=\psi(a)\psi(a')`$. All measures below are s-finite: $`\theta_b`$ by construction, Haar measures on $`A^n`$, and the measure $`\zeta`$ of a fibre bound by definition. So Tonelli's theorem holds for measurable functions with values in $`[0,\infty]`$, and Fubini's theorem holds for integrable functions. The same holds for every upper measure $`\theta_{\ge l}`$: it is an iterated convolution of floor measures, that is, a pushforward of a finite product of s-finite measures under multiplication, hence s-finite. The group $`G`$ carries the measurable structure of its matrix coordinates; since $`A`$ is Polish, products of Borel structures on $`G`$ are Borel, and multiplication on $`G`$, being polynomial in the entries, is measurable.

We first prove three auxiliary claims.

**Claim A (measurability of the averaged kernel).** For every $`l\in\mathbb N`$ the map $`(g,y)\mapsto(\mathrm{av}_{\ge l}k)(g,y)=\int_Gk(\tau g,\tau y)\,d\theta_{\ge l}(\tau)`$ is strongly measurable, hence measurable, on $`G\times G`$.

*Proof.* By condition 1 of a [pairing kernel](../definitions/grh_is_pairing_kernel.md), $`k`$ is jointly measurable, and $`(\tau,(g,y))\mapsto(\tau g,\tau y)`$ is measurable. So $`(\tau,(g,y))\mapsto k(\tau g,\tau y)`$ is a measurable, hence strongly measurable, complex function on $`G\times(G\times G)`$. Since $`\theta_{\ge l}`$ is s-finite, its Bochner integral in $`\tau`$ is a strongly measurable function of the parameter $`(g,y)`$ (measurability of parametric integrals, Mathlib `StronglyMeasurable.integral_prod_right`). The convention that a non-integrable integrand has integral $`0`$ is the one used in both places. $`\square`$

**Claim B (integrability over one floor).** For all $`g,y\in G`$, the function $`\sigma\mapsto(\mathrm{av}_{\ge b+1}k)(\sigma g,\sigma y)`$ is $`\theta_b`$-integrable.

*Proof.* By condition 4 of a pairing kernel (with $`\ell=b`$), $`\int_G\|k(\tau g,\tau y)\|\,d\theta_{\ge b}(\tau)<\infty`$. With condition 1, $`\tau\mapsto k(\tau g,\tau y)`$ is $`\theta_{\ge b}`$-integrable. By [the successor convolution identity](grh_upper_measure_eq_succ_mconv.md), $`\theta_{\ge b}=\theta_{\ge b+1}*\theta_b`$, the pushforward of $`\theta_{\ge b+1}\otimes\theta_b`$ under $`(\tau,\sigma)\mapsto\tau\sigma`$. Integrability against a pushforward by a measurable map is integrability of the composite, so $`(\tau,\sigma)\mapsto k(\tau\sigma g,\tau\sigma y)`$ is $`\theta_{\ge b+1}\otimes\theta_b`$-integrable. Both factors are s-finite, so by Fubini the function $`\sigma\mapsto\int_Gk(\tau(\sigma g),\tau(\sigma y))\,d\theta_{\ge b+1}(\tau)=(\mathrm{av}_{\ge b+1}k)(\sigma g,\sigma y)`$ is $`\theta_b`$-integrable. $`\square`$

**Claim C (Plancherel inequality on $`A^\iota`$).** Let $`W=A^\iota`$ with the product of the volume measures, $`\eta\in A^\times`$, and let $`\phi\colon W\to\mathbb C`$ be measurable and integrable. For $`\lambda\in A`$ put $`\widehat\phi_\lambda(v)=\int_W\psi(\lambda\langle v,w\rangle)\phi(w)\,dw`$. Then

```math
\int_W|\widehat\phi_\eta(v)|^2\,dv\le\Bigl(\frac{c}{\mathrm{mod}_A(\eta)}\Bigr)^{|\iota|}\int_W|\phi(w)|^2\,dw .
```

*Proof.* (i) *Kernel.* By the [place structure](../definitions/grh_place_2.md) there is a continuous integrable $`E\colon A\to\mathbb R`$ with $`E\ge0`$, $`E(0)=1`$ and $`\int_A|\widehat E(z)|\,dz\le c`$, where $`\widehat E(z)=\int_AE(s)\psi(\bar sz)\,ds`$. For a unit $`u`$, $`\mathrm{mod}_A(u)\mathrm{mod}_A(u^{-1})=\mathrm{mod}_A(1)=1`$, so $`\mathrm{mod}_A(u)\in(0,\infty)`$; also $`\mathrm{mod}_A(\bar u)=\mathrm{mod}_A(u)`$.

(ii) *Reduction to a damped integral.* Every nonempty open subset of $`A`$ has positive Haar measure, while the nonunits form a null set; so every neighbourhood of $`0`$ contains a unit. As $`A`$ is metrizable, there are units $`u_n\to0`$, and then $`\bar u_n\to0`$. For each $`v\in W`$, continuity of $`E`$ and $`E(0)=1`$ give $`\prod_aE(\bar u_nv_a)\to1`$. The function $`\widehat\phi_\eta`$ is continuous by dominated convergence ($`\psi`$ is continuous, $`|\psi|=1`$, $`\phi`$ integrable), hence measurable. By Fatou's lemma,

```math
\int_W|\widehat\phi_\eta|^2\le\liminf_n I(u_n),\qquad I(u):=\int_W|\widehat\phi_\eta(v)|^2\prod_{a\in\iota}E(\bar uv_a)\,dv .
```

So it suffices to show $`I(u)\le(c/\mathrm{mod}_A(\eta))^{|\iota|}\int_W|\phi|^2`$ for every unit $`u`$.

(iii) *Rescaling.* Fix a unit $`u`$ and let $`M`$ be the scalar matrix $`\overline{u^{-1}}\cdot1`$ on $`W`$. Its determinant $`\overline{u^{-1}}^{\,|\iota|}`$ is a unit with modulus $`\mathrm{mod}_A(u)^{-|\iota|}`$, so the place axiom gives $`M_*\mathrm{vol}_W=\mathrm{mod}_A(u)^{|\iota|}\mathrm{vol}_W`$, that is, $`\int_WH(v)\,dv=\mathrm{mod}_A(u)^{-|\iota|}\int_WH(Mv')\,dv'`$ for measurable $`H\ge0`$. For $`v=Mv'`$ we have $`\bar uv_a=v'_a`$ and $`\eta\langle v,w\rangle=\lambda\langle v',w\rangle`$ with $`\lambda=\eta u^{-1}`$. Hence

```math
I(u)=\mathrm{mod}_A(u)^{-|\iota|}\int_W|\widehat\phi_\lambda(v')|^2\prod_aE(v'_a)\,dv' .
```

(iv) *Expansion.* Since $`|\psi|=1`$ and $`\psi`$ is additive, $`\overline{\psi(a)}=\psi(-a)`$. Writing $`|\widehat\phi_\lambda|^2=\overline{\widehat\phi_\lambda}\,\widehat\phi_\lambda`$ as an integral over $`W\times W`$ (Fubini; the integrand has modulus $`|\phi(w_1)||\phi(w_2)|`$), we get $`|\widehat\phi_\lambda(v')|^2\prod_aE(v'_a)=\int_{W\times W}\Gamma(v',w_1,w_2)\,d(w_1,w_2)`$, where

```math
\Gamma(v',w_1,w_2)=\prod_aE(v'_a)\,\psi\bigl(\lambda\langle v',w_2-w_1\rangle\bigr)\,\overline{\phi(w_1)}\,\phi(w_2).
```

$`\Gamma`$ is measurable with $`|\Gamma|=\prod_aE(v'_a)|\phi(w_1)||\phi(w_2)|`$, which is integrable on $`W\times(W\times W)`$. Also $`|\widehat\phi_\lambda|^2\prod_aE(v'_a)\le(\int|\phi|)^2\prod_aE(v'_a)`$ is integrable, so its lower integral is the real integral. By Fubini, exchanging the order and bounding the modulus,

```math
\int_W|\widehat\phi_\lambda(v')|^2\prod_aE(v'_a)\,dv'\le\int_{W\times W}\Bigl|\int_W\Gamma(v',w_1,w_2)\,dv'\Bigr|\,d(w_1,w_2).
```

(v) *Inner integral.* As $`\psi(\lambda\langle v',z\rangle)=\prod_a\psi(\overline{v'_a}\,\lambda z_a)`$ and $`\mathrm{vol}_W`$ is a product measure, $`\int_W\Gamma(v',w_1,w_2)\,dv'=\overline{\phi(w_1)}\phi(w_2)\prod_a\widehat E(\lambda(w_2-w_1)_a)`$.

(vi) *Bound.* Substitute $`w_2=w_1+z`$; the map $`(w_1,z)\mapsto(w_1,w_1+z)`$ preserves $`\mathrm{vol}_W\otimes\mathrm{vol}_W`$ by translation invariance. By Tonelli, the right side of (iv) is

```math
\int_W\prod_a|\widehat E(\lambda z_a)|\Bigl(\int_W|\phi(w_1)||\phi(w_1+z)|\,dw_1\Bigr)dz\le\Bigl(\int_W|\phi|^2\Bigr)\Bigl(\int_A|\widehat E(\lambda s)|\,ds\Bigr)^{|\iota|},
```

using Cauchy–Schwarz and translation invariance for the inner integral and Tonelli for the product. The $`1\times1`$ case of the place axiom gives $`\int_A|\widehat E(\lambda s)|\,ds=\mathrm{mod}_A(\lambda)^{-1}\int_A|\widehat E|\le c\,\mathrm{mod}_A(u)/\mathrm{mod}_A(\eta)`$, as $`\mathrm{mod}_A(\lambda)=\mathrm{mod}_A(\eta)/\mathrm{mod}_A(u)`$ with both factors in $`(0,\infty)`$.

(vii) Combining (iii), (iv) and (vi), and using $`\mathrm{mod}_A(u)^{-|\iota|}\mathrm{mod}_A(u)^{|\iota|}=1`$, we get $`I(u)\le(c/\mathrm{mod}_A(\eta))^{|\iota|}\int_W|\phi|^2`$ in $`[0,\infty]`$. $`\square`$

**Step 1 (part 1: support).** By [almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md), $`\theta_b`$-almost every $`\sigma`$ lies in $`H_b`$. Fix such a $`\sigma`$ with $`f(\sigma)\ne0`$, that is, $`(\mathrm{av}_{\ge b+1}k)(\sigma x,\sigma y)\ne0`$. By condition 5 of a [pairing kernel](../definitions/grh_is_pairing_kernel.md) (with $`\ell=b+1`$), $`\sigma x`$ is [near](../definitions/grh_is_near.md) at $`b+1`$. Put $`n_0=\sigma(t^{-1}q)\sigma^{-1}`$. Since $`\sigma\in H_b`$ and $`t^{-1}q\in\mathcal N_{< b}`$, [conjugation by the floor stabilizer](grh_conj_mem_unipotent_below.md) gives $`n_0\in\mathcal N_{< b}`$, and $`\mathcal N_{< b}\subseteq Q_{b+1}`$ by [the inclusion lemma](grh_unipotent_below_le_unitri_group.md). Hence [left multiplication](grh_is_near_mul_iff.md) by $`Q_{b+1}`$ preserves nearness, so $`(\sigma t^{-1})(qx)=n_0\,\sigma x`$ is near at $`b+1`$. Now $`\sigma t^{-1}\in H_b`$ because $`H_b`$ is a subgroup, and every entry of $`qx`$ lies in $`B_j`$. So [the size bound for orbit points](grh_orbit_point_mem_vecs_of_size.md), applied to $`\sigma t^{-1}`$ and $`g=qx`$, gives

```math
(\sigma t^{-1})^{-1}f_b=t\sigma^{-1}f_b\in B^I_{j+6}.
```

(That lemma numbers the frame from $`1`$, so its $`f_{b+1}`$ is our $`f_b`$, the frame vector of index $`b`$.) This proves part 1.

**Step 2 (notation and the quadric chart).** Let $`\mathcal Q=\mathcal Q_{b,m}`$ be the [pair index set](../definitions/grh_floor_pairs.md), let $`D=\{0,1\}\sqcup(\mathcal Q\sqcup(\iota\sqcup\mathcal Q))`$, and let $`B=B_{F,b}`$ be the [floor-basis matrix](../definitions/grh_floor_basis.md), so that $`u\mapsto Bu`$ maps $`A^D`$ to $`A^I`$. For $`u\in A^D`$, write $`u_0,u_1`$ for its head coordinates, $`u'\in A^{\mathcal Q}`$ for its first $`\mathcal Q`$-block, $`u''\in A^\iota`$ for its $`\iota`$-block and $`u'''\in A^{\mathcal Q}`$ for its second $`\mathcal Q`$-block. Put $`X=A\times A^{\mathcal Q}`$ and $`W=A^\iota`$, with their volume measures, and set $`\pi(u)=(u_1,u')\in X`$. By [the Gram matrix of the floor basis](grh_gram_floor_basis.md), for all $`u,\tilde u\in A^D`$,

```math
\langle B\tilde u,JBu\rangle=\tilde u^*(B^*JB)u=\overline{\tilde u_0}u_1+\overline{\tilde u_1}u_0+\langle\tilde u',u'''\rangle+\langle\tilde u'',u''\rangle+\langle\tilde u''',u'\rangle. \qquad\text{(G)}
```

Let $`\mathsf q_b`$ be the floor quadric measure of $`F`$ at $`b`$. By [the fibre bound for the floor quadric](grh_has_fibre_bound_floor_quadric.md), applied at size $`j+6`$, there are a measurable space $`Z`$, an s-finite measure $`\zeta`$ on $`Z`$, a measure $`\rho`$ on $`A^D`$, a map $`K\colon(X\times W)\times Z\to A^D`$ and a measurable $`\mu\colon X\to[0,\infty]`$ with the following properties.

- (K1) $`K`$ is measurable and pushes $`\mathbb P:=(\mathrm{vol}_X\otimes\mathrm{vol}_W)\otimes\zeta`$ forward to $`\rho`$, and $`B_*\rho=\mathsf q_b`$. Hence $`(B\circ K)_*\mathbb P=\mathsf q_b`$.
- (K2) For all $`((x,w),z)`$ with $`x=(x_1,x')`$, the point $`u=K((x,w),z)`$ satisfies $`u_1=x_1`$, $`u'=x'`$ and $`u''=w`$.
- (K3) For all $`x\in X`$ and $`w\in W`$, the set $`S_{x,w}=\{z:K((x,w),z)\in B^D_{j+10}\}`$ has $`\zeta(S_{x,w})\le\mu(x)`$.
- (K4) $`\int_X\mu\,d\mathrm{vol}_X\le\Lambda^{99n(j+12)}`$.

The sets $`S_{x,w}`$ are measurable, because [size sets are measurable](grh_measurable_set_vecs_of_size.md) and $`K`$ is measurable.

**Step 3 (factorization through the orbit point).** The function $`f`$ is measurable: $`\mathrm{av}_{\ge b+1}k`$ is jointly measurable by Claim A, and $`\sigma\mapsto(\sigma x,\sigma y)`$ is measurable. Let $`s\in Q_{b+1}\cap H_b`$ and $`\sigma\in G`$. Since $`k`$ is a pairing kernel for $`(b,d)`$ and $`b\le b+1`$, [the invariance of averaged pairing kernels](grh_upper_pairing_invariant.md) gives

```math
f(s\sigma)=(\mathrm{av}_{\ge b+1}k)(s\sigma x,s\sigma y)=(\mathrm{av}_{\ge b+1}k)(\sigma x,\sigma y)=f(\sigma).
```

$`\mathbb C`$ is a nonempty standard Borel space. So [the factorization through the orbit point](grh_exists_factor_orbit_point.md) gives a measurable $`\mathcal A\colon A^I\to\mathbb C`$ with $`f(\sigma)=\mathcal A(\sigma^{-1}f_b)`$ for every $`\sigma\in H_b`$.

**Step 4 (equality of laws).** Define the measurable map $`r\colon A^I\to A^I\times\mathbb C`$ by

```math
r(v)=\bigl(v,\ \mathbf 1_{B^I_{j+6}}(v)\,\mathcal A(t^{-1}v)\bigr),
```

and put $`\Pi(\sigma)=(t\sigma^{-1}f_b,f(\sigma))`$ for $`\sigma\in G`$. We claim that $`\Pi=r(t\sigma^{-1}f_b)`$ for $`\theta_b`$-a.e. $`\sigma`$. By Step 1, a.e. $`\sigma`$ lies in $`H_b`$ and satisfies the implication of part 1. For such $`\sigma`$ there are two cases. If $`t\sigma^{-1}f_b\in B^I_{j+6}`$, the second component of $`r(t\sigma^{-1}f_b)`$ is $`\mathcal A(t^{-1}t\sigma^{-1}f_b)=\mathcal A(\sigma^{-1}f_b)=f(\sigma)`$ by Step 3. Otherwise it is $`0`$, and $`f(\sigma)=0`$ by part 1. By [measure preservation of the translated orbit map](grh_measure_preserving_mul_vec_orbit_point.md) (applicable since $`t\in H_b`$), $`\sigma\mapsto t\sigma^{-1}f_b`$ is measurable and pushes $`\theta_b`$ to $`\mathsf q_b`$, and $`\mathsf q_b=(B\circ K)_*\mathbb P`$ by (K1). Therefore

```math
\Pi_*\theta_b=r_*\mathsf q_b=(r\circ B\circ K)_*\mathbb P. \qquad\text{(L)}
```

Hence, for every measurable $`\Phi\colon A^I\times\mathbb C\to\mathbb C`$, the function $`\Phi\circ\Pi`$ is $`\theta_b`$-integrable if and only if $`\Phi\circ r\circ B\circ K`$ is $`\mathbb P`$-integrable, and then the integrals agree. Likewise lower integrals of measurable $`\Phi\ge0`$ agree. Write $`s(u)`$ for the second component of $`r(Bu)`$, for $`u\in A^D`$. If $`s(u)\ne0`$, then $`Bu\in B^I_{j+6}`$, so $`u\in B^D_{j+10}`$ by [the size bound for floor-basis coordinates](grh_mem_vecs_of_size_of_floor_basis_mul_vec.md). Applying (L) to $`\Phi(a,c)=|c|^2`$ and then Tonelli gives

```math
\int_G|f|^2\,d\theta_b=\int_X\beta(x)\,dx,\qquad \beta(x):=\int_W\!\int_Z|s(K((x,w),z))|^2\,d\zeta(z)\,dw. \qquad\text{(E)}
```

**Step 5 (the amplitude in chart coordinates).** For $`u_0\in A^D`$, define the measurable function $`g_{u_0}(a,c)=\psi\bigl(\xi\langle Bu_0+y',Ja\rangle\bigr)\,c`$ on $`A^I\times\mathbb C`$, and put $`h_{u_0}=g_{u_0}\circ r\circ B\circ K`$ on $`(X\times W)\times Z`$. Then $`g_{u_0}(\Pi(\sigma))=\psi(\xi\langle Bu_0+y',Jt\sigma^{-1}f_b\rangle)f(\sigma)`$ is exactly the inner integrand of part 2 at $`v=Bu_0`$. Its modulus is $`|f(\sigma)|`$. By Claim B (with $`g=x`$), $`f`$ is $`\theta_b`$-integrable, and $`g_{u_0}\circ\Pi`$ is measurable. So $`g_{u_0}\circ\Pi`$ is integrable, and by (L) $`h_{u_0}`$ is $`\mathbb P`$-integrable with

```math
\int_G\psi(\xi\langle Bu_0+y',Jt\sigma^{-1}f_b\rangle)f(\sigma)\,d\theta_b(\sigma)=\int h_{u_0}\,d\mathbb P. \qquad\text{(I)}
```

Moreover $`|h_{u_0}((x,w),z)|=|s(K((x,w),z))|`$.

**Step 6 (phase identity).** For $`u_0\in A^D`$, let $`u_0^\flat\in A^D`$ have head $`(0,(u_0)_1)`$, first $`\mathcal Q`$-block $`u_0'`$, and zero $`\iota`$-block and second $`\mathcal Q`$-block. For $`x=(x_1,x')\in X`$, let $`x^\sharp\in A^D`$ have head $`(x_1,0)`$, zero first $`\mathcal Q`$-block and $`\iota`$-block, and second $`\mathcal Q`$-block $`x'`$. We claim that for all $`((x,w),z)`$

```math
h_{u_0}((x,w),z)=\psi(\xi\langle u_0,x^\sharp\rangle)\,\psi(\xi\langle u_0'',w\rangle)\,h_{u_0^\flat}((x,w),z). \qquad\text{(P)}
```

Put $`u=K((x,w),z)`$. Both sides contain the same factor $`s(u)`$. The phases are $`\psi(\xi(\langle Bu_0,JBu\rangle+\langle y',JBu\rangle))`$ and $`\psi(\xi(\langle Bu_0^\flat,JBu\rangle+\langle y',JBu\rangle))`$. By (G) and (K2) ($`u_1=x_1`$, $`u'=x'`$, $`u''=w`$),

```math
\langle Bu_0,JBu\rangle-\langle Bu_0^\flat,JBu\rangle=\overline{(u_0)_0}\,x_1+\langle u_0'',w\rangle+\langle u_0''',x'\rangle=\langle u_0,x^\sharp\rangle+\langle u_0'',w\rangle,
```

and the additivity of $`\psi`$ gives (P).

**Step 7 (applying the fibre bound of $`\nu`$).** Fix $`\xi,y',\nu,i,M`$ as in part 2, and set $`C=(c/\mathrm{mod}_A(\xi))^{|\iota|}`$ and

```math
\Phi(v)=\Bigl|\int_G\psi(\xi\langle v+y',Jt\sigma^{-1}f_b\rangle)f(\sigma)\,d\theta_b(\sigma)\Bigr|^2\qquad(v\in A^I).
```

For $`p=(p_1,p')\in X`$ let $`p^\flat\in A^D`$ have head $`(0,p_1)`$, first $`\mathcal Q`$-block $`p'`$ and zeros elsewhere (so $`u_0^\flat=\pi(u_0)^\flat`$). For $`x\in X`$ and $`w'\in W`$ define

```math
\varphi_{p,x}(w)=\int_Zh_{p^\flat}((x,w),z)\,d\zeta(z),\qquad N_p(x,w')=\Bigl|\int_W\psi(\xi\langle w',w\rangle)\,\varphi_{p,x}(w)\,dw\Bigr|,\qquad G_p(w')=\Bigl(\int_XN_p(x,w')\,dx\Bigr)^2.
```

The integrand $`(x,w',w,z)\mapsto\psi(\xi\langle w',w\rangle)h_{p^\flat}((x,w),z)`$ is measurable. By the measurability of parametric integrals against s-finite measures (Mathlib `StronglyMeasurable.integral_prod_right`), $`\varphi_{p,x}(w)`$ is measurable in $`(x,w)`$ and $`N_p`$ is measurable in $`(x,w')`$. By Tonelli, $`G_p`$ is measurable. Below we show:

- (a) $`\int_WG_p(w')\,dw'\le\Lambda^{99n(j+12)}\bigl(C\int_G|f|^2\,d\theta_b\bigr)`$ for every $`p\in X`$;
- (b) $`\Phi(Bu_0)\le G_{\pi(u_0)}(u_0'')`$ for every $`u_0\in A^D`$.

Given (a) and (b), [the set-integral bound from a fibre bound](grh_set_l_integral_le_of_has_fibre_bound.md), applied to $`\nu`$ (which has fibre bound $`M`$ at floor $`b`$ and size $`i`$), to $`\Phi`$, to the family $`(G_p)_{p\in X}`$ and to $`K_0=\Lambda^{99n(j+12)}(C\int|f|^2d\theta_b)`$, gives $`\int_{B_i^I}\Phi\,d\nu\le MK_0`$. This is part 2.

**Step 8 (proof of (b)).** Let $`u_0\in A^D`$ and $`p=\pi(u_0)`$. By (I), and by Fubini applied twice to the $`\mathbb P`$-integrable $`h_{u_0}`$ (first over $`(X\times W)\times Z`$, then over $`X\times W`$),

```math
\int_G\psi(\xi\langle Bu_0+y',Jt\sigma^{-1}f_b\rangle)f\,d\theta_b=\int_X\Bigl(\int_W\!\int_Zh_{u_0}((x,w),z)\,d\zeta\,dw\Bigr)dx.
```

Pull the constant $`\psi(\xi\langle u_0,x^\sharp\rangle)`$ out of the Bochner integrals; this is valid unconditionally. Then (P) gives, for every $`x`$,

```math
\int_W\!\int_Zh_{u_0}\,d\zeta\,dw=\psi(\xi\langle u_0,x^\sharp\rangle)\int_W\psi(\xi\langle u_0'',w\rangle)\varphi_{p,x}(w)\,dw .
```

Since $`|\psi|=1`$, this has modulus $`N_p(x,u_0'')`$. With $`|\int_X\cdot|\le\int_X|\cdot|`$ we get $`\Phi(Bu_0)\le(\int_XN_p(x,u_0'')\,dx)^2=G_p(u_0'')`$.

**Step 9 (proof of (a)).** Fix $`p\in X`$ and put $`a(x)=\int_WN_p(x,w')^2\,dw'`$.

*Minkowski.* By Tonelli, $`G_p(w')=\int_X\int_XN_p(x,w')N_p(\tilde x,w')\,dx\,d\tilde x`$. Integrating over $`w'`$, exchanging the order by Tonelli, and applying Cauchy–Schwarz in $`w'`$ gives

```math
\int_WG_p\le\int_X\!\int_Xa(x)^{1/2}a(\tilde x)^{1/2}\,dx\,d\tilde x=\Bigl(\int_Xa^{1/2}\Bigr)^2.
```

*Plancherel for a.e. $`x`$.* Since $`h_{p^\flat}`$ is $`\mathbb P`$-integrable, Fubini shows that $`(x,w)\mapsto\varphi_{p,x}(w)`$ is integrable on $`X\times W`$. Hence, for a.e. $`x\in X`$, $`\varphi_{p,x}`$ is integrable on $`W=A^\iota`$, and it is measurable. For such $`x`$, Claim C with $`\eta=\xi`$ and $`\phi=\varphi_{p,x}`$ gives $`a(x)\le C\int_W|\varphi_{p,x}(w)|^2\,dw`$. By Step 5, $`|h_{p^\flat}((x,w),z)|=|s(K((x,w),z))|`$, and this vanishes for $`z\notin S_{x,w}`$ (Step 4). So Cauchy–Schwarz on $`Z`$ and (K3) give

```math
|\varphi_{p,x}(w)|^2\le\Bigl(\int_{S_{x,w}}|s(K((x,w),z))|\,d\zeta\Bigr)^2\le\zeta(S_{x,w})\int_Z|s(K((x,w),z))|^2\,d\zeta\le\mu(x)\int_Z|s(K((x,w),z))|^2\,d\zeta .
```

Integrating over $`w`$ gives $`a(x)\le C\mu(x)\beta(x)`$ for a.e. $`x`$, with $`\beta`$ as in (E).

*Conclusion.* By the two previous bounds, Cauchy–Schwarz in $`x`$, (K4) and (E),

```math
\int_WG_p\le\Bigl(\int_X(C\mu\beta)^{1/2}\Bigr)^2=C\Bigl(\int_X\mu^{1/2}\beta^{1/2}\Bigr)^2\le C\int_X\mu\int_X\beta\le\Lambda^{99n(j+12)}\Bigl(C\int_G|f|^2\,d\theta_b\Bigr).
```

This proves (a), which completes Step 7 and the proof. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/WeightPlancherel.lean#L141-L188)

```lean
lemma Gauge.amplitude_support_and_plancherel (ht : t ∈ GT b) (h : Γ.HasMatSize j (q * x).1.1) (hk :
  F.IsPairingKernel b k d) y (hq : t⁻¹ * q ∈ unipotentBelow b
  := by simp) : let f σ := F.upperPairing (b + 1) k (σ * x) (σ * y); (∀ᵐ σ ∂F.floorMeasure b,
    f σ ≠ 0 → t.1.1 *ᵥ orbitPoint b σ ∈ Γ.vecsOfSize (j + 6)) ∧ ∀ (ξ : Aˣ) y {q i M},
    Γ.HasFibreBound b q i M → ∫⁻ v in Γ.vecsOfSize i, ‖∫ σ, ψ (ξ * star (v + y) ⬝ᵥ T.splitGram *ᵥ
    t *ᵥ orbitPoint b σ) * f σ ∂F.floorMeasure b‖ₑ ^ 2 ∂q ≤ M * (Γ.Λ ^ (99 * 𝔰.n * (j + 12)) *
    ((P.c / P.md ξ) ^ card ι * ∫⁻ σ, ‖f σ‖ₑ ^ 2 ∂F.floorMeasure b)) := by
```
