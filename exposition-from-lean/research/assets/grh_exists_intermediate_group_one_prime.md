---
type: lemma
title: "An intermediate group fixing a line at one chosen place"
status: draft
source:
  kind: note
depends_on: [grh_exists_to_places_eq, grh_mem_lat_stabilizer_iff, grh_volume_nonunits_le, grh_inv_g_idele_smul_mem_iff, grh_gap_floor_zero_form_le_main_term, grh_card_res_field_eq_level_prime, grh_bessel_frame_injective, grh_is_mul_right_invariant_group_measure, grh_group_measure_ne_top, grh_inv_mul_simple_root_sum_mem, grh_big_cell_measurable_and_conv_sfinite, grh_level_gauge_measure_sfinite_and_right_invariant, grh_measurable_floor_weyl, grh_map_split_gram_lat_middle]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_is_admissible, grh_shape_k, grh_integral_place, grh_level_2, grh_is_filling_level, grh_g_idele, grh_fixing_set, grh_floor_zero_form, grh_group_measure, grh_shape_n, grh_integral_place_r, grh_integral_place_int_units, grh_semilocal_field, grh_place_2, grh_is_std_level, grh_is_lattice_level, grh_g_res, grh_filling_g_fin, grh_integral_place_phase, grh_stack_measure, grh_floor_measure, grh_heisenberg_measure, grh_heisenberg_elem, grh_weyl_law, grh_floor_weyl, grh_split_gram, grh_bessel_index, grh_bessel_frame, grh_bessel_u, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsFillingLevel.exists_intermediateGroup_one_prime"
  module: "New.Filling.FixedLines"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FixedLines.lean"
  lines: "40-81"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with [number of indices](../definitions/grh_shape_k.md) $`k`$, and $`S`$ an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) with scale $`b`$ and [finite idele](../definitions/grh_g_idele.md) $`g`$. Let $`T_0`$ and $`T`$ be finite sets of finite places of $`E`$, with $`T`$ stable under complex conjugation, let $`R_T=\prod_{w\in T}E_w`$ carry an [integral place](../definitions/grh_integral_place.md) structure with integral subring $`R`$, and let $`F`$ be a [level](../definitions/grh_level_2.md) that is a [filling level](../definitions/grh_is_filling_level.md) for $`S`$ on $`T`$, with unit $`g_F`$, [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ and unitary group $`G=U(J)`$. For $`a\in R_T^\times`$ let $`\Gamma_J(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$; write $`K_F(g)=\Gamma_J(g_F)`$ and $`K=\Gamma_J(1)`$. Let $`\Sigma\subseteq\mathcal P_0`$ be finite and $`d`$ a family as in the [fixing set](../definitions/grh_fixing_set.md) $`\mathsf G_S^{\Sigma,d}`$.

Let $`o`$ be either the symbol $`\varnothing`$ or an element $`w\in\Sigma`$. Assume that $`g^{-1}`$ lies in the ring $`\mathbb A_{E,f}^{\mathrm{int},T_0}`$ of finite adeles integral off $`T_0`$, and that, if $`o=w\in\Sigma`$, then for every finite place $`j`$ of $`E`$,

```math
j\in T\iff\bigl(j\in T_0\ \text{and}\ (j=w\ \text{or}\ j^\ast=w)\bigr).
```

Put $`c_o=1`$ if $`o=\varnothing`$ and $`c_o=b^{6k}`$, viewed in $`[0,\infty]`$, if $`o\in\Sigma`$. Then there is a subgroup $`Z`$ of $`G`$ with $`K_F(g)\le Z\le K`$ such that:

1. for every $`x`$ in the lattice stabilizer $`K^{\mathrm{lat}}`$ whose reduction lies in $`\mathsf G_S^{\Sigma,d}`$, its restriction $`x_T`$ to the places of $`T`$ lies in $`Z`$;
2. in $`[0,\infty]`$,

```math
\mathcal Q^0_F(Z)\,\mathsf M(K)\,c_o\le\mathcal Q^0_F(K)\,\mathsf M(Z),
```

where $`\mathcal Q^0_F`$ is the [floor-zero integral](../definitions/grh_floor_zero_form.md) of $`F`$.

## Proof

Throughout, $`A=R_T=\prod_{w\in T}E_w`$, and $`R=\prod_{w\in T}\mathcal O_w`$ is its [integral subring](../definitions/grh_integral_place_r.md). This is the compact open subring $`O`$ of the [semilocal field](../definitions/grh_semilocal_field.md) structure on $`A`$, which the [integral place](../definitions/grh_integral_place.md) structure uses. $`R^\times`$ is the set of [integral units](../definitions/grh_integral_place_int_units.md). $`J`$ is the [split Gram matrix](../definitions/grh_split_gram.md) of $`F`$, $`G=U(J)`$, $`K=\Gamma_J(1)`$, $`K_g=K_F(g)=\Gamma_J(g_F)`$, $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)), $`k=|\kappa|`$, and $`B`$ is the [Bessel index set](../definitions/grh_bessel_index.md), so $`r:=|B|=2\varrho+k+1`$. For a matrix $`X`$ over $`A`$, "$`X`$ is integral" means that all entries of $`X`$ lie in $`R`$. All inequalities between measures are in $`[0,\infty]`$.

**Step 0 (standing facts).**

(a) *Integrality.* By the [filling-level](../definitions/grh_is_filling_level.md) condition, $`F`$ is a [standard level](../definitions/grh_is_std_level.md), hence a [lattice level](../definitions/grh_is_lattice_level.md). So $`J`$ is Hermitian and lies in $`\mathrm{GL}_B(R)`$, which means $`J`$ and $`J^{-1}`$ are integral. The box conditions of a standard level also hold: $`B_{\mathrm{box}}=\Gamma_J(1)=K`$, $`\mu_H(K)=1`$ and $`\mathrm{vol}_A(R^\times)\le\theta(K)`$. By the [integral place](../definitions/grh_integral_place.md) structure, $`R`$ is open, compact, and stable under the involution. Also $`\mathrm{vol}_A(R)=1`$, $`\tau\in R`$, and $`\mathrm{vol}_{A^-}(A^-\cap R)=1`$. Finally, $`\psi(a)=1`$ for every $`a\in R`$: take $`r=1`$ in requirement 2 of an [integral place](../definitions/grh_integral_place.md).

(b) *Topology.* $`G`$ carries the topology of a subgroup of $`\mathrm{GL}_B(A)`$, for which $`x\mapsto x_{ij}`$ and $`x\mapsto(x^{-1})_{ij}`$ are continuous. For $`x\in G`$ we have $`x^{-1}=J^{-1}x^{\mathrm H}J`$. Since $`A`$ is locally compact Polish, $`G`$ is second countable, and its Borel $`\sigma`$-algebra is generated by these coordinate functions. So a map into $`G`$ is Borel as soon as its matrix entries and those of its inverse are Borel. Multiplication $`G\times G\to G`$ is continuous, and right translations are homeomorphisms.

(c) *Claim 0 (the groups $`\Gamma_J(a)`$).* For $`a\in A^\times`$, $`\Gamma_J(a)`$ is an open subgroup of $`G`$. Moreover $`\Gamma_J(g_F)\le\Gamma_J(1)=K`$, $`K=\{x\in G: x\text{ integral}\}`$, and $`K_g`$ is normal in $`K`$.

*Proof.* $`\Gamma_J(a)`$ consists of the $`x\in G`$ such that $`x`$, $`x^{-1}`$ and $`a^{-1}(x-1)`$ are integral. It contains $`1`$. If $`x,y\in\Gamma_J(a)`$, then $`xy`$ and $`(xy)^{-1}=y^{-1}x^{-1}`$ are integral. Also $`a^{-1}(xy-1)=a^{-1}(x-1)y+a^{-1}(y-1)`$ and $`a^{-1}(x^{-1}-1)=-x^{-1}a^{-1}(x-1)`$ are integral. So $`\Gamma_J(a)`$ is a subgroup. It is a finite intersection of sets $`\{x:f(x)\in R\}`$ with $`f`$ continuous (part (b)) and $`R`$ open, so it is open. For $`a=1`$ the condition on $`a^{-1}(x-1)`$ follows from the integrality of $`x`$. Moreover $`x^{-1}=J^{-1}x^{\mathrm H}J`$ is integral when $`x`$ is, because $`J,J^{-1}`$ are integral and $`R`$ is stable under the involution. Hence $`K=\{x\in G:x\text{ integral}\}`$, and $`\Gamma_J(g_F)\subseteq K`$. Finally, let $`y\in K`$ and $`x\in K_g`$. Then $`yxy^{-1}`$ and its inverse $`yx^{-1}y^{-1}`$ are integral, and $`g_F^{-1}(yxy^{-1}-1)=y\,\bigl(g_F^{-1}(x-1)\bigr)\,y^{-1}`$ is integral. So $`yxy^{-1}\in K_g`$. $`\square`$

(d) *Claim 0' (the phase on $`K_g`$).* For $`x'\in K_g`$, the [Bessel phase](../definitions/grh_integral_place_phase.md) satisfies $`\chi_{g_F}(x')=1`$.

*Proof.* The witness $`u=1\in\mathsf U`$ satisfies $`u^{-1}x'\in K_g`$, so a witness exists. By item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the chosen $`u\in\mathsf U`$ satisfies $`u^{-1}x'\in K_g`$ because the witness $`1`$ exists. Then $`u=x'(u^{-1}x')^{-1}\in K_g`$, because $`K_g`$ is a subgroup. Thus $`u\in U(J)`$ lies in $`\mathrm{GL}_B(R)`$, and $`g_F^{-1}(u-1)`$ is integral. By [the integrality of the simple-root sum](grh_inv_mul_simple_root_sum_mem.md), applied with $`Q=R`$, $`g_F^{-1}\sigma(u)\in R`$. Here $`\sigma(u)=\sum_{a<\varrho}u_{f(a),f(a+1)}`$ is the sum used in the phase. By (a), $`\chi_{g_F}(x')=\psi(g_F^{-1}\sigma(u))=1`$. $`\square`$

(e) *Measures.* Let $`\mathsf M`$ be the [group measure](../definitions/grh_group_measure.md). By [right invariance](grh_is_mul_right_invariant_group_measure.md), the pushforward of $`\mathsf M`$ under $`y\mapsto yx`$ is $`\mathsf M`$ for every $`x\in G`$. For a Borel set $`E`$ this gives $`\mathsf M(Ex)=\mathsf M(E)`$, because $`Ex`$ is the preimage of $`E`$ under $`y\mapsto yx^{-1}`$. By [finiteness on integral subgroups](grh_group_measure_ne_top.md), $`\mathsf M(K)<\infty`$. The additive and skew Haar volumes are $`\sigma`$-finite: $`A`$ and its closed skew subspace are locally compact and second countable, so each is covered by countably many compact sets of finite Haar measure. The same holds for the finite coordinate powers of $`A`$. The level supplies s-finiteness of $`\theta`$ and $`\mu_H`$, where s-finite means a countable sum of finite measures.

The Weyl density $`\mathrm{mod}_A(c)^{d_l}`$ for $`l<\varrho`$ has exponent $`d_l=k+1+2(\varrho-(l+1))`$. It is measurable and finite on $`A^\times`$, since the modulus sends a unit to an invertible element of $`[0,\infty]`$. By the [place axiom](../definitions/grh_place_2.md), the nonunits are Haar-null. Intersecting a compact exhaustion with the sets on which the density is bounded gives a countable cover up to a null set for the weighted measure, with finite weighted mass on each piece. Thus the weighted input is $`\sigma`$-finite. Its image $`\omega_l`$ is s-finite, since a measurable pushforward sends each finite summand to a finite measure. The pushforward map is the [measurable single-floor Weyl map](grh_measurable_floor_weyl.md) followed by continuous group inversion. The Weyl result applies to the place $`A`$ and the Hermitian invertible $`J`$ from (a).

When both factors are s-finite, their product is the sum of the finite product measures over pairs of summands. Finite-measure Tonelli followed by nonnegative summation gives the product integral formula and the rectangle identity used in (f). Convolution is the measurable pushforward $`\mu*\mu'=m_*(\mu\otimes\mu')`$ under $`m(x,y)=xy`$, so it too is s-finite. Part 3 of the [Bruhat measure results](grh_big_cell_measurable_and_conv_sfinite.md) gives s-finiteness of each Heisenberg measure $`\eta_l`$ for this place and $`J`$, and [s-finiteness of the floor measures, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md) applies to $`F`$. Thus each factor $`\eta_l*\theta_l`$ is s-finite. Part 6 of the same Bruhat measure results applies to this family and gives s-finiteness of every stack measure, including $`\mathsf M`$.

(f) *Claim 0'' (convolution and $`K`$).* For s-finite measures $`\mu,\mu'`$ on $`G`$, $`(\mu*\mu')(K)\ge\mu(K)\,\mu'(K)`$.

*Proof.* $`K`$ is open, hence Borel, and $`m`$ is continuous. Since $`K`$ is a subgroup, $`K\times K\subseteq m^{-1}(K)`$. So $`(\mu*\mu')(K)=(\mu\otimes\mu')(m^{-1}K)\ge(\mu\otimes\mu')(K\times K)=\mu(K)\mu'(K)`$, using the rectangle identity with the s-finite right-hand factor $`\mu'`$. $`\square`$

(g) *The restriction.* Evaluation $`\mathbb A_{E,f}\to A`$, $`a\mapsto a_T`$, is a ring homomorphism compatible with the involution. So $`x\mapsto x_T`$ is a group homomorphism from the [finite adelic unitary group](../definitions/grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$ to $`G`$ (it maps the lattice Gram matrix over $`\mathbb A_{E,f}`$ to $`J`$). Let $`p\colon K^{\mathrm{lat}}\to G`$, $`p(x)=x_T`$, be its restriction to the lattice stabilizer $`K^{\mathrm{lat}}=G^{\mathrm{lat}}_f\cap\mathrm{GL}_B(\widehat{\mathcal O}_E)`$.

**Step 1 (the image of $`p`$ is $`K`$).** If $`x\in K^{\mathrm{lat}}`$, then $`x_T\in K`$ by the forward direction of [the membership criterion for the lattice stabilizer](grh_mem_lat_stabilizer_iff.md). Conversely, let $`y\in K`$. By [the existence of global lifts](grh_exists_to_places_eq.md) there is $`x\in G^{\mathrm{lat}}_f`$ with $`x_T=y`$ such that the entries of $`x`$ and $`x^{-1}`$ are integral at every finite place outside $`T`$. Since $`x_T=y\in\Gamma_J(1)`$, the backward direction of the membership criterion gives $`x\in K^{\mathrm{lat}}`$. Hence $`p(K^{\mathrm{lat}})=K`$.

**Step 2 (the case $`o=\varnothing`$).** Take $`Z=K`$. Then $`K_g\le Z\le K`$ by Claim 0. For property 1, every $`x\in K^{\mathrm{lat}}`$ satisfies $`x_T\in K`$ by Step 1. For property 2, $`c_\varnothing=1`$, and both sides equal $`\mathcal Q^0_F(K)\,\mathsf M(K)`$.

From now on $`o=w\in\Sigma\subseteq\mathcal P_0`$. By hypothesis, for every finite place $`j`$,

```math
j\in T\iff\bigl(j\in T_0\ \text{and}\ (j=w\ \text{or}\ j^\ast=w)\bigr).
```

**Step 3 (the places).**

*Claim 1.* $`T\subseteq\{w,w^\ast\}`$. Hence, with $`\beta=\iota(b^9)=b^9\in[0,\infty]`$ and $`\nu=\mathrm{vol}_A(R\setminus R^\times)`$, we have $`2\le\beta<\infty`$ and $`\nu\le\beta^{-1}`$.

*Proof.* If $`j\in T`$, then $`j=w`$ or $`j^\ast=w`$, and in the second case $`j=j^{\ast\ast}=w^\ast`$. Since $`w\in\mathcal P_0`$, this gives $`T\subseteq\bigcup_{i}\bigcup_{p\in\mathcal P_i}\{p,p^\ast\}`$. $`T`$ is stable under conjugation, so [the volume bound for nonunits](grh_volume_nonunits_le.md) applies and gives $`2\le\iota(b^9)`$ and $`\nu\le\iota(b^9)^{-1}`$. Since $`b\ge1000`$ ([filling datum](../definitions/grh_filling_2.md)), $`\iota(b^9)=b^9`$ is finite and positive. $`\square`$

*Claim 2.* $`w\in T`$.

*Proof.* Suppose $`w\notin T`$. The displayed equivalence with $`j=w`$ reads $`w\in T\iff w\in T_0`$, so $`w\notin T_0`$. Let $`e_w\in\widehat{\mathcal O}_E`$ be the adele with component $`1`$ at $`w`$ and $`0`$ elsewhere. Since $`g^{-1}\in\mathbb A^{\mathrm{int},T_0}_{E,f}`$ and $`w\notin T_0`$, the component $`(g^{-1})_w`$ lies in $`\mathcal O_w`$. So $`g^{-1}e_w`$, whose only nonzero component is $`(g^{-1})_w`$, lies in $`\widehat{\mathcal O}_E`$. By [the divisibility criterion](grh_inv_g_idele_smul_mem_iff.md) for $`g`$, applied with $`r=e_w`$ and the index $`((0,w),\mathrm{false})`$, we get $`\mathrm{red}_w(e_w)=0`$. But $`\mathrm{red}_w(e_w)=\mathrm{red}_w(1)=1\ne0`$ in the residue field $`k_w`$. This is a contradiction. $`\square`$

**Step 4 (the kernel claim).**

*Claim 3.* Let $`x\in K^{\mathrm{lat}}`$ with $`x_T\in K_g`$. Then the component $`\mathrm{red}(x)_{0,w}\in\mathrm{GL}_B(k_w)`$ of its reduction is the identity matrix.

*Proof.* The entries $`x_{ij}`$ lie in $`\widehat{\mathcal O}_E`$. Fix $`i,j\in B`$ and put $`r=e_w(x_{ij}-\delta_{ij})\in\widehat{\mathcal O}_E`$. The adele $`g^{-1}r`$ vanishes at every place other than $`w`$, and its component at $`w`$ is $`g_w^{-1}\bigl((x_{ij})_w-\delta_{ij}\bigr)`$. By the filling-level condition, $`g_F=g_T`$. Since $`x_T\in\Gamma_J(g_F)`$, every entry of $`g_T^{-1}(x_T-1)`$ lies in $`R=\prod_{w'\in T}\mathcal O_{w'}`$. As $`w\in T`$ (Claim 2), the $`w`$-component of the $`(i,j)`$ entry gives $`g_w^{-1}((x_{ij})_w-\delta_{ij})\in\mathcal O_w`$. Hence $`g^{-1}r\in\widehat{\mathcal O}_E`$. The divisibility criterion with the index $`((0,w),\mathrm{false})`$ gives $`\mathrm{red}_w(r)=0`$. Since $`\mathrm{red}_w`$ (evaluation at $`w`$ followed by reduction) is a ring homomorphism and $`\mathrm{red}_w(e_w)=1`$, this says $`\mathrm{red}_w(x_{ij})=\delta_{ij}`$. The reduction of $`x`$ at the chosen place $`(0,w)`$ is the matrix $`(\mathrm{red}_w(x_{ij}))_{i,j}`$, so it is the identity. $`\square`$

**Step 5 (the group $`Z`$).** Write $`d(w)=(\varepsilon_w,v_w)`$, let $`u_w\in k_w^B`$ be the vector of the [fixing set](../definitions/grh_fixing_set.md), and let $`A_w(s)`$ be as there: $`A_w(s)=s_{0,w}`$ if $`\varepsilon_w`$ is false, and $`A_w(s)=J_w^{-1}(s_{0,w}^{-1})^{\mathsf T}J_w`$ if it is true. By Claim 2, $`w\in T`$, so projection to $`\mathcal O_w`$ followed by reduction gives a unital ring homomorphism $`\rho_w:R\to k_w`$. By Step 0(a), both $`J`$ and $`J^{-1}`$ have entries in $`R`$. The [change-of-rings formula for the split lattice Gram matrix](grh_map_split_gram_lat_middle.md) gives $`\rho_w(J)=J_w`$ entrywise. Its middle block is formed with the image of $`N`$ in $`k_w`$, and the two outer identity blocks are preserved. Reducing $`JJ^{-1}=J^{-1}J=I`$ gives $`J_w\rho_w(J^{-1})=\rho_w(J^{-1})J_w=I`$. The map $`s\mapsto A_w(s)`$ from the [residue group](../definitions/grh_g_res.md) $`\mathsf G_S`$ to $`\mathrm{GL}_B(k_w)`$ is a homomorphism: $`s\mapsto s_{0,w}`$ is one, $`s\mapsto(s^{-1})^{\mathsf T}`$ is one because $`((st)^{-1})^{\mathsf T}=(s^{-1})^{\mathsf T}(t^{-1})^{\mathsf T}`$, and conjugation by $`J_w`$ is one. The reduction $`\mathrm{red}\colon K^{\mathrm{lat}}\to\mathsf G_S`$ is a homomorphism, since it is induced by ring homomorphisms. Hence

```math
\varphi\colon K^{\mathrm{lat}}\to\mathrm{GL}_B(k_w),\qquad \varphi(x)=A_w(\mathrm{red}(x)),
```

is a homomorphism. Put $`H=\varphi^{-1}(\mathrm{Stab}(u_w))`$, a subgroup of $`K^{\mathrm{lat}}`$, and $`Z=p(H)`$, a subgroup of $`G`$.

(i) $`p^{-1}(K_g)\subseteq H`$. If $`x_T\in K_g`$, then $`\mathrm{red}(x)_{0,w}=1`$ by Claim 3, so $`\varphi(x)=1`$ in either case of $`\varepsilon_w`$, and $`\varphi(x)u_w=u_w`$. In particular $`\ker p\subseteq p^{-1}(K_g)\subseteq H`$.

(ii) $`K_g\le Z\le K`$. By Step 1, $`Z\subseteq p(K^{\mathrm{lat}})=K`$. If $`y\in K_g`$, then $`y\in K`$ by Claim 0, so $`y=p(x)`$ for some $`x\in K^{\mathrm{lat}}`$ (Step 1). Then $`x\in p^{-1}(K_g)\subseteq H`$ by (i), so $`y\in Z`$.

(iii) Property 1. Let $`x\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(x)\in\mathsf G_S^{\Sigma,d}`$. Since $`w\in\Sigma`$, the definition of the fixing set gives $`A_w(\mathrm{red}(x))u_w=u_w`$. So $`x\in H`$ and $`x_T=p(x)\in Z`$.

(iv) $`Z`$ is open, hence Borel: it is a union of cosets $`zK_g`$ of the open subgroup $`K_g`$ (Claim 0).

**Step 6 (the index).**

*Claim 4.* Let $`q=\#k_w`$. The subgroup $`Z`$ has finite index in $`K`$, and $`[K:Z]=q^r-1`$.

*Proof.* (a) *Transfer along $`p`$.* The map $`xH\mapsto p(x)Z`$ from left cosets of $`H`$ in $`K^{\mathrm{lat}}`$ to left cosets of $`Z`$ in $`K`$ is well defined and injective. Indeed, $`p(x)^{-1}p(x')\in Z=p(H)`$ means $`p(x^{-1}x')=p(h)`$ for some $`h\in H`$. Then $`x^{-1}x'h^{-1}\in\ker p\subseteq H`$ by Step 5(i), so this condition is equivalent to $`x^{-1}x'\in H`$. The map is surjective because $`p`$ maps onto $`K`$ (Step 1). So $`[K:Z]=[K^{\mathrm{lat}}:H]`$.

(b) *Transfer along $`\varphi`$.* $`\varphi`$ is surjective, for three reasons. First, red is surjective by [admissibility](../definitions/grh_filling_is_admissible.md). Second, $`s\mapsto s_{0,w}`$ is surjective on the product $`\mathsf G_S`$: take $`s`$ with the given component at $`(0,w)`$ and $`1`$ elsewhere. Third, $`s\mapsto A_w`$-transform is a bijection of $`\mathrm{GL}_B(k_w)`$, being the identity or a composite of the bijections $`s\mapsto(s^{-1})^{\mathsf T}`$ and conjugation by $`J_w`$. For the surjective homomorphism $`\varphi`$, the same argument as in (a) shows that $`x\varphi^{-1}(L)\mapsto\varphi(x)L`$ is a bijection of coset spaces for any subgroup $`L`$; here $`\ker\varphi\subseteq\varphi^{-1}(L)`$ holds automatically. So $`[K^{\mathrm{lat}}:H]=[\mathrm{GL}_B(k_w):\mathrm{Stab}(u_w)]`$.

(c) *Orbit–stabilizer.* The vector $`u_w`$ has the coordinates of $`v_w\ne0`$ at the frame positions $`f_0,\dots,f_{n-1}`$ and zeros elsewhere. The frame is injective ([injectivity of the Bessel frame](grh_bessel_frame_injective.md)), so $`u_w`$ has a nonzero coordinate and $`u_w\ne0`$. $`\mathrm{GL}_B(k_w)`$ acts transitively on $`k_w^B\setminus\{0\}`$. Indeed, two nonzero vectors $`u,u'`$ extend to bases $`(u,b_2,\dots,b_r)`$ and $`(u',b_2',\dots,b_r')`$, and the invertible matrix taking the first basis to the second maps $`u`$ to $`u'`$. By orbit–stabilizer, $`[\mathrm{GL}_B(k_w):\mathrm{Stab}(u_w)]=\#(k_w^B\setminus\{0\})=q^r-1`$. $`\square`$

By [the residue field count](grh_card_res_field_eq_level_prime.md), $`q=g_0`$, the level prime of index $`0`$. By the filling datum, $`g_0`$ is prime, so $`q\ge2`$, and $`b^{10}\le g_0`$.

**Step 7 (the measure of $`Z`$).**

*Claim 5.* $`\mathsf M(K)=(q^r-1)\,\mathsf M(Z)`$. With $`t=k-10^{10}n^4`$, also $`t+10^{10}n^4\le k`$, $`6k\le 9t`$, and

```math
\mathsf M(Z)\,\beta^{t+1}\le\mathsf M(K).
```

*Proof.* Inversion maps left cosets $`aZ`$ bijectively onto right cosets $`Za^{-1}`$. So $`K`$ is the disjoint union of $`q^r-1`$ right cosets $`Zk_1,\dots,Zk_{q^r-1}`$ (Claim 4). Each is open, hence Borel (Step 5(iv) and Step 0(b)) and has measure $`\mathsf M(Zk_c)=\mathsf M(Z)`$ by right invariance (Step 0(e)). Additivity gives $`\mathsf M(K)=(q^r-1)\mathsf M(Z)`$.

By the filling datum, $`10^{10}n^4\le n^6`$, $`3n^6+12\le n^7`$ and $`n^7\le k`$. As $`n\ge1`$, $`10^{10}n^4\le n^6\le n^7\le k`$, so $`t`$ is the true difference and $`t+10^{10}n^4=k`$. Also $`9n^6\le3(3n^6+12)\le 3k`$, so $`9t=9k-9\cdot10^{10}n^4\ge9k-9n^6\ge6k`$.

Since $`b\ge1`$, $`\beta=b^9\le b^{10}\le g_0=q`$, so $`\beta^{t+1}\le q^{t+1}`$. Moreover $`t+1\le k< k+2\varrho+1=r`$ (as $`t\le k-10^{10}`$). Since $`q\ge2`$, this gives $`q^{t+1}< q^r`$, hence $`q^{t+1}\le q^r-1`$ in $`\mathbb N`$. Therefore $`\mathsf M(Z)\beta^{t+1}\le(q^r-1)\mathsf M(Z)=\mathsf M(K)`$. $`\square`$

**Step 8 (a lower bound for $`\mathsf M(K)`$).**

*Claim 6.* $`2^{-n}\le\mathsf M(K)`$.

*Proof.* (a) *Units.* Let $`c\in R^\times`$, so $`c,c^{-1}\in R`$. The place axiom on linear maps, for the $`1\times1`$ matrix $`(c)`$, says that $`y\mapsto cy`$ pushes $`\mathrm{vol}_A`$ forward to $`\mathrm{mod}_A(c)^{-1}\mathrm{vol}_A`$. Hence $`\mathrm{vol}_A\{y:cy\in R\}=\mathrm{mod}_A(c)^{-1}\mathrm{vol}_A(R)=\mathrm{mod}_A(c)^{-1}`$. But $`\{y:cy\in R\}=c^{-1}R=R`$, because $`c^{-1}R\subseteq R`$ and $`R=c^{-1}(cR)\subseteq c^{-1}R`$. So $`\mathrm{mod}_A(c)=1`$.

(b) *Measurability.* $`A`$ is locally compact Polish, hence $`\sigma`$-compact. The set $`C=\{(c,d)\in A^2:cd=1\}`$ is closed. For closed $`F\subseteq A`$, the set $`\{c\in A^\times:c^{-1}\in F\}=\pi_1(C\cap(A\times F))`$ is a continuous image of a $`\sigma`$-compact set, hence $`\sigma`$-compact and Borel. With $`F=A`$, the set $`A^\times`$ is Borel. The Borel sets $`F`$ for which $`\{c\in A^\times:c^{-1}\in F\}`$ is Borel form a $`\sigma`$-algebra containing the closed sets, so inversion $`A^\times\to A`$ is Borel. Also $`R^\times=\pi_1(C\cap(R\times R))`$ is compact, hence Borel.

(c) *The factors.* Let $`\eta_l`$, $`\omega_l`$, $`\theta_l`$ be the [Heisenberg measures](../definitions/grh_heisenberg_measure.md), [Weyl laws](../definitions/grh_weyl_law.md) and [floor measures](../definitions/grh_floor_measure.md): $`\theta_l=\omega_l*\eta_l`$ for $`l<\varrho`$, $`\theta_\varrho=\theta`$, $`\theta_{\varrho+1}=\mu_H`$, and $`\eta_l=\delta_1`$ for $`l\ge\varrho`$.

- Let $`l<\varrho`$; we show $`\eta_l(K)\ge1`$. Let $`v\in R^{I_l}`$ and $`\beta'\in A^-\cap R`$. Put $`x=e_{l+1}`$, $`u=-\tilde v`$ and $`s=\tau h(\tilde v,\tilde v)-\beta'`$, where $`\tilde v`$ is the extension by zero and $`h(y,y')=\bar y^{\mathsf T}Jy'`$. By the definition of the [Heisenberg element](../definitions/grh_heisenberg_elem.md), $`\nu_l(v,\beta')`$ has matrix $`N=1+x\bar u^{\mathsf T}J-(u+sx)x^{\mathsf T}J`$ (the entries of $`x`$ are $`0,1`$). By (a) of Step 0, $`\tau\in R`$, $`J`$ is integral and $`R`$ is stable under the involution, so $`h(\tilde v,\tilde v)\in R`$ and $`s\in R`$. Hence $`N`$ is integral, and $`N^{-1}=J^{-1}N^{\mathrm H}J`$ is integral. So $`\nu_l(v,\beta')\in K`$ by Claim 0. The map $`\nu_l`$ is continuous, since its entries are polynomials in the coordinates of $`v`$, their conjugates and $`\beta'`$. So $`\eta_l(K)=(\mu_l\otimes\mathrm{vol}_{A^-})(\nu_l^{-1}K)\ge(\mu_l\otimes\mathrm{vol}_{A^-})(R^{I_l}\times(A^-\cap R))=\mathrm{vol}_A(R)^{|I_l|}\cdot1=1`$.
- Let $`l<\varrho`$; we show $`\omega_l(K)\ge\mathrm{vol}_A(R^\times)`$. Let $`f_l(c)=s_l(c)^{-1}`$ with $`s_l(c)`$ the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`l`$. On the Borel set $`A^\times`$, the entries of $`f_l(c)`$ and of $`f_l(c)^{-1}=s_l(c)`$ are constants, $`c`$, $`\bar c`$, $`c^{-1}`$ and $`\bar c^{-1}`$, which are Borel by (b) and the continuity of the involution. Off $`A^\times`$, $`f_l`$ is constantly $`1`$. So $`f_l`$ is Borel by Step 0(b), and $`\omega_l(Y)=\int_{f_l^{-1}(Y)}\mathrm{mod}_A(c)^{d_l}\,dc`$ for Borel $`Y`$. For $`c\in R^\times`$ the off-identity entries of $`f_l(c)`$ are $`c^{-1},\bar c`$, and those of $`s_l(c)`$ are $`\bar c^{-1}=\overline{c^{-1}}`$ and $`c`$. All of them lie in $`R`$, so $`f_l(c)\in K`$ by Claim 0. Hence $`\omega_l(K)\ge\int_{R^\times}\mathrm{mod}_A(c)^{d_l}\,dc=\mathrm{vol}_A(R^\times)`$ by (a).

(d) *Assembly.* By Claim 0'' and the above, for $`l<\varrho`$,

```math
(\eta_l*\theta_l)(K)\ge\eta_l(K)\,\omega_l(K)\,\eta_l(K)\ge\mathrm{vol}_A(R^\times).
```

Also $`(\eta_\varrho*\theta_\varrho)(K)=(\delta_1*\theta)(K)=\theta(K)\ge\mathrm{vol}_A(R^\times)`$ and $`(\eta_{\varrho+1}*\theta_{\varrho+1})(K)=\mu_H(K)=1`$ (Step 0(a)). The [stack measure](../definitions/grh_stack_measure.md) satisfies $`\mathsf m_{a,0}=\delta_1`$ and $`\mathsf m_{a,i+1}=\mathsf m_{a+1,i}*(\eta_a*\theta_a)`$. Since $`\delta_1(K)=1`$, Claim 0'' and induction on $`i`$ give $`\mathsf m_{a,i}(K)\ge\prod_{a\le l< a+i}(\eta_l*\theta_l)(K)`$. With $`\mathsf M=\mathsf m_{0,\varrho+2}`$, this gives $`\mathsf M(K)\ge\mathrm{vol}_A(R^\times)^{\varrho+1}=\mathrm{vol}_A(R^\times)^n`$.

(e) Finally, $`1=\mathrm{vol}_A(R)\le\mathrm{vol}_A(R^\times)+\nu\le\mathrm{vol}_A(R^\times)+\beta^{-1}\le\mathrm{vol}_A(R^\times)+\tfrac12`$ by Claim 1. So $`\mathrm{vol}_A(R^\times)\ge\tfrac12`$, and $`\mathsf M(K)\ge2^{-n}`$. $`\square`$

**Step 9 (a lower bound for $`\mathcal Q^0_F(K)`$).**

*Claim 7.* $`\mathcal Q^0_F(K)\ge\mathsf M(K)^2\,\mathsf M(K_g)`$.

*Proof.* Let $`x\in K_g`$ and $`y\in K`$. Then $`yxy^{-1}\in K_g`$ by Claim 0, so $`\chi_{g_F}(yxy^{-1})=1`$ by Claim 0'. On $`K`$ the inner integrand of the [floor-zero integral](../definitions/grh_floor_zero_form.md) is the constant $`1`$, which is integrable because $`\mathsf M(K)<\infty`$ by Step 0(e). The integral is $`\mathsf M(K)`$ converted to a real scalar, and its extended nonnegative norm is $`\mathsf M(K)`$ by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), since the measure is finite. The outer lower integral over $`G`$ is at least the integral of the measurable function $`\mathsf M(K)^2\mathbf 1_{K_g}`$, which equals $`\mathsf M(K)^2\mathsf M(K_g)`$. $`\square`$

**Step 10 (conclusion).** Write $`m_Z=\mathsf M(Z)`$, $`m_K=\mathsf M(K)`$, $`m_g=\mathsf M(K_g)`$. We have $`K_g\le Z\le K`$ (Step 5(ii)), $`F`$ is standard, and $`t+10^{10}n^4\le k`$ (Claim 5). So [the main-term bound for the floor-zero integral](grh_gap_floor_zero_form_le_main_term.md) gives

```math
\mathcal Q^0_F(Z)\le m_Zm_g\bigl(m_Z+\nu^{t+1}2^{-n}\bigr)\le m_Zm_g\bigl(m_Z+\beta^{-(t+1)}m_K\bigr),
```

using $`\nu\le\beta^{-1}`$ (Claim 1) and $`2^{-n}\le m_K`$ (Claim 6). Since $`b\ge1`$ and $`6k\le9t`$, we get $`b^{6k}\le b^{9t}`$, so $`c_w=b^{6k}\le(b^9)^t=\beta^t`$ in $`[0,\infty]`$.

Next, $`X:=(m_Z+\beta^{-(t+1)}m_K)\beta^t\le m_K`$. Indeed, using $`2\le\beta`$, $`0<\beta<\infty`$ (so $`\beta^{-(t+1)}\beta^{t+1}=1`$) and Claim 5,

```math
2X\le\beta X=m_Z\beta^{t+1}+m_K\le m_K+m_K=2m_K,
```

and $`2X\le2m_K`$ implies $`X\le m_K`$ in $`[0,\infty]`$. Therefore, using Claim 7 at the end,

```math
\mathcal Q^0_F(Z)\,m_K\,c_w\le m_Zm_g\,m_K\,X\le m_Z\,m_K^2m_g\le\mathcal Q^0_F(K)\,\mathsf M(Z).
```

This is property 2, and together with Step 5(ii), (iii) it completes the case $`o=w`$. With Step 2, the lemma is proved. $`\blacksquare`$

## Formalization

```lean
lemma IsFillingLevel.exists_intermediateGroup_one_prime (o : Option Sg) d (hT :
  ↑S.gIdele⁻¹ ∈ integralOff T₀) (f : ∀ w ∈ o, ∀ j, j ∈ T ↔ j ∈ T₀ ∧ (j = w
  ∨ star j = w)) : ∃ Z : F.IntermediateGroup,
  (∀ k, S.reduction k ∈ S.fixingSet Sg d → S.toPlaces T k ∈ Z.1) ∧ let K := unitaryLevel R 1 _
  F.floorZeroForm Z * F.groupMeasure K * o.elim 1 (fun _ ↦ .ofReal (S.b ^ (6 * 𝔰.k))) ≤
    F.floorZeroForm K * F.groupMeasure Z
```
