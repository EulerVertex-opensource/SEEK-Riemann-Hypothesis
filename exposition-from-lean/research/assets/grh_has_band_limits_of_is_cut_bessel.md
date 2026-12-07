---
type: lemma
title: "Band limits for a cut Bessel function under a Schur bound"
status: draft
source:
  kind: note
depends_on: [grh_is_cut_complex_level, grh_exists_gauge_is_head, grh_norm_floor_form_le, grh_continuous_sieve_vector, grh_cartan_decomposition_2, grh_weyl_elem_mul_left_comm, grh_lintegral_form_majorant_ne_top, grh_unitri_group_inf_floor_group_last, grh_desc_conv_add, grh_real_frame_gram_cell_chart, grh_open_cell_const_pos, grh_form_const_mul_lintegral_le, grh_mem_unitri_group_of_mem_bessel_u, grh_gap_integral_succ_floor_eq, grh_gap_form_modulus_sq_le_of_char, grh_gap_form_modulus_sq_le_of_heads, grh_haar_ratio_spec, grh_is_pairing_kernel_translate_pairing, grh_enorm_floor_form_le, grh_measurable_floor_weyl, grh_big_cell_measurable_and_conv_sfinite, grh_ae_mem_floor_unipotent, grh_unipotent_below_le_unitri_group, grh_weyl_elem_succ, grh_commute_weyl_elem, grh_desc_conv_succ, grh_level_gauge_measure_sfinite_and_right_invariant, grh_is_pairing_kernel_self, grh_form_integrand_one_eq, grh_upper_measure_eq_succ_mconv, grh_cell_chart_mem_2, grh_of_floor_group_mul, grh_unipotent_below_eq_bessel_u, grh_has_mat_size_of_is_head, grh_is_haar_measure_haar_u]
uses_definitions: [grh_schur_le, grh_band_const, grh_shape_r, grh_has_band_limits, grh_translate_pairing, grh_form_const, grh_sieve_vector, grh_wave, grh_embed_h, grh_shape_top, grh_place_2, grh_open_cell_const, grh_desc_conv, grh_is_bessel, grh_is_head, grh_size_2, grh_bessel_quot_measure, grh_real_place_sizes, grh_is_cut_pair, grh_simple_root_sum, grh_in_cut, grh_damped_power, grh_head_weight, grh_group_measure, grh_upper_measure, grh_floor_form, grh_cell_chart_2, grh_cell_law, grh_stack_measure, grh_form_integrand_one, grh_form_majorant, grh_floor_weyl, grh_heisenberg_measure, grh_floor_measure, grh_head_density, grh_bessel_correlation, grh_real_place_sizes_gauge, grh_has_mat_size, grh_is_near]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hasBandLimits_of_isCutBessel"
  module: "New.RealPlace.BandLimits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/BandLimits.lean"
  lines: "43-125"
  statement_hash: "208d59df3e92"
  proof_hash: "67a95d7495fc"
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, a finite basis index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Write $`N=\varrho+1`$, $`k=|\kappa|`$, and $`r=2\varrho+k+1`$. Let $`G_1`$ be the unitary group of this Hermitian space, with the identity form on $`X_0`$ and $`h(z,z)=-1`$ on the remaining line. Write $`\mu`$ for the prescribed Haar measure on $`G_1`$ and $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md), the measure on $`G_1`$ used to integrate left-$`\mathcal U`$-invariant functions over $`\mathcal U\backslash G_1`$, where $`\mathcal U`$ is the Bessel unipotent subgroup. Define
```math
V(j)=\prod_{a=0}^{j-1}\frac{2\pi^{a+1}}{a!},\qquad
\Theta_{\mathfrak s}=\frac{V(k)}{V(r)}\pi^{(2\varrho+1)k},\qquad
c_{G,\mathfrak s}=\frac{V(k)}{V(r)}\frac{2\pi^k}{(k-1)!}.
```
Here $`\Theta_{\mathfrak s}`$ is the [band constant](../definitions/grh_band_const.md) and $`c_{G,\mathfrak s}`$ the [open-cell constant](../definitions/grh_open_cell_const.md).
Use the [wave character](../definitions/grh_wave.md) $`\mathrm{wave}(c)=\exp(c-\overline c)`$ and the Hermitian inner product conjugate-linear in its first argument.

Let $`s,f\in\mathbb N`$, let $`I`$ be a finite index set, let $`R\colon U(X_0)\to U(\mathbb C^I)`$ be a group homomorphism, let $`\rho,b\in\mathbb R`$, and let $`F,W\colon G_1\to\mathbb C^I`$ be continuous. Assume that $`F`$ is a cut Bessel function for $`(R,\rho,s,b,W,f)`$: the [numerical size conditions at a real place](../definitions/grh_real_place_sizes.md) hold and $`(W,F)`$ is a [cut pair](../definitions/grh_is_cut_pair.md). Its numerical conditions are
```math
\rho=b^{6N+2},\qquad 8r\le\rho,\qquad k=s+3N+2,\qquad
10^9N^3< s,\qquad N^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```
Its cut-pair conditions use $`W_{\rm full}=W`$ and $`W_{\rm cut}=F`$. Both functions are bounded and strongly measurable, transform on the left by $`\mathrm{wave}(\sigma_{T_1}(u))`$, with $`\sigma_{T_1}`$ the [sum of the simple-root entries](../definitions/grh_simple_root_sum.md), for $`u\in\mathcal U`$, and transform by $`R(h)`$ under the embedded $`h\in U(X_0)`$. The function $`W`$ is integrable for $`d\dot g_{\mathfrak s}`$, and
```math
\int\|W\|^2\,d\dot g_{\mathfrak s}=|I|,\qquad
\int\|F\|^2\,d\dot g_{\mathfrak s}\le |I|,\qquad
\int\|F-W\|^2\,d\dot g_{\mathfrak s}\le b^{-10r^2}|I|.
```
Here and below, integrals of nonnegative functions in inequalities are extended nonnegative integrals. Also $`F(y)\ne0`$ implies that $`y`$ [lies in the cut](../definitions/grh_in_cut.md) $`C_b`$ for $`b`$. There exist a measurable left-$`\mathcal U`$-invariant $`A\colon G_1\to[0,\infty]`$ and a finite measure $`\eta`$ on $`G_1`$ such that, for every $`t\in\{\rm full,\rm cut\}`$ and $`y\in G_1`$, the product of $`\|W_t(y)\|`$ with $`1`$ if $`W(y)=F(y)`$ and with $`b^{3r^3f}`$ otherwise is at most $`A(y)`$. They also satisfy
```math
A(y)\le\eta\{g\in G_1\mid yg\in C_b\}\quad(y\in G_1),\qquad
\eta(G_1)\int A\,d\dot g_{\mathfrak s}\le b^{2r^3}|I|.
```

Assume now that $`I`$ is nonempty. Let $`d\in\mathbb R`$ satisfy $`d>0`$ and $`d\Theta_{\mathfrak s}\le b^{4r^2}`$. Suppose that for every $`\phi\colon G_1\to\mathbb C`$ integrable for $`\mu`$,
```math
\int_{G_1}\left\|\int_{G_1}\phi(y)W(\gamma y)\,d\mu(y)\right\|^2\,d\dot g_{\mathfrak s}(\gamma)
\le \frac{|I|}{d}\int_{G_1}|\phi(y)|^2\,d\mu(y).
```
Then there exists a family $`J\colon\mathbb N\times(\mathbb C^\times)^{\mathbb N}\times(\mathbb C^\times)^{\mathbb N}\to\mathbb C`$ with the following properties. Put $`D_a(t)=t^a\min(1,t)^6`$, the [damped power](../definitions/grh_damped_power.md), and consider the [head weights](../definitions/grh_head_weight.md) and the bound
```math
\Lambda^{\infty}_{N^6}(i,p)=\prod_{l=0}^{i-1}D_{N^6}\!\left(\left|\prod_{a=0}^{l}p_a\right|^{-1}\right),\qquad
B(\xi)=\Theta_{\mathfrak s} b^{2000N^9}D_{k-N^7}(|\xi|^{-1}).
```
The inverse in $`B(0)`$ has value $`0`$. For $`c\in\mathbb C`$, let $`u(c)=c`$ as a unit if $`c\ne0`$, and let $`u(0)=1`$. Write $`p[i\leftarrow u(c)]`$ for the sequence obtained by replacing entry $`i`$ of $`p`$ by $`u(c)`$.

- $`\mathrm{wave}(0)=1`$. For every $`i\in\mathbb N`$, every $`p,q\in(\mathbb C^\times)^{\mathbb N}`$ and every $`\xi\in\mathbb C`$, if $`i\le\varrho`$, then the function

  $`\displaystyle c\longmapsto \mathrm{wave}(\xi c)J_{i+1}\bigl(p[i\leftarrow u(c)],q[i\leftarrow u(c)]\bigr)`$

  is integrable for Lebesgue measure on $`\mathbb C`$. Its integral is $`J_i(p,q)`$ when $`\xi=0`$. When $`\xi\ne0`$, the modulus of its integral is at most $`B(\xi)\Lambda^{\infty}_{N^6}(i,p)\Lambda^{\infty}_{N^6}(i,q)`$.
- For every finite index set $`T`$, every family $`(p^{(a)})_{a\in T}`$ of unit sequences, and every $`t\in\mathbb C^\times`$, if $`p^{(a)}_\varrho=t`$ for every $`a\in T`$, then the matrix $`(J_N(p^{(a)},p^{(b)}))_{a,b\in T}`$ is positive semidefinite. The function $`(p,q)\mapsto J_N(p,q)`$ is continuous in the product topology.
- For every $`p,q`$, one has $`|J_0(p,q)|\le (1+b^{-10})/d`$. For every $`i,p,q`$ with $`i<\varrho`$, if $`\xi=p_i^{-1}-q_i^{-1}\ne0`$, then $`|J_{i+1}(p,q)|\le B(\xi)\Lambda^{\infty}_{N^6}(i+1,p)\Lambda^{\infty}_{N^6}(i+1,q)`$.
- For every $`\sigma\in G_1`$ that fixes all the hyperbolic basis pairs pointwise, and every $`p,q`$, if $`h(z,\sigma z)=p_\varrho`$ and $`q_\varrho=p_\varrho`$, then

  $`\displaystyle J_N(p,q)=\langle C_\sigma(p),C_\sigma(q)\rangle.`$

  To define $`C_\sigma(p)`$, let $`w_p`$ be the length-$`\varrho`$ Weyl element sending $`e_{a+1}`$ to $`p_a e^*_{a+1}`$ and $`e^*_{a+1}`$ to $`e_{a+1}/\overline{p_a}`$ for $`0\le a<\varrho`$ and fixing the middle space. In $`\mathbb C^{I\times I}`$ set

  $`\displaystyle C_\sigma(p)_{ij}= \frac{\sqrt{c_{G,\mathfrak s}}}{|I|}\left(\sqrt{\max(|p_\varrho|^2-1,0)}\right)^{k-1} \prod_{a=0}^{\varrho-1}|p_a|^{k+1+2(\varrho-a-1)} \int_{G_1} F_i(y)\overline{F_j((w_p\sigma)^{-1}y)}\,d\mu(y).`$

  The coordinate integrals use the Bochner integral, with value zero for a nonintegrable integrand.

## Proof

Let $`L=L_{\mathbb C}`$ be the complex level supplied by the numerical hypotheses. Write $`\mathsf M`$ for its [group measure](../definitions/grh_group_measure.md), $`\nu=\theta_{\ge0}`$ for its [upper measure](../definitions/grh_upper_measure.md) at floor $`0`$, $`m=|I|`$, and $`v_0=V(k)/V(r)`$. By [the Haar normalization and quotient integration for the complex level](grh_haar_ratio_spec.md) there is a finite positive Haar ratio $`\lambda`$ with $`\mathsf M=\lambda\mu`$, $`v_0\lambda\le1`$, and
```math
\int \chi\,d\nu=\lambda\int \chi\,d\dot g_{\mathfrak s}
```
for every measurable, nonnegative, left-$`\mathcal U`$-invariant $`\chi`$. Put $`c_{\mathrm{cut}}=v_0/(\lambda m)^2`$, the [normalization constant of the cut pair](../definitions/grh_form_const.md). The level unit is $`1`$, its positions are all of $`G_1`$, and its compact measure $`\mu_H`$ is Haar probability on the embedded $`U(X_0)`$. By [the cut condition at the complex level](grh_is_cut_complex_level.md), $`F`$ satisfies the level's cut condition. Use the gauge for $`L`$ at size parameter $`\rho`$ unless another gauge is specified.

Write $`Z_i(x)=h(f_i,xf_i)`$, with the frame indexed from $`0`$ and $`f_\varrho=z`$. Write $`\mathcal Q_{i,p,q}(\omega)`$ for the [floor form](../definitions/grh_floor_form.md) $`\mathcal Q_i(\omega)`$ at $`L`$ with function $`F`$, heads $`p,q`$, and weight $`\omega`$. Let $`v(c)=s^{\mathrm{cell}}_\varrho(c)`$ be the [cell chart](../definitions/grh_cell_chart_2.md) and let $`\mathbf s_F(p)=C_{v(p_\varrho)}(p)`$ be the [sieve vector](../definitions/grh_sieve_vector.md). Define
```math
J_i(p,q)=\begin{cases}
c_{\mathrm{cut}}\mathcal Q_{i,p,q}(1),&i\le\varrho,\\
\langle \mathbf s_F(p),\mathbf s_F(q)\rangle,&i>\varrho.
\end{cases}
```
Every finite matrix formed from the terminal values is a Gram matrix, so it is positive semidefinite, in particular under the common-entry hypothesis. The terminal function is continuous by [the continuity of the normalized cut Bessel correlation](grh_continuous_sieve_vector.md) and continuity of the inner product. The formula for $`\mathrm{wave}`$ gives $`\mathrm{wave}(0)=1`$ and $`|\mathrm{wave}|=1`$.

Fix $`i\le\varrho`$, $`p,q`$ and $`\xi`$. Set $`\omega_\xi(x)=\mathrm{wave}(\xi Z_i(x))`$. We first show that the function in the step condition is integrable and has integral $`c_{\mathrm{cut}}\mathcal Q_{i,p,q}(\omega_\xi)`$. Suppose $`i<\varrho`$. Apply the [successor-floor integral identity](grh_gap_integral_succ_floor_eq.md) with scalar $`c_{\mathrm{cut}}`$, character parameter $`\xi`$, chart $`c\mapsto s_i(c)`$ given by the [single-floor Weyl element](../definitions/grh_floor_weyl.md), and $`\zeta`$ equal to the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) $`\eta_i`$. Put $`a_i=k+1+2(\varrho-i-1)`$. Since the complex place modulus is $`|c|^2`$, the [floor measure](../definitions/grh_floor_measure.md) on this branch is
```math
\theta_i=\bigl(c\mapsto s_i(c)^{-1}\bigr)_*(D_i(c)\,dc)*\eta_i,\qquad D_i(c)=|c|^{2a_i}.
```
The density is continuous and finite, and the [floor Weyl map is measurable](grh_measurable_floor_weyl.md) since the split Gram matrix is Hermitian and invertible. The measure $`\eta_i`$ is s-finite by [part 3 of the Bruhat measure results](grh_big_cell_measurable_and_conv_sfinite.md). Here one can also see $`\sigma`$-finiteness directly from the Heisenberg action in part 5. The image of $`e^*_{i+1}`$ determines the vector parameter and then the skew parameter. Thus the continuous parameter map is injective, and the images of a compact exhaustion of its parameter space are compact sets of finite pushforward mass whose union has full measure. By [almost-everywhere membership in the floor unipotent subgroup](grh_ae_mem_floor_unipotent.md), $`\eta_i`$ is carried by $`H_i\cap\mathcal N_{< i+1}`$, which lies in $`Q_{i+1}\cap H_i`$ by the [unitriangular inclusion](grh_unipotent_below_le_unitri_group.md). Since $`i\le\varrho`$ and $`I`$ is nonempty, [the form majorant integral is finite](grh_lintegral_form_majorant_ne_top.md) for $`F`$ in both slots.

For $`c\ne0`$ write $`p'=p[i\leftarrow c]`$ and $`q'=q[i\leftarrow c]`$, viewing $`c`$ as a unit. Since $`s_i(c)e_{i+1}=c e^*_{i+1}`$ and $`h(e_{i+1},e^*_{i+1})=1`$, we have $`Z_i(s_i(c))=c`$. Let $`w_p,w_q`$ be the length-$`i`$ Weyl elements. Updating entry $`i`$ leaves them unchanged. By the [successor identity for Weyl elements](grh_weyl_elem_succ.md), the length-$`(i+1)`$ elements for $`p',q'`$ are $`s_i(c)w_p,s_i(c)w_q`$, so their ratio is still $`w_q^{-1}w_p`$. Moreover $`s_i(c)`$ fixes all earlier pairs and hence [commutes](grh_commute_weyl_elem.md) with the length-$`i`$ Weyl element, giving the required first element $`w_p s_i(c)`$. The new factor in the [head density](../definitions/grh_head_density.md) is $`(\mathrm{mod}_{\mathbb C}(c^2)^{1/2})^{a_i}=D_i(c)`$, so $`\kappa_{i+1}(p',q')=\kappa_i(p,q)D_i(c)`$.

The [successor identity for descending convolution](grh_desc_conv_succ.md) gives $`\mathsf m_{0,i+1}=(\eta_i*\theta_i)*\mathsf m_{0,i}`$, since each factor $`\eta_l*\theta_l`$ is a convolution of s-finite measures by part 3 above and [s-finiteness of the floor measures, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md). Thus the outer measure at floor $`i+1`$ is $`\mathsf M\otimes((\eta_i*\theta_i)*\mathsf m_{0,i})`$ on $`(x,g)`$, with $`x`$ the translation variable. As $`F`$ is cut for $`L`$ and hence Bessel of the level frequency, its [self-pairing](grh_is_pairing_kernel_self.md) and [Weyl-translated pairing](grh_is_pairing_kernel_translate_pairing.md) satisfy the pairing-kernel integrability bounds. The [weight-one integrand identity](grh_form_integrand_one_eq.md) therefore absorbs each $`\theta_{i+1}`$ average into its upper pairing using the [upper-measure recursion](grh_upper_measure_eq_succ_mconv.md) $`\theta_{\ge i+1}=\theta_{\ge i+2}*\theta_{i+1}`$. With the phase, density, Weyl elements and measure just computed, the integrand required by the successor-floor identity is exactly $`\mathrm{wave}(\xi c)c_{\mathrm{cut}}\mathcal Q_{i+1,p',q'}(1)=\mathrm{wave}(\xi c)J_{i+1}(p',q')`$, since $`i+1\le\varrho`$. This holds Lebesgue-almost everywhere because $`\{0\}`$ is null. The identity gives both integrability and the claimed integral.

At $`i=\varrho`$, use [the successor-floor integral identity for a level](grh_gap_integral_succ_floor_eq.md) with chart $`v`$, compact measure $`\mu_H`$, and density
```math
D(c)=\frac{2\pi^k}{(k-1)!}\max(|c|^2-1,0)^{k-1}.
```
The chart and density are measurable and the density is finite. The definition of the complex level $`L_{\mathbb C}`$ and of the [cell law](../definitions/grh_cell_law.md) $`\omega^{\mathrm{cell}}_\varrho`$ give the top floor measure $`\theta_i=(v^{-1})_*(D(c)\,dc)*\mu_H`$, where $`v^{-1}`$ here denotes $`c\mapsto v(c)^{-1}`$. The support condition on $`\mu_H`$ in the successor-floor lemma follows from the defining property of $`\mu_H`$ and [the intersection of the unitriangular and floor subgroups at the last position](grh_unitri_group_inf_floor_group_last.md). The required floor majorant is integrable by the finiteness of the form majorant integral.

To verify the almost-everywhere integrand identity in that lemma, take $`c\ne0`$ and put $`p'=p[i\leftarrow c]`$ and $`q'=q[i\leftarrow c]`$, with $`c`$ viewed as a unit. The complement of these $`c`$, the point $`0`$, is null for Lebesgue measure on $`\mathbb C`$. If $`|c|\le1`$, both the density and the terminal Gram entry vanish because $`k>1`$. Suppose $`|c|>1`$. Then $`Z_i(v(c))=c`$ by [the last frame Gram entry of the top-floor cell chart](grh_real_frame_gram_cell_chart.md). The convolution in the second variable of the successor-floor lemma is $`(\mu_H*\theta_i)*\mathsf m_{0,i}=\mathsf M`$, with $`\mathsf m_{0,i}`$ the [stack measure](../definitions/grh_stack_measure.md), by the value of the top stack measure and [the splitting of a descending convolution](grh_desc_conv_add.md).

At floor $`N`$ the upper measure is the probability measure $`\mu_H`$. In the first pairing in the [product of two averaged pairing kernels](../definitions/grh_form_integrand_one.md) $`\mathcal Q^{(1)}_{i+1}`$, averaging over $`\mu_H`$ leaves $`\langle F(g),F(gx)\rangle`$, since both arguments transform by the same unitary operator $`R(h)`$. In the second pairing, the embedded compact group and $`v(c)`$ both lie in $`H_\varrho`$ (the latter by [the complex cell chart lies in the floor subgroup](grh_cell_chart_mem_2.md)), so both $`w_p`$ and $`w_q`$ commute with them by [left-multiplication commutation for Weyl elements](grh_weyl_elem_mul_left_comm.md). Hence for every $`h\in U(X_0)`$, with $`\iota(h)`$ its [embedded element](../definitions/grh_embed_h.md), we have $`w_q^{-1}w_p\,\iota(h)(w_pv(c))^{-1}=\iota(h)(w_qv(c))^{-1}`$. By equivariance and unitarity of $`R(h)`$, the second average likewise drops out, and the integrand in the lemma, before its density and phase factors, becomes
```math
\langle F(g),F(gx)\rangle\,
\overline{\left\langle F((w_pv(c))^{-1}g),F((w_qv(c))^{-1}gx)\right\rangle}.
```

We next establish the inner-product formula for the [Bessel correlation](../definitions/grh_bessel_correlation.md) $`\mathcal C_\mu(F,\gamma)`$: for any $`p^*,q^*\in(\mathbb C^\times)^{\mathbb N}`$ and any $`u_0\in H_\varrho`$, with length-$`\varrho`$ Weyl elements $`w_{p^*},w_{q^*}`$,
```math
\bigl\langle \mathcal C_\mu(F,w_{p^*}u_0),\,\mathcal C_\mu(F,w_{q^*}u_0)\bigr\rangle
=\int_{G_1\times G_1}\langle F(y_1),F(y_2)\rangle\,
\overline{\left\langle F\bigl((w_{p^*}u_0)^{-1}y_1\bigr),F\bigl((w_{q^*}u_0)^{-1}y_2\bigr)\right\rangle}
\,d(\mu\otimes\mu)(y_1,y_2).
```
To prove this, apply [the common complex gauge for two heads](grh_exists_gauge_is_head.md) at length $`\varrho`$ with exponent zero to obtain $`\rho_*\ge\rho`$ such that $`p^*`$ and $`q^*`$ are both [heads of length](../definitions/grh_is_head.md) $`\varrho`$ for the [closed-disk gauge](../definitions/grh_real_place_sizes_gauge.md) $`\mathsf G_{\rho_*}`$. Let $`K\subseteq G_1`$ be the set of matrices having [entrywise size](../definitions/grh_has_mat_size.md) $`60N^2`$ for $`\mathsf G_{\rho_*}`$, meaning every entry has modulus at most $`\rho_*^{60N^2}`$. Because the split Gram matrix $`J_1`$ is Hermitian and invertible (in fact $`J_1^*=J_1`$ and $`J_1^2=I`$), the condition $`y^*J_1y=J_1`$ cuts out a closed subset of the $`r\times r`$ complex matrices consisting automatically of invertible matrices; thus $`G_1\hookrightarrow M_r(\mathbb C)`$ is a closed embedding, and $`K`$ is compact as the preimage of a compact box of matrices. Suppose $`y\in G_1`$ satisfies $`F(y)\ne0`$ and $`F((w_{p^*}u_0)^{-1}y)\ne0`$. Since $`F`$ is cut for $`L`$ by [the cut condition at the complex level](grh_is_cut_complex_level.md), there exist $`u_1,u_2\in\mathcal U`$ with $`u_1y\in B_{\mathrm{box}}`$ and $`u_2(w_{p^*}u_0)^{-1}y\in B_{\mathrm{box}}`$, where $`B_{\mathrm{box}}=\{g\in G_1:\|g\|_{\mathrm{op}}\le\rho\}`$ is the level box. By [the inclusion of the Bessel unipotent subgroup in every unitriangular subgroup](grh_mem_unitri_group_of_mem_bessel_u.md), both $`u_1`$ and $`u_2`$ belong to $`Q_\varrho`$. Thus $`u_0^{-1}(w_{p^*}^{-1}y)=(w_{p^*}u_0)^{-1}y`$ is [near at floor](../definitions/grh_is_near.md) $`\varrho`$, witnessed by $`u_2`$. Since $`u_0^{-1}\in H_\varrho`$, [removing a left floor-group factor from a near element](grh_of_floor_group_mul.md) at $`i=j=\varrho`$ gives $`\eta\in Q_\varrho`$ with $`\eta w_{p^*}^{-1}y\in B_{\mathrm{box}}`$. Also $`u_1\in\mathcal N_{<\varrho}`$ by [the equality of the floor-defined and Bessel unipotent subgroups](grh_unipotent_below_eq_bessel_u.md) at $`l=\varrho`$, and every matrix in $`B_{\mathrm{box}}`$ has entrywise size $`1`$ for $`\mathsf G_{\rho_*}`$ because each entry has modulus at most the operator norm, hence at most $`\rho\le \rho_*`$. Therefore [the size bound from a head and two near-box conditions](grh_has_mat_size_of_is_head.md) at $`j=\varrho`$ shows that $`y`$ has size $`60N^2`$ for $`\mathsf G_{\rho_*}`$, so $`y\in K`$. The same argument with $`q^*`$ in place of $`p^*`$ shows that $`F(y)\ne0`$ and $`F((w_{q^*}u_0)^{-1}y)\ne0`$ also force $`y\in K`$.

Now fix $`a,b\in I`$ and set $`f_{a,b}(y)=F_a(y)\overline{F_b((w_{p^*}u_0)^{-1}y)}`$ and $`g_{a,b}(y)=F_a(y)\overline{F_b((w_{q^*}u_0)^{-1}y)}`$. Both functions are continuous on $`G_1`$ because $`F`$ and the group operations are continuous, and both vanish outside the compact set $`K`$. By [the Haar measure theorem for the Cayley-chart measure](grh_is_haar_measure_haar_u.md), $`\mu`$ is a left Haar measure on the second-countable locally compact group $`G_1`$, so $`\mu`$ is $`\sigma`$-finite and $`\mu(K)<\infty`$. Consequently $`f_{a,b}`$ and $`g_{a,b}`$ are bounded, continuous, and supported in a set of finite $`\mu`$-measure, hence $`\mu`$-integrable, and $`(y_1,y_2)\mapsto\overline{f_{a,b}(y_1)}\,g_{a,b}(y_2)`$ is continuous and vanishes outside $`K\times K`$, hence $`(\mu\otimes\mu)`$-integrable. Since conjugation commutes with the Bochner integral, Fubini's theorem and linearity of the integral over the finite index set $`I\times I`$ yield
```math
\begin{aligned}
\bigl\langle \mathcal C_\mu(F,w_{p^*}u_0),\,\mathcal C_\mu(F,w_{q^*}u_0)\bigr\rangle
&=\sum_{a,b\in I}\overline{\int_{G_1}f_{a,b}(y_1)\,d\mu(y_1)}\int_{G_1}g_{a,b}(y_2)\,d\mu(y_2)\\
&=\sum_{a,b\in I}\int_{G_1\times G_1}\overline{f_{a,b}(y_1)}\,g_{a,b}(y_2)\,d(\mu\otimes\mu)(y_1,y_2)\\
&=\int_{G_1\times G_1}\sum_{a,b\in I}\overline{F_a(y_1)}\,F_a(y_2)\,F_b\bigl((w_{p^*}u_0)^{-1}y_1\bigr)\,\overline{F_b\bigl((w_{q^*}u_0)^{-1}y_2\bigr)}\,d(\mu\otimes\mu)(y_1,y_2)\\
&=\int_{G_1\times G_1}\langle F(y_1),F(y_2)\rangle\,
\overline{\left\langle F\bigl((w_{p^*}u_0)^{-1}y_1\bigr),F\bigl((w_{q^*}u_0)^{-1}y_2\bigr)\right\rangle}
\,d(\mu\otimes\mu)(y_1,y_2),
\end{aligned}
```
establishing the correlation inner-product formula.

Returning to the top-floor integral, the homeomorphism $`(x,g)\mapsto(g,gx)`$ preserves the law $`\mathsf M\otimes\mathsf M`$ by left invariance of the $`\sigma`$-finite Haar measure $`\mathsf M=\lambda\mu`$ and interchange of the product factors. Since $`\mathsf M\otimes\mathsf M=\lambda^2(\mu\otimes\mu)`$ and $`v(c)\in H_\varrho`$, applying the correlation inner-product formula with $`p',q'`$ and $`u_0=v(c)`$ identifies the integral of the displayed product against $`\mathsf M\otimes\mathsf M`$ with $`\lambda^2\langle\mathcal C_\mu(F,w_pv(c)),\mathcal C_\mu(F,w_qv(c))\rangle`$, where updating entry $`i=\varrho`$ has left the length-$`\varrho`$ Weyl elements $`w_p,w_q`$ unchanged.

The real head density at floor $`i`$ is $`\prod_{a< i}|p_aq_a|^{k+1+2(i-a-1)}`$, since the complex modulus $`\mathrm{mod}_{\mathbb C}`$ is the squared absolute value. Consequently $`c_{\mathrm{cut}}\lambda^2`$ times this head density times $`D(c)`$ equals the product of the two real normalization factors in $`C_{v(c)}(p')`$ and $`C_{v(c)}(q')`$. In fact $`c_{\mathrm{cut}}\lambda^2D(c)=c_{G,\mathfrak s}(|c|^2-1)^{k-1}/m^2`$ on $`|c|>1`$. Including the phase $`\mathrm{wave}(\xi c)`$ gives exactly the integrand in the terminal step. The successor-floor lemma therefore supplies both its integrability and the claimed integral identity.

For $`\xi=0`$ the weight is identically one, so that identity gives $`J_i(p,q)`$. For $`\xi\ne0`$, apply [the damped bound for the normalized complex floor form](grh_norm_floor_form_le.md) at floor $`i`$ with the unit $`\xi`$ and weight $`\omega_\xi`$. The weight has modulus one. For every gauge and head required by that estimate, [the squared-modulus bound for character weights](grh_gap_form_modulus_sq_le_of_char.md) supplies the squared-modulus hypothesis by taking both character parameters equal to $`\xi`$. The resulting bound is $`B(\xi)\Lambda^{\infty}_{N^6}(i,p)\Lambda^{\infty}_{N^6}(i,q)`$. For the off-diagonal condition take $`i<\varrho`$ and $`\xi=p_i^{-1}-q_i^{-1}\ne0`$. Apply the same floor-form bound at floor $`i+1`$ with weight one. Its squared-modulus hypothesis is [the squared-modulus bound from distinct heads](grh_gap_form_modulus_sq_le_of_heads.md), because the level unit is one and the head difference at coordinate $`i`$ is exactly $`\xi`$. This gives the asserted bound with $`\Lambda^{\infty}_{N^6}(i+1,\cdot)`$.

For the terminal correlation identity, let $`\sigma,p,q`$ satisfy the stated conditions and put $`c=p_\varrho=q_\varrho`$. When $`|c|\le1`$, both normalized vectors for either $`v(c)`$ or $`\sigma`$ are zero because $`k>1`$. When $`|c|>1`$, the [Cartan decomposition at the last floor](grh_cartan_decomposition_2.md) gives $`\sigma=\iota(h_1)v(c)\iota(h_2)`$ with $`h_1,h_2\in U(X_0)`$. Since $`\sigma\in H_\varrho`$ by hypothesis and $`v(c)\in H_\varrho`$ by [the complex cell chart lies in the floor subgroup](grh_cell_chart_mem_2.md), the correlation inner-product formula established above applies to both $`u_0=\sigma`$ and $`u_0=v(c)`$. Moreover $`\iota(h_1)\in H_\varrho`$ commutes with $`w_p`$ and $`w_q`$ by [left-multiplication commutation for Weyl elements](grh_weyl_elem_mul_left_comm.md), so $`(w_p\sigma)^{-1}\iota(h_1)y_1=\iota(h_2^{-1})(w_pv(c))^{-1}y_1`$ and $`(w_q\sigma)^{-1}\iota(h_1)y_2=\iota(h_2^{-1})(w_qv(c))^{-1}y_2`$. In the $`(\mu\otimes\mu)`$-integral for $`\sigma`$, translate each variable on the left by $`\iota(h_1)`$, which preserves $`\mu\otimes\mu`$ by left invariance of the Haar measure $`\mu`$. The first inner product is unchanged by equivariance and unitarity of $`R(h_1)`$, and in the second inner product equivariance and unitarity of $`R(h_2^{-1})`$ remove the factor $`\iota(h_2^{-1})`$. Hence $`\langle\mathcal C_\mu(F,w_p\sigma),\mathcal C_\mu(F,w_q\sigma)\rangle=\langle\mathcal C_\mu(F,w_pv(c)),\mathcal C_\mu(F,w_qv(c))\rangle`$. Multiplying by the real normalization factors, which depend only on $`p`$ and $`q`$, proves $`J_N(p,q)=\langle C_\sigma(p),C_\sigma(q)\rangle`$.

It remains to prove the bottom bound. For a Bessel function $`Y`$ of frequency one in the sense of the [definition of Bessel functions](../definitions/grh_is_bessel.md), put
```math
A_Y(x)=\int_{G_1}\langle F(z),Y(zx)\rangle\,d\nu(z),\qquad \delta=A_W.
```
The functions $`F`$, $`W`$, and $`F-W`$ all satisfy this frequency-one condition. For the difference, strong measurability and boundedness follow by subtraction and the common transformation law is linear. [The pairing-kernel property of Weyl-translated Bessel pairings](grh_is_pairing_kernel_translate_pairing.md) at floor zero applies to each of the three pairings. Its pairing-kernel consequences give measurability of the averages, integrability of the defining kernels for each $`x`$, and a uniform finite bound on their integrals of absolute values.

First bound the energy of $`\delta`$. For a measurable set $`S`$ of finite $`\mu`$-measure, set $`\beta=\mathbf 1_S\overline\delta`$ and $`E_S=\int_S|\delta|^2\,d\mu`$. The uniform kernel bound makes $`\beta`$ bounded and integrable, and $`E_S`$ is finite. Also $`\int\beta\delta\,d\mu=E_S=\int|\beta|^2\,d\mu`$. The double integral for $`\int\beta\delta\,d\mu`$ is absolutely integrable, since integrating the absolute value of the pairing in $`z`$ gives a uniform bound and $`\int|\beta|\,d\mu<\infty`$. Fubini's theorem and linearity in the second inner-product argument give
```math
E_S=\int_{G_1}\langle F(z),T_\beta(z)\rangle\,d\nu(z),\qquad
T_\beta(z)=\int_{G_1}\beta(x)W(zx)\,d\mu(x).
```
The inner vector integral exists by boundedness of $`W`$. Both $`F`$ and $`T_\beta`$ transform under left multiplication by $`\mathcal U`$ by the same unit-modulus character. The product of their norms is therefore measurable and left invariant. Taking absolute values, converting the resulting $`\nu`$ integral to $`d\dot g_{\mathfrak s}`$, and applying Cauchy–Schwarz gives
```math
E_S^2\le\lambda^2\left(\int\|F\|^2\,d\dot g_{\mathfrak s}\right)
\left(\int\|T_\beta\|^2\,d\dot g_{\mathfrak s}\right)
\le\lambda^2\frac{m^2}{d}E_S.
```
The last inequality uses the cut norm bound and the Schur bound applied to $`\beta`$. If $`E_S>0`$, divide by $`E_S`$. If $`E_S=0`$, the same bound on $`E_S`$ holds directly. An increasing exhaustion by sets of finite Haar measure, using the $`\sigma`$-finiteness of $`\mu`$, and monotone convergence now yield
```math
\int_{G_1}|\delta|^2\,d\mu\le\lambda^2m^2/d.
```

Let $`P_0(x)=\mathcal Q^+_0(x)`$ be the [form majorant](../definitions/grh_form_majorant.md) at floor $`0`$ for the heads $`p,q`$ and the functions $`F`$ and $`F-W`$. At floor zero, the head density is one, the stack measure is the unit mass at the identity, and both Weyl elements are the identity. Thus the floor-zero formula for the averaged pairing product identifies the floor modulus at weight one with $`|A_F(x)|^2`$. Linearity gives $`\delta=A_F-A_{F-W}`$. The reverse triangle inequality, squared, gives
```math
|A_F|^2\le |\delta|^2+2|A_F||A_{F-W}|\le |\delta|^2+2P_0.
```
The second inequality is the pivot-modulus bound for pairing kernels for the two kernels, since the floor-zero majorant is the product of their pivot moduli. Applying the [modulus bound for the floor form](grh_enorm_floor_form_le.md) and $`\mathsf M=\lambda\mu`$ gives
```math
|J_0(p,q)|\le c_{\mathrm{cut}}\lambda\int|\delta|^2\,d\mu+2c_{\mathrm{cut}}\int P_0\,d\mathsf M.
```
The first term is at most $`v_0\lambda/d\le1/d`$.

For the second term use [the normalized integral bound for the cut Bessel form](grh_form_const_mul_lintegral_le.md) at floor zero with size parameter $`\rho`$, shell parameter $`1`$, function $`F-W`$, majorant input $`P_0`$, and $`\varepsilon=b^{-5r^2}`$. The squared norm hypothesis is the cut-pair error bound. The empty head meets the size condition. Every point $`y`$ is near at floor zero, since its inverse lies in the floor-zero unitriangular group, which is all of $`G_1`$, and $`y^{-1}y=1`$ lies in the level box because $`\|1\|_{\mathrm{op}}=1\le\rho`$. The extra pointwise estimate conditional on the shell parameter exceeding one is vacuous. With $`A=10^9N^4+24k`$, the lemma gives
```math
c_{\mathrm{cut}}\int P_0\,d\mathsf M\le\Theta_{\mathfrak s}\rho^A b^{-5r^2}.
```
Since $`r\ge k>s>10^9N^3`$ by the size conditions, $`A\le r(N+24)`$ and $`r\ge200N^2+11`$. As $`N\ge1`$, $`(6N+2)(N+24)\le200N^2`$, so $`(6N+2)A+11\le r^2`$. Substituting $`\rho=b^{6N+2}`$ and using $`2\le b`$ and $`d\Theta_{\mathfrak s}\le b^{4r^2}`$ gives
```math
2\Theta_{\mathfrak s}\rho^A b^{-5r^2}\le d^{-1}b^{1+(6N+2)A-r^2}\le d^{-1}b^{-10}.
```
Combining the two energy terms gives $`|J_0(p,q)|\le(1+b^{-10})/d`$. All the defining clauses of the [band limits](../definitions/grh_has_band_limits.md) now hold for the constructed family.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/BandLimits.lean#L43-L125)

```lean
/-- Let W, F be a cut pair of Bessel functions with the numerical conditions of `IsCutBessel`. If W
has Schur's bound with constant deg⁻¹|I|, where 0 < deg and deg·Θ ≤ b^{4r²} (Θ =
`Shape.bandConst`), then F has the band
limits `HasBandLimits` for some forms J.

Real-place Bessel integrals: band limits, energy and open-cell bound. -/
lemma hasBandLimits_of_isCutBessel [Nonempty I]
    {deg} (hd : 0 < deg) (hS : SchurLe W (.ofReal deg⁻¹ * card I))
  (hD : deg * 𝔰.bandConst ≤ b ^ (4 * 𝔰.r ^ 2)) : ∃ J, HasBandLimits b F deg J := by
  let δ := hF.complexLevel.upperPairing 0 (translatePairing F W 1) 1
  obtain ⟨c, Γ, ⟨_, _, a⟩, ⟨_, _, d⟩, hW, b2, _, B, _, v, H, l⟩ := hF.isCut_complexLevel, hF.gauge,
    hF.isCut_complexLevel.1.1, (hF.isBesselFunction .full).1, hF.isBesselFunction .full,
    hF.two_le_b, hF.k_eq, hF.isBesselFunction .cut, hF.haarRatio_spec
  choose _ _ x y _ using (hF.exists_gauge_isHead 𝔰.ϱ · · 0)
  refine ⟨fun i p q ↦ ite (i ≤ 𝔰.ϱ) (hF.formConst * hF.complexLevel.floorForm i p q
    F 1) ⟪sieveVector F p, sieveVector F q⟫_ℂ, ⟨by simp [wave], fun i p q ξ hi ↦
    .imp_right (fun e ↦ ⟨(e.trans <| by simp [·, hi, Pi.one_def]), ((congrArg _ e).trans_le <|
    hF.norm_floorForm_le hi ·.unit (by simp) (·.formModulus_sq_le_of_char c hi · ⟨⟩
    fun _ _ ↦ rfl))⟩) ?_, fun _ _ _ ↦ by simpa using! posSemidef_gram .., by
    simpa using! hF.continuous_sieveVector.fst'.inner hF.continuous_sieveVector.snd', fun p q ↦ ?_,
    fun i p q h y ↦ ite_eq_left h ▸ hF.norm_floorForm_le h y.unit (by simp)
    (·.formModulus_sq_le_of_heads c h · ⟨⟩ rfl (by simp))⟩, fun σ h p q e f ↦ by
    -- the isometry clause
    by_cases! t : ‖(p 𝔰.ϱ).1‖ ≤ 1
    simp [sieveVector, *]
    obtain ⟨k, k', rfl⟩ := cartan_decomposition h e t
    simp [sieveVector, *, inner_besselCorrelation _ c F.2 (x p q)]
    nth_rw 2 [← integral_mul_left_eq_self _ (embedH k, embedH k)]; simp [mul_assoc, ← map_inv _ k',
      -map_inv, B.3, weylElem_mul_left_comm]⟩
  obtain h | rfl := hi.lt_or_eq
  simpa [h] using Γ.integral_floorForm_succ c ⟨i, h⟩ _ ξ (hF.lintegral_formMajorant_ne_top hi)
  -- the top floor is the integral of the products of two vectors with one last entry
  refine integral_succ_floor_eq Γ c 𝔰.top ξ (hF.lintegral_formMajorant_ne_top hi)
    (hF.complexLevel.measureH_spec.1.mono unitriGroup_inf_floorGroup_last.ge) (by simp)
    ((ite_eq_right (by simp)).trans (ite_eq_left rfl)) (Place.ae_isUnit.mono fun
      | _, ⟨z, rfl⟩ => ?_)
  by_cases! hl : ‖z.1‖ ≤ 1; simp [sieveVector, *]
  erw [← stackMeasure_top, (by simp [descConv_add] : _ ∗ₘ _ = hF.complexLevel.groupMeasure), v]
  simp [sieveVector, inner_besselCorrelation _ c F.2 (x p q) (y p q), prod_smul_left,
    prod_smul_right, realFrameGram_cellChart hl,
    mul_left_comm _ (wave _), ← mul_assoc _ _ (integral ..)]
  rw [← (measurePreserving_prod_mul_swap ..).hasLaw.integral_comp (by fun_prop)]
  norm_cast; congr 3
  simp [headDensity, prod_range, ne_of_lt, ← toReal_rpow, ← one_div,
    ← sqrt_eq_rpow, mul_pow, posPart_def]; rw [toReal_ofReal (by positivity)]
  grind [formConst, toReal_ne_zero, Shape.openCellConst, 𝔰.openCellConst_pos, pow_right_comm]
  simp (disch := fun_prop) [formIntegrandOne, descConv, integral_map]
  simp [mul_assoc, weylElem_mul_left_comm, B.3]
  -- the energy
  have K {B} h := by simpa using Γ.isPairingKernel_translatePairing (W' := B) c h 0 1 1
  obtain ⟨k, k', V⟩ := K c.1, @K W ⟨hW.1, by simpa using hW.2⟩, (⟨⟨by fun_prop, _,
    (norm_sub_le_of_le (a _) <| d ·)⟩, by simp_all [hW.2, B.2, smul_sub]⟩ :
    Place.IsBessel (⇑F - ⇑W) 1)
  grw [ite_eq_left, add_div, one_div, ← ofReal_le_ofReal_iff, ofReal_add, ← (?_ : 2 * _ ≤ _ / deg),
    ofReal_mul, ← hF.formConst_mul_lintegral_le zero_le V hF.lintegral_sq_sub_le _ _ _ (fun {y} _ ↦
    ⟨y⁻¹, by simp [hF.ten_le.trans']⟩) le_rfl le_rfl, ofReal_norm, enorm_mul, enorm_floorForm_le,
    lintegral_mono fun x ↦ (?_ : _ ≤ ‖δ x‖ₑ ^ 2 + 2 * hF.complexLevel.formMajorant 0 p q F (F - W)
    x), lintegral_add_left, lintegral_const_mul', headDensity, prod_range_zero, one_mul, mul_add,
    mul_left_comm _ 2, v, lintegral_smul_measure, lintegral_le_of_forall_fin_meas_le
    (hF.haarRatio ^ 2 * card I * (.ofReal deg⁻¹ * card I)) fun s hs h ↦ ?_, show _ * _ ≤
    .ofReal deg⁻¹ by simpa [← toReal_le_toReal, field, formConst, mul_eq_top, le_of_lt, *] using l]
  any_goals first | finiteness | fun_prop | simp [Size.IsHead, Size.zero_one_mem_ofSize]
  obtain ⟨⟨D, d, f⟩, _⟩ := k'.exists_lintegral_le 0, Fact.mk h.lt_top; let β := s.indicator (star δ)
  have m q : MemLp β q := (memLp_indicator_iff_restrict hs.nullMeasurableSet).2
    (.star (.of_enorm_bound
    (by fun_prop) d.ne (.of_forall ((enorm_integral_le_lintegral_enorm _).trans <|
    f 1 ·)))); have i := memLp_one_iff_integrable.1 (m 1); have e := lintegral_enorm_sq i (m ⊤)
  grw [setLIntegral_mono' hs (g := (‖β ·‖ₑ ^ 2)) (by simp +contextual [β]), restrict_le_self,
    ← ENNReal.mul_div_cancel_right' id (e.trans_ne coe_ne_top).elim, div_le_of_le_mul]
  grw [← sq, mul_assoc, mul_assoc, ← hS _ i, ← hF.lintegral_sq_cut_le, ← sq_lintegral_le
    (by fun_prop) (Measurable.aemeasurable (by fun_prop)) fun z ↦ (mul_pow ..).le, ← mul_pow, ← H _
    (by fun_prop) (by simp +contextual [B.enorm_besselS_mul (mem_unitriGroup_of_mem_besselU _),
    hW.enorm_integral_besselS_mul (mem_unitriGroup_of_mem_besselU _)]), e,
    ofReal_le_enorm, ← Complex.ofRealLI.enorm_map, ← LinearIsometry.integral_comp_comm,
    integral_congr_ae (.of_forall fun x ↦ .trans (b := β x * δ x) (by by_cases x ∈ s <;> simp [β, *,
    RCLike.conj_mul]) (integral_const_mul ..).symm), integral_integral_swap ⟨by fun_prop,
    (lintegral_prod_le _).trans_lt ?_⟩, enorm_integral_le_lintegral_enorm]
  gcongr; simp [← inner_smul_right, integral_inner, hW.integrable_smul i, enorm, ← ENNReal.coe_mul,
    nnnorm_inner_le_nnnorm]
  simp_rw [uncurry, enorm_mul, lintegral_const_mul' _ _ enorm_ne_top]
  grw [f, lintegral_mul_const'] <;> finiteness [i.2]
  simp [formModulus, formMajorant, descConv, ← formIntegrandOne_eq Γ c]
  grw [← k.enorm_upperPairing_le, ← (K V).enorm_upperPairing_le, Eq.trans (a := δ x) (by simp [δ])
    (integral_sub (k.integrable_upperMeasure 0 1 x) ((K V).integrable_upperMeasure 0 1 x)),
    ← toReal_le_toReal, toReal_add] <;> simp [formIntegrandOne, mul_ne_top]
  grw [← abs_norm_sub_norm_le, sq_abs, sub_sq]; nlinarith
  grw [(le_div_iff₀' hd).2 hD, b2]; simp [hF.rho_eq, field, ← pow_mul, ← pow_add, *]
  gcongr; any_goals bound [hF.ten_le]
  clear * - hF; obtain ⟨_, rfl⟩ := hF.mul_cube_lt_s.dest; lia
```
