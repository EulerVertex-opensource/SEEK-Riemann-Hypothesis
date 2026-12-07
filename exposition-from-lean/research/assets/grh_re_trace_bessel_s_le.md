---
type: lemma
title: "Bessel-subgroup trace bound for a central idempotent"
status: draft
source:
  kind: note
depends_on: [grh_inv_g_idele_smul_mem_iff, grh_exists_is_filling_level, grh_volume_nonunits_le, grh_mem_lat_stabilizer_iff, grh_amplitude_sum_bessel_u_mul, grh_is_stable_bessel_s, grh_amplitude_sum_bessel_s_one, grh_unip_covolume_pos, grh_exists_bessel_u_mul_to_bessel_h, grh_rat_to_fin_to_bessel_h, grh_eq_one_of_reduce_at_eq_one, grh_reduction_incl_h_fin_eq_one_iff, grh_mem_unitary_level_of_bessel_u_mul, grh_incl_h_fin_mem_bessel_h, grh_bessel_h_apply_eq_or, grh_reduction_apply_congr, grh_gap_floor_zero_form_le_main_term, grh_incl_h_fin_mem_lat_stabilizer, grh_is_central_proj_is_char, grh_exists_to_places_eq, grh_principal_level_eq_unitary_level, grh_int_gl_map_reduce_above_g, grh_mem_unitary_level_iff, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_is_mul_right_invariant_group_measure, grh_stack_measure_ne_zero, grh_group_measure_box_set_le, grh_mem_unitri_group_of_mem_bessel_u, grh_simple_root_sum_mul, grh_inv_mul_simple_root_sum_mem, grh_to_lat_basis_mem_bessel_u, grh_mem_unitri_group_of_mem_floor_group, grh_bessel_s_le_normalizer_bessel_u, grh_adele_of_local_eval_places_mul, grh_adele_of_local_star, grh_is_unimodular_lat_middle, grh_map_split_gram_lat_middle, grh_mem_bessel_s_iff_frame_image, grh_mem_bessel_u, grh_mem_floor_group, grh_mem_int_gl, grh_mem_u, grh_mem_unitri_group, grh_u_form_mul_inv_eq, grh_idem_mem_ud4, grh_star_idem, grh_reduce_at_idem, grh_idem_mul_mem_ud4, grh_mem_integral_off, grh_unitary_level_one, grh_unitary_level_one_le_normalizer, grh_reduce_at_eq_zero]
uses_definitions: [grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_amplitude_sum, grh_rat_middle, grh_unip_covolume, grh_column_dim, grh_reduce_above_g, grh_terms_over, grh_incl_h_fin, grh_term_position, grh_floor_zero_form, grh_semilocal_field, grh_filling_classes, grh_g_idele, grh_group_measure, grh_lat_middle, grh_integral_place_phase, grh_simple_root_sum, grh_integral_place_int_units, grh_unipotent_char, grh_to_bessel_h, grh_filling_reduction, grh_is_central_proj, grh_lat_stabilizer, grh_is_std_level, grh_integral_place, grh_floor_measure, grh_heisenberg_measure, grh_weyl_law, grh_is_lattice_level, grh_char_on_places, grh_adele_of_local, grh_desc_conv, grh_fi_level, grh_filling_g_2, grh_filling_is_stable, grh_fin_place, grh_floor_of, grh_floor_weyl, grh_heisenberg_elem, grh_int_gl_map, grh_is_filling_level, grh_lat_basis, grh_level_2, grh_reduce_at_2, grh_shape_2, grh_split_gram, grh_stably_unram, grh_u_sign, grh_to_places, grh_unitary_level, grh_fin_place_q]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.re_trace_besselS_le"
  module: "New.Filling.Moments"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Moments.lean"
  lines: "40-100"
  statement_hash: "785587da9c20"
  proof_hash: "e9f22571d26e"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and Weil data, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$ satisfying $`\mathrm{is\,admissible}(S)`$. Write $`b=b_S`$ and $`\nu=d_{\mathrm{unip},S}>0`$. Put $`J=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, and for $`j\in\{0,1\}`$ write

```math
G_j=\prod_{w\in \mathcal P^{S}(j)}\mathrm{GL}_{J}(k_w),\qquad G_{\mathrm{res}}=G_0\times G_1,
```

where $`k_w`$ is the residue field at $`w`$. Let $`\iota_j\colon G_j\to G_{\mathrm{res}}`$ be the insertion into factor $`j`$ with identity in the other factor.

Let $`\mathcal C=\mathcal C_S`$ be the double-coset set of the standard unitary group on $`\kappa`$ over the finite adeles, modulo the image of its rational points on the left and the column level subgroup of $`S`$ on the right. Let $`I=\prod_{v\mid\infty} I_v`$, where $`I_v`$ is the coordinate set of the local Bessel system of $`S`$ at $`v`$, and let $`D_c=|\mathcal C|\,|I|=\dim_{\mathrm{col}}(S)`$. Write $`\mathcal B`$ for the rational Bessel subgroup of the full unitary group with $`\varrho`$ hyperbolic planes and middle Gram matrix $`\mathrm{diag}(1_\kappa,-N_S)`$, formed by the elements acting unitriangularly on the Bessel frame $`(e_1,\ldots,e_{\varrho},z)`$. For $`c,c'\in\mathcal C`$ and $`r\in G_{\mathrm{res}}`$, let $`A_{\mathcal B}(c,r,c')`$ be the matrix of full amplitudes summed over the rational elements $`\gamma\in\mathcal B`$ for which $`h_c^{-1}\gamma_fh_{c'}`$ belongs to $`K^{\mathrm{lat}}`$ and has reduction $`r`$, where $`\gamma_f`$ is the finite adelic image of $`\gamma`$ in lattice coordinates. Here $`h_c={\iota^{\mathrm{lat}}}(\tilde c)`$ for the chosen double-coset representative $`\tilde c`$, the entries are indexed by $`I\times I`$, and the sum is the unconditional sum, with value zero for a nonsummable family.

Fix $`i\in\{0,1\}`$ and $`x\in\mathbb C[G_i]`$, writing $`x_s`$ for its coefficient at $`s`$. Suppose that $`x^2=x`$, that $`x_{tst^{-1}}=x_s`$ for all $`s,t\in G_i`$, and that $`\mathrm{Re}x_1\le b^{-8}/2`$. Then

```math
\mathrm{Re}\left(\sum_{s\in G_i}x_s\sum_{(c,a)\in\mathcal C\times I}\frac{A_{\mathcal B}(c,\iota_i(s)^{-1},c)_{a,a}}{\nu}\right)\le b^{-4}D_c.
```

## Proof

Let $`T`$ be the union of the two finite families of chosen places and their conjugates ([Definition A.97](../definitions/grh_fin_place.md)). Put $`O=\widehat{\mathcal O}_E`$ and let $`g_f`$ be the underlying finite adele of the level idele $`\iota^\times(g_S)`$. By [Lemmas A.101](grh_idem_mem_ud4.md) and [A.99](grh_star_idem.md), the indicator adele $`e_{T^c}`$, equal to $`1`$ off $`T`$ and $`0`$ on $`T`$, is integral and fixed by conjugation. [Lemma A.109](grh_reduce_at_idem.md) gives that it and its conjugate reduce to zero at every chosen place. The inverse-level integrality criterion in [Lemma A.673](grh_inv_g_idele_smul_mem_iff.md) gives $`g_f^{-1}e_{T^c}\in O`$. Thus $`g_f^{-1}`$ is integral off $`T`$ by [Lemmas A.103](grh_idem_mul_mem_ud4.md) and [A.113](grh_mem_integral_off.md).

Put $`A=\prod_{w\in T}E_w`$ and $`R=\prod_{w\in T}\mathcal O_w`$. Choose the integral place $`P`$ ([Definition A.177](../definitions/grh_integral_place.md)) and the standard filling level $`F`$ on $`A`$ given by [Lemma A.685](grh_exists_is_filling_level.md). Write $`g=g_F`$ and $`\mu=\mathsf M_F`$. Let $`J_f`$ be the split lattice Gram matrix over the finite adeles and $`J_{\mathrm{lat}}`$ its restriction to $`A`$, as in [Lemma A.616](grh_map_split_gram_lat_middle.md). The middle block is the identity away from $`(k_0,z)`$, where it is $`\left(\begin{smallmatrix}0&-1\\-1&-N_S\end{smallmatrix}\right)`$ of determinant $`-1`$. Middle-block unimodularity over $`O`$ and $`R`$ ([Unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md)), together with the hyperbolic outer blocks ([Split Gram matrix with a prescribed middle block](../definitions/grh_split_gram.md)), makes both split forms Hermitian and gives

```math
J_f,J_f^{-1}\in\mathrm{Mat}_J(O),\qquad
J_{\mathrm{lat}},J_{\mathrm{lat}}^{-1}\in\mathrm{Mat}_J(R).
```

Put $`K=K^{\mathrm{lat}}`$, $`\rho=\mathrm{red}_S`$, $`K_0=\Gamma_{J_{\mathrm{lat}}}(1)`$, and $`K_g=\Gamma_{J_{\mathrm{lat}}}(g)`$. Entrywise restriction $`\lambda`$ ([Definition A.617](../definitions/grh_to_places.md)) is a group homomorphism on the unitary group, since restriction commutes with conjugation and sends $`J_f`$ to $`J_{\mathrm{lat}}`$. The filling-level conditions ([Definition A.684](../definitions/grh_is_filling_level.md)) give $`g=(g_f)_T\in R`$, the diagonal image of $`q_0q_1`$, where $`q_j`$ is the $`j`$th level prime.

For $`k,l\in K`$, set $`d=k^{-1}l\in K`$. Both $`d`$ and $`d^{-1}`$ have entries in $`O`$, and $`\lambda(d)\in K_0`$ by [Lemma A.629](grh_mem_lat_stabilizer_iff.md). Let $`r_w:O\to k_w`$ be evaluation at $`w`$ followed by reduction ([Definition A.108](../definitions/grh_reduce_at_2.md)). If $`\rho(k)=\rho(l)`$, then $`r_w(d)=I_J`$ at every chosen $`w`$, since the reduction homomorphism of [Definition A.630](../definitions/grh_filling_reduction.md) has these entrywise components. Entrywise reduction on integral invertible matrices ([Definition A.47](../definitions/grh_int_gl_map.md) and [Entrywise characterization of the image of a general linear group over a subring](grh_mem_int_gl.md)) gives $`r_w(d^{-1})=r_w(d)^{-1}=I_J`$. With $`\dagger`$ denoting conjugate transpose, the form–inverse identity (Form matrix intertwines an element of $`U(J)`$ with its inverse [↗](grh_u_form_mul_inv_eq.md)) gives $`d^\dagger=J_f d^{-1}J_f^{-1}`$. The factors on the right have entries in $`O`$, so entrywise reduction gives $`r_w(d^\dagger)=r_w(J_f)I_Jr_w(J_f^{-1})=I_J`$. Transposing gives $`r_w(\bar d)=I_J`$, with the bar denoting entrywise CM conjugation. Thus, for each entry $`a`$ of $`d-I_J`$, both $`r_w(a)`$ and $`r_w(\bar a)`$ vanish at every chosen $`w`$. Apply [Lemma A.673](grh_inv_g_idele_smul_mem_iff.md) to each $`a`$ and restrict to $`T`$. This gives $`g^{-1}(\lambda(d)-I_J)\in\mathrm{Mat}_J(R)`$, hence $`\lambda(d)\in K_g`$ by [Definition A.50](../definitions/grh_unitary_level.md).

Conversely, if $`\lambda(d)\in K_g`$, then $`\lambda(d)-I_J\in g\mathrm{Mat}_J(R)`$. At a chosen $`w\in\mathcal P^S(j)`$, the residue-field cardinality $`q(w)`$ is the prime $`q_j`$, so the residue field has characteristic $`q_j`$ ([Definitions A.106](../definitions/grh_fin_place_q.md) and [A.612](../definitions/grh_filling_2.md)). The $`w`$-component of $`g`$, the image of $`q_0q_1`$ by [Definition A.684](../definitions/grh_is_filling_level.md), therefore reduces to zero. Since $`w\in T`$, the congruence gives $`r_w(d)=I_J`$ at every chosen $`w`$. Thus $`\rho(d)=1`$ by [Definition A.630](../definitions/grh_filling_reduction.md), and $`\rho(k)=\rho(l)`$. We have proved

```math
\rho(k)=\rho(l)\quad\Longleftrightarrow\quad\lambda(k)^{-1}\lambda(l)\in K_g.
```

By admissibility ([Definition A.665](../definitions/grh_filling_is_admissible.md)), $`\rho`$ is surjective. Choose $`\sigma_s\in K`$ with $`\rho(\sigma_s)=\iota_i(s)`$ for each $`s\in G_i`$, and write $`p_s=\lambda(\sigma_s)\in K_0`$ by [Lemma A.629](grh_mem_lat_stabilizer_iff.md). If $`p_sK_g`$ and $`p_tK_g`$ intersect, then $`p_s^{-1}p_t\in K_g`$. The equivalence gives $`\iota_i(s)=\iota_i(t)`$, hence $`s=t`$.

Use the unitary group convention in [Definition A.48](../definitions/grh_u_sign.md) and put

```math
G=U(J_{\mathrm{lat}})=\{w\in\mathrm{GL}_J(A):w^\dagger J_{\mathrm{lat}}w=J_{\mathrm{lat}}\}.
```

This is a locally compact second-countable group. The unitary equation defines a closed matrix locus over $`A`$, and the inverse there is $`J_{\mathrm{lat}}^{-1}w^\dagger J_{\mathrm{lat}}`$. The subgroup $`K_0`$ is compact and open. In the coordinates $`w\mapsto(w,w^{-1})`$ it is the closed subset of pairs of matrices over the compact ring $`R`$ satisfying the inverse and unitary equations. The condition that both matrices have entries in $`R`$ is open in $`G`$ ([Definition A.177](../definitions/grh_integral_place.md) and [Lemma A.52](grh_unitary_level_one.md)). Since $`g`$ is a unit of $`A`$, $`gR`$ is open in $`A`$. The congruence condition in [Definition A.50](../definitions/grh_unitary_level.md) therefore makes $`K_g`$ an open subgroup of $`K_0`$ containing the identity.

The group measure $`\mu`$ is the descending convolution of the factors $`\eta_l*\theta_l`$ for $`l=\varrho+1,\ldots,0`$ ([The group measure of a level](../definitions/grh_group_measure.md) and [Descending convolution of consecutive measures](../definitions/grh_desc_conv.md)). For $`l<\varrho`$, the Heisenberg parameter map is continuous by its matrix formula ([Heisenberg element at a given floor](../definitions/grh_heisenberg_elem.md)). Its source measure gives mass $`1`$ to the product of the integral coordinate module and $`A^-\cap R`$, where $`A^-=\{a\in A:\bar a=-a\}`$. Thus $`\eta_l(G)>0`$ ([Heisenberg measures on the split unitary group](../definitions/grh_heisenberg_measure.md)). The Weyl factor $`\omega_l`$ is the pushforward of a measure whose density is a power of the place modulus ([Weighted Pushforward Measure of the Inverse Weyl Element](../definitions/grh_weyl_law.md)). The unit locus is conull and has positive volume, and the modulus takes values in $`(0,\infty)`$ on units by multiplicativity ([Definition A.177](../definitions/grh_integral_place.md)). The Weyl map is Borel by its continuous formula on the open unit locus and its constant formula elsewhere ([Weyl element at a single floor](../definitions/grh_floor_weyl.md)). Thus $`\omega_l(G)>0`$. These parameter measures are $`\sigma`$-finite because the additive Haar measures are on locally compact second-countable groups and the Weyl density is finite almost everywhere. Their measurable pushforwards are $`s`$-finite. For $`l\ge\varrho`$, $`\eta_l=\delta_1`$.

The two remaining floor measures are $`\theta_\varrho=\theta`$ and $`\theta_{\varrho+1}=\mu_H`$. The standard lattice-level conditions in [Lemma A.685](grh_exists_is_filling_level.md) and the [Lattice level at an integral place](../definitions/grh_is_lattice_level.md) give $`F.\mathrm{box}=K_0`$, $`\theta(K_0)\ge\mathrm{vol}(R^\times)>0`$, and $`\mu_H(K_0)=1`$. Here $`R^\times=\prod_{w\in T}\mathcal O_w^\times`$ is a nonempty open subset of $`A`$. Both measures are $`s`$-finite by the [Level data for a Hermitian form](../definitions/grh_level_2.md). For $`s`$-finite measures on $`G`$, multiplication is Borel, convolution is $`s`$-finite, and

```math
(\alpha*\beta)(G)=\int_G\beta(G)\,d\alpha=\alpha(G)\beta(G).
```

It follows that every $`\theta_l=\omega_l*\eta_l`$ with $`l<\varrho`$ has positive total mass, as does each factor $`\eta_l*\theta_l`$. Starting with $`\delta_1`$ and iterating the identity through the finite descending convolution gives $`\mu(G)>0`$.

The result [The group measure of a level is right invariant](grh_is_mul_right_invariant_group_measure.md) assumes a commutative ring with involution, topology, measure space and place structure, a finite auxiliary index set, and a Hermitian invertible split form. For a [Level data for a Hermitian form](../definitions/grh_level_2.md) $`F`$ with these data, the full convolution $`\mathsf M_F=\mathsf m_{0,\varrho+2}`$ is invariant under right multiplication by every element of the unitary group. The standard-level box bound (The box of a standard level has group measure at most $`1+2^{-n}`$ [↗](grh_group_measure_box_set_le.md)) assumes a semilocal field with involution, an integral place structure $`P`$, a finite auxiliary index set $`\iota`$, a Hermitian invertible split form, and a standard level $`F`$ of parameter $`m+1`$. It gives $`\mathsf M_F(F.\mathrm{box})\le 1+2^{-(\varrho+1)}`$. Standardness ([Standard lattice level at an integral place](../definitions/grh_is_std_level.md)) consists of the lattice-level conditions, the bounds

```math
\zeta_R(m)^{\varrho+1}\le 1+2^{-(\varrho+1)},\qquad
m<9(\varrho+1),\qquad 13(\varrho+1)\le|\iota|,
```

and the existence of a bi-invariant Haar measure on the unitary group.

Here $`A`$ carries the product topology, Borel structure, product additive Haar measure normalized on $`R`$, and the involution transported between conjugate places. [Lemma A.685](grh_exists_is_filling_level.md) supplies the [Semilocal field structure](../definitions/grh_semilocal_field.md) and the integral place structure, hence also the underlying place structure ([Definition A.177](../definitions/grh_integral_place.md)). It gives $`F`$ for the middle lattice form $`T^{\mathrm{lat}}_S(A)`$ with split matrix $`J_{\mathrm{lat}}`$, a finite auxiliary index set of size $`\max\{|\kappa|-(6\varrho+13),0\}`$, and parameter $`m+1=3\varrho+6`$. It supplies the basis and measure data of the level, the lattice-level conditions including $`F.\mathrm{box}=K_0`$, the three numerical bounds, and a bi-invariant Haar measure $`\lambda_H`$ on $`G`$ ([Definition A.684](../definitions/grh_is_filling_level.md)). Thus both results apply to the same full convolution $`\mu`$, giving right invariance and $`\mu(K_0)\le 1+2^{-(\varrho+1)}<\infty`$.

Set $`m_0=\mu(K_0)`$ and $`h_0=\lambda_H(K_0)\in(0,\infty)`$, using compactness and openness of $`K_0`$. The disjoint open right cosets $`K_0y`$ are at most countably many by second countability. Right invariance gives each coset mass $`m_0`$ for $`\mu`$ and $`h_0`$ for $`\lambda_H`$. Both measures are therefore $`\sigma`$-finite. Also $`m_0>0`$, since $`m_0=0`$ would imply $`\mu(G)=0`$.

For a Borel set $`B\subseteq G`$, integrate $`\mathbf1_{K_0}(x)\mathbf1_B(xy)`$ against $`\mu(dx)\lambda_H(dy)`$. Integrating over $`y`$ first gives $`m_0\lambda_H(B)`$ by left invariance of $`\lambda_H`$. By Tonelli's theorem, we can integrate over $`x`$ first and substitute $`z=xy`$ using right invariance of $`\mu`$. The same integral then equals

```math
\int_G\mathbf1_B(z)
\left(\int_G\mathbf1_{K_0}(zy^{-1})\,d\lambda_H(y)\right)\,d\mu(z)
=h_0\mu(B),
```

because $`zy^{-1}\in K_0`$ exactly when $`y\in K_0z`$, which has $`\lambda_H`$-mass $`h_0`$. Hence $`\mu=(m_0/h_0)\lambda_H`$, a positive finite multiple of bi-invariant Haar measure. Since $`K_g`$ is nonempty and open and lies in $`K_0`$, and left translation preserves $`\mu`$,

```math
0<m_g:=\mu(K_g)\le m_0<\infty,\qquad \mu(p_sK_g)=m_g.
```

Write $`\sigma(u)`$ for the simple-root sum in the local lattice basis. The [Bessel phase at an integral place](../definitions/grh_integral_place_phase.md) $`\phi(w)`$ is zero if no local Bessel unipotent $`u`$ satisfies $`u^{-1}w\in K_g`$, and equals $`\psi_P(g^{-1}\sigma(u))`$ otherwise. If $`u,u'`$ are two witnesses, then $`v=u^{-1}u'=(u^{-1}w)(u'^{-1}w)^{-1}`$ belongs to the unipotent subgroup and to $`K_g`$. The unipotent subgroup lies in the Bessel frame subgroup at floor $`\varrho+1`$ (The Bessel unipotent subgroup is contained in every $`Q_l`$ [↗](grh_mem_unitri_group_of_mem_bessel_u.md)). Since $`u'=uv`$, [Additivity of the simple-root sum on the Bessel subgroup](grh_simple_root_sum_mul.md) gives $`\sigma(u')=\sigma(u)+\sigma(v)`$. The normalized simple-root integrality lemma for $`v\in K_g`$ gives $`g^{-1}\sigma(v)\in R`$ ([The normalized simple-root sum lies in the level subring](grh_inv_mul_simple_root_sum_mem.md)). Self-duality, tested at $`1\in R`$, gives $`\psi_P(g^{-1}\sigma(v))=1`$ ([Definition A.177](../definitions/grh_integral_place.md)). The character law then gives the same phase for both witnesses.

Right multiplication by $`h\in K_g`$ leaves the witness set unchanged. Thus $`\phi`$ is constant on each open coset $`wK_g`$ and is continuous, with $`|\phi|\le 1`$. Set

```math
f(w)=\int_{K_0}\phi(ywy^{-1})\,d\mu(y),\qquad Z_s=f(p_s).
```

The integral exists because the integrand is continuous and bounded by one and $`m_0`$ is finite. Dominated convergence gives continuity of $`f`$. By [Lemma A.51](grh_unitary_level_one_le_normalizer.md), $`K_0`$ normalizes $`K_g`$, so $`y(wh)y^{-1}=(ywy^{-1})(yhy^{-1})`$ gives $`f(wh)=f(w)`$. The [The floor-zero integral of a conjugated phase](../definitions/grh_floor_zero_form.md) $`\mathcal Q_F^0(K_0)`$ is the integral of $`|f|^2`$ against $`\mu`$. Restricting it to the disjoint cosets gives

```math
m_g\sum_{s\in G_i}|Z_s|^2\le \mathcal Q_F^0(K_0).
```

Let $`n=\varrho+1`$, $`k=|\kappa|`$, and $`\eta=\mathrm{vol}(R\setminus R^\times)`$. The [Main-term bound for the floor-zero integral of an intermediate group](grh_gap_floor_zero_form_le_main_term.md) applies over a semilocal field $`A`$ with a ring involution and integral place structure $`P`$. Its other data are a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$ ([Shape of a Hermitian Space with a Distinguished Index](../definitions/grh_shape_2.md)), a finite auxiliary index set, a form for $`\mathfrak s`$ with Hermitian invertible split Gram matrix, and a standard level $`F`$ of parameter $`m+1`$ for that form. Let $`K_0^F`$ be the integral unitary subgroup over $`R=P.R`$, let $`K_g^F`$ be its principal congruence subgroup at the distinguished unit $`g_F`$, and let $`\mathsf M_F`$ be the group measure of $`F`$. For every subgroup $`Z`$ with $`K_g^F\le Z\le K_0^F`$ and every $`t\in\mathbb N`$ with $`t+10^{10}n^4\le k`$, the theorem gives the bound in $`[0,\infty]`$

```math
\mathcal Q_F^0(Z)
\le \mathsf M_F(Z)\,\mathsf M_F(K_g^F)
\left(\mathsf M_F(Z)+
\mathrm{vol}(P.R\setminus P.\mathrm{intUnits})^{t+1}\,2^{-n}\right).
```

Thus $`t`$ controls the power on the nonunit volume subject to the stated rank inequality. The theorem forms its gauge from standardness.

Here the finite product $`A`$ with its CM involution and $`P`$ supplies the ambient structures. The form for $`\mathfrak s`$ is $`T^{\mathrm{lat}}_S(A)`$ with the Hermitian invertible split matrix $`J_{\mathrm{lat}}`$ above. [Lemma A.685](grh_exists_is_filling_level.md) supplies the finite auxiliary index set of size $`\max\{k-(6\varrho+13),0\}`$ and the standard level of parameter $`m+1=3\varrho+6`$, with its lattice conditions, the zeta and rank bounds, and the bi-invariant Haar measure required by standardness ([Definition A.684](../definitions/grh_is_filling_level.md)). Its distinguished unit is $`g_F=g`$. With $`P.R=R`$ and this split matrix, $`K_0^F=K_0`$ and $`K_g^F=K_g`$ by [Definition A.50](../definitions/grh_unitary_level.md). Hence $`Z=K_0`$ is intermediate. The filling bounds ([Definition A.612](../definitions/grh_filling_2.md)) give $`10^{10}n^4\le n^6\le n^7\le k`$, so $`t=0`$ is admissible.

Both integrations in the theorem use $`\mathsf M_F=\mathsf m_{0,\varrho+2}=\mu`$. The inner measure for $`Z=K_0`$ is $`\mu|_{K_0}`$, and the character and modulus in the theorem's phase are $`\psi_P`$ and $`g_F=g`$. Its phase therefore equals $`\phi`$ by the witness calculation above, and its floor-zero integral is $`\int_G|f(w)|^2\,d\mu(w)`$ ([The floor-zero integral of a conjugated phase](../definitions/grh_floor_zero_form.md)). The accompanying volume is the additive Haar measure on $`A`$ with $`\mathrm{vol}(P.R)=1`$ ([Definition A.177](../definitions/grh_integral_place.md)). Since $`P.\mathrm{intUnits}`$ is the image of $`R^\times`$ in $`A`$ ([Definition A.179](../definitions/grh_integral_place_int_units.md)), the error factor at $`t=0`$ is exactly $`\eta 2^{-n}`$. Substituting $`\mathsf M_F(Z)=m_0`$ and $`\mathsf M_F(K_g^F)=m_g`$ gives

```math
\mathcal Q_F^0(K_0)\le m_0m_g\bigl(m_0+\eta 2^{-n}\bigr).
```

Since $`\mathrm{vol}(R)=1`$, we have $`\eta\le 1`$. The definition of $`T`$ allows [Lemma A.566](grh_volume_nonunits_le.md) to give $`2\le b^9`$ and $`\eta\le b^{-9}`$. The [standard-level lower mass bound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/TopFloor.lean#L207-L213) states that $`2\le B`$ and $`\mathrm{vol}(P.R\setminus P.\mathrm{intUnits})\le B^{-1}`$ imply $`2^{-n}\le\mathsf M_F(K_0^F)`$. Apply it with $`B=b^9`$ to get $`2^{-n}\le m_0`$. All masses on the right are finite. Divide by $`m_g>0`$ and apply $`\eta 2^{-n}\le m_0`$ to obtain

```math
\sum_{s\in G_i}|Z_s|^2\le 2m_0^2.
```

The sets $`\mathcal C`$ and $`I`$ are finite by [Definition A.657](../definitions/grh_column_dim.md). For $`r\in G_{\mathrm{res}}`$, use the diagonal coordinate of the full amplitude sum in the statement and put

```math
M(r)=\sum_{(c,a)\in\mathcal C\times I}\frac{A_{\mathcal B}(c,r^{-1},c)_{a,a}}{\nu}.
```

We show that $`M(\rho(l))=D_c\phi(\lambda(l))`$ for any $`l\in K`$ whose reduction is the identity in factor $`i+1`$, with addition modulo $`2`$.

Before considering local witnesses, identify $`\mathcal B`$ with the subgroups in the cited criteria. Write $`G_S(E)`$ for the rational unitary group of the split Gram matrix with $`\varrho`$ hyperbolic pairs and middle block $`\mathrm{diag}(I_\kappa,-N_S)`$ ([Definition A.619](../definitions/grh_filling_g_2.md)). This is the ambient group of $`\mathcal B`$, of the stability definition and lemma, and of the amplitude sums. Let $`\ell`$ and $`\mathrm{fl}`$ be the level and floor functions on $`J`$ ([Definition A.57](../definitions/grh_fi_level.md) and [Floor of a Bessel basis index](../definitions/grh_floor_of.md)). With $`n=\varrho+1`$, the frame columns are $`f_a=e_{a+1}`$ for $`a<\varrho`$ and $`f_\varrho=z`$. For $`j=f_a`$ we have $`\mathrm{fl}(j)=\ell(j)=a<n`$. For $`j\in\kappa`$ we have $`\mathrm{fl}(j)=n`$, and for $`j=e^*_{a+1}`$ with $`a<\varrho`$ we have $`\ell(j)=2\varrho-a\ge n`$. Thus $`\max\{\mathrm{fl}(j),\ell(j)\}<n`$ holds exactly for the frame columns, on which $`\ell(f_a)=a`$. For $`g'\in G_S(E)`$, the condition

```math
g'_{ij}=\delta_{ij}
\quad\text{whenever}\quad
\ell(j)\le\ell(i)\ \text{and}\ \max\{\mathrm{fl}(j),\ell(j)\}<n
```

therefore says exactly that $`g'_{i,f_a}=\delta_{i,f_a}`$ whenever $`a\le\ell(i)`$. This is unitriangularity on $`(e_1,\ldots,e_\varrho,z)`$, the condition defining $`\mathcal B`$. Over $`E`$ with middle form $`\mathrm{diag}(I_\kappa,-N_S)`$, [Lemma A.568](grh_mem_bessel_s_iff_frame_image.md) identifies this condition with membership in the Bessel subgroup $`\mathsf S`$. The [Entrywise criterion for membership in the unitriangular subgroup](grh_mem_unitri_group.md) at floor $`n`$, where its alternative inequality $`n<n`$ is false, also identifies it with membership in $`Q_n`$. Thus the set $`B`$ of [Lemma A.677](grh_is_stable_bessel_s.md), $`Q_n`$, $`\mathsf S`$, and $`\mathcal B`$ are the same subset of $`G_S(E)`$, by the equivalences just proved. Likewise, the subgroup $`U`$ of that lemma consists of the matrices with $`g'_{ij}=\delta_{ij}`$ whenever $`\ell(j)\le\ell(i)`$. By the [Entrywise criterion for membership in the Bessel unipotent subgroup](grh_mem_bessel_u.md), this is the subgroup $`U_S(E)`$ of block upper unitriangular matrices in [Definition A.676](../definitions/grh_filling_is_stable.md). [Lemma A.677](grh_is_stable_bessel_s.md) now gives

```math
u^{-1}\gamma u'\in\mathcal B\quad\Longleftrightarrow\quad\gamma\in\mathcal B
\qquad
(u,u'\in U_S(E),\ \gamma\in G_S(E)).
```

This is stability under left and right Bessel unipotent translations in the sense of [Definition A.676](../definitions/grh_filling_is_stable.md).

Suppose a local Bessel unipotent witness $`u_0`$ for $`\lambda(l)`$ exists, so $`u_0^{-1}\lambda(l)\in K_g`$. Since $`l\in K`$, the stabilizer criterion ([Lemma A.629](grh_mem_lat_stabilizer_iff.md)) gives $`\lambda(l)\in K_0`$. Hence $`u_0=\lambda(l)(u_0^{-1}\lambda(l))^{-1}\in K_0`$. Let $`\iota_T:A\to\mathbb A_{E,f}`$ be extension by zero ([Extension by zero from a finite product of local fields to the finite adeles](../definitions/grh_adele_of_local.md)). This is a non-unital ring homomorphism, commutes with conjugation because $`T`$ is stable under conjugation ([Extension by zero commutes with complex conjugation](grh_adele_of_local_star.md)), and satisfies $`\lambda\circ\iota_T=\mathrm{id}_A`$. Apply these maps entrywise, put $`Z=u_0-I_J`$, and set

```math
u=I_J+\iota_T(Z).
```

The component of $`u`$ at each place of $`T`$ is that of $`u_0`$, and the component at every other place is $`I_J`$. Componentwise multiplication shows that $`I_J+\iota_T(u_0^{-1}-I_J)`$ is a two-sided inverse. For an adelic matrix $`X`$ and a matrix $`Y`$ over $`A`$, both sides of each identity

```math
X\iota_T(Y)=\iota_T(\lambda(X)Y),\qquad
\iota_T(Y)X=\iota_T(Y\lambda(X))
```

agree on $`T`$ and vanish outside $`T`$. Also $`\lambda(J_f)=J_{\mathrm{lat}}`$ by [Lemma A.616](grh_map_split_gram_lat_middle.md). Consequently,

```math
\begin{aligned}
u^\dagger J_f u-J_f
&=\iota_T\bigl(Z^\dagger J_{\mathrm{lat}}+J_{\mathrm{lat}}Z+Z^\dagger J_{\mathrm{lat}}Z\bigr)\\
&=\iota_T\bigl(u_0^\dagger J_{\mathrm{lat}}u_0-J_{\mathrm{lat}}\bigr)=0.
\end{aligned}
```

The unitary-membership criterion ([Membership in the unitary subgroup of a matrix](grh_mem_u.md)) puts $`u`$ in the finite adelic unitary group in lattice coordinates, and $`\lambda(u)=u_0`$. Both $`u`$ and $`u^{-1}`$ are the identity off $`T`$, hence integral there, and $`u_0\in K_0`$. [Lemma A.629](grh_mem_lat_stabilizer_iff.md) then gives $`u\in K`$. The [Entrywise criterion for membership in the Bessel unipotent subgroup](grh_mem_bessel_u.md) over $`A`$ gives $`Z_{ij}=0`$ whenever $`\ell(j)\le\ell(i)`$. Extension by zero preserves these zeros, so $`u_{ij}=\delta_{ij}`$ there and $`u`$ is finite-adelic Bessel unipotent. Since $`\lambda(u)^{-1}\lambda(l)=u_0^{-1}\lambda(l)\in K_g`$, the reduction equivalence gives $`\rho(u)=\rho(l)`$.

The frame entries $`u_{f_a,f_{a+1}}`$ are off the diagonal, so they equal $`\iota_T((u_0)_{f_a,f_{a+1}})`$. By additivity the adelic simple-root sum is $`\sigma(u)=\iota_T(\sigma(u_0))`$. Let $`g_{\mathbb A}`$ be the finite idele of $`q_0q_1`$. The unit condition in [Definition A.684](../definitions/grh_is_filling_level.md) gives $`\lambda(g_{\mathbb A}^{-1})=g_F^{-1}=g^{-1}`$. The [Extension by zero commutes with multiplication by a finite adele](grh_adele_of_local_eval_places_mul.md) then gives $`g_{\mathbb A}^{-1}\sigma(u)=\iota_T(g^{-1}\sigma(u_0))`$. The filling-level character condition in [Definition A.684](../definitions/grh_is_filling_level.md) gives $`\psi_P=\psi_S\circ\iota_T`$ ([Definition A.636](../definitions/grh_char_on_places.md)). Hence by [Definition A.674](../definitions/grh_unipotent_char.md),

```math
\chi_S^{\mathrm{unip}}(u)
=\psi_S\bigl(g_{\mathbb A}^{-1}\sigma(u)\bigr)
=\psi_P\bigl(g^{-1}\sigma(u_0)\bigr)
=\phi(\lambda(l)).
```

The last equality uses the independence of the Bessel phase from the choice of witness proved above.

The Weil data supply a primitive $`5040`$th root of unity ([Definition A.85](../definitions/grh_weil_data.md)), so $`E`$ is stably unramified ([Definition A.111](../definitions/grh_stably_unram.md)). By [Definitions A.668](../definitions/grh_amplitude_sum.md) and [A.656](../definitions/grh_terms_over.md), the matrix $`A_{\mathcal B}(c,r,c')`$ is the full-side sum $`A_{S,\mathrm{full},\mathcal B}(c,r,c')`$. Its index set consists of the $`\gamma\in\mathcal B`$ whose term position $`h_c^{-1}\gamma_fh_{c'}`$ lies in $`K`$ with reduction $`r`$. Apply [Lemma A.675](grh_amplitude_sum_bessel_u_mul.md) to the stable set $`\mathcal B`$ and the admissible filling $`S`$ on the full side, with left multiplier $`1\in K`$, right multiplier $`u\in K`$, initial residue $`1`$, and both classes equal to $`c`$. Both multipliers are finite-adelic Bessel unipotent. We have $`\rho(1)=1`$, $`\rho(u)=\rho(l)`$, and $`\chi_S^{\mathrm{unip}}(1)=\psi_S(0)=1`$ because the simple-root entries of $`I_J`$ vanish. The law therefore gives

```math
A_{\mathcal B}(c,\rho(l)^{-1},c)=\chi_S^{\mathrm{unip}}(u)\,A_{\mathcal B}(c,1,c).
```

The character in this law is $`v\mapsto\psi_S(g_{\mathbb A}^{-1}\sigma(v))`$, which is $`\chi_S^{\mathrm{unip}}`$. [Lemma A.678](grh_amplitude_sum_bessel_s_one.md) uses the rational Bessel subgroup defined by unitriangularity on the full frame, which is $`\mathcal B`$. It gives every diagonal entry of $`A_{\mathcal B}(c,1,c)`$ as $`\nu>0`$ ([Lemma A.641](grh_unip_covolume_pos.md)). The sum defining $`M`$ has $`|\mathcal C|\,|I|=D_c`$ terms ([Definition A.657](../definitions/grh_column_dim.md)), each equal to $`\chi_S^{\mathrm{unip}}(u)\nu/\nu`$. Therefore $`M(\rho(l))=D_c\phi(\lambda(l))`$.

If there is no witness, suppose a rational $`\gamma\in\mathcal B`$ contributes to the sum at $`(c,\rho(l)^{-1},c)`$. By [Definition A.656](../definitions/grh_terms_over.md), its term position $`q=h_c^{-1}\gamma_fh_c`$ belongs to $`K`$ with $`\rho(q)=\rho(l)^{-1}`$. Over $`E`$ the middle form $`\mathrm{diag}(I_\kappa,-N_S)`$ ([Definition A.619](../definitions/grh_filling_g_2.md)) is Hermitian because it has rational entries, and it is invertible because $`N_S`$ is a nonzero rational prime. Its split form is then Hermitian and invertible because the outer blocks are identity pairings. Put $`\tau=1/2`$, so $`\tau+\bar\tau=1`$, and note that $`N_S`$ is a unit of $`E`$. Since $`\gamma\in\mathcal B=\mathsf S=Q_{\varrho+1}`$, [Lemma A.157](grh_exists_bessel_u_mul_to_bessel_h.md), applied over $`E`$ with this $`\tau`$ and $`N=N_S`$, writes $`\gamma=u_E\iota_{\mathfrak s,N_S}(\delta)`$ with $`u_E`$ Bessel unipotent and $`\delta\in U(I_\kappa)(E)`$.

Put $`d_c=\tilde c\in U(I_\kappa)(\mathbb A_{E,f})`$, $`z_c=d_c^{-1}\delta_f d_c`$, and $`h=\iota^{\mathrm{lat}}(z_c)`$. The finite adelic map is multiplicative, $`h_c=\iota^{\mathrm{lat}}(d_c)`$, and $`(\iota_{\mathfrak s,N_S}(\delta))_f=\iota^{\mathrm{lat}}(\delta_f)`$ by [Lemma A.652](grh_rat_to_fin_to_bessel_h.md). The term-position formula ([Definition A.653](../definitions/grh_term_position.md)) and the homomorphism property of $`\iota^{\mathrm{lat}}`$ give

```math
\begin{aligned}
q&=h_c^{-1}(u_E)_f\,\iota^{\mathrm{lat}}(\delta_fd_c)\\
 &=h_c^{-1}(u_E)_f\,\iota^{\mathrm{lat}}(d_c)\,\iota^{\mathrm{lat}}(z_c)
 =h_c^{-1}(u_E)_fh_c\,h.
\end{aligned}
```

It follows that

```math
qh^{-1}=h_c^{-1}(u_E)_fh_c.
```

The finite adelic embedding preserves the block unitriangular entry conditions. The lattice basis change ([Definition A.644](../definitions/grh_lat_basis.md)) is block diagonal for the level blocks ([Definition A.57](../definitions/grh_fi_level.md)), with the middle block at level $`\varrho`$. Conjugation by it preserves upper block triangularity and identity diagonal blocks. Thus $`(u_E)_f`$ is Bessel unipotent by the [Entrywise criterion for membership in the Bessel unipotent subgroup](grh_mem_bessel_u.md). The middle embeddings $`\iota^{\mathrm{lat}}(k)`$ fix every $`e_a`$, every $`e^*_a`$, and $`z`$ ([Lemma A.651](grh_incl_h_fin_mem_bessel_h.md)). These are exactly the columns $`j`$ with $`\mathrm{fl}(j)<\varrho+1`$, so the [Entrywise criterion for membership in the floor subgroup](grh_mem_floor_group.md) puts $`h_c^{\pm1}`$ and $`h`$ in $`H_{\varrho+1}`$. The [Inclusion of the floor subgroup into the unitriangular subgroup at the same floor](grh_mem_unitri_group_of_mem_floor_group.md) puts $`h_c^{-1}`$ in $`Q_{\varrho+1}=\mathsf S`$. Apply [The Bessel subgroup normalizes the unipotent subgroup](grh_bessel_s_le_normalizer_bessel_u.md) with $`s=h_c^{-1}`$ and $`y=(u_E)_f`$. It gives that $`qh^{-1}=h_c^{-1}(u_E)_fh_c`$ is Bessel unipotent. Apply [Lemma A.91](grh_mem_unitary_level_of_bessel_u_mul.md) to the unipotent–middle product $`q=(qh^{-1})h`$ over $`\mathbb A_{E,f}`$, with subring $`\widehat{\mathcal O}_E`$ and unit $`1`$. The congruence condition at unit $`1`$ is automatic, so the level subgroup is $`K`$. It follows that $`h\in K`$.

Since $`\rho(q)=\rho(l)^{-1}`$ and $`\rho(l)`$ is the identity in factor $`i+1`$ modulo $`2`$, $`q`$ reduces to the identity at every chosen place of that factor. Apply [Lemma A.89](grh_bessel_h_apply_eq_or.md) with $`u=qh^{-1}\in\mathsf U`$ and $`h\in H_{\varrho+1}`$. Each entry $`h_{ab}`$ equals $`q_{ab}`$ or $`\delta_{ab}=(I_J)_{ab}`$. [Lemma A.631](grh_reduction_apply_congr.md), applied to $`h,q\in K`$ or to $`h,I_J\in K`$, shows that at every chosen place in that factor the $`(a,b)`$ entry of the reduction of $`h`$ equals that of $`q`$ or of $`I_J`$. Both equal $`\delta_{ab}`$, so $`h`$ reduces to the identity at each of those places. The element $`z_c`$ belongs to $`U(I_\kappa)(\mathbb A_{E,f})`$ as a product of unitary elements. Since $`h=\iota^{\mathrm{lat}}(z_c)\in K`$, the [Lattice stabilizer criterion for the finite adelic unitary embedding](grh_incl_h_fin_mem_lat_stabilizer.md) makes $`z_c`$ integral with integral inverse. [Lemma A.632](grh_reduction_incl_h_fin_eq_one_iff.md) shows that $`z_c`$ reduces to the identity at those places. Apply [Lemma A.567](grh_eq_one_of_reduce_at_eq_one.md) to $`\delta`$ and $`d_c^{-1}\delta_f d_c`$ with index set $`\kappa`$ and factor $`i+1`$ modulo $`2`$. The cardinality hypothesis holds with equality, and the Weil data supply the required primitive root. Thus $`\delta=1`$, whence $`z_c=1`$ and $`h=1`$. It follows that $`q=qh^{-1}`$ is Bessel unipotent, so $`q^{-1}\in K`$ is Bessel unipotent as well. Since $`\rho(q^{-1})=\rho(l)`$, the reduction equivalence gives $`\lambda(q^{-1})^{-1}\lambda(l)\in K_g`$. Entrywise restriction is a homomorphism into $`G`$ and sends identity entries to identity entries, so it preserves the entrywise unipotent conditions. Hence $`\lambda(q^{-1})`$ is a local Bessel unipotent witness for $`\lambda(l)`$, a contradiction. All the diagonal sums in this case are empty, giving $`M(\rho(l))=0=\phi(\lambda(l))D_c`$.

For $`y\in K_0`$, [Lemma A.622](grh_exists_to_places_eq.md) gives a finite adelic unitary element $`k_y`$ with $`\lambda(k_y)=y`$ whose entries and inverse entries are integral off $`T`$. Since $`\lambda(k_y)=y\in K_0`$, the stabilizer criterion ([Lemma A.629](grh_mem_lat_stabilizer_iff.md)) gives $`k_y\in K`$. For $`l=k_y\sigma_s k_y^{-1}`$, we have $`\lambda(l)=yp_sy^{-1}`$ and $`\rho(l)=\iota_i(\rho(k_y)_i s\rho(k_y)_i^{-1})`$. The identity for $`M`$ and conjugation invariance of the coefficients give, after reindexing,

```math
\sum_{s\in G_i}x_s M(\iota_i(s))=D_c\sum_{s\in G_i}x_s\phi(yp_sy^{-1}).
```

Integrating in $`y`$ over $`K_0`$ and dividing by $`m_0`$ makes the right side $`D_c m_0^{-1}\sum_s x_s Z_s`$.

Finally, $`s\mapsto |G_i|x_s`$ is a character by [Lemma A.92](grh_is_central_proj_is_char.md). Averaging an inner product realizes its representation as unitary, so $`x_{s^{-1}}=\overline{x_s}`$. Taking the identity coefficient in $`x^2=x`$ gives

```math
\sum_{s\in G_i}|x_s|^2=\sum_{s\in G_i}x_s x_{s^{-1}}=x_1=\mathrm{Re}x_1\le b^{-8}/2.
```

Cauchy–Schwarz now gives

```math
\left|\sum_{s\in G_i}x_s M(\iota_i(s))\right|
\le \frac{D_c}{m_0}\left(\frac{b^{-8}}{2}\right)^{1/2}(2m_0^2)^{1/2}
=b^{-4}D_c.
```

Here $`b>0`$ by the filling bounds ([Definition A.612](../definitions/grh_filling_2.md)) and $`m_0>0`$ as above. Since $`\mathrm{Re}z\le |z|`$ for every complex $`z`$, the definition of $`M`$ gives the stated bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Moments.lean#L40-L100)

```lean
/-- Let x be a central idempotent of ℂ[𝖦_i] with Re x(1) ≤ b⁻⁸/2. Then Re ∑_s x(s)·ν⁻¹∑_c tr
A_S(c,s⁻¹,c) ≤ b⁻⁴D_c, where A_S sums the amplitudes of terms in the Bessel subgroup. -/
lemma re_trace_besselS_le [WeilData E] {𝔰} (S : Filling E 𝔰) [ok : S.IsAdmissible] {i x} (hx :
  IsCentralProj x) (b : (x.coeff 1).re ≤ (S.b ^ 8)⁻¹ / 2) :
  (∑ s, x.coeff s * ∑ y : _ × _, S.amplitudeSum (S.ratMiddle E).besselS y.1
  (Pi.mulSingle i s)⁻¹ y.1 (y.2, y.2) / S.unipCovolume).re ≤ (S.b ^ 4)⁻¹ * S.columnDim := by
  let T := univ.biUnion fun p : Σ i, S.chosenPlaces i ↦ {p.2.1, star p.2.1}
  have : T.StarStable := ⟨by aesop⟩
  have := Fact.mk ((mem_integralOff T).2
    (idem_mul_mem_Ô.1 ((mul_comm ..).subst ((S.inv_gIdele_smul_mem_iff ⟨idem Tᶜ, idem_mem_Ô _⟩).2
    (by simp [reduceAboveG, -reduceAt_eq_zero]; grind [reduceAt_idem, star_idem, coe_star_Ô])))))
  have ⟨P, F, hF⟩ := S.exists_isFillingLevel T
  obtain ⟨G, B, σ, _⟩ := hF.reduction_eq_iff,
    hF.floorZeroForm_le_main_term ⟨_, unitaryLevel_le_unitaryLevel_one, le_rfl⟩ 0
    (by grind [S.pow_chain]), axiomOfChoice (ok.reduction_surjective <| Pi.mulSingle i ·)
  have z g := ENNReal.toReal_pos (unitaryLevel_open_compact.1 (g := g).measure_ne_zero _ (by simp))
    (hF.groupMeasure_ne_top unitaryLevel_le_unitaryLevel_one)
  grw [Level.floorZeroForm, ← setLIntegral_le_lintegral, lintegral_iUnion (fun s ↦
    measurable_const_mul (S.toPlaces T (σ s))⁻¹ (measurableSet_unitaryLevel (g := F.g))) fun s t n ↦
    Set.disjoint_left.2 fun z u ↦ mt (div_mem u.out) (by simp [← G, *]),
    ← setLIntegral_mono' (measurable_const_mul _ measurableSet_unitaryLevel) fun z e ↦ by
    rw [setIntegral_congr_fun measurableSet_unitaryLevel fun y a ↦ (phase_mul_of_mem_unitaryLevel
      (unitaryLevel_one_le_normalizer a (inv_mem e))).symm.trans (by rfl)], sdiff_le,
    SemilocalField.volume_O, hF.inv_two_pow_le_groupMeasure (volume_nonunits_le le_rfl)] at B
  grw [re_le_norm, ← mul_le_mul_iff_right₀ (z 1), ← norm_smul_of_nonneg, ← measureReal_def,
    ← sq_le_sq₀, ← setIntegral_const, ← setIntegral_congr_fun measurableSet_unitaryLevel (f := fun y
    ↦ S.columnDim * ∑ s, x.coeff s * phase F.g (y * S.toPlaces T (σ s) * y⁻¹)) fun y a ↦ ?_,
    integral_const_mul, integral_finsetSum _ fun s _ ↦
    ContinuousOn.integrableOn_compact unitaryLevel_open_compact.2 (by fun_prop)]
  simp [mul_pow]
  grw [norm_sum_le, norm_mul_le, sum_mul_sq_le_sq_mul_sq, (by simpa [by simpa [-Fintype.card_pi]
    using hx.isChar.apply_inv, x.coeff_mul_apply_left, Finsupp.sum_fintype, mul_conj',
    ← ofReal_pow] using (hx.1.eq ▸ b :) :), (by simpa [← sum_mul, ENNReal.toReal_sum, ← le_div_iff₀,
    z, ← two_mul] using (ENNReal.toReal_mono (by simp [ENNReal.mul_ne_top,
    hF.groupMeasure_ne_top unitaryLevel_le_unitaryLevel_one]) B) :)]
  have := (z F.g).ne'; simp [field, Measure.real]
  any_goals positivity
  obtain ⟨k, rfl, o, -⟩ := exists_toPlaces_eq y
  lift k to S.latStabilizer using mem_latStabilizer_iff.2 ⟨o, a⟩
  rw [← (MulAut.conj (S.reduction k i)).sum_comp]; simp [mul_sum]; congr with s
  let l := k * σ s * k⁻¹
  erw [hx.2, show _ * _ = S.toPlaces T l by simp [l], Pi.mulSingle, Function.update_eq_iff
    (g := S.reduction l).2 (by simp_all [l]), phase]
  split_ifs with hs
  · obtain ⟨⟨k, r, o⟩, b, e⟩ := exists_toPlaces_eq hs.choose, hs.choose_spec; rw [← r] at *
    lift k to S.latStabilizer using mem_latStabilizer_iff.2 ⟨o.1, by
      simpa using div_mem (mem_latStabilizer_iff.1 l.2).2 (unitaryLevel_le_unitaryLevel_one e)⟩
    simp [↓hF.psi_simpleRootSum_eq_unipotentChar, o, by simpa [(G ..).2 e] using
      (amplitudeSum_besselU_mul isStable_besselS (u := 1) (one_mem _)
      (o.2.1 b) · 1), amplitudeSum_besselS_one, S.unipCovolume_pos.ne', columnDim]
  have {c} : IsEmpty ↥(_ ∩ S.termsOver c (S.reduction l)⁻¹ c) :=
    ⟨fun ⟨_, a, k, e, f⟩ ↦ have ⟨_, hu, δ, _⟩ := exists_besselU_mul_toBesselH a; hs ?_⟩
  simp [amplitudeSum, tsum_empty]
  let y := c.out⁻¹ * stdEmbFin δ * c.out
  have f : k * (S.inclHFin y)⁻¹ ∈ besselU := by simpa [*, y, termPosition, ratToFin_toBesselH,
    mul_assoc] using hu.termPosition_mem_besselU _
  cases eq_one_of_reduceAt_eq_one le_rfl _ _ ((forall_congr'
    (S.reduction_inclHFin_eq_one_iff (mem_unitaryLevel_of_besselU_mul f (inclHFin_mem_besselH y)
    (unitaryLevel_one.ge (by simpa [latStabilizer] using k.2))).1 (i + 1))).1
    fun _ ↦ by ext a b; cases (besselH_apply_eq_or f (inclHFin_mem_besselH y) a b) <;> simp [*, l,
    reduction_apply_congr k, reduction_apply_congr 1, -Matrix.one_apply])
  exact ⟨_, (by simpa [y] using f : k⁻¹.1 ∈ besselU).map_mem_unitriangularOn _,
    (G k⁻¹ _).1 (by simp [*])⟩
```
