---
type: lemma
title: "Convolution bound for the inverse weight after a Weyl translation"
status: draft
source:
  kind: note
depends_on: [grh_ae_asc_conv_mem_unipotent_below, grh_unipotent_below_le_unitri_group, grh_exists_floor_group_mul_unipotent_below, grh_unitri_group_anti, grh_asc_conv_heisenberg_measure_invariant, grh_asc_conv_heisenberg_measure_dirac_comm, grh_weyl_elem_mul_left_comm, grh_asc_conv_heisenberg_measure_succ, grh_lintegral_heisenberg_measure_le, grh_set_l_integral_orthonormal_part_le, grh_has_fibre_bound_floor_volume, grh_head_entries_mem_of_size, grh_heisenberg_elem_mem_floor_unipotent, grh_sub_mem_of_size, grh_has_mat_size_one, grh_floor_weight_succ, grh_weyl_elem_succ, grh_unipotent_below_mul_vec_apply, grh_mem_unitri_group_of_mem_floor_group, grh_big_cell_measurable_and_conv_sfinite, grh_measurable_set_is_near, grh_is_near_mul_iff, grh_floor_weight_mul_left, grh_floor_weyl_mem_floor_group, grh_floor_weight_ne_zero_and_ne_top, grh_heisenberg_elem_mul_vec, grh_mem_unitri_group]
uses_definitions: [grh_is_near, grh_inv_weight, grh_weyl_elem, grh_asc_conv, grh_heisenberg_measure, grh_floor_modulus, grh_global_const, grh_floor_weight, grh_orthonormal_part, grh_fi_level, grh_weyl_on, grh_place_2, grh_split_gram, grh_bessel_index, grh_level_2, grh_gauge, grh_is_head, grh_close_pairs, grh_floor_values, grh_volume_exponent, grh_vecs_of_size, grh_floor_volume, grh_floor_weyl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.lintegral_mul_invWeight_le"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "98-135"
  statement_hash: "496a4db947db"
  proof_hash: "d04ab0f897a9"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$, with modulus $`\mathrm{mod}_A`$ and Haar measure $`\mathrm{vol}_{A^-}`$ on the skew-adjoint elements. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\kappa`$ finite and $`k_0\in\kappa`$, and let $`\iota`$ be a finite index set. Take $`m,j\in\mathbb N`$ and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$, and assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J=J_T`$ is Hermitian and invertible. Write $`G=\{g\in\mathrm{GL}(V):g^*Jg=J\}`$ for the unitary group on the full coordinate module $`V=A^{I_{\mathrm{Bessel}}}`$, where $`I_{\mathrm{Bessel}}`$ is the [basis index set](../definitions/grh_bessel_index.md). Write $`(e_a,e_a^*)`$ for the split hyperbolic pairs, indexed by $`0\le a<\varrho`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with box $`B_{\mathrm{box}}`$, positions $`C_{\mathrm{pos}}`$, ball $`\mathcal B_F`$ and unit $`g_F`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$. Put $`n=\varrho+1`$, let $`\Lambda`$ be the parameter of $`\Gamma`$, and write $`B_r`$ for its size sets.

Take $`x\in G`$, a sequence $`p:\mathbb N\to A^\times`$, a natural number $`b`$, a function $`\Phi:G\to[0,\infty]`$, and an s-finite measure $`\rho`$ on $`G`$, meaning a countable sum of finite measures. Assume $`j\le\varrho`$, that $`p`$ is a [head](../definitions/grh_is_head.md) of length $`j`$ for $`\Gamma`$, that $`x\in C_{\mathrm{pos}}`$, and that $`j\le b`$. The head condition means that the underlying element of $`\bigl(\prod_{a=0}^{r-1}p(a)\bigr)^{-1}`$ belongs to $`B_1`$ for every $`r\in\mathbb N`$ with $`r\le j`$. Write $`Q_r`$ for the subgroup of $`G`$ unitriangular on the first $`r`$ frame vectors and say that $`g`$ is [near](../definitions/grh_is_near.md) at $`r`$ when $`Q_rg`$ meets $`B_{\mathrm{box}}`$. Assume that $`\Phi(qg)=\Phi(g)`$ for every $`q\in Q_b`$ and $`g\in G`$, that $`\Phi(g)=0`$ whenever $`g`$ is not near at $`b`$, and that $`\Phi`$ is measurable.

Write $`w_j(p)=w_{T,j}(p)`$ for the [Weyl element](../definitions/grh_weyl_elem.md) sending $`e_a`$ to $`p(a)e_a^*`$ and $`e_a^*`$ to $`\overline{p(a)}^{-1}e_a`$ for $`a< j`$ and fixing the remaining basis vectors. Let $`\eta_a`$ be the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at $`a`$ and $`\eta_{< j}=\eta_0*\cdots*\eta_{j-1}`$ its [ascending convolution](../definitions/grh_asc_conv.md), with $`\eta_{<0}=\delta_1`$. For $`a<\varrho`$, $`\eta_a`$ is the pushforward of coordinate volume times $`\mathrm{vol}_{A^-}`$ under the floor-$`a`$ Heisenberg parametrization, whose vector parameter has coordinates on floors at least $`a+1`$ and whose scalar parameter is skew-adjoint. For $`a\ge\varrho`$, $`\eta_a=\delta_1`$. Convolution uses the product map $`(u,v)\mapsto uv`$.

Let $`\mathcal B^{(2)}`$ be the set of [close pairs](../definitions/grh_close_pairs.md), the set of $`(v,v')`$ with $`v\in \mathcal B_F`$ and $`g_F^{-1}(v-v')\in \mathcal B_F`$. For $`a<\varrho`$ and $`z\in G`$, the set of [floor values](../definitions/grh_floor_values.md) is

```math
\mathfrak g_a(z,zx)=\bigl\{v_{e_a^*}:v\in V,\ (z^{-1}v,(zx)^{-1}v)\in \mathcal B^{(2)},\ v_{e_c^*}=0\text{ for every }c< a\bigr\}.
```

With the [volume exponent](../definitions/grh_volume_exponent.md) $`s_F=\max\{|\iota|-(3n+1+m),0\}`$, let $`\check\wp_{r,x}(z)`$, the [inverse floor weight](../definitions/grh_inv_weight.md), be the reciprocal of $`\prod_{a<\min(r,\varrho)}\mathrm{vol}_A(\mathfrak g_a(z,zx))^{s_F}`$ when $`z`$ is near at $`r`$, and zero otherwise. Let $`\mathrm{mod}^{(a)}`$ be the [floor modulus](../definitions/grh_floor_modulus.md). For $`a<\varrho`$ and $`u\in A^\times`$, it is $`\mathrm{mod}^{(a)}(u)=\mathrm{mod}_A(u)^{|\kappa|+1+2(\varrho-a-1)}\mathrm{mod}_A(u)^{1/2}`$. Then

```math
\int_G^- \Phi(g)\check\wp_{j,x}\bigl(w_j(p)g\bigr)\,d(\eta_{< j}*\rho)(g)
\le
\left(\prod_{a=0}^{j-1}\mathrm{mod}^{(a)}(p(a)^{-1})\right)
\Lambda^{10^6n^3}\int_G^-\Phi(g)\,d\rho(g).
```

Here $`\Lambda^{10^6n^3}=C_\Gamma`$ is the [global constant](../definitions/grh_global_const.md) of $`\Gamma`$. All integrals and products in this inequality take values in $`[0,\infty]`$, with $`0\cdot\infty=0`$ and empty products equal to $`1`$.

## Proof

Write $`\mathcal N_{< r}`$ for the block-unipotent subgroup below floor $`r`$, $`H_r`$ for the subgroup fixing the basis below floor $`r`$, and $`w_r=w_r(p)`$. For this place and the Hermitian invertible $`J`$, the [s-finiteness of Heisenberg measures and ascending convolutions, parts 3 and 7](grh_big_cell_measurable_and_conv_sfinite.md) gives s-finiteness of every $`\eta_a`$ and $`\eta_{< r}`$, applying part 7 to the family from part 3. The place makes $`A`$ a locally compact Polish topological ring with continuous involution and its Borel measurable structure. The matrix topology on $`G`$ is second countable because the matrix index set is finite, and $`G`$ carries the corresponding Borel measurable structure. Multiplication and the action on $`V`$ are continuous, and inversion is continuous by $`z^{-1}=J^{-1}z^*J`$.

Apply [measurability of the near set at a level](grh_measurable_set_is_near.md) to $`F`$ at index $`r`$. The [entrywise criterion](grh_mem_unitri_group.md) for $`Q_r`$ expresses it as an intersection of closed entry equalities. The near set is $`Q_rB_{\mathrm{box}}`$, since $`Q_r`$ is closed under inversion. This product is closed because $`B_{\mathrm{box}}`$ is compact and $`G`$ is a topological group.

For $`d<\varrho`$, let the right multiplier $`t\in G`$ vary. Fix the coordinates of a witness $`v`$ at $`e_c^*`$ for $`c< d`$ to zero, and use the remaining coordinates as free variables. In these variables the conditions $`(z^{-1}v,(zt)^{-1}v)\in\mathcal B^{(2)}`$ define an open set, since both ball conditions are continuous preimages of the open ball. Projecting to $`(z,t,v_{e_d^*})`$ is an open coordinate projection. Its image is the set of triples $`(z,t,u)`$ with $`u\in\mathfrak g_d(z,zt)`$, so this set is open and measurable in the product Borel structure. Additive Haar measure on $`A`$ is $`\sigma`$-finite because $`A`$ is locally compact and second countable. Integrating the indicator in $`u`$ gives the measurable function $`(z,t)\mapsto\mathrm{vol}_A(\mathfrak g_d(z,zt))`$ by Tonelli.

Taking the natural powers and their finite product gives a jointly measurable floor weight. Fix $`t=x`$, take the extended nonnegative reciprocal, and restrict it to the Borel near set by multiplying by its indicator. This gives the measurable inverse weight $`\check\wp_{r,x}`$. The integrand $`(\nu,y)\mapsto\Phi(\nu y)\check\wp_{j,x}(w_j\nu y)`$ is jointly measurable by continuity of multiplication and left translation and measurability of $`\Phi`$. Thus Tonelli applies with $`\eta_{< j}`$ and $`\rho`$, both s-finite. Define

```math
I_r(y)=\int_G^- \check\wp_{r,x}(w_r\nu y)\,d\eta_{< r}(\nu).
```

By [almost-everywhere membership in the unipotent subgroup for ascending Heisenberg convolution](grh_ae_asc_conv_mem_unipotent_below.md), $`\nu\in \mathcal N_{< j}`$ for $`\eta_{< j}`$-almost every $`\nu`$. The [inclusion of the floor-truncated unipotent subgroup in every frame unitriangular subgroup](grh_unipotent_below_le_unitri_group.md) gives $`\mathcal N_{< j}\subseteq Q_b`$, so $`\Phi(\nu y)=\Phi(y)`$ for these $`\nu`$. The convolution formula, almost-everywhere congruence, and pulling out the constant $`\Phi(y)`$ therefore give

```math
\int_G^- \Phi(g)\check\wp_{j,x}(w_jg)\,d(\eta_{< j}*\rho)(g)
=\int_G^-\Phi(y)I_j(y)\,d\rho(y).
```

For $`y`$ near at $`b`$, choose $`\xi\in Q_b`$ such that $`g_0=\xi y\in B_{\mathrm{box}}`$. By [antitonicity of the unitriangular subgroups](grh_unitri_group_anti.md), $`\xi\in Q_j`$, and the [factorization into a floor subgroup and a unipotent subgroup](grh_exists_floor_group_mul_unipotent_below.md) gives $`\xi=\gamma u`$ with $`\gamma\in H_j`$ and $`u\in \mathcal N_{< j}`$. The equality $`\delta_\gamma*\eta_{< j}=\eta_{< j}*\delta_\gamma`$ from the commutation of [Dirac measures at floor subgroup elements with the ascending Heisenberg convolution](grh_asc_conv_heisenberg_measure_dirac_comm.md) permits replacing an integrated argument $`\nu\gamma`$ by $`\gamma\nu`$. Thus

```math
I_j(g_0)=\int_G^- \check\wp_{j,x}(w_j\gamma\nu u y)\,d\eta_{< j}(\nu)
=\int_G^- \check\wp_{j,x}(w_j\nu u y)\,d\eta_{< j}(\nu)=I_j(y).
```

For the second equality, $`\gamma`$ commutes with $`w_j`$ by [commutation of Weyl elements with the floor subgroup](grh_weyl_elem_mul_left_comm.md), and $`\gamma\in Q_j`$ since $`H_j\subseteq Q_j`$ [↗](grh_mem_unitri_group_of_mem_floor_group.md). For every $`\xi\in Q_j`$, the [left invariance of nearness](grh_is_near_mul_iff.md) preserves the near-set indicator, and the [left invariance of the floor weight](grh_floor_weight_mul_left.md) preserves the reciprocal factor with the right multiplier $`x`$ fixed. Thus the inverse weight is left invariant under $`Q_j`$, so $`\gamma`$ can be removed. The last equality follows from $`\eta_{< j}*\delta_u=\eta_{< j}`$ by the [two-sided invariance of ascending Heisenberg convolutions](grh_asc_conv_heisenberg_measure_invariant.md) and integration against right convolution by a Dirac measure. It is consequently enough to estimate $`I_j`$ on the box.

Set $`D=\Lambda^{10^6n^2}`$. We prove, for $`0\le r\le\varrho`$ and $`g_0\in B_{\mathrm{box}}`$, that whenever $`p`$ is a head of length $`r`$,

```math
I_r(g_0)\le D^r\prod_{a=0}^{r-1}\mathrm{mod}^{(a)}(p(a)^{-1}).
```

For $`r=0`$, the weight is the indicator of nearness at zero because the floor product is empty. Since $`\eta_{<0}=\delta_1`$, we have $`I_0(g_0)\le1`$.

Suppose the bound is proved for $`a`$ and $`a+1\le\varrho`$. Assume $`p`$ is a head of length $`a+1`$. The convolution identity [convolving the last Heisenberg measure on the left](grh_asc_conv_heisenberg_measure_succ.md) puts the new factor on the left. The function $`(h,\nu)\mapsto\check\wp_{a+1,x}(w_{a+1}h\nu g_0)`$ is jointly measurable by the inverse-weight argument above and continuity of multiplication. Since $`\eta_a`$ and $`\eta_{< a}`$ are s-finite, Tonelli gives

```math
I_{a+1}(g_0)=\int_G^-\left[\int_G^-\check\wp_{a+1,x}(w_{a+1}h\nu g_0)\,d\eta_a(h)\right]d\eta_{< a}(\nu).
```

Fix $`\nu\in \mathcal N_{< a}`$, which suffices for the outer integral. Let $`\mathsf O`$ be the [orthonormal part](../definitions/grh_orthonormal_part.md) of $`F`$, viewed as a map from $`A^\iota`$ to $`V`$, and use the Hermitian pairing $`\langle v,w\rangle=v^*Jw`$. Define $`\mathcal W\subseteq A^\iota`$ by requiring that $`\nu \mathsf Oc`$ have zero coordinates at every $`e_d`$ for $`d<\varrho`$ and that $`(g_0^{-1}\mathsf Oc,(g_0x)^{-1}\mathsf Oc)\in \mathcal B^{(2)}`$. In the close-pair axiom of the gauge use the box point $`g_0`$, the position $`x`$, and the matrix of the $`e_d`$-rows of $`\nu \mathsf O`$. This gives a measurable function $`\varphi:A^\iota\to[0,\infty]`$ such that

```math
\left(\mathrm{vol}_A\{\lambda^*c:c\in\mathcal W\}\right)^{-1}\le\varphi(\lambda),
\qquad
\int_{B_q^\iota}^-\varphi(\lambda)^{s_F}\,d\lambda
\le\Lambda^{99n(q+1)}
```

for every $`\lambda\in A^\iota`$ in the first inequality and every $`q\in\mathbb N`$ in the second. The integral uses coordinate volume, and $`B_q^\iota`$ is the set of [vectors of size](../definitions/grh_vecs_of_size.md) $`q`$.

Let $`u_a=(-\overline{p(a)})^{-1}\in A^\times`$, let $`q_0=20n+1`$, and put $`\Psi(v)=\varphi(\mathsf O^*Jv)^{s_F}`$. This function is measurable because the coordinate linear map and the power are measurable. The [uniform fibre bound for floor volume](grh_has_fibre_bound_floor_volume.md) at floor $`a+1`$ and size $`q_0`$ has constant $`\Lambda^{99n(q_0+6)}`$. Apply the [integral bound for the orthonormal coordinates under a fibre bound](grh_set_l_integral_orthonormal_part_le.md) with $`\lambda\mapsto\varphi(\lambda)^{s_F}`$ and use the preceding bound at $`q=q_0+4`$. It follows that

```math
\int_{B_{q_0}^I}^-\Psi(v)\,d\mathrm{vol}_{\ge a+1}(v)
\le M,
\qquad M=\Lambda^{99n(q_0+6)+99n(q_0+5)}.
```

Here $`I=I_{\mathrm{Bessel}}`$ and $`\mathrm{vol}_{\ge a+1}`$ is the [volume on the coordinates of floor at least](../definitions/grh_floor_volume.md) $`a+1`$.

We verify the pointwise premises of the [gauge bound for the lower integral against Heisenberg measure](grh_lintegral_heisenberg_measure_le.md) for the function $`h\mapsto \check\wp_{a+1,x}(w_{a+1}h\nu g_0)`$. Take a Heisenberg element $`h`$ of floor $`a`$ with parameters $`(v,\beta)`$, with $`v`$ extended by zero to $`V`$, and write $`z=w_{a+1}h\nu g_0`$. Suppose $`\check\wp_{a+1,x}(z)\ne0`$. Then $`z`$ is near at $`a+1`$. Since [the Heisenberg element at floor](grh_heisenberg_elem_mem_floor_unipotent.md) $`a`$ belongs to the floor unipotent subgroup, $`h\in H_a\cap \mathcal N_{< a+1}`$. The inclusion of the floor-truncated unipotent subgroup in the unitriangular subgroups puts both $`h\in\mathcal N_{< a+1}`$ and $`\nu\in\mathcal N_{< a}`$ in $`Q_{a+1}`$. Thus $`t_0=(h\nu)^{-1}`$ belongs to $`Q_{a+1}`$ and $`t_0(h\nu g_0)=g_0`$ is in the box. Apply the [size bound for a head entry, its inverse, and the corresponding dual column](grh_head_entries_mem_of_size.md) with box $`B_{\mathrm{box}}`$, group element $`h\nu g_0`$, correcting element $`t_0`$, and head $`\overline p`$. The box matrices have size $`1`$ by the gauge axioms. The inverse prefix products for $`\overline p`$ are the involutes of those for $`p`$, and $`B_1`$ is stable under involution, so $`\overline p`$ is a head of length $`a+1`$. The required nearness witness comes from nearness of $`z`$ because $`w_{a+1}(\overline p)^{-1}=w_{a+1}(p)`$, since pointwise involution inverts the Weyl element. The lemma puts $`\overline{p(a)}`$ and every entry of the $`e_a^*`$-column of $`t_0`$ in $`B_{10n}`$. The corresponding entries of the identity are also in $`B_{10n}`$, since [the identity matrix has every size](grh_has_mat_size_one.md). [Subtraction](grh_sub_mem_of_size.md) puts the column difference in $`B_{10n+1}`$ entry by entry. Negation preserves size, so multiplication by $`u_a^{-1}=-\overline{p(a)}`$ puts that difference in $`B_{20n+1}`$ entry by entry. Since $`t_0=\nu^{-1}h^{-1}`$ and $`\nu^{-1}\in \mathcal N_{< a}`$, this supplies the required witness for the size condition of the gauge bound against Heisenberg measure.

For its other pointwise premise, put $`z_0=w_a\nu g_0`$. By the [successor identity for Weyl elements](grh_weyl_elem_succ.md) and commutation of $`h\in H_a`$ with $`w_a`$, we have $`z=qz_0`$ with $`q=s_a(p(a))h`$, where $`s_a(p(a))`$ is the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`a`$. This element [belongs](grh_floor_weyl_mem_floor_group.md) to $`H_a`$, so $`q\in H_a\subseteq Q_a`$. Nearness of $`z`$ at $`a+1`$ implies nearness at $`a`$ since $`Q_{a+1}\subseteq Q_a`$.

The section $`\mathfrak g_a(z,zx)`$ is open by the argument above. Since $`0\in\mathcal B_F`$ by the level axioms, the zero vector witnesses both ball conditions and all the earlier coordinate conditions, so the section contains $`0`$. The first ball condition puts each witnessing vector in $`z\mathcal B_F`$. Thus the section is contained in the $`e_a^*`$-coordinate projection of $`z\overline{\mathcal B_F}`$, a compact set by continuity and the level's compact-closure condition. Haar measure is positive on nonempty open sets and finite on compact sets, so $`\mathrm{vol}_A(\mathfrak g_a(z,zx))`$ is positive and finite. Its $`s_F`$-th power is therefore positive and finite, as is the preceding weight at $`(z,zx)`$ by [positivity and finiteness of the floor weights](grh_floor_weight_ne_zero_and_ne_top.md) applied to $`F`$ at index $`a`$. We may consequently take the reciprocal of the product in [the floor weight at a successor index](grh_floor_weight_succ.md) factor by factor. Nearness at both indices and left invariance of the inverse weight under $`Q_a`$ give

```math
\check\wp_{a+1,x}(z)=\check\wp_{a,x}(z_0)\bigl(\mathrm{vol}_A \mathfrak g_a(z,zx)\bigr)^{-s_F},
```

where the last factor denotes the $`s_F`$-th power of the reciprocal.

Set $`\lambda=\mathsf O^*J(u_a^{-1}v)`$. We show that every $`\lambda^*c`$ with $`c\in\mathcal W`$ belongs to $`\mathfrak g_a(z,zx)`$. Take such a $`c`$ and set $`Y=w_{a+1}h\nu \mathsf Oc`$ and $`R=\nu \mathsf Oc`$. Cancellation gives $`z^{-1}Y=g_0^{-1}\mathsf Oc`$ and $`(zx)^{-1}Y=(g_0x)^{-1}\mathsf Oc`$, so this pair is in $`\mathcal B^{(2)}`$. For $`d< a`$, $`h`$ fixes $`e_d^*`$ since $`h\in H_a`$. Its unitarity then implies $`(hR)_{e_d}=\langle e_d^*,hR\rangle=\langle e_d^*,R\rangle=0`$, the last equality by the definition of $`\mathcal W`$. The Weyl action gives $`Y_{e_d^*}=0`$ for every $`d< a`$.

The vector $`\mathsf Oc`$ has only middle-block coordinates, so all its $`e_d^*`$-coordinates for $`d< a`$ vanish. By [coordinate preservation under the subgroup unipotent below a floor](grh_unipotent_below_mul_vec_apply.md), applied to $`\nu\in\mathcal N_{< a}`$, $`R=\nu \mathsf Oc`$ agrees with $`\mathsf Oc`$ in all coordinates of floor at least $`a`$. In particular $`R_{e_a^*}=0`$, and $`R_{e_a}=0`$ by the definition of $`\mathcal W`$. The Heisenberg element is the Eichler map with distinguished vector $`e_a`$, vector parameter $`-v`$, and scalar parameter $`\tau\langle v,v\rangle-\beta`$, where $`\tau`$ is the place's trace-one element. Since $`\langle e_a,R\rangle=R_{e_a^*}=0`$, the [formula for the Heisenberg action](grh_heisenberg_elem_mul_vec.md) on $`R`$ with parameters $`(v,\beta)`$ gives $`hR=R-\langle v,R\rangle e_a`$. The Gram matrix pairs hyperbolic coordinates within each floor and sends the middle block into itself. Thus $`Jv`$ is supported on floors at least $`a+1`$, and agreement of $`R`$ with $`\mathsf Oc`$ on these floors gives $`\langle v,R\rangle=\langle v,\mathsf Oc\rangle`$. Applying the Weyl action in floor $`a`$ now yields

```math
Y_{e_a^*}=-p(a)\langle v,\mathsf Oc\rangle=(\mathsf O^*J(u_a^{-1}v))^*c=\lambda^*c.
```

The middle equality uses $`J^*=J`$ and $`\overline{u_a^{-1}}=-p(a)`$. This proves the claimed inclusion. Monotonicity of volume, reversal of order on taking extended nonnegative reciprocals, and the first bound from the close-pair axiom give

```math
\check\wp_{a+1,x}(z)\le \check\wp_{a,x}(z_0)\varphi(\lambda)^{s_F}=\check\wp_{a,x}(z_0)\Psi(u_a^{-1}v).
```

We have verified both premises for every Heisenberg parameter where the integrand is nonzero. The finite powers in the estimate satisfy

```math
\mathrm{mod}^{(a)}(u_a)\Lambda^{q_0+2}M
\le\mathrm{mod}^{(a)}(p(a)^{-1})D.
```

Indeed, $`u_a=-\overline{p(a)^{-1}}`$, and the place axioms $`\mathrm{mod}_A(\bar u)=\mathrm{mod}_A(u)=\mathrm{mod}_A(-u)`$ give equality of the two floor moduli. The total exponent of $`\Lambda`$ on the left is $`q_0+2+99n(2q_0+11)=3960n^2+1307n+3\le10^6n^2`$ for $`n\ge1`$, and $`\Lambda\ge1`$. Applying the gauge bound against Heisenberg measure gives

```math
\int_G^- \check\wp_{a+1,x}(w_{a+1}h\nu g_0)\,d\eta_a(h)
\le \check\wp_{a,x}(w_a\nu g_0)\,\mathrm{mod}^{(a)}(p(a)^{-1})D.
```

Integrate this bound over $`\nu`$ using almost-everywhere membership in $`\mathcal N_{< a}`$. This bounds $`I_{a+1}(g_0)`$ by $`\mathrm{mod}^{(a)}(p(a)^{-1})D I_a(g_0)`$. The head condition at length $`a+1`$ implies the condition at length $`a`$ by restriction of its prefix inequalities, so the induction hypothesis applies and proves the claimed product bound.

Finally $`j\le\varrho< n`$ gives $`D^j\le\Lambda^{10^6n^3}`$. For every $`y`$ near at $`b`$, the box reduction thus bounds $`I_j(y)`$ by the constant on the right of the desired inequality. For every other $`y`$, the factor $`\Phi(y)`$ is zero, so the same bound after multiplication by $`\Phi(y)`$ holds everywhere. Integrating it against $`\rho`$ and taking the constant outside the nonnegative integral proves the result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/WeightPlancherel.lean#L98-L135)

```lean
/-- Let p be a head of length j ≤ ϱ, x a position, b ≥ j, ρ an s-finite measure, Φ ≥ 0
measurable, left Q_b-invariant, zero off points near at b. Over g with w_p g near at j,
∫Φ(g)/℘_j(w_p g, w_p gx) d(η_{<j} ∗ ρ) ≤ Λ^{10⁶(ϱ+1)³} ∏_{a<j} fl_a(p_{a+1}⁻¹) ∫Φ dρ. -/
lemma Gauge.lintegral_mul_invWeight_le {b Φ ρ} [SFinite ρ] (hj : j ≤ 𝔰.ϱ) (hp : Γ.IsHead j p) (o :
  x ∈ F.positions) (n : j ≤ b) (k : (unitriGroup b).FixesLeft Φ ∧ ∀ g, ¬F.IsNear b g → Φ g = 0) (l :
  Measurable Φ) : ∫⁻ g, Φ g * F.invWeight j x (weylElem j p * g) ∂ascConv heisenbergMeasure j ∗ₘ ρ ≤
  (∏ a ∈ .range j, F.floorModulus a (p a)⁻¹) * Γ.globalConst * ∫⁻ g, Φ g ∂ρ := by
  rw [lintegral_mconv_symm, mul_comm, ← lintegral_mul_const]; gcongr
  rw [lintegral_congr_of_ae_imp ae_ascConv_mem_unipotentBelow fun ν
    e ↦ by rw [k.1 ν (unipotentBelow_le_unitriGroup e)], lintegral_const_mul]
  obtain z | ⟨_, hξ, hg⟩ := em' (F.IsNear b y); simp_all
  obtain ⟨γ, k, u, l, rfl⟩ := exists_floorGroup_mul_unipotentBelow (unitriGroup_anti n hξ); gcongr
  grw [← (ascConv_heisenbergMeasure_invariant l).1, lintegral_mconv_dirac,
    lintegral_eq_of_dirac_mconv_eq (ascConv_heisenbergMeasure_dirac_comm _ k), globalConst,
    pow_three, ← Nat.mul_le_mul_left _ hj.step]
  simp [weylElem_mul_left_comm, k, pow_mul]
  refine j.rec (by simp [invWeight, floorWeight]) (fun a ih hj hp ↦ ?_) hj hp
  lift a to Fin 𝔰.ϱ using hj
  grw [ascConv_heisenbergMeasure_succ, lintegral_mconv_symm, Finset.prod_range_succ, pow_succ,
    mul_mul_mul_comm, ← ih _ (hp · ·.step), ← lintegral_mul_const,
    lintegral_le_of_ae_imp ae_ascConv_mem_unipotentBelow fun ν l ↦ ?_]
  refine (Γ.com _ hg x o (ν.1.1 * F.orthonormalPart).toRows₁).elim fun φ ⟨_, h, e⟩ ↦
    lintegral_heisenbergMeasure_le (-star p a)⁻¹
    (setLIntegral_orthonormalPart_le hasFibreBound_floorVolume (e _)) fun t n ↦ ⟨⟨_, inv_mem l,
    (head_entries_mem_ofSize Γ.hasMatSize_box a.2 (by simpa [IsNear, invWeight] using
    n) ⟨inv_mem (mul_mem (unipotentBelow_le_unitriGroup (heisenbergElem_mem_floorUnipotent a t).2)
    (unipotentBelow_le_unitriGroup l)), by simpa using hg⟩ hp.star_head .refl).elim fun L k
    i ↦ by simpa [Γ.neg_star_mem_ofSize] using
    Γ.mul_mem_ofSize L (sub_mem_ofSize (k.2 i) (HasMatSize.one ..))⟩, ?_⟩
  grw [invWeight, indicator_le_self .., floorWeight_succ, ENNReal.mul_inv, ENNReal.inv_pow, ← (h
    _).1, ← show invWeight .. = (floorWeight ..)⁻¹ from ite_eq_left
      ((mem_of_indicator_ne_zero n).imp (by grind))]; gcongr
  simp [weylElem_succ, weylElem_mul_left_comm,
    Subgroup.mem_inf.1 (heisenbergElem_mem_floorUnipotent ..)]
  rintro _ ⟨u, ⟨k, c⟩, rfl⟩
  use (weylElem a.succ p * (P.heisenbergElem a t * ν)).1.1 *ᵥ F.orthonormalPart *ᵥ u,
    ⟨by simpa using c, ?_⟩ <;> simp [-mulVec_add, ← mulVec_mulVec, -fromRows_mulVec, funext (g :=
    F.orthonormalPart *ᵥ u) (Sum.rec (by simpa [↓mulVec_mulVec] using! (congrFun k)) fun i ↦
    unipotentBelow_mulVec_apply l (by simp) _ (by
      revert i; simp [level]; lia))] <;> simp [mulVec_apply_eq_sum, weylElem, weylOn, level]; lia
  repeat first | fun_prop | simp
```
