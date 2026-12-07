---
type: lemma
title: "Plancherel bound on a Heisenberg floor for a twisted pairing kernel"
status: draft
source:
  kind: note
depends_on: [grh_ae_mem_floor_unipotent, grh_exists_ne_zero_of_ae, grh_exists_floor_group_mul_floor_unipotent, grh_exists_eq_heisenberg_elem_of_mem, grh_heisenberg_measure_mconv_dirac, grh_dirac_mconv_heisenberg_measure_comm, grh_amplitude_support_and_plancherel, grh_has_fibre_bound_floor_volume, grh_lintegral_heisenberg_measure_le, grh_heisenberg_elem_inv, grh_heisenberg_elem_mem_floor_unipotent, grh_incl_matrix_mul_vec_floor_block, grh_upper_measure_eq_succ_mconv, grh_ae_floor_measure_mem, grh_big_cell_measurable_and_conv_sfinite, grh_level_gauge_measure_sfinite_and_right_invariant]
uses_definitions: [grh_place_2, grh_shape_2, grh_shape_n, grh_split_gram, grh_level_2, grh_gauge, grh_is_pairing_kernel, grh_upper_pairing, grh_floor_unipotent, grh_simple_root_sum, grh_bessel_frame, grh_has_mat_size, grh_vecs_of_size, grh_e_star, grh_heisenberg_measure, grh_floor_measure, grh_floor_modulus, grh_floor_of, grh_fi_level, grh_heisenberg_elem, grh_orbit_point, grh_floor_volume, grh_has_fibre_bound, grh_upper_measure, grh_trace_one_2, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.parseval_heisenbergMeasure_of_box"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "194-220"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$ with modulus $`\mathrm{mod}_A`$ and constant $`c`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md) with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$ and $`I`$ for its basis index set. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g_F`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$ with parameter $`\Lambda`$ and size sets $`B_r`$ ($`r\in\mathbb N`$).

For $`\ell\in\mathbb N`$ write $`H_\ell`$ for the subgroup of $`G`$ fixing every basis vector of [floor](../definitions/grh_floor_of.md) less than $`\ell`$, $`\mathcal N_{<\ell}`$ for the block unitriangular subgroup below floor $`\ell`$, $`\mathcal N_\ell=H_\ell\cap\mathcal N_{<\ell+1}`$ for the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md), and $`Q_\ell`$ for the subgroup unitriangular on the first $`\ell`$ frame vectors (its elements have $`(r,c_0)`$ entry $`\delta_{r,c_0}`$ whenever $`\mathrm{lev}(c_0)\le\mathrm{lev}(r)`$ and either $`\max\{\mathrm{fl}(c_0),\mathrm{lev}(c_0)\}<\ell`$ or $`n<\ell`$, with $`\mathrm{lev}`$ the [level](../definitions/grh_fi_level.md) of an index). Let $`\sigma_T`$ be the [sum of the superdiagonal frame entries](../definitions/grh_simple_root_sum.md), $`\eta_a`$ the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at $`a`$, $`\theta_\ell`$ the [floor measure](../definitions/grh_floor_measure.md) of $`F`$, $`\mathrm{mod}^{(a)}`$ the [floor modulus](../definitions/grh_floor_modulus.md), and $`e_a^*`$ the [index](../definitions/grh_e_star.md) of $`a`$ in the last block of $`I`$.

Let $`a\in\{0,\ldots,\varrho-1\}`$, $`i,j,\varepsilon\in\mathbb N`$, $`S\subseteq G`$, $`\Phi\colon G\to[0,\infty]`$, $`\xi,u\in A^\times`$, $`C\in[0,\infty]`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(a+1,d)`$, with averaged kernels $`K_\ell=\mathrm{av}_{\ge\ell}k`$ ([average over the upper floors](../definitions/grh_upper_pairing.md)). Let $`x,y\in G`$. Assume:

1. for every $`s\in\mathcal N_a`$, $`g_F^{-1}\bigl(\sigma_T(dsd^{-1})-\sigma_T(s^\varepsilon)\bigr)=\xi\,\sigma_T(s)`$;
2. for every $`\nu\in\mathcal N_a`$ with $`\Phi(\nu)\ne0`$, one has $`\nu\in S`$ and $`\Phi(\nu)\le C\,|K_{a+1}(\nu^\varepsilon x,\nu y)|^2`$;
3. for every $`\mu\in S`$ there are $`t\in Q_{a+1}\cap H_a`$ and $`q\in\mathcal N_{< a+1}`$ such that the matrix $`tqx`$ [has size](../definitions/grh_has_mat_size.md) $`i`$ and such that for every $`\nu\in S`$ there is $`\nu'\in\mathcal N_{< a}`$ for which the vector $`u^{-1}\bigl(\nu't\mu(t\nu)^{-1}-1\bigr)e_a^*`$, the column $`e_a^*`$ of the matrix $`\nu't\mu(t\nu)^{-1}-1`$ multiplied by $`u^{-1}`$, lies in the set $`B_j^I`$ of [vectors of size](../definitions/grh_vecs_of_size.md) $`j`$.

Then

```math
\int_G^-\Phi\,d\eta_a\le C\left(\Bigl(\frac{c}{\mathrm{mod}_A(\xi u)}\Bigr)^{|\iota|}\mathrm{mod}^{(a)}(u)\,\Lambda^{100n(i+j+31)}\int_G^-|K_{a+2}(\sigma x,\sigma y)|^2\,d\theta_{a+1}(\sigma)\right)
```

in $`[0,\infty]`$.

## Proof

**Step 0 (notation and two routine facts).** Write $`\eta=\eta_a`$, $`\theta=\theta_{a+1}`$, $`h(v,v')=v^*J_Tv'`$ for $`v,v'\in A^I`$, $`I_{\ge a+1}=\{i\in I:a+1\le\mathrm{fl}(i)\}`$, and $`E\colon A^{I_{\ge a+1}}\to A^I`$ for extension by zero. For $`w\colon I_{\ge a+1}\to A`$ and $`\beta\in A`$ with $`\bar\beta=-\beta`$, write $`\nu_a(w,\beta)\in G`$ for the [Heisenberg element](../definitions/grh_heisenberg_elem.md) of floor $`a`$. Recall $`\mathcal N_a=H_a\cap\mathcal N_{< a+1}`$ and $`H_{a+1}\subseteq H_a`$; all the groups $`H_\ell`$, $`\mathcal N_{<\ell}`$, $`\mathcal N_\ell`$, $`Q_\ell`$ are subgroups of $`G`$. Put

```math
f(\sigma)=K_{a+2}(\sigma x,\sigma y)\qquad(\sigma\in G).
```

The right-hand side of the claim is $`C\cdot K`$ with

```math
K=\Bigl(\frac{c}{\mathrm{mod}_A(\xi u)}\Bigr)^{|\iota|}\mathrm{mod}^{(a)}(u)\,\Lambda^{100n(i+j+31)}\int_G^-|f|^2\,d\theta .
```

(T) *Transport along translations.* Let $`\mu`$ be an s-finite measure on $`G`$ and $`s_1,t_1\in G`$ with $`\delta_{s_1}*\mu=\mu*\delta_{t_1}`$. Then for every $`\Phi_1\colon G\to[0,\infty]`$,

```math
\int_G^-\Phi_1\,d\mu=\int_G^-\Phi_1(s_1^{-1}xt_1)\,d\mu(x).
```

Convolution is the image of the product measure under group multiplication. Since $`\mu`$ is s-finite and the Dirac factors are finite, fixing the Dirac coordinate gives $`\delta_{s_1}*\mu`$ as the image of $`\mu`$ under $`x\mapsto s_1x`$ and $`\mu*\delta_{t_1}`$ as its image under $`x\mapsto xt_1`$. Both translations are measurable equivalences with inverses given by translation by $`s_1^{-1}`$ on the left and $`t_1^{-1}`$ on the right. For a measurable equivalence $`\phi`$, the change-of-variables formula $`\int^-g\,d(\phi_*\mu)=\int^-(g\circ\phi)\,d\mu`$ holds for arbitrary $`[0,\infty]`$-valued $`g`$. Apply it to $`g(x)=\Phi_1(s_1^{-1}x)`$ to obtain

```math
\int^-\Phi_1\,d\mu=\int^-g(s_1x)\,d\mu=\int^-g\,d(\delta_{s_1}*\mu)=\int^-g\,d(\mu*\delta_{t_1})=\int^-g(xt_1)\,d\mu=\int^-\Phi_1(s_1^{-1}xt_1)\,d\mu .
```

(U) *Invariance of $`h`$.* For $`g\in G`$ and $`v,v'\in A^I`$, $`h(gv,gv')=v^*g^*J_Tgv'=h(v,v')`$, since $`g^*J_Tg=J_T`$.

(H) *Action of Heisenberg elements.* Let $`b_0\in A^I`$ be the standard basis vector at the index of $`a`$ in the first block (the vector $`e_{a+1}`$); the opposite index is $`e_a^*`$. Let $`\tau`$ be the trace-one element of the place structure, so $`\tau+\bar\tau=1`$, and write $`\mathrm{sk}(c)=c-\bar c`$ for $`c\in A`$; then $`\overline{\mathrm{sk}(c)}=-\mathrm{sk}(c)`$. By the definition of the [Heisenberg element](../definitions/grh_heisenberg_elem.md), for $`w\colon I_{\ge a+1}\to A`$, skew $`\beta`$ and $`y\in A^I`$,

```math
\nu_a(w,\beta)\,y=y-h(Ew,y)\,b_0+h(b_0,y)\bigl(Ew-\lambda_{w,\beta}\,b_0\bigr),\qquad \lambda_{w,\beta}=\tau\,h(Ew,Ew)-\beta .
```

The row of $`J_T`$ at the index of $`b_0`$ is the coordinate row at $`e_a^*`$, so $`h(b_0,y)=y_{e_a^*}`$. The index $`e_a^*`$ has floor $`a< a+1`$, so $`(Ew)_{e_a^*}=0`$ and $`(b_0)_{e_a^*}=0`$. Hence $`h(b_0,Ew)=h(b_0,b_0)=0`$. Since $`J_T`$ is Hermitian, $`h(y,y')=\overline{h(y',y)}`$, and so also $`h(Ew,b_0)=0`$. The form $`h`$ is linear in its second argument. Two elements of $`G`$ are equal when their matrices act equally on every $`y\in A^I`$.

*Claim (H1) (product of Heisenberg elements).* For $`w,w'\colon I_{\ge a+1}\to A`$ and skew $`\beta,\beta'`$,

```math
\nu_a(w,\beta)\,\nu_a(w',\beta')=\nu_a\bigl(w+w',\ \beta+\beta'+\mathrm{sk}(\tau\,h(Ew',Ew))\bigr).
```

*Proof.* Write $`v=Ew`$, $`v'=Ew'`$, $`\lambda=\lambda_{w,\beta}`$, $`\lambda'=\lambda_{w',\beta'}`$, and let $`y\in A^I`$. Put $`y'=\nu_a(w',\beta')y=y-h(v',y)b_0+h(b_0,y)(v'-\lambda'b_0)`$. Using $`h(b_0,b_0)=h(b_0,v')=0`$ and $`h(v,b_0)=0`$, we get $`h(b_0,y')=h(b_0,y)`$ and $`h(v,y')=h(v,y)+h(b_0,y)h(v,v')`$. Therefore

```math
\nu_a(w,\beta)y'=y'-h(v,y')b_0+h(b_0,y')(v-\lambda b_0)=y-h(v+v',y)\,b_0+h(b_0,y)\bigl(v+v'-(\lambda+\lambda'+h(v,v'))\,b_0\bigr).
```

The pair on the right of the claim has first component $`w+w'`$, with $`E(w+w')=v+v'`$, and skew second component $`\beta''=\beta+\beta'+\mathrm{sk}(\tau h(v',v))`$. It remains to check $`\tau h(v+v',v+v')-\beta''=\lambda+\lambda'+h(v,v')`$. Expanding,

```math
\tau h(v+v',v+v')-\beta''=\tau h(v,v)+\tau h(v',v')+\tau h(v,v')+\tau h(v',v)-\beta-\beta'-\tau h(v',v)+\bar\tau\,\overline{h(v',v)} .
```

Since $`\overline{h(v',v)}=h(v,v')`$ and $`\tau+\bar\tau=1`$, this equals $`\tau h(v,v)-\beta+\tau h(v',v')-\beta'+h(v,v')=\lambda+\lambda'+h(v,v')`$. So both sides act equally on every $`y`$. $`\square`$

*Claim (H2) (commutation with $`H_{a+1}`$).* Let $`g\in H_{a+1}`$ with matrix $`S`$, and let $`S_{a+1}`$ be its square submatrix on $`I_{\ge a+1}`$. Then for all $`w`$ and skew $`\beta`$,

```math
g\,\nu_a(w,\beta)=\nu_a(S_{a+1}w,\beta)\,g .
```

*Proof.* The index of $`b_0`$ has floor $`a< a+1`$, so $`gb_0=b_0`$. Since $`a+1\le\varrho`$, [the block rule for extension by zero](grh_incl_matrix_mul_vec_floor_block.md) with $`l=a+1`$ gives $`E(S_{a+1}w)=gEw`$. Put $`v=Ew`$. By (U), $`h(gv,gy)=h(v,y)`$, $`h(gv,gv)=h(v,v)`$, and $`h(b_0,gy)=h(gb_0,gy)=h(b_0,y)`$; in particular $`\lambda_{S_{a+1}w,\beta}=\lambda_{w,\beta}=:\lambda`$. Hence, for every $`y`$,

```math
\nu_a(S_{a+1}w,\beta)(gy)=gy-h(gv,gy)b_0+h(b_0,gy)(gv-\lambda b_0)=gy-h(v,y)\,gb_0+h(b_0,y)\,g(v-\lambda b_0)=g\bigl(\nu_a(w,\beta)y\bigr). \qquad\square
```

*Claim (H3) (superdiagonal sum of a conjugated Heisenberg element).* Let $`g\in H_{a+1}`$, and let $`f_{a+1}\in A^I`$ be the coordinate vector at the [frame](../definitions/grh_bessel_frame.md) index of $`a+1`$ (the index of $`e_{a+2}`$ if $`a+1<\varrho`$, of $`z`$ if $`a+1=\varrho`$), so that $`g^{-1}f_{a+1}`$ is the [moved frame vector](../definitions/grh_orbit_point.md). Then for all $`w`$ and skew $`\beta`$,

```math
\sigma_T\bigl(g\,\nu_a(w,\beta)\,g^{-1}\bigr)=-h\bigl(Ew,\ g^{-1}f_{a+1}\bigr).
```

*Proof.* By Claim (H2), $`g\nu_a(w,\beta)g^{-1}=\nu_a(S_{a+1}w,\beta)=:\nu''`$, and $`E(S_{a+1}w)=gEw=:v''`$. For $`0\le b<\varrho`$ let $`f_b,f_{b+1}`$ be the coordinate vectors at the frame indices of $`b`$ and $`b+1`$. The entry of $`\nu''`$ in row $`f_b`$ (the index of $`e_{b+1}`$) and column $`f_{b+1}`$ is the $`f_b`$-coordinate of

```math
\nu''f_{b+1}=f_{b+1}-h(v'',f_{b+1})\,b_0+h(b_0,f_{b+1})(v''-\lambda b_0),\qquad\lambda=\lambda_{S_{a+1}w,\beta}.
```

Here $`h(b_0,f_{b+1})=(f_{b+1})_{e_a^*}=0`$, because the frame index of $`b+1`$ is never in the last block. Also $`(f_{b+1})_{f_b}=0`$, and the $`f_b`$-coordinate of $`b_0`$ is $`1`$ if $`b=a`$ and $`0`$ otherwise. So this entry is $`-h(v'',f_{a+1})`$ for $`b=a`$ and $`0`$ for $`b\ne a`$. Since $`a<\varrho`$, the [sum of the superdiagonal frame entries](../definitions/grh_simple_root_sum.md) is $`\sigma_T(\nu'')=-h(gEw,f_{a+1})=-h(gEw,g\,g^{-1}f_{a+1})=-h(Ew,g^{-1}f_{a+1})`$ by (U). $`\square`$

*Claim (D) (one-floor descent of the averaged kernel).* For every $`l\in\mathbb N`$ and all $`g_1,y_1\in G`$,

```math
K_l(g_1,y_1)=\int_GK_{l+1}(\sigma g_1,\sigma y_1)\,d\theta_l(\sigma),
```

where $`K_l=\mathrm{av}_{\ge l}k`$, $`\theta_l`$ is the floor measure, and both sides are Bochner integrals.

*Proof.* Put $`\phi(\rho)=k(\rho g_1,\rho y_1)`$. Group multiplication on $`G`$ is continuous, hence measurable, so $`\phi`$ is measurable by condition 1 of a [pairing kernel](../definitions/grh_is_pairing_kernel.md). The target $`\mathbb C`$ is separable, so $`\phi`$ is strongly measurable, and condition 4 gives $`\int\|\phi\|_{\mathrm e}\,d\theta_{\ge l}<\infty`$. Thus $`\phi`$ is $`\theta_{\ge l}`$-integrable. The floor measures of the given level $`F`$ are s-finite by [s-finiteness of floor measures, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md). Each upper measure is a finite descending convolution of these measures, so it is s-finite by [s-finiteness of descending convolutions, part 6](grh_big_cell_measurable_and_conv_sfinite.md). By [the successor identity for upper measures](grh_upper_measure_eq_succ_mconv.md), $`\theta_{\ge l}=\theta_{\ge l+1}*\theta_l`$, the image of $`\theta_{\ge l+1}\otimes\theta_l`$ under $`(\rho,\sigma)\mapsto\rho\sigma`$. Pulling back $`\phi`$ along multiplication gives an integrable function for that product measure with the same integral. Fubini's theorem applies to the two s-finite factors and gives

```math
\int\phi\,d\theta_{\ge l}=\int_G\Bigl(\int_Gk(\rho\sigma g_1,\rho\sigma y_1)\,d\theta_{\ge l+1}(\rho)\Bigr)d\theta_l(\sigma)=\int_GK_{l+1}(\sigma g_1,\sigma y_1)\,d\theta_l(\sigma),
```

by the definition of the [averaged kernel](../definitions/grh_upper_pairing.md). The left side is $`K_l(g_1,y_1)`$ by definition. $`\square`$

**Step 1 (base point).** If $`\int^-_G\Phi\,d\eta=0`$, the claim holds because its right-hand side lies in $`[0,\infty]`$. Assume from now on that $`\int^-\Phi\,d\eta\ne0`$. By [the support of the Heisenberg measure](grh_ae_mem_floor_unipotent.md), $`\eta`$-almost every point lies in $`\mathcal N_a`$. So [the existence of a nonzero point](grh_exists_ne_zero_of_ae.md) gives $`n_0\in\mathcal N_a`$ with $`\Phi(n_0)\ne0`$. By hypothesis 2, $`n_0\in S`$. Hypothesis 3 at $`\mu=n_0`$ gives $`s\in Q_{a+1}\cap H_a`$ and $`q\in\mathcal N_{< a+1}`$ such that $`sqx`$ has size $`i`$, together with the following property.

(∗) For every $`\nu\in S`$ there is $`\nu'\in\mathcal N_{< a}`$ with $`u^{-1}\bigl(\nu's n_0(s\nu)^{-1}-1\bigr)e_a^*\in B_j^I`$.

**Step 2 (decompositions).** By [the floor decomposition](grh_exists_floor_group_mul_floor_unipotent.md) with $`l=a`$, there are $`t\in H_{a+1}`$ and $`r\in\mathcal N_a`$ with $`s=tr`$. By [the Heisenberg parametrization](grh_exists_eq_heisenberg_elem_of_mem.md) of $`\mathcal N_a`$, $`r=\nu_a(p,\pi)`$ and $`n_0=\nu_a(z,\zeta)`$ for some $`p,z\colon I_{\ge a+1}\to A`$ and skew $`\pi,\zeta\in A`$.

**Step 3 (recentring).** Since $`a<\varrho`$, $`\eta`$ is the image under the continuous Heisenberg map of the product of the $`\sigma`$-finite coordinate Haar volume and skew Haar measure. It is s-finite by [s-finiteness of the Heisenberg measure, part 3](grh_big_cell_measurable_and_conv_sfinite.md), as required in both applications of (T). Since $`r\in\mathcal N_a`$ and $`rn_0\in\mathcal N_a`$, [the translation invariance](grh_heisenberg_measure_mconv_dirac.md) of $`\eta`$ under $`\mathcal N_a`$ gives $`\delta_r*\eta=\eta`$ and $`\eta*\delta_{rn_0}=\eta`$, hence $`\delta_r*\eta=\eta*\delta_{rn_0}`$. By (T),

```math
\int^-\Phi\,d\eta=\int^-\Phi(r^{-1}xrn_0)\,d\eta(x).
```

Since $`t\in H_{a+1}`$, [the commutation](grh_dirac_mconv_heisenberg_measure_comm.md) of $`\eta`$ with $`H_{a+1}`$ gives $`\delta_t*\eta=\eta*\delta_t`$. Applying (T) to the function $`x\mapsto\Phi(r^{-1}xrn_0)`$ and using $`r^{-1}t^{-1}=s^{-1}`$ and $`tr=s`$, we get

```math
\int^-\Phi\,d\eta=\int^-\Phi'\,d\eta,\qquad \Phi'(x)=\Phi(s^{-1}xsn_0).
```

**Step 4 (the amplitude bound).** Let $`\psi`$ be the place's additive character. Put $`\xi'=-\xi\bar u\in A^\times`$ and $`y'=u^{-1}tEz\in A^I`$, and define $`\Psi\colon A^I\to[0,\infty]`$ by

```math
\Psi(v)=\Bigl|\int_G\psi\bigl(\xi'\,h(v+y',\,t\sigma^{-1}f_{a+1})\bigr)f(\sigma)\,d\theta(\sigma)\Bigr|^2 ,
```

with a Bochner integral. Here $`\xi'h(v+y',t\sigma^{-1}f_{a+1})=\xi'\sum_{e\in I}\overline{(v+y')_e}\,(J_Tt\sigma^{-1}f_{a+1})_e`$. We apply [the amplitude support and Plancherel bound](grh_amplitude_support_and_plancherel.md) with $`b=a+1\le\varrho`$, size $`i`$ in place of its $`j`$, the given $`d`$ and $`k`$ ($`k`$ is a pairing kernel for $`(a+1,d)`$), the given $`t,x,y`$, and $`q'=sq=trq`$ in place of its $`q`$. Its hypotheses hold: $`t\in H_{a+1}`$; $`t^{-1}q'=rq\in\mathcal N_{< a+1}`$, since $`r\in\mathcal N_a\subseteq\mathcal N_{< a+1}`$ and $`q\in\mathcal N_{< a+1}`$; and $`q'x=sqx`$ has size $`i`$. Its function $`f`$ is our $`f`$. By [the fibre bound of the floor volume](grh_has_fibre_bound_floor_volume.md) with $`b=a+1`$ and size $`j`$, the measure $`\mathrm{vol}_{\ge a+1}`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`M_0=\Lambda^{99n(j+6)}`$ at floor $`a+1`$ and size $`j`$. Part 2 of the amplitude bound, with $`\xi'`$, $`y'`$, $`\nu=\mathrm{vol}_{\ge a+1}`$, size $`j`$ and $`M_0`$, gives

```math
\int^-_{B_j^I}\Psi\,d\mathrm{vol}_{\ge a+1}\le M:=\Lambda^{99n(j+6)}\Bigl(\Lambda^{99n(i+12)}\Bigl(\bigl(\tfrac{c}{\mathrm{mod}_A(\xi')}\bigr)^{|\iota|}\int^-_G|f|^2\,d\theta\Bigr)\Bigr).
```

By the [place structure](../definitions/grh_place_2.md), $`\mathrm{mod}_A`$ is multiplicative and $`\mathrm{mod}_A(-x)=\mathrm{mod}_A(\bar x)=\mathrm{mod}_A(x)`$. Hence $`\mathrm{mod}_A(\xi')=\mathrm{mod}_A(\xi)\mathrm{mod}_A(u)=\mathrm{mod}_A(\xi u)`$.

*$`\Psi`$ is measurable.* For $`\sigma\in G`$ we have $`\sigma^{-1}=J_T^{-1}\sigma^*J_T`$, so $`(v,\sigma)\mapsto\psi(\xi'h(v+y',t\sigma^{-1}f_{a+1}))`$ is continuous on $`A^I\times G`$ by continuity of the character, the ring operations and the involution. The function $`(g,y,\rho)\mapsto k(\rho g,\rho y)`$ is jointly measurable by condition 1 of a [pairing kernel](../definitions/grh_is_pairing_kernel.md) and measurability of multiplication. The [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge a+2}`$ is s-finite by Claim (D), and $`\mathbb C`$ is a second-countable real normed space. Thus [measurability of parameter integrals, part 1](grh_big_cell_measurable_and_conv_sfinite.md) gives joint measurability of $`K_{a+2}`$. The map $`\sigma\mapsto(\sigma x,\sigma y)`$ is measurable, so $`f`$ is measurable. The integrand defining $`\Psi`$ is then jointly measurable, and the same parameter-integral result applies since the floor measure $`\theta=\theta_{a+1}`$ is s-finite by Claim (D). Taking the squared absolute value gives a measurable $`\Psi`$.

**Step 5 (the pointwise hypotheses).** Let $`w\colon I_{\ge a+1}\to A`$ and $`\beta\in A`$ skew, put $`\nu=\nu_a(w,\beta)`$, and assume $`\Phi'(\nu)\ne0`$. Put $`n'=s^{-1}\nu sn_0`$, so that $`\Phi'(\nu)=\Phi(n')`$.

(a) *$`n'`$ is a Heisenberg element.* Let $`\tilde w=(t^{-1})_{a+1}w`$, where $`(t^{-1})_{a+1}`$ is the square submatrix of the matrix of $`t^{-1}`$ on $`I_{\ge a+1}`$. Since $`t^{-1}\in H_{a+1}`$, Claim (H2) gives $`t^{-1}\nu=\nu_a(\tilde w,\beta)t^{-1}`$, that is, $`t^{-1}\nu t=\nu_a(\tilde w,\beta)`$. By [the inverse formula](grh_heisenberg_elem_inv.md), $`r^{-1}=\nu_a(-p,\pi')`$ for some skew $`\pi'`$. Hence

```math
n'=r^{-1}t^{-1}\nu\,t\,r\,n_0=\nu_a(-p,\pi')\,\nu_a(\tilde w,\beta)\,\nu_a(p,\pi)\,\nu_a(z,\zeta).
```

Three applications of Claim (H1) add the first components and produce a skew second component (a sum of skew elements and elements of the form $`\mathrm{sk}(\cdot)`$). So $`n'=\nu_a(\tilde w+z,\beta^\sharp)`$ for some skew $`\beta^\sharp`$, because $`-p+\tilde w+p+z=\tilde w+z`$. In particular $`n'\in\mathcal N_a`$ by [the membership of Heisenberg elements](grh_heisenberg_elem_mem_floor_unipotent.md). Moreover $`a+1\le\varrho`$ and $`t^{-1}\in H_{a+1}`$, so [the block rule for extension by zero](grh_incl_matrix_mul_vec_floor_block.md) gives $`E\tilde w=t^{-1}Ew`$, hence

```math
E(\tilde w+z)=t^{-1}Ew+Ez. \qquad\text{(1)}
```

(b) *Hypothesis 2 at $`n'`$.* Since $`n'\in\mathcal N_a`$ and $`\Phi(n')\ne0`$, we have $`n'\in S`$ and $`\Phi'(\nu)=\Phi(n')\le C\,|K_{a+1}(n'^\varepsilon x,n'y)|^2`$.

(c) *The column condition.* Apply (∗) to $`n'\in S`$. We have $`sn_0(sn')^{-1}=sn_0\,n_0^{-1}s^{-1}\nu^{-1}s\,s^{-1}=\nu^{-1}`$. So there is $`\nu'\in\mathcal N_{< a}`$ with $`u^{-1}(\nu'\nu^{-1}-1)e_a^*\in B_j^I`$, which is the first condition of [the integral bound](grh_lintegral_heisenberg_measure_le.md) for $`\eta_a`$ at $`(w,\beta)`$; its column $`e^*_{a+1}`$ is our index $`e_a^*`$.

(d) *Identification of the kernel value.* We show $`|K_{a+1}(n'^\varepsilon x,n'y)|^2=\Psi(u^{-1}Ew)`$. By Claim (D) with $`l=a+1`$, $`g_1=n'^\varepsilon x`$ and $`y_1=n'y`$,

```math
K_{a+1}(n'^\varepsilon x,n'y)=\int_GK_{a+2}(\sigma n'^\varepsilon x,\sigma n'y)\,d\theta(\sigma).
```

Fix $`\sigma\in H_{a+1}`$ and put $`c_\sigma=\sigma n'\sigma^{-1}`$. By Claim (H2), $`c_\sigma=\nu_a(\sigma_{a+1}(\tilde w+z),\beta^\sharp)`$, so $`c_\sigma\in\mathcal N_a\subseteq\mathcal N_{< a+1}`$, and also $`c_\sigma^\varepsilon\in\mathcal N_{< a+1}`$. Since $`c_\sigma^\varepsilon=\sigma n'^\varepsilon\sigma^{-1}`$, we have $`\sigma n'^\varepsilon x=c_\sigma^\varepsilon(\sigma x)`$ and $`\sigma n'y=c_\sigma(\sigma y)`$. Condition 2 of a pairing kernel (the law), with $`\ell=a+1`$, twist $`d`$, and multipliers $`c_\sigma^\varepsilon`$ for the first argument and $`c_\sigma`$ for the second, gives

```math
K_{a+2}(\sigma n'^\varepsilon x,\sigma n'y)=\psi\bigl(g_F^{-1}[\sigma_T(dc_\sigma d^{-1})-\sigma_T(c_\sigma^\varepsilon)]\bigr)f(\sigma)=\psi\bigl(\xi\,\sigma_T(c_\sigma)\bigr)f(\sigma),
```

where the second equality is hypothesis 1 at $`c_\sigma\in\mathcal N_a`$. By Claim (H3) (with $`g=\sigma\in H_{a+1}`$, applied to $`n'=\nu_a(\tilde w+z,\beta^\sharp)`$), together with (1) and (U) for $`t`$,

```math
\sigma_T(c_\sigma)=-h\bigl(E(\tilde w+z),\sigma^{-1}f_{a+1}\bigr)=-h\bigl(t^{-1}Ew+Ez,\sigma^{-1}f_{a+1}\bigr)=-h\bigl(Ew+tEz,\,t\sigma^{-1}f_{a+1}\bigr).
```

On the other hand, $`u^{-1}Ew+y'=u^{-1}(Ew+tEz)`$. The involution is a ring automorphism, so $`\overline{u^{-1}}=\bar u^{-1}`$, and therefore

```math
\xi'h\bigl(u^{-1}Ew+y',t\sigma^{-1}f_{a+1}\bigr)=-\xi\bar u\,\bar u^{-1}h\bigl(Ew+tEz,t\sigma^{-1}f_{a+1}\bigr)=\xi\,\sigma_T(c_\sigma).
```

Hence, for every $`\sigma\in H_{a+1}`$,

```math
K_{a+2}(\sigma n'^\varepsilon x,\sigma n'y)=\psi\bigl(\xi'h(u^{-1}Ew+y',t\sigma^{-1}f_{a+1})\bigr)f(\sigma).
```

By [the support of the floor measure](grh_ae_floor_measure_mem.md), $`\theta`$-almost every $`\sigma`$ lies in $`H_{a+1}`$. So the two integrands agree $`\theta`$-almost everywhere and have the same Bochner integral, with item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md) in force. Therefore $`|K_{a+1}(n'^\varepsilon x,n'y)|^2=\Psi(u^{-1}Ew)`$. With (b), $`\Phi'(\nu)\le C\,\Psi(u^{-1}Ew)`$, which is the second condition of the integral bound for $`\eta_a`$.

**Step 6 (constants and conclusion).** Rearranging in the commutative semiring $`[0,\infty]`$ and using $`\mathrm{mod}_A(\xi')=\mathrm{mod}_A(\xi u)`$, we get

```math
\mathrm{mod}^{(a)}(u)\,\Lambda^{j+2}M=\Bigl(\frac{c}{\mathrm{mod}_A(\xi u)}\Bigr)^{|\iota|}\mathrm{mod}^{(a)}(u)\,\Lambda^{e}\int^-|f|^2\,d\theta,\qquad e=j+2+99n(i+j+18).
```

Since $`n\ge1`$, we have $`100n(i+j+31)-99n(i+j+18)=n(i+j+31)+1287n\ge j+2`$, so $`e\le100n(i+j+31)`$. The [gauge](../definitions/grh_gauge.md) has $`\Lambda\ge2\ge1`$, so $`\Lambda^e\le\Lambda^{100n(i+j+31)}`$. Multiplication in $`[0,\infty]`$ is monotone, hence $`\mathrm{mod}^{(a)}(u)\Lambda^{j+2}M\le K`$.

We now apply [the integral bound](grh_lintegral_heisenberg_measure_le.md) for $`\eta_a`$ to $`\Phi'`$, $`\Psi`$, $`u`$, the size $`j`$ and the constants $`C,K,M`$. Its hypotheses are: the integral bound $`\int^-_{B_j^I}\Psi\,d\mathrm{vol}_{\ge a+1}\le M`$ (Step 4); for every $`(w,\beta)`$ with $`\Phi'(\nu_a(w,\beta))\ne0`$, the column condition and the bound $`\Phi'(\nu_a(w,\beta))\le C\,\Psi(u^{-1}Ew)`$ (Step 5(c), (d)); the constant bound $`\mathrm{mod}^{(a)}(u)\Lambda^{j+2}M\le K`$ (above); and measurability of $`\Psi`$ (Step 4). It yields $`\int^-\Phi'\,d\eta\le CK`$. By Step 3, $`\int^-_G\Phi\,d\eta_a=\int^-\Phi'\,d\eta\le C\cdot K`$, which is the claim. $`\square`$

## Formalization

```lean
lemma Gauge.parseval_heisenbergMeasure_of_box {S : Set _} {i} {Φ : _ → _} (ξ u : Aˣ) (ε : ℕ) C (hk :
  F.IsPairingKernel (a + 1) k d) x y (e : ∀ s ∈ floorUnipotent a, F.g⁻¹.1 * (simpleRootSum (d * s *
  d⁻¹) - simpleRootSum (s ^ ε)) = ξ * simpleRootSum s) (o : ∀ n ∈ floorUnipotent a, Φ n ≠ 0 → n ∈
  S ∧ Φ n ≤ C * ‖F.upperPairing (a + 1) k (n ^ ε * x) (n * y)‖ₑ ^ 2) (h : ∀ m ∈ S, ∃ t ∈ unitriGroup
  (a + 1) ⊓ GT a, ∃ q ∈ unipotentBelow (a + 1), Γ.HasMatSize i (t * q * x).1.1 ∧ ∀ n ∈ S, ∃ ν ∈
  unipotentBelow a, u⁻¹.1 • (((ν * (t * m * (t * n)⁻¹)).1.1 - 1) · (eStar a)) ∈ Γ.vecsOfSize j) : ∫⁻
  n, Φ n ∂heisenbergMeasure a ≤ C * ((P.c / P.md (ξ * u)) ^ card ι * F.floorModulus a u * Γ.Λ ^ (100
  * 𝔰.n * (i + j + 31)) * ∫⁻ σ, ‖F.upperPairing (a + 1 + 1) k (σ * x) (σ * y)‖ₑ ^ 2 ∂F.floorMeasure
  (a + 1)) :=
```
