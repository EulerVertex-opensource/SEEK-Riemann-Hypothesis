---
type: lemma
title: "Energy bound for prescribed vector fixing at chosen places"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_tail_scale_pow_four, grh_energy_le_of_link_energy_le, grh_exists_has_sum_coset_amplitude, grh_map_split_gram_lat_middle, grh_frame_gram_term_position, grh_frame_scale_sq_pos, grh_exists_is_filling_level, grh_sieve, grh_bessel_degree_pos, grh_rat_to_inf_weyl_elem_mul, grh_gap_exists_finite_sieve_system, grh_gap_sum_blocks_le_top_kernel, lib_product_formula, grh_real_frame_gram_rat_to_inf, grh_eventually_is_integral_off, grh_exists_places_integral_off, grh_compact_dual_haar_measure, grh_open_cell_const_pos, grh_volud4_ne_zero]
uses_definitions: [grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_energy, grh_amplitude_sum, grh_fixing_set, grh_main_energy, grh_tail_scale, grh_bessel_energy, grh_link_energy, grh_frame_scale_sq, grh_bessel_degree, grh_pad_tuple, grh_unit_or_one, grh_bessel_coord, grh_packet_const, grh_siegel_const, grh_frame_scale_prod, grh_norm_correlation, grh_bessel_fn, grh_bessel_correlation, grh_head_density, grh_unip_covolume, grh_bessel_index, grh_fixes_norm_at_least, grh_term_disc, grh_terms_of_link, grh_frame_products, grh_coset_amplitude, grh_open_cell_const, grh_loc_prod_2, grh_reduce_at_2, grh_formalization_conventions, grh_rat_to_fin, grh_link_2, grh_filling_kappa, grh_char_on_places, grh_filling_g_2, grh_filling_reduction, grh_fin_head_weight, grh_frequency_gain, grh_integral_place, grh_is_filling_level, grh_lat_stabilizer, grh_rat_to_inf, grh_term_position, grh_volud4, grh_weyl_elem, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.energy_fixingSet_le"
  module: "New.Filling.Moments"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Moments.lean"
  lines: "105-182"
  statement_hash: "d813fcf68a80"
  proof_hash: "c329beac0964"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with Weil data. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be filling data of shape $`\mathfrak{s}`$ over $`E`$ satisfying the admissibility conditions. Write $`k=|\kappa|`$, $`n=\varrho+1`$, $`b=b_S`$, $`\nu=d_{\mathrm{unip},S}`$, and $`\mathcal D=d_{\mathrm{main}}`$. Let $`W_i=\mathcal P^{S}(i)`$ for $`i=0,1`$, and write $`\mathbf k_w`$ for the residue field at $`w`$. The residue group is $`G_{\mathrm{res}}=\prod_{i=0}^1\prod_{w\in W_i}\mathrm{GL}_{2\varrho+k+1}(\mathbf k_w)`$, with the matrices indexed by the Bessel index set.

For every finite subset $`\Sigma\subseteq W_0`$ and every assignment $`D(w)=(\epsilon_w,d_w)`$ on **all** $`w\in W_0`$, where $`\epsilon_w`$ is Boolean and $`d_w\in\mathbf k_w^{\mathrm{Fin}(n)}\setminus\{0\}`$, define $`\Omega=\mathrm{fixing\,set}_S(\Sigma,D)`$ as follows. For each $`w\in\Sigma`$, the frame vector with coordinates $`d_w`$ must be fixed by $`s_{0,w}`$ if $`\epsilon_w`$ is false, and by $`J_w^{-1}s_{0,w}^{-\mathsf T}J_w`$ if $`\epsilon_w`$ is true. Here $`J_w`$ is the Gram matrix in the lattice basis over $`\mathbf k_w`$, and the coordinates of $`d_w`$ refer to the frame $`(e_1,\ldots,e_\varrho,z)`$. In addition, either $`\Sigma=W_0`$ or there is some $`w\in W_0`$ at which every leading principal minor of the frame submatrix of $`J_ws_{0,w}`$ is nonzero. The minor orders run from $`0`$ through $`n`$, with the order-zero minor equal to $`1`$.

Let $`A(c,s,c')`$ be the full-side sum of the amplitudes of all rational terms over $`(c,s,c')`$, with $`c,c'\in \mathcal C_S`$ and $`s\in G_{\mathrm{res}}`$. The sum uses the convention that a nonsummable family has sum zero. Then

```math
\frac{1}{\nu^2}\sum_{c,c'\in \mathcal C_S}\sum_{s\in\Omega}\|A(c,s,c')\|^2
\le (1-b^{-4})(1+9b^{-4})\,\mathcal D\,b^{-6k|\Sigma|}.
```

## Proof

Put $`f=|\mathrm{Inf}(E)|`$, $`m=|\Sigma|`$, $`y=b^{-6km}`$, $`\tau=\tau_{\mathrm{tail},S}`$, and $`B=d_{1,S}`$. By [Definition A.612](../definitions/grh_filling_2.md), there are $`|W_0|=f`$ chosen places in layer $`0`$, so $`m\le f`$, and $`k\ge 1000(2\varrho+2)\ge 1`$. Also, $`k_0\in\kappa`$ gives $`k\ge1`$, and $`k\le f`$ gives $`f\ge1`$. By [Lemma A.664](grh_of_size_bounds.md), $`b\ge 1000`$, $`\tau\ge 2`$, $`B\ge 0`$, $`\mathcal D\ge 0`$, $`N=N_S>0`$, and $`\nu>0`$. Since $`\nu>0`$, the displayed left-hand side is the energy $`\mathcal E_\Omega(A)=\sum_{c,c'\in\mathcal C_S}\sum_{s\in\Omega}\|A(c,s,c')\|^2/\nu^2`$ of [Lemma A.679](grh_energy_le_of_link_energy_le.md), with a nonzero denominator. By [Lemma A.663](grh_tail_scale_pow_four.md), $`\tau^4=b^{kf}`$. Item 8 of [Definition A.665](../definitions/grh_filling_is_admissible.md) gives $`\tau^{44}B\le\mathcal D`$, since $`d_0=d_{\mathrm{main}}`$ by [Definition A.660](../definitions/grh_main_energy.md). Using $`\tau\ge 2>0`$, $`b\ge 1000\ge 1`$, $`k\ge 1`$, $`m\le f`$, and $`\mathcal D\ge 0`$, we obtain

```math
\tau^{20}B\le \tau^{-24}\mathcal D=(\tau^4)^{-6}\mathcal D=b^{-6kf}\mathcal D\le b^{-6km}\mathcal D=y\mathcal D.
```

Apply [Lemma A.679](grh_energy_le_of_link_energy_le.md) with the whole rational unitary group $`G_S(E)`$ of [Definition A.619](../definitions/grh_filling_g_2.md) as the term set. Set $`C=y\mathcal D`$, $`X=q_0^m`$ with $`q_0=\mathbf g_S(0)`$, $`w_*=(1+b^{-4})y\mathcal D`$, and

```math
\mathcal R=\{\Lambda\subseteq E^{M\sqcup M}:\Lambda\text{ is an }E\text{-subspace and }\Sigma\ne W_0\},
\qquad M=\kappa\sqcup\{z\}.
```

The Weil datum gives a primitive $`5040`$th root of unity in $`E`$ ([Definition A.85](../definitions/grh_weil_data.md)), and $`G_S(E)`$ is stable under left and right multiplication by the rational Bessel unipotent subgroup $`U(E)\le G_S(E)`$. The preceding bound gives $`\tau^{20}B\le C`$, in particular in the normal-form case, and $`\tau\ge 2`$ with $`B\ge 0`$ gives $`B\le C`$. By [Definition A.612](../definitions/grh_filling_2.md), $`q_0`$ is prime, so $`X=q_0^m>0`$. Both $`C`$ and $`w_*`$ are nonnegative since $`b>0`$ and $`\mathcal D\ge 0`$.

For each $`s\in\Omega`$ ([Definition A.625](../definitions/grh_fixing_set.md)), the map $`w\mapsto(0,w,\epsilon_w)`$ from $`\Sigma`$ into $`\{0,1\}\times(W_0\cup W_1)\times\{0,1\}`$ is injective, with false identified with $`0`$ and true with $`1`$. Its image is a finite set of triples whose associated level primes have product $`q_0^m=X`$ (*Level*). For each such triple, the nonzero tuple $`d_w\in\mathbf k_w^{\mathrm{Fin}(n)}\setminus\{0\}`$ gives a nonzero vector in the span of the linearly independent frame vectors $`(e_1,\ldots,e_\varrho,z)`$. This vector is fixed by $`s_{0,w}`$ if $`\epsilon_w`$ is false and by $`J_w^{-1}s_{0,w}^{-\mathsf T}J_w`$ if $`\epsilon_w`$ is true. If a subspace $`\Lambda`$ lies outside $`\mathcal R`$, then $`\Sigma=W_0`$ and $`m=f`$. Since $`q_0\ge b^{10}`$ by [Definition A.612](../definitions/grh_filling_2.md), $`X^k=q_0^{kf}\ge b^{10kf}`$, while $`\tau^{12}=(\tau^4)^3=b^{3kf}`$ by [Lemma A.663](grh_tail_scale_pow_four.md). Therefore

```math
\frac{\tau^{12}}{X^k}\mathcal D\le b^{-7kf}\mathcal D\le b^{-6kf}\mathcal D=C.
```

Thus [Lemma A.679](grh_energy_le_of_link_energy_le.md) reduces the desired estimate to showing that the cut-side link energy $`\mathcal L_\Omega(G_S(E)\cap\{\mathfrak d_S\ne 0\};\mathcal R)`$ is at most $`\max(w_*\nu^2,0)=w_*\nu^2`$ in $`[0,\infty]`$. It then bounds the energy by $`(1+b^{-4})^2w_*+b^{-12}C`$.

For a link-energy index $`j=(c_j,c'_j,s_j,\Lambda_j)`$ with $`c_j,c'_j\in\mathcal C_S`$, $`s_j\in\Omega`$, and $`\Lambda_j\in\mathcal R`$, write

```math
B_j=A_{S,\mathrm{cut},\mathcal T_S(\Lambda_j)}(c_j,s_j,c'_j)
```

on the cut side, where $`\mathcal T_S(\Lambda_j)=\{\gamma\in G_S(E):\mathfrak d_S(\gamma)\ne 0\text{ and }\mathrm{link}(\gamma)=\Lambda_j\}`$ ([Definition A.682](../definitions/grh_terms_of_link.md)). By [Definition A.670](../definitions/grh_link_energy.md), the cut-side link energy is the iterated extended nonnegative sum of $`\|B_j\|^2`$ over $`c_j,c'_j\in\mathcal C_S`$, $`s_j\in\Omega`$, and $`\Lambda_j\in\mathcal R`$. This equals the unordered sum over all such $`j`$ with $`B_j\ne 0`$, since zero summands contribute zero to finite subsums. It therefore equals the supremum of $`\sum_{j\in F}\|B_j\|^2`$ over finite subsets $`F`$ of such indices. Fix such an $`F`$. If $`F=\varnothing`$, then $`\sum_{j\in F}\|B_j\|^2=0\le w_*\nu^2`$. For the finite-block estimate assume $`F\ne\varnothing`$.

Fix $`j\in F`$. Since $`\Lambda_j\in\mathcal R`$, we have $`\Sigma\ne W_0`$. By [Definition A.625](../definitions/grh_fixing_set.md), $`s_j\in\Omega`$ supplies a chosen place $`w\in W_0`$ at which all leading principal minors $`D_\ell(Z_w(s_j))`$, $`0\le\ell\le n`$, of the frame submatrix of $`J_w(s_j)_{0,w}`$ are nonzero. Every rational term $`\gamma\in G_S(E)`$ over $`(c_j,s_j,c'_j)`$ has position $`t_\gamma=\mathrm{pos}_S(c_j,c'_j,\gamma)=h_{c_j}^{-1}\gamma_f h_{c'_j}\in K^{\mathrm{lat}}`$ with $`\mathrm{red}_S(t_\gamma)=s_j`$ ([Definition A.653](../definitions/grh_term_position.md), [Definition A.628](../definitions/grh_lat_stabilizer.md), and [Definition A.630](../definitions/grh_filling_reduction.md)). By [Lemma A.655](grh_frame_gram_term_position.md), the frame Gram matrix $`Z_{T_S^{\mathrm{lat}}(\mathbb A_{E,f})}(t_\gamma)`$ equals $`\iota_*(Z_S(\gamma))`$, where $`\iota\colon E\to\mathbb A_{E,f}`$ is the canonical embedding and $`Z_S(\gamma)`$ is the $`(\varrho+1)\times(\varrho+1)`$ frame-product matrix in the ordered frame $`(f_0,\ldots,f_\varrho)=(e_0,\ldots,e_{\varrho-1},z)`$ ([Definition A.627](../definitions/grh_frame_products.md)).

Since $`t_\gamma\in K^{\mathrm{lat}}`$ has entries in $`\widehat{\mathcal O}_E`$ by [Definition A.628](../definitions/grh_lat_stabilizer.md), applying [Lemma A.616](grh_map_split_gram_lat_middle.md) to the inclusion $`\widehat{\mathcal O}_E\hookrightarrow\mathbb A_{E,f}`$ identifies $`Z_{T_S^{\mathrm{lat}}(\mathbb A_{E,f})}(t_\gamma)`$ with the image of the frame submatrix of $`J_{T_S^{\mathrm{lat}}(\widehat{\mathcal O}_E)}t_\gamma`$ over $`\widehat{\mathcal O}_E`$. Applying the same lemma to the residue homomorphism $`\mathrm{red}_w\colon\widehat{\mathcal O}_E\to\mathbf k_w`$ gives $`(\mathrm{red}_w)_*(J_{T_S^{\mathrm{lat}}(\widehat{\mathcal O}_E)})=J_w`$, while $`(\mathrm{red}_w)_*(t_\gamma)=(s_j)_{0,w}`$ by [Definition A.630](../definitions/grh_filling_reduction.md). Ring homomorphisms commute with taking leading principal submatrices and determinants. Thus the integral leading minor of order $`\ell`$ maps to $`\iota(D_\ell(\gamma))`$ in the finite adeles and to $`D_\ell(Z_w(s_j))\ne0`$ in the residue field. If $`D_\ell(\gamma)=0`$, injectivity of $`\widehat{\mathcal O}_E\hookrightarrow\mathbb A_{E,f}`$ would make the integral minor zero, and its residue would then be zero. Hence $`D_\ell(\gamma)\ne0`$ for every such $`\gamma`$ and every $`0\le\ell\le n`$.

Apply [Lemma A.683](grh_exists_has_sum_coset_amplitude.md) to each $`j\in F`$, using $`B_j\ne0`$ and the nonvanishing minors just established. It gives $`t_j\in E^\times`$, $`\sigma_j\in H_\varrho\le G_S(E)`$, and $`u_j\in K^{\mathrm{lat}}`$ with $`\mathrm{red}_S(u_j)=s_j`$. Here $`H_\varrho`$ fixes every $`e_a`$ and $`e_a^*`$ for $`a<\varrho`$. We have $`h(z,\sigma_j z)=Z_S(\sigma_j)_{\varrho\varrho}=t_j`$, $`|\Phi_v(t_j)|^2>N^2`$ for every infinite place $`v`$, and $`\Lambda_j=\mathrm{link}(w_\varrho(1)\sigma_j)`$, where $`w_\varrho`$ is the Weyl element for the rational middle Gram form $`\mathrm{diag}(I_\kappa,-N)`$ ([Definition A.588](../definitions/grh_weyl_elem.md)). For $`p\in(E^\times)^{\mathrm{Fin}(\varrho)}`$, let $`a_{t,p}=(p,t,1,1,\ldots)`$ be the padded tuple ([Definition A.570](../definitions/grh_pad_tuple.md)), equal to $`p`$ below $`\varrho`$, to $`t`$ at $`\varrho`$, and to $`1`$ above $`\varrho`$. The lemma supplies a summable family $`L_j\colon(E^\times)^{\mathrm{Fin}(\varrho)}\to\ell^2(I\times I;\mathbb C)`$ with $`I`$ specified below, whose unordered sum is $`B_j`$. The same lemma gives the directed limit

```math
{A^{\mathrm{cos}}}_{S,T,\mathrm{cut}}(c_j,s_j,c'_j;w_\varrho(a_{t_j,p})\sigma_j)\longrightarrow L_j(p)
```

as $`T`$ increases over finite sets of finite places ordered by inclusion. Moreover, on $`F`$ (and hence on each fiber $`F_t=\{j\in F:t_j=t\}`$), the map $`j\mapsto (c_j,c'_j,\mathrm{red}_S(u_j),\sigma_j)`$ is injective, because it recovers $`s_j=\mathrm{red}_S(u_j)`$ and $`\Lambda_j=\mathrm{link}(w_\varrho(1)\sigma_j)`$ and thus $`j=(c_j,c'_j,s_j,\Lambda_j)`$.

Write $`I_v`$ for the finite nonempty coordinate set of the local Bessel system $`S_{\mathrm{loc}}(v)`$ and $`I=\prod_v I_v`$ (*Bessel coordinate tuples at the infinite places*). Put $`s_{v,a}=\mathrm{frame\,scale\,sq}_S(v,a)`$ ([Definition A.637](../definitions/grh_frame_scale_sq.md)), and let $`c_G=c_{G,\mathfrak s}`$ be the open-cell constant used in the correlation normalization (*Normalized Bessel correlation*) and the admissibility conditions ([Definition A.665](../definitions/grh_filling_is_admissible.md)). For all $`a\in\mathbb N`$, $`s_{v,a}=\kappa_v^{2\max(\varrho-a,0)}/N`$. In particular, $`s_{v,\varrho}=1/N`$. Since $`\mathrm{vol}\,U(m)=\prod_{0\le i<m}(2\pi^{i+1}/i!)>0`$ and $`k\ge 1`$, we have

```math
c_G=\frac{\mathrm{vol}\,U(k)}{\mathrm{vol}\,U(k+2\varrho+1)}\frac{2\pi^k}{(k-1)!}>0.
```

Set $`d_a=k-1+2(\varrho-a)`$ for $`0\le a\le\varrho`$ and define

```math
r=\frac{\prod_v\bigl(\sqrt{c_G}\prod_{a=0}^{\varrho}s_{v,a}^{d_a}\bigr)}{|I|}.
```

Each $`s_{v,a}>0`$ by [Lemma A.638](grh_frame_scale_sq_pos.md). Since $`c_G>0`$ and $`|I|\ge1`$, we have $`r>0`$.

Let $`U\subseteq E^\times`$ be finite with $`U_0=\{t_j:j\in F\}\subseteq U`$. By [Lemma A.621](grh_eventually_is_integral_off.md), there is a finite set $`T_{\mathrm{ev}}`$ outside which all positions $`\mathrm{pos}_S(c_j,c'_j,\sigma_j)`$ and $`\mathrm{pos}_S(c_j,c'_j,w_\varrho(a_{t_j,p})\sigma_j)`$ are integral for $`j\in F`$ and $`p\in U^{\mathrm{Fin}(\varrho)}`$. Given any finite set $`T_0`$ of finite places, apply [Lemma A.672](grh_exists_places_integral_off.md) with the unit set $`U`$ and the place set $`T_0\cup T_{\mathrm{ev}}`$. It gives a conjugation-stable finite superset $`T`$ outside which every $`u\in U`$ and its inverse, the idele $`(\iota^\times(g))^{-1}`$, the lattice basis matrix and its inverse, and $`N^{-1}`$ are integral. Here $`g=\mathbf g_S(0)\mathbf g_S(1)`$. By the formula in *Underlying finite adele of the level-product idele*, the underlying adele of $`(\iota^\times(g))^{-1}`$ is $`\iota(g^{-1})`$, so $`g^{-1}`$ is integral off $`T`$ as a field element. These sets $`T`$ are cofinal and satisfy the position integrality conditions.

For each such $`T`$, put $`A=\prod_{w\in T}E_w`$ and $`O=\prod_{w\in T}\mathcal O_{E_w}`$. Choose the integral place $`P`$ ([Definition A.177](../definitions/grh_integral_place.md)) from the construction in [Lemma A.685](grh_exists_is_filling_level.md). Its distinguished integral subring is $`R_P^{\mathrm{int}}=O`$, and its additive volume is the product of the additive Haar measures giving each $`\mathcal O_{E_w}`$ mass one. Thus $`\mathrm{vol}_P(O)=1`$, as prescribed in [Definition A.684](../definitions/grh_is_filling_level.md). The same existence result gives a standard level $`\mathcal F`$ relative to $`P`$ (*Level*), with $`\psi_P=\psi_S^{\mathrm{loc}}(T)=\psi_{S,T}`$ ([Definition A.636](../definitions/grh_char_on_places.md)) and $`g_{\mathcal F}=(\mathrm{eval\,places}_T)_*(\iota^\times(g))`$. These are the conditions for a filling level (*Level*) in [Definition A.684](../definitions/grh_is_filling_level.md). In particular, the finite sieve and the top-kernel denominator use the same additive volume, normalized on $`O`$.

Apply the finite-sieve construction in *a filling level gives a finite sieve system of normalized floor forms* to $`\mathcal F`$, the fixed data $`(\Sigma,D)`$, and the inverse-idele integrality established above. It gives one intermediate group $`Z`$ with $`K_{\mathcal F}(g)\le Z\le K`$. For every $`j\in F`$, the restriction $`(u_j)_T`$ belongs to $`Z`$, since $`u_j\in K^{\mathrm{lat}}`$ and $`\mathrm{red}_S(u_j)=s_j\in\Omega`$. For every compact open additive subgroup $`V\le A`$, the same result gives the sieve system

```math
\Bigl(\mathrm{unit},\ y\mapsto\iota_T(g^{-1})y^{-1},\ \varrho,\ J'_V,\ \psi_{S,T},\ \frac{1+b^{-6}}{(b^{6k})^{|\Sigma|}},\ \Lambda^{\mathrm{fin}}_{n^6},\ \beta_{S,T}\Bigr)
```

whose unit lift, head weight, and frequency gain are those of [Definition A.571](../definitions/grh_unit_or_one.md), [Definition A.606](../definitions/grh_fin_head_weight.md), and [Definition A.607](../definitions/grh_frequency_gain.md), respectively. Its bottom bound is $`(1+b^{-6})y`$.

Use the same filling level $`\mathcal F`$ (*Level*), group $`Z`$, and coset representatives in both finite-place results. Write $`G_T`$ for the unitary group of the split lattice Gram matrix over $`A`$, $`h_{\mathrm{lat}}`$ for its form, and $`\mathsf M`$ and $`\mathsf m_{\varrho,2}`$ for the group measure and the stack measure of $`\mathcal F`$. For each right coset $`K_{\mathcal F}(g)a`$ of $`Z`$, take the finite Bessel vector with coordinate $`W_Z(u)_{K_{\mathcal F}(g)a}=\chi_{g_{\mathcal F}}(ua^{-1})`$. The vector formula is given by *The finite Bessel vector of an intermediate group is cut*, and the phase $`\chi_{g_{\mathcal F}}`$ by *Bessel phase at an integral place*. The recursion in *Descending convolution of the measures of a level* gives $`\mathsf m_{\varrho,2}=\sigma_{\varrho+1}*\sigma_\varrho`$, with $`\sigma_a=\eta_a*\theta_a`$.

For a sequence $`\omega`$ of units of $`A`$ and $`\ell\in G_T`$, write

```math
\mathcal J_Z(\omega,\ell)
=\kappa_\varrho(\omega,1)^{\mathrm{to\,real}}\,
\mathcal C_{\mathsf M}\bigl(W_Z,w_\varrho(\omega)\ell^{-1}\bigr)
```

for the head-density-weighted correlation of $`W_Z`$ at $`(\omega,\ell)`$. Here $`\kappa_\varrho(\omega,1)`$ is the head density of *Head density of two families of units*, with its value in $`[0,\infty]`$ converted to a real number, and $`\mathcal C_{\mathsf M}`$ is the *Bessel correlation* for the group measure. Put

```math
K^{\mathrm{top}}_V(\omega,\omega')
=\int_{\{\ell\in G_T:\,h_{\mathrm{lat}}(z,\ell^{-1}z)-\omega_\varrho\in V\}}
\bigl\langle\mathcal J_Z(\omega,\ell),\mathcal J_Z(\omega',\ell)\bigr\rangle\,
d\mathsf m_{\varrho,2}(\ell),
```

with the Hermitian inner product conjugate-linear in the first slot. By *Frame Submatrix of the Split Gram Product*, the terminal frame Gram entry $`Z_{T^{\mathrm{lat}}}(\ell^{-1})_{\varrho\varrho}`$ equals $`h_{\mathrm{lat}}(z,\ell^{-1}z)`$, so both finite-place statements integrate over this region.

The two finite-place results give the same kernel.
- (i) The *bound on the sum of squared truncated amplitudes for a common terminal term* defines the top kernel of $`\mathcal F`$ and $`Z`$ at $`V`$ by integrating against the stack measure $`\mathsf m_{\varrho,2}`$ of $`\mathcal F`$ (*Descending convolution of the measures of a level*). The integral is over $`\ell`$ with $`h(z,\ell^{-1}z)-\omega_\varrho\in V`$, and its integrand is the inner product of $`\kappa_\varrho(\omega,1)\mathcal C_{\mathsf M}(W_Z,w_\varrho(\omega)\ell^{-1})`$ and $`\kappa_\varrho(\omega',1)\mathcal C_{\mathsf M}(W_Z,w_\varrho(\omega')\ell^{-1})`$, with the head densities read as real numbers and $`W_Z`$ the finite Bessel vector of $`Z`$. These are $`\mathcal J_Z(\omega,\ell)`$ and $`\mathcal J_Z(\omega',\ell)`$, so this kernel is $`K^{\mathrm{top}}_V(\omega,\omega')`$.
- (ii) The finite-sieve construction in *a filling level gives a finite sieve system of normalized floor forms* defines its top kernel by

  $`\displaystyle \begin{aligned} \mathcal K_V(Z;\omega,\omega') &=\int_{\{\ell:\,Z_{T^{\mathrm{lat}}}(\ell^{-1})_{\varrho\varrho}-\omega_\varrho\in V\}} \bigl\langle\mathcal J(\omega,\ell),\mathcal J(\omega',\ell)\bigr\rangle\, d\mathsf m_{\varrho,2}(\ell),\\ \mathcal J(\omega,\ell) &=\kappa_\varrho(\omega,1)\,\mathcal C_{\mathsf M}\bigl(W_Z,w_\varrho(\omega)\ell^{-1}\bigr), \end{aligned}`$

  with the head density read as a real number and $`\langle u,u'\rangle=\sum_i\overline{u_i}u'_i`$.

Both results use the same filling level $`\mathcal F`$ (*Level*), so they use the same group measure $`\mathsf M`$, Weyl elements $`w_\varrho`$, head density $`\kappa_\varrho`$, and stack measure $`\mathsf m_{\varrho,2}`$. Both use the intermediate group $`Z`$ from the finite-sieve construction and the same coset representatives, so the finite Bessel vector $`W_Z`$, with coordinate $`\chi_{g_{\mathcal F}}(ua^{-1})`$ at $`K_{\mathcal F}(g)a`$, agrees in the two formulas. Thus $`\mathcal J(\omega,\ell)=\mathcal J_Z(\omega,\ell)`$ for all $`\omega,\ell`$. Both inner products are conjugate-linear in the first slot. The regions of integration agree by the identity $`Z_{T^{\mathrm{lat}}}(\ell^{-1})_{\varrho\varrho}=h_{\mathrm{lat}}(z,\ell^{-1}z)`$, and both integrals are against $`\mathsf m_{\varrho,2}`$. Therefore $`\mathcal K_V(Z;\omega,\omega')=K^{\mathrm{top}}_V(\omega,\omega')`$ for all sequences $`\omega,\omega'`$ of units of $`A`$.

Set $`\mathsf m(Z)=\mathsf M(Z)\,\mathsf M(K_{\mathcal F}(g))/(\prod_{l<\varrho}\mathrm{mod}^{(l)}(g_{\mathcal F}))^2`$, read as a real number. This is the mass ratio $`\mathcal M(Z)`$ of the finite-sieve construction and the mass ratio $`\mathsf m(Z)`$ of the block bound. Both use the group measure $`\mathsf M`$ and the product of the floor moduli at floors $`l<\varrho`$ for the level modulus $`g_{\mathcal F}`$ of $`\mathcal F`$ (*Level*). The finite-sieve kernel family uses the floor form for $`j\le\varrho`$ and the top kernel for $`j>\varrho`$. At $`n=\varrho+1>\varrho`$ this gives

```math
J'_{V,n}(\omega,\omega')
=\frac{K^{\mathrm{top}}_V(\omega,\omega')}{\mathrm{vol}_P(V)\,\mathsf m(Z)}.
```

The block bound uses the same numerator, the same additive volume $`\mathrm{vol}_P(V)`$ for the integral place $`P`$ fixed above ([Definition A.177](../definitions/grh_integral_place.md)), with $`\mathrm{vol}_P(O)=1`$, and the same mass ratio. Thus it uses exactly this normalized kernel.

Fix $`t\in U_0`$, so $`F_t=\{j\in F:t_j=t\}`$ is finite and nonempty. For $`p\in U^{\mathrm{Fin}(\varrho)}`$, let $`\omega_{t,p}=\iota_T\circ a_{t,p}`$ be the tuple $`a_{t,p}`$ mapped into $`A^\times`$. Let $`x_{v,t,p}`$ be the complex unit tuple with $`x_{v,t,p}(a)=\mathrm{unit}(s_{v,a}\Phi_v(a_{t,p}(a)))`$ ([Definition A.571](../definitions/grh_unit_or_one.md)). Its underlying complex value is $`s_{v,a}\Phi_v(a_{t,p}(a))\ne0`$, since $`s_{v,a}>0`$, $`a_{t,p}(a)\in E^\times`$, and $`\Phi_v`$ is injective. In particular, $`x_{v,t,p}(\varrho)`$ has value $`\Phi_v(t)/N`$, independent of $`p`$.

For $`j\in F_t`$ and an infinite place $`v`$, write $`(\sigma_{j,\infty})_v\in G_1`$ for the $`v`$-component of the rescaled archimedean image of $`\sigma_j`$ ([Definition A.647](../definitions/grh_rat_to_inf.md) and *Normalized archimedean projection of the adelic unitary group*). It is $`D_v^{-1}\Phi_v(\sigma_j)D_v`$, where $`D_v=\mathrm{diag}(\lambda_v)\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb C)`$ is the invertible real diagonal matrix of normalized basis scales (*Diagonal matrix of normalized basis scales at an infinite place*), with $`\lambda_v(z)=1/\sqrt N`$. Because $`\sigma_j\in H_\varrho`$, its columns at $`e_a`$ and $`e_a^*`$ for $`a<\varrho`$ are the corresponding standard basis columns. Conjugation by $`D_v`$ preserves these columns, so $`(\sigma_{j,\infty})_v\in H_\varrho\le G_1`$ by the entrywise subgroup criterion (*Entrywise criterion for membership in the floor subgroup*). By the identity in *The scaled basis has the normalized split Gram matrix* and $`D_v^*=D_v`$, we have $`J_{T_1}=D_v\Phi_v(J_{T_N})D_v`$, whence

```math
J_{T_1}(\sigma_{j,\infty})_v=D_v\Phi_v(J_{T_N})D_v\cdot D_v^{-1}\Phi_v(\sigma_j)D_v=D_v\Phi_v(J_{T_N}\sigma_j)D_v.
```

Taking the $`(z,z)`$ entry gives

```math
h_1\bigl(z,(\sigma_{j,\infty})_v z\bigr)=(J_{T_1}(\sigma_{j,\infty})_v)_{z,z}=\frac{1}{N}\Phi_v\bigl((J_{T_N}\sigma_j)_{z,z}\bigr)=\frac{\Phi_v(t)}{N},
```

which equals the complex value of $`x_{v,t,p}(\varrho)`$. Furthermore, [Lemma A.648](grh_rat_to_inf_weyl_elem_mul.md) gives $`\bigl((w_\varrho(a_{t,p})\sigma_j)_\infty\bigr)_v=w_\varrho(x_{v,t,p})(\sigma_{j,\infty})_v`$ in $`G_1`$ for every $`v`$.

Define the $`U^{\mathrm{Fin}(\varrho)}\times U^{\mathrm{Fin}(\varrho)}`$ matrix

```math
R_t(p,q)=\prod_v J_{S_{\mathrm{loc}}(v),n}(x_{v,t,p},x_{v,t,q}),
```

where $`J_{S_{\mathrm{loc}}(v)}`$ is the band-limit form of $`S_{\mathrm{loc}}(v)`$ (*Full and Cut Bessel Functions with Schur Bounds and Band Limits*). Put $`G_t=\bigl(\prod_v(|\Phi_v(t)|^2-N^2)\bigr)^{k-1}>0`$ and

```math
\lambda_t(p)=r\sqrt{G_t}\prod_{a<\varrho}\prod_v|\Phi_v(p_a)|^{d_a}.
```

We verify the Gram and head-density hypotheses of the *bound on the sum of squared truncated amplitudes for a common terminal term* for $`F_t`$ with $`\rho=\lambda_t`$ and $`R=R_t`$. At each $`v`$, $`(\sigma_{j,\infty})_v\in H_\varrho`$ and $`h_1(z,(\sigma_{j,\infty})_v z)`$ represents the same unit as $`x_{v,t,p}(\varrho)`$ and $`x_{v,t,q}(\varrho)`$. The second band-limit identity in the definition of the Bessel system (*Full and Cut Bessel Functions with Schur Bounds and Band Limits*) gives

```math
J_{S_{\mathrm{loc}}(v),n}(x_{v,t,p},x_{v,t,q})=\bigl\langle C_{(\sigma_{j,\infty})_v}(x_{v,t,p}),\,C_{(\sigma_{j,\infty})_v}(x_{v,t,q})\bigr\rangle_{\mathbb C^{I_v\times I_v}},
```

where the inner product is conjugate-linear in the first slot (*Bessel correlation*, *Normalized Bessel correlation*, and *Full and Cut Bessel Functions with Schur Bounds and Band Limits*). The normalized vector $`C_\sigma(x_{v,t,p})`$ is the local Bessel correlation $`\mathcal C_{\mu_{J_1}}(W_{v,\mathrm{cut}},w_\varrho(x_{v,t,p})\sigma)`$ multiplied by

```math
\frac{\sqrt{c_G}}{|I_v|}\bigl(\sqrt{|\Phi_v(t)/N|^2-1}\bigr)^{k-1}\prod_{a=0}^{\varrho-1}\bigl(s_{v,a}|\Phi_v(p_a)|\bigr)^{k+1+2(\varrho-(a+1))}.
```

The exponent at $`a<\varrho`$ is $`d_a`$. The terminal factor is $`s_{v,\varrho}^{k-1}(\sqrt{|\Phi_v(t)|^2-N^2})^{k-1}`$ since $`s_{v,\varrho}=1/N`$ and $`|\Phi_v(t)|^2>N^2`$. Thus the product of the local scalars equals $`\lambda_t(p)`$.

The global correlation in the block estimate uses the designated measure on $`G_\infty=\prod_vG_1`$, namely $`\mu_\infty=\bigotimes_v\mu_{J_1}`$ (*Archimedean Bessel amplitude for a pair of classes*). The local normalized correlation uses the same Cayley-chart factor $`\mu_{J_1}`$ (*Normalized Bessel correlation*). Since $`J_{T_1}^*=J_{T_1}`$ and $`J_{T_1}^2=1`$, each factor is Haar and finite on compact sets by the *Cayley-chart Haar theorem*. The equation $`g^*J_{T_1}g=J_{T_1}`$ forces invertibility and defines a closed subset of the ambient complex matrix space. Its intersections with closed balls of integer radius are compact and exhaust $`G_1`$, so $`\mu_{J_1}`$ is $`\sigma`$-finite.

By the product formula for the coordinates (*Product of local Bessel coordinates over the infinite places*) and the definition of *Bessel correlation*, the $`(i,l)`$ coordinate of $`\mathcal C_{\mu_\infty}(W_{S,\mathrm{cut}},(w_\varrho(a_{t,p})\sigma_j)_\infty)`$ is the integral of $`\prod_v f_v(y_v)`$, where the continuous factors are

```math
f_v(y_v)=W_{v,\mathrm{cut}}(y_v)_{i_v}
\,\overline{W_{v,\mathrm{cut}}\bigl((w_\varrho(x_{v,t,p})(\sigma_{j,\infty})_v)^{-1}y_v\bigr)_{l_v}}.
```

Repeated application of Tonelli's theorem [Gerald B. Folland, *Real Analysis: Modern Techniques and Their Applications*, Theorem 2.37(a), §2.5] gives

```math
\int_{G_\infty}\prod_v|f_v|\,d\mu_\infty
=\prod_v\int_{G_1}|f_v|\,d\mu_{J_1}
```

in $`[0,\infty]`$. If a local absolute integral is zero, the local factor vanishes almost everywhere and the global product does too by $`\sigma`$-finiteness. If all local absolute integrals are positive and one is infinite, the global integrand and that local factor are nonintegrable. Their integrals are zero by the coordinate convention for the *Bessel correlation*. In both cases the global integral and the product of the local integrals equal zero. If all local absolute integrals are finite, repeated application of Fubini's theorem [Gerald B. Folland, *Real Analysis: Modern Techniques and Their Applications*, Theorem 2.37(b), §2.5] gives

```math
\int_{G_\infty}\prod_v f_v\,d\mu_\infty=\prod_v\int_{G_1}f_v\,d\mu_{J_1}.
```

The same identity therefore holds under the stated convention in all cases.

Thus $`\lambda_t(p)\mathcal C_{\mu_\infty}\bigl(W_{S,\mathrm{cut}},(w_\varrho(a_{t,p})\sigma_j)_\infty\bigr)_{(i,l)}=\prod_v C_{(\sigma_{j,\infty})_v}(x_{v,t,p})_{(i_v,l_v)}`$. Distributing the finite sum over $`(i,l)\in\prod_v(I_v\times I_v)`$ in the $`\mathbb C^{I\times I}`$ inner product therefore yields

```math
\Bigl\langle \lambda_t(p)\mathcal C_{\mu_\infty}\bigl(W_{S,\mathrm{cut}},(w_\varrho(a_{t,p})\sigma_j)_\infty\bigr),\,\lambda_t(q)\mathcal C_{\mu_\infty}\bigl(W_{S,\mathrm{cut}},(w_\varrho(a_{t,q})\sigma_j)_\infty\bigr)\Bigr\rangle = R_t(p,q)
```

for every $`j\in F_t`$. To check the head-density identity, use the head-density formula (*Head density of two families of units*) to write $`\kappa_\varrho(\omega_{t,p},1)=\prod_{a<\varrho}\bigl(\mathrm{mod}_A(\iota_T(p_a))^{1/2}\bigr)^{d_a}`$. Since $`p_a`$ and $`p_a^{-1}`$ are integral off $`T`$ and $`T`$ is conjugation-stable, the formula for the *modulus at the exceptional places of a unit outside them, through its infinite absolute values* gives $`\mathrm{mod}_A(\iota_T(p_a))^{1/2}=\bigl(\prod_v|\Phi_v(p_a)|\bigr)^{-1}\in(0,\infty)`$. Hence $`\kappa_\varrho(\omega_{t,p},1)`$ is finite and positive, and its real value satisfies

```math
\lambda_t(p)\,\kappa_\varrho(\omega_{t,p},1)^{\mathrm{to\,real}}=r\sqrt{G_t}.
```

Apply the *bound on the sum of squared truncated amplitudes for a common terminal term* to each nonempty fiber $`F_t`$, $`t\in U_0`$, with side $`\pi=\mathrm{cut}`$. Its Gram hypothesis uses $`W_{S,\mathrm{cut}}`$, the Bessel function for the same side as the coset amplitudes $`A^{\mathrm{cos}}_{S,T,\mathrm{cut}}`$. Take head-coordinate set $`T_0=U`$, and index set $`F_t`$. For $`j\in F_t`$, take $`\gamma_j=\sigma_j\in H_\varrho`$ and $`n_j=u_j\in K^{\mathrm{lat}}`$, with $`(u_j)_T\in Z`$. The map $`j\mapsto(c_j,c'_j,\mathrm{red}_S(u_j),\sigma_j)`$ is injective, $`Z_S(\sigma_j)_{\varrho\varrho}=t`$, and $`|\Phi_v(t)|^2>N^2`$ for every $`v`$. The positions $`\mathrm{pos}_S(c_j,c'_j,\sigma_j)`$ and $`\mathrm{pos}_S(c_j,c'_j,w_\varrho(a_{t,p})\sigma_j)`$ are integral off $`T`$. The Gram and head-density identities above give the two normalization hypotheses.

For each $`t\in U_0`$, the block bound supplies a neighborhood $`W_t`$ of zero such that the fiber inequality holds whenever $`V\subseteq W_t`$ is compact and open and contains zero. The finite intersection $`W=\bigcap_{t\in U_0}W_t`$ is a neighborhood of zero. If $`T=\varnothing`$, use $`V=O=\{0\}`$. Otherwise $`W`$ contains a product of neighborhoods of zero in the $`E_w`$. For local uniformizers $`\varpi_w`$, the subgroups $`\varpi_w^\ell\mathcal O_{E_w}`$ shrink to zero as $`\ell`$ increases ([Lemma A.685](grh_exists_is_filling_level.md)). Choose a common $`\ell`$ with $`V=\prod_{w\in T}\varpi_w^\ell\mathcal O_{E_w}\subseteq W`$. This is a compact open additive subgroup since multiplication by $`(\varpi_w^\ell)_{w\in T}`$ is an additive homeomorphism of $`A`$ and $`O`$ is compact and open.

For each $`t`$ and $`p,q`$, substitute the common kernel at $`(\omega_{t,p},\omega_{t,q})`$ in the block bound. The restricted integral with the two head-density factors, divided by $`\mathrm{vol}_P(V)\,\mathsf m(Z)`$, gives $`J'_{V,n}(\omega_{t,p},\omega_{t,q})`$. Also $`a_{*,S}\ge0`$ by the defining formulas (*The packet constant of a filling datum* and *The Siegel constant of a filling datum*). Summing the fiber inequalities gives

```math
\begin{aligned}
&r^2\sum_{j\in F}\Bigl\|\sum_{p\in U^{\mathrm{Fin}(\varrho)}}{A^{\mathrm{cos}}}_{S,T,\mathrm{cut}}(c_j,s_j,c'_j;w_\varrho(a_{t_j,p})\sigma_j)\Bigr\|^2\\
&\quad\le (1+b^{-6})a_{*,S}\,\mathrm{Re}\sum_{t\in U_0}\sum_{p,q\in U^{\mathrm{Fin}(\varrho)}}R_t(p,q)J'_{V,n}(\omega_{t,p},\omega_{t,q}).
\end{aligned}
```

Apply [Lemma A.666](grh_sieve.md) with $`U`$ as both the allowed units and the head-coordinate set, terminal parameters $`U_0\subseteq U`$, and the sieve system $`J'_V`$ with bottom bound $`(1+b^{-6})y`$. The conjugation-stable set $`T`$ satisfies the integrality conditions for $`U`$ and $`g^{-1}`$. The two constructions use the same $`O`$ and volume. The reciprocal Haar scaling factor $`G`$ of [Lemma A.666](grh_sieve.md) is the generalized index in [Definition A.606](../definitions/grh_fin_head_weight.md) and [Definition A.607](../definitions/grh_frequency_gain.md). Since the prefix $`P_j`$ of [Lemma A.666](grh_sieve.md) is the prefix $`D_{j-1}`$ of [Definition A.606](../definitions/grh_fin_head_weight.md), the head weight of the sieve system is $`\Lambda^{\mathrm{fin}}_{n^6}=\Lambda_T`$. The formula in [Definition A.607](../definitions/grh_frequency_gain.md) similarly gives $`\beta_{S,T}=\beta_T`$. The character is $`\psi_{S,T}`$. With $`M_0=\mathrm{vol}(\widehat{\mathcal O}_E)=2^{r_2(E)}/\sqrt{|\mathrm{disc}(E)|}`$ ([Definition A.93](../definitions/grh_volud4.md)) and $`d=\prod_v\deg S_{\mathrm{loc}}(v)`$, the sieve bound is

```math
\mathrm{Re}\sum_{t\in U_0}\sum_{p,q\in U^{\mathrm{Fin}(\varrho)}}R_t(p,q)J'_{V,n}(\omega_{t,p},\omega_{t,q})\le \frac{M_0^n}{\prod_v\prod_{a=0}^{\varrho}s_{v,a}^2}\,\frac{1}{d}\left[(1+b^{-10})^f(1+b^{-6})y+b^{-(6kf+10)}\right].
```

Multiplication by $`(1+b^{-6})a_{*,S}\ge0`$ gives the following bound, which is independent of $`T`$, $`V`$, and $`U`$.

```math
\begin{aligned}
&r^2\sum_{j\in F}\Bigl\|\sum_{p\in U^{\mathrm{Fin}(\varrho)}}{A^{\mathrm{cos}}}_{S,T,\mathrm{cut}}(c_j,s_j,c'_j;w_\varrho(a_{t_j,p})\sigma_j)\Bigr\|^2\\
&\quad\le (1+b^{-6})a_{*,S}\,\frac{M_0^n}{\prod_v\prod_{a=0}^{\varrho}s_{v,a}^2}\,\frac{1}{d}\left[(1+b^{-10})^f(1+b^{-6})y+b^{-(6kf+10)}\right].
\end{aligned}
```

For fixed $`U`$, continuity of finite sums and $`\|\cdot\|^2`$ implies that the left-hand side converges to $`r^2\sum_{j\in F}\|\sum_{p\in U^{\mathrm{Fin}(\varrho)}}L_j(p)\|^2`$ as $`T`$ increases along finite sets of finite places. The eligible sets $`T`$ are cofinal, and the half-line of numbers at most the displayed upper bound is closed. The limit therefore satisfies the same bound with $`L_j(p)`$ in place of $`{A^{\mathrm{cos}}}_{S,T,\mathrm{cut}}`$. Next let $`U`$ increase over finite subsets of $`E^\times`$ containing $`U_0`$ ordered by inclusion. Every finite set $`S_{\mathrm{tup}}\subseteq (E^\times)^{\mathrm{Fin}(\varrho)}`$ is contained in $`U^{\mathrm{Fin}(\varrho)}`$ once $`U`$ contains $`U_0`$ and all coordinates of elements of $`S_{\mathrm{tup}}`$ (for $`\varrho=0`$, $`(E^\times)^{\mathrm{Fin}(0)}=U^{\mathrm{Fin}(0)}`$ is a singleton), so $`\sum_{p\in U^{\mathrm{Fin}(\varrho)}}L_j(p)\to B_j`$ for each $`j\in F`$. By continuity of finite sums and $`\|\cdot\|^2`$ and closure of upper bounds under limits,

```math
r^2\sum_{j\in F}\|B_j\|^2\le (1+b^{-6})a_{*,S}\,\frac{M_0^n}{\prod_v\prod_{a=0}^{\varrho}s_{v,a}^2}\,\frac{1}{d}\left[(1+b^{-10})^f(1+b^{-6})y+b^{-(6kf+10)}\right].
```

In the weighted product $`\Lambda_S^{\mathrm{fr}}`$ (*Weighted product of squared frame scales*), the exponent of $`s_{v,a}`$ is $`k+2(\varrho-a)=d_a+1`$. Hence

```math
r^2=\frac{c_G^f(\Lambda_S^{\mathrm{fr}})^2}{|I|^2\prod_v\prod_{a=0}^{\varrho}s_{v,a}^2}>0.
```

By [Lemma A.659](grh_bessel_degree_pos.md) and [Lemma A.94](grh_volud4_ne_zero.md), $`d>0`$ and $`M_0>0`$. Item 13 of [Definition A.665](../definitions/grh_filling_is_admissible.md) gives

```math
a_{*,S}\le\frac{(1+b^{-9})\mathcal D\,d\,c_G^f}{M_0^n}\left(\frac{\nu\Lambda_S^{\mathrm{fr}}}{|I|}\right)^2,
```

Substitution and division by $`r^2>0`$ cancel $`c_G^f`$, $`(\Lambda_S^{\mathrm{fr}})^2`$, $`|I|^{-2}`$, $`M_0^n`$, $`d`$, and $`\prod_v\prod_{a=0}^\varrho s_{v,a}^2`$, leaving

```math
\sum_{j\in F}\|B_j\|^2\le (1+b^{-6})(1+b^{-9})\mathcal D\nu^2\left[(1+b^{-10})^f(1+b^{-6})y+b^{-(6kf+10)}\right].
```

By [Definition A.612](../definitions/grh_filling_2.md), $`f\le b/1000`$. Since $`b\ge1000`$, $`z=fb^{-10}`$ satisfies $`0\le z\le b^{-9}/1000\le 1/2`$, so $`(1+b^{-10})^f\le e^z\le (1-z)^{-1}=1+z/(1-z)\le 1+2z\le 1+b^{-9}`$. Also $`m\le f`$, $`k\ge 1`$, and $`b\ge 1`$ give $`b^{-(6kf+10)}\le yb^{-10}`$. Put $`\delta=b^{-6}\in(0,1]`$, so $`b^{-9}\le\delta`$ and $`b^{-10}\le\delta`$. Factoring out $`y\mathcal D\nu^2\ge0`$, the remaining multiplier is at most

```math
(1+\delta)^2\bigl((1+\delta)^2+\delta\bigr)=1+5\delta+8\delta^2+5\delta^3+\delta^4\le 1+19\delta\le 1+b^{-4},
```

where the last inequality uses $`b^2\ge 19`$ (as $`b\ge 1000`$). Taking the supremum over finite $`F`$ (including the empty case when $`\mathcal R=\varnothing`$) establishes $`\mathcal L_\Omega(G_S(E)\cap\{\mathfrak d_S\ne 0\};\mathcal R)\le w_*\nu^2`$.

By [Lemma A.679](grh_energy_le_of_link_energy_le.md), $`\mathcal E_\Omega(A)\le\bigl((1+b^{-4})^3+b^{-12}\bigr)y\mathcal D`$. For $`x=b^{-4}`$, $`b\ge 1000`$ gives $`0<x\le 1/4`$, and

```math
(1-x)(1+9x)-\bigl((1+x)^3+x^3\bigr)=x(5-12x-2x^2)\ge 0.
```

Multiplying by $`y\mathcal D\ge 0`$ yields

```math
\frac{1}{\nu^2}\sum_{c,c'\in\mathcal C_S}\sum_{s\in\Omega}\|A(c,s,c')\|^2\le (1-b^{-4})(1+9b^{-4})\mathcal D\,b^{-6k|\Sigma|}.
```

*Results from the literature on which this result depends:* Product formula [Neukirch, *Algebraic Number Theory*, Ch. III, Prop. (1.3), p. 185].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Moments.lean#L105-L182)

```lean
/-- Main-term estimate: under the standing hypotheses, for every set Σ of chosen places
above q₀, the `Filling.energy` of all terms over `Filling.fixingSet` Σ is
at most (1 − b⁻⁴)(1 + 9b⁻⁴)·𝖽·b^{−6k|Σ|}, where k = |κ|. -/
lemma energy_fixingSet_le [WeilData E] {𝔰} {S : Filling E 𝔰} [S.IsAdmissible] Sg D :
  energy (S.amplitudeSum .univ) (fixingSet Sg D) ≤ (1 - (S.b ^ 4)⁻¹) *
  ((1 + 9 / S.b ^ 4) * S.mainEnergy * (S.b ^ (6 * 𝔰.k))⁻¹ ^ #Sg) := S.of_size_bounds (by
  intros; set y : ℝ := _ ^ #Sg
  obtain ⟨⟨x, u, e⟩, a, c⟩ := exists_nonneg_add_of_le S.thousand_le_b, S.ϱ_le_k,
    S.card_chosenPlaces 0 ▸ Sg.card_le_univ
  have hy : S.tailScale ^ 20 * S.besselEnergy ≤ y * S.mainEnergy := by
    grw [← IsAdmissible.besselEnergy_le]; simp [y, field]; grw [c, pow_mul _ 4 6,
      tailScale_pow_four]; ring_nf; rfl; bound
  grw [energy_le_of_linkEnergy_le _ (by tauto) (by tauto) (by simp) (fun s k ↦ ⟨Sg.image
    fun w ↦ (⟨0, w⟩, (D w).1), (prod_image (by simp)).ge, forall_mem_image.2 (⟨_, k.1 · ·⟩)⟩)
    (w := (1 + (S.b ^ 4)⁻¹) * y * S.mainEnergy) _ (by grw [← hy, ← ‹2 ≤ S.tailScale›]; bound)
    {_Λ | Sg ≠ univ} (by
    simp; intro; grw [← le_levelPrime, pow_mul _ 4 3, tailScale_pow_four]; simp [y, field,
      S.card_chosenPlaces, *]
    ring_nf; gcongr; lia), ← e, ← sub_nonneg]; field_simp; ring_nf; any_goals positivity
  simp_rw [linkEnergy, Set.univ_inter, ← ENNReal.tsum_prod]
  refine (tsum_subtype_support _).ge.trans (ENNReal.summable.tsum_le_of_sum_le fun F ↦ ?_)
  choose t σ n ht L H H' using fun j : F ↦ S.exists_hasSum_cosetAmplitude (j.1.2 ∘ sq_eq_zero_iff.2
    ∘ enorm_eq_zero.2) fun _ ⟨k, r, f⟩ l e ↦ j.1.1.2.2.1.2.2.elim j.1.1.2.2.2.2 fun ⟨w, z⟩ ↦ z l (by
    erw [← r, leadingMinor, submatrix_submatrix, ← map_splitGram_latMiddle (reduceAt _),
      ← Matrix.map_mul, submatrix_map,
      ← RingHom.map_det, Subtype.ext (((Ô E).subtype.map_det _).trans _), map_zero]
    erw [RingHom.mapMatrix_apply, ← submatrix_map, Matrix.map_mul, map_splitGram_latMiddle,
      ← submatrix_submatrix, ← frameGram, congr(frameGram _ ($f).1.1), frameGram_termPosition,
      submatrix_map, ← RingHom.map_det]; simpa)
  simp (disch := bound) only [← ofReal_norm, ← ENNReal.ofReal_pow, ← F.sum_coe_sort,
    ← ENNReal.ofReal_sum_of_nonneg]; gcongr; cases' hk : 𝔰.k with k; omega
  let r := (∏ v, √𝔰.openCellConst * ∏ a : Fin 𝔰.n,
    S.frameScaleSq v a ^ (k + 2 * a.rev)) / Fintype.card S.BesselCoord
  have c0 := 𝔰.openCellConst_pos; choose τ hτ using (Real.range_exp.ge <| S.frameScaleSq_pos · ·)
  refine le_of_tendsto_of_frequently (tendsto_finsetSum _ fun j _ ↦ (H j).norm.pow 2)
    (Filter.frequently_atTop.2 fun A ↦ let T₀ := A.biUnion univ.image ∪ univ.image t
    ⟨univ.map (.arrowCongrRight (.subtype (· ∈ T₀))), fun p h ↦ mem_map.2 ⟨(⟨p ·, by grind⟩),
    by simp, rfl⟩, le_of_mul_le_mul_left (a := r ^ 2) ?_ (by simp [r, ← hτ]; positivity)⟩)
  apply le_of_tendsto_of_frequently ((tendsto_finsetSum _ fun j _ ↦ (tendsto_finsetSum _ fun p _ ↦
    H' j p).norm.pow 2).const_mul _) ((S.exists_places_integralOff T₀).mp (.mono _ _)); rotate_right
  rintro T (o : ∀ i j, _ ∧ _) ⟨_, h₀, g, hT⟩; obtain ⟨P, G, hG⟩ := S.exists_isFillingLevel T
  obtain ⟨Y, hm, K⟩ := hG.exists_finite_sieveSystem Sg D
  apply ((Filter.Eventually.all fun i ↦ hG.sum_blocks_le_topKernel hT (j := {j // t j = t i}) _ (ht
    · |>.1) (fun j ↦ (ht j).2.1.trans congr($(j.2))) (ht i).2.2.1 (fun j ↦ hm (n j) (by simp [ht]))
    (o i · |>.1) ⟨i, rfl⟩ («π» := .cut) _ _ (o i · |>.2)
    ).exists_mem_basis_of_smallSets Metric.nhds_basis_closedBall).elim
  rintro ε ⟨p, M⟩; let V := IsUltrametricDist.closedBall_openAddSubgroup (LocProd T) p
  apply ((mul_le_mul_of_nonneg_left (S.sieve T h₀ g.1 (K V (isCompact_closedBall ..))
    le_sup_right) _).trans _).trans'
  · rw [mul_sum, ← sum_fiberwise_of_maps_to fun i ↦ mem_image_of_mem t, re_sum, mul_sum]
    use sum_le_sum (forall_mem_image.2 fun i _ ↦ by
      simpa only [← sum_subtype_eq_sum_filter, ht, subtype_univ, Subtype.prop (p := (t · = _)),
        sum_map, Nat.not_succ_le_self] using! M i ⟨V.2, isCompact_closedBall .., zero_mem V⟩)
  · unfold packetConst siegelConst; positivity
  · obtain D := ‹0 ≤ S.mainEnergy›, S.besselDegree_pos, volÔ_ne_zero (E := E)
    simp [prod_range]
    grw [← besselDegree, prod_comm, IsAdmissible.packetConst_mul_mass_le, ← sq_sqrt c0.le,
      (?_ : (1 + _) ^ _ ≤ 1 + S.b⁻¹ ^ 9), ← c]
    simp only [y, frameScaleProd, hk, pow_add, prod_mul_distrib, prod_pow, fieldLe, ← e, inv_pow,
      ← hτ, card_univ, prod_const, Fin.val_rev, Nat.succ_sub_succ, pow_mul]
    clear * - u D; rw [← sub_nonneg]; ring_nf; positivity
    grw [add_comm, add_one_le_exp, ← Real.exp_nat_mul, S.f_le_b, Real.exp_bound' _ _ one_pos] <;>
      simp [field] <;> bound
  intro i j l e; ext <;> simp only [ht, by simpa [ht] using e]; swap
  · -- the correlation integrals of the product vector are the products of the local ones
    intro i j; ext
    rw [Finset.prod_congr rfl fun v _ ↦
      (S.besselSys v).band_limits.2 _ ((ht j).1.ratToInf_mem_unitriangularOn v) _ _ ?_ ?_]
    simp_rw [normCorrelation, gram_apply, inner_smul_left_eq_smul, inner_smul_right_eq_smul,
      real_smul]
    simp only [inner, besselFn, besselCorrelation, Pi.mul_apply, Pi.inv_apply, star_def,
      prod_univ_sum, ratToInf_weylElem_mul, prod_mul_distrib, ← map_prod, sum_prod_type,
      ← integral_fintype_prod_volume_eq_prod, ← ofReal_prod]; rfl'
    repeat simp [ht, frameScaleSq, padTuple, unitOrOne, j.2]
  · intro i p
    simp [frameScaleSq.eq_1 S _ 𝔰.ϱ, div_pow, div_mul_eq_mul_div, div_sub_one, -one_div, hk,
      mul_add, unitOrOne, ↓Fin.prod_univ_castSucc, mul_pow, abs_of_pos, pow_add, Fin.rev_castSucc,
      padTuple, prod_pow, prod_range, (S.frameScaleSq_pos ..).ne', Level.headDensity,
      P.md_evalPlaces_rpow_half (h₀ _ (p _).2), @prod_comm (Fin 𝔰.ϱ), prod_eq_zero_iff, field]
    simp [sqrt_eq_rpow, rpow_pow_comm, finsetProd_rpow, ((ht i).2.2.1 _).le, prod_nonneg]
  simp [↓Filter.eventually_all, eventually_isIntegralOff, -Filter.eventually_atTop])
```
