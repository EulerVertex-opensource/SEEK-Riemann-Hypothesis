---
type: lemma
title: "The Bessel Poincaré series of an algebraic form is generic"
status: draft
source:
  kind: note
depends_on: [grh_gap_poincare_bessel_normal_form, grh_simple_root_sum_mul, grh_simple_root_sum_eq_zero_of_mem_bessel_h, grh_simple_root_sum_inv, grh_exists_bessel_group_proj, grh_rat_coord_matrix_incl_x, grh_mem_unitri_group, grh_is_open_level_of, grh_mem_std_principal_level_iff, grh_exists_is_compact_finite_part]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_frame_2, grh_space_2, grh_grading_2, grh_filling_g, grh_rat_bessel, grh_grading_is_generic, grh_rat_middle, grh_filling_g_2, grh_split_gram, grh_rat_coord_matrix, grh_simple_root_sum, grh_std_add_char, grh_to_adele_2, grh_bessel_index_equiv, grh_rat_gram, grh_unipotent, grh_bessel_group, grh_bessel_fn, grh_bessel_fin, grh_grading_shift, grh_bessel_frame, grh_graded_blocks, grh_grade_of, grh_fi_level, grh_floor_of, grh_e_star, grh_incl_h_fin, grh_to_bessel_h, grh_filling_h, grh_to_lat_basis, grh_bessel_lattice_basis, grh_filling_g_fin, grh_a, lib_standard_additive_character_adeles, grh_class_cutoff, grh_formalization_conventions, grh_std_space_2, grh_space_gamma_f, grh_filling_classes, grh_bessel_coord]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.Fits.isGeneric_poincare"
  module: "New.Seesaw.BesselGeneric"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/BesselGeneric.lean"
  lines: "101-123"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) with distinguished element $`j\in E`$. Let $`S`$ be [filling data](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$ that are [admissible](../definitions/grh_filling_is_admissible.md), with prime $`N`$ and element $`\varpi\in\mathcal O_E`$, and fix a [unitary sign frame](../definitions/grh_frame_2.md) for $`\mathfrak s`$ with signs $`\varepsilon`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) with signs $`\varepsilon`$, let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameter $`N`$ and scalar $`c_Y`$, let $`l`$ and $`k_w`$ be families indexed by the infinite places, and let $`\eta\in G_f(E,\kappa)`$. Assume that $`V`$ fits $`S`$ with these data: at every infinite place $`v`$ the Bessel system of $`S`$ is a Bessel system of type $`(l(v),k_w(v))`$, the indexing of $`Y`$ is the Bessel indexing of $`\mathfrak s`$, the type kernel of $`l`$ is an idempotent kernel, the finite frame of $`V`$ is $`u`$ times the image of $`\eta`$ times the lattice basis of $`S`$ times an integral matrix $`k`$ that reduces to $`1`$ at every chosen place, for some finite idele $`u`$, and $`\eta`$ commutes with every element of $`G_f(E,\kappa)`$. Assume moreover that

```math
j\,c_Y=-(g\varpi)^{-1}\quad\text{in }E,
```

where $`g=g_0g_1`$ is the [product of the level primes](../definitions/grh_filling_g.md) of $`S`$. Let $`\psi`$ be an algebraic form of weight $`(k_w,0)`$ on $`U(X_0)`$ that is invariant under the column level $`K_c`$ of $`S`$, and let $`\varphi\in\ell^2(\mathcal C_S\times I_S)`$ be its column coordinates: its values at the class representatives, written in the Weyl–Bessel coordinates. Then the Poincaré series

```math
h\longmapsto\sum_{a}\varphi_a\sum_{\gamma\in B_Y(E)}W^{\mathrm{cut}}_a(\gamma h)
```

of $`\varphi`$ over the [rational Bessel subgroup](../definitions/grh_rat_bessel.md) $`B_Y(E)`$ is [generic](../definitions/grh_grading_is_generic.md) for $`Y`$. Here $`a`$ runs over the pairs (class, Bessel coordinate) of $`S`$, the inner sum uses the unconditional sum of item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and for $`a=(d,i)`$ the cut Bessel function $`W^{\mathrm{cut}}_a(h)`$ is the real value of the [class cutoff](../definitions/grh_class_cutoff.md) at $`d`$ (item 18 of the same conventions) times the full Bessel function in coordinate $`i`$, both evaluated at $`\mathrm{fr}_\infty(h_\infty)`$, when $`\mathrm{fr}_f^{-1}(h_d^{-1}\eta)\,h_f`$ lies in the standard principal level at the chosen places, and $`0`$ otherwise; here $`\mathrm{fr}_\infty`$ and $`\mathrm{fr}_f`$ are the archimedean and finite frame changes given by the fit, and $`h_d`$ is the representative of the class $`d`$.

## Proof

**Notation.**
- $`G=G(E,\varepsilon)=G_\infty\times G_f`$, and $`h=(h_\infty,h_f)`$ for its elements; $`G_f=G_f(E,I_{\mathrm{Bessel}})`$.
- $`K^{\mathrm{std}}\le G_f`$ is the standard principal level at the chosen places. It is the common kernel of the chosen residue reductions on the integral subgroup $`K_0\le G_f`$. The subgroup $`K_0`$ is open because all entries of a matrix and its inverse must lie in the open subring $`\widehat{\mathcal O}_E`$. On $`K_0`$ each reduction is locally constant, since fixing an entry modulo the maximal ideal at a chosen place imposes an open condition. The Bessel index set is finite, and the two level primes each have finitely many chosen places. Thus [openness of a level defined by finitely many reductions](grh_is_open_level_of.md), applied to this family and the trivial residual subgroup, gives openness of $`K^{\mathrm{std}}`$ in $`G_f`$. Under the assumed fit, the [finite frame change](grh_mem_std_principal_level_iff.md) identifies $`K^{\mathrm{std}}`$ with the reduction kernel in lattice coordinates.
- $`P`$ is the Poincaré series of the statement, $`P(h)=\sum_a\varphi_a\sum_{\gamma\in B_Y(E)}W^{\mathrm{cut}}_a(\gamma h)`$.
- $`\lambda=-(g\varpi)^{-1}\in E`$. Here $`g=g_0g_1`$ is the level product; group elements are written $`x,y,h,n,m,b`$, never $`g`$.
- $`T=T_{S,\mathbb A_E}=\mathrm{diag}(I_\kappa,-N)`$ is the [middle Gram matrix](../definitions/grh_rat_middle.md) over $`\mathbb A_E`$ ($`N`$ embedded diagonally). $`G_S(\mathbb A_E)=U(J_T)`$ is the [unitary group of the filling](../definitions/grh_filling_g_2.md), with $`J_T`$ the [split Gram matrix](../definitions/grh_split_gram.md).
- $`\mathfrak a(h)=M_V(h)=x_Vhx_V^{-1}`$ is the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), with $`x_V`$ the point of $`V`$.
- $`\sigma(h)=\sigma_T(\mathfrak a(h))\in\mathbb A_E`$, with $`\sigma_T`$ the [simple-root sum](../definitions/grh_simple_root_sum.md), and $`\chi(h)=\psi_E(\iota(\lambda)\sigma(h))`$, with $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md) and $`\iota`$ the [diagonal embedding](../definitions/grh_to_adele_2.md).
- For $`y\in G`$ put $`U_y=\{x\in G:(y^{-1}x)_f\in K^{\mathrm{std}}\}`$.

Because the indexing of $`Y`$ is the [Bessel indexing](../definitions/grh_bessel_index_equiv.md) $`\Phi_{\mathfrak s}\colon\kappa\sqcup\{0,\dots,2\varrho\}\to I_{\mathrm{Bessel}}`$, the grading has $`X=\kappa`$ and $`s=2\varrho+1`$. Its parameter is the prime $`N`$ of $`S`$.

Two more pieces of notation.
- $`i_Y\colon G(E,\mathbf 1_\kappa)\to G`$ is the inclusion of the definite factor, with $`\mathbf 1_\kappa`$ the constant sign $`1`$ on $`\kappa`$. By [the rational-coordinate matrix of the definite factor](grh_rat_coord_matrix_incl_x.md), $`M_V(i_Y(b))=b\oplus_{\Phi_{\mathfrak s},\Phi_{\mathfrak s}}I_{2\varrho+1}`$, the [reindexed block-diagonal matrix](../definitions/grh_graded_blocks.md) with the adelic matrix of $`b`$ on $`\kappa`$ and the identity on the string indices. Since $`\Phi_{\mathfrak s}`$ sends $`k\in\kappa`$ to the middle index $`k`$ and the string summand onto $`\{e_a\}\cup\{z\}\cup\{e^*_a\}`$, this is $`D(b)=\mathrm{diag}(I_\varrho,b,1,I_\varrho)`$, the [block-diagonal embedding](../definitions/grh_to_bessel_h.md).
- *Finite frame change.* Let $`B^{\mathrm{lat}}`$ be the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) of $`S`$, and let $`\iota_\kappa\colon G_f(E,\kappa)\to G^{\mathrm{lat}}_f`$ be the [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md), $`\iota_\kappa(c)=(B^{\mathrm{lat}})^{-1}D(c)B^{\mathrm{lat}}`$, a group homomorphism into the [finite unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md). For a class $`d`$ with chosen representative $`r_d\in G_f(E,\kappa)`$ we have $`h_d=\iota_\kappa(r_d)`$ ([class representative](../definitions/grh_filling_h.md)). The finite frame change of the fit is the group isomorphism $`\mathrm{fr}_f\colon G_f\to G^{\mathrm{lat}}_f`$,

  $`\displaystyle \mathrm{fr}_f(k)=\iota_\kappa(\eta)^{-1}(B^{\mathrm{lat}})^{-1}x_{V,f}\,k\,x_{V,f}^{-1}B^{\mathrm{lat}}\iota_\kappa(\eta),`$

  conjugation by $`x_{V,f}`$, then the [change to the lattice basis](../definitions/grh_to_lat_basis.md), then conjugation by $`\iota_\kappa(\eta)^{-1}`$. In the statement, $`h_d^{-1}\eta`$ stands for $`h_d^{-1}\iota_\kappa(\eta)`$, so the cut condition reads $`\mathrm{fr}_f^{-1}(h_d^{-1}\iota_\kappa(\eta))\,h_f\in K^{\mathrm{std}}`$. For $`q\in G`$, the finite component of $`\mathfrak a(q)`$ is $`x_{V,f}q_fx_{V,f}^{-1}`$, because taking the finite component is a ring homomorphism applied entrywise. Writing $`\mathfrak a(q)_f=(B^{\mathrm{lat}})^{-1}x_{V,f}q_fx_{V,f}^{-1}B^{\mathrm{lat}}`$ for its image in the lattice basis, we get $`\mathrm{fr}_f(q_f)=\iota_\kappa(\eta)^{-1}\mathfrak a(q)_f\,\iota_\kappa(\eta)`$.

**Step 0: preliminaries.**

(a) *$`J_V=J_S`$, and $`\mathfrak a`$ is a homomorphism into $`G_S(\mathbb A_E)`$.* By the [grading](../definitions/grh_grading_2.md), $`J_V`$ is the graded Gram matrix for the indexing $`\Phi_{\mathfrak s}`$. On $`\kappa`$ it is the identity. On string indices $`a,b\in\{0,\dots,2\varrho\}`$ it is nonzero only for $`a+b=2\varrho`$, with value $`1`$ if $`a\ne b`$ and $`-N`$ if $`a=b=\varrho`$. For $`a<\varrho`$ we have $`\Phi_{\mathfrak s}(a)=e_a`$ and $`\Phi_{\mathfrak s}(2\varrho-a)=e^*_a`$, and $`\Phi_{\mathfrak s}(\varrho)=z`$. So $`J_V`$ pairs $`e_a`$ with $`e^*_a`$ by $`1`$, has $`-N`$ at $`(z,z)`$, has the identity on $`\kappa`$, and is zero elsewhere. This is the [rational Gram matrix](../definitions/grh_rat_gram.md) $`J_S`$.

Now let $`h\in G`$. Write $`J_\varepsilon`$ for the standard form, so that $`x_V^*J_{V,\mathbb A}x_V=J_\varepsilon`$ and $`h^*J_\varepsilon h=J_\varepsilon`$. Then

```math
\mathfrak a(h)^*J_{V,\mathbb A}\mathfrak a(h)=x_V^{-*}h^*J_\varepsilon hx_V^{-1}=J_{V,\mathbb A}=J_T .
```

So $`\mathfrak a(h)\in G_S(\mathbb A_E)`$, and $`h\mapsto\mathfrak a(h)`$ is a group homomorphism, since it is conjugation by $`x_V`$.

(b) *$`N_Y\subseteq B_Y`$.* By definition, $`n\in`$ $`N_Y`$ [↗](../definitions/grh_unipotent.md) means $`M_V(n)_{ik}=\delta_{ik}`$ whenever $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)`$. Membership in $`B_Y`$ [↗](../definitions/grh_bessel_group.md) asks for the same equality only under the stronger hypothesis $`t(k)\le\mathrm{gr}_Y(k)`$ and $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)`$. So for $`n\in N_Y`$ we get $`n\in B_Y`$, and then $`\mathfrak a(n)\in\mathsf S=Q_{\varrho+1}`$ by Claim 1 below.

*Claim 1. If $`q\in B_Y`$, then $`\mathfrak a(q)`$ lies in the Bessel subgroup $`\mathsf S=Q_{\varrho+1}`$ of $`G_S(\mathbb A_E)`$, the subgroup of elements unitriangular on the Bessel frame $`(e_0,\dots,e_{\varrho-1},z)`$.*

*Proof of Claim 1.* Let $`\mathrm{gr}=\mathrm{gr}_Y`$ be the [integer grade](../definitions/grh_grade_of.md), $`\ell`$ the [level](../definitions/grh_fi_level.md) and $`\mathrm{fl}`$ the [floor](../definitions/grh_floor_of.md) on $`I_{\mathrm{Bessel}}`$. The grade of the string index $`\Phi_{\mathfrak s}(a)`$ is $`s-1-2a=2\varrho-2a`$, and the grade of an index of $`\kappa`$ is $`0`$. Hence $`\mathrm{gr}(e_a)=2\varrho-2a`$ and $`\mathrm{gr}(e^*_a)=\mathrm{gr}(\Phi_{\mathfrak s}(2\varrho-a))=2a-2\varrho`$ for $`a<\varrho`$, and $`\mathrm{gr}=0`$ on the middle block. Since $`\ell(e_a)=a`$, $`\ell=\varrho`$ on the middle block and $`\ell(e^*_a)=2\varrho-a`$, we get $`\mathrm{gr}=2\varrho-2\ell`$ on all of $`I_{\mathrm{Bessel}}`$. So $`\mathrm{gr}(i)\le\mathrm{gr}(k)`$ if and only if $`\ell(i)\ge\ell(k)`$.

Next, the condition $`t(k)\le\mathrm{gr}(k)`$ in the definition of $`B_Y`$ fails for $`k\in\kappa`$, where $`t=1>0=\mathrm{gr}`$. For a string index it means $`\mathrm{gr}(k)\ge0`$. This holds exactly for $`k\in\{e_0,\dots,e_{\varrho-1},z\}`$, since $`2a-2\varrho<0`$ for $`a<\varrho`$. So $`q\in B_Y`$ says:
```math
\mathfrak a(q)_{ik}=\delta_{ik}\quad\text{for every }k\in\{e_0,\dots,e_{\varrho-1},z\}\text{ and every }i\text{ with }\ell(i)\ge\ell(k).
```
On the other side, [the membership criterion](grh_mem_unitri_group.md) for $`Q_l`$ with $`l=\varrho+1`$ says that $`u\in U(J_T)`$ lies in $`Q_{\varrho+1}`$ if and only if $`u_{ij}=\delta_{ij}`$ whenever $`\ell(j)\le\ell(i)`$ and $`\max\{\mathrm{fl}(j),\ell(j)\}<\varrho+1`$; the alternative $`\varrho+1<\varrho+1`$ is false. The condition $`\max\{\mathrm{fl}(j),\ell(j)\}<\varrho+1`$ holds exactly for the frame indices: $`\mathrm{fl}(e_a)=\ell(e_a)=a`$ and $`\mathrm{fl}(z)=\ell(z)=\varrho`$, while $`\mathrm{fl}=\varrho+1`$ on $`\kappa`$ and $`\ell(e^*_a)=2\varrho-a\ge\varrho+1`$. So both conditions are the same. Since $`\mathfrak a(q)\in G_S(\mathbb A_E)=U(J_T)`$ by (a), $`\mathfrak a(q)\in\mathsf S`$. $`\square`$

(c) *$`\chi`$ is a character on $`N_Y`$.* Let $`n,m\in N_Y`$. By (a) and (b), $`\mathfrak a(nm)=\mathfrak a(n)\mathfrak a(m)`$ with both factors in $`\mathsf S`$. So [additivity of the simple-root sum](grh_simple_root_sum_mul.md) gives $`\sigma(nm)=\sigma(n)+\sigma(m)`$. Also $`\mathfrak a(1)=1`$ lies in the subgroup $`\mathsf H=H_{\varrho+1}`$, so $`\sigma(1)=0`$ by [vanishing on the Bessel middle subgroup](grh_simple_root_sum_eq_zero_of_mem_bessel_h.md). The character laws of $`\psi_E`$ then give

```math
\chi(nm)=\chi(n)\chi(m),\qquad \chi(1)=1 .
```

(d) *Topology.*
- $`G`$ is a topological group: it is a product of matrix groups over $`\mathbb C`$ and over $`\mathbb A_{E,f}`$. The projection $`h\mapsto h_f`$ is a continuous homomorphism.
- Since $`K^{\mathrm{std}}`$ is open, $`U_y`$ is the preimage of $`K^{\mathrm{std}}`$ under the continuous map $`x\mapsto(y^{-1}x)_f`$, hence open. It contains $`y`$, since $`(y^{-1}y)_f=1`$.
- The archimedean frame change $`\mathrm{fr}_\infty`$ is continuous. At each infinite place $`v`$ it is $`h_v\mapsto d_v^{-1}x_{V,v}h_vp^{-1}`$ for fixed invertible matrices $`d_v`$, $`x_{V,v}`$ and $`p`$, the frame of $`\varepsilon`$.
- Each coordinate $`y\mapsto W_S(y)_i`$ of the [Bessel function](../definitions/grh_bessel_fn.md) is continuous. Here $`W_S`$ denotes the full Bessel function. Its $`i`$-th coordinate is the finite product over infinite places $`v`$ of the $`i(v)`$-th coordinates of the continuous maps $`W_{v,\mathrm{full}}`$ evaluated at $`y(v)`$.
- Hence, for every fixed $`b\in G`$, the map $`x\mapsto W_S(\mathrm{fr}_\infty((bx)_\infty))_i`$ is continuous.

(e) *Conjugation and $`\iota`$.* For $`z\in E`$ we have $`\iota(\overline z)=\overline{\iota(z)}`$. At an infinite place this holds because $`E`$ is a CM field: complex conjugation induces the CM involution under every complex embedding $`\Phi_w`$. On $`\mathbb A_{E,f}`$ it holds because the involution there is the continuous extension of the CM involution of $`E`$. The involution of $`\mathbb A_E`$ is a ring automorphism of the commutative ring $`\mathbb A_E`$.

(f) *Finiteness of the outer index set $`\mathcal C_S\times I_S`$.* Apply [cocompactness of the finite adelic image for a definite unitary space](grh_exists_is_compact_finite_part.md) to the [standard pointed definite space](../definitions/grh_std_space_2.md) $`I_\kappa`$ on the finite index set $`\kappa`$, whose signs are all $`+1`$. This yields a compact set $`C_f\subseteq G_f(E,\kappa)`$ such that every $`g_f\in G_f(E,\kappa)`$ admits $`\gamma_f`$ in the [finite adelic image](../definitions/grh_space_gamma_f.md) $`\Gamma_{I_\kappa,f}`$ with $`\gamma_fg_f\in C_f`$. By the definition of [filling data](../definitions/grh_filling_2.md), the column level $`K_c`$ is open in the topological group $`G_f(E,\kappa)`$. Every left coset $`xK_c`$ is therefore open in $`G_f(E,\kappa)`$, and hence every double coset $`\Gamma_{I_\kappa,f}xK_c=\bigcup_{\gamma\in\Gamma_{I_\kappa,f}}(\gamma x)K_c`$ is open as well. Thus the quotient topology on the [filling class set](../definitions/grh_filling_classes.md) $`\mathcal C_S=\Gamma_{I_\kappa,f}\backslash G_f(E,\kappa)/K_c`$ is discrete. The continuous quotient map $`G_f(E,\kappa)\to\mathcal C_S`$ maps the compact set $`C_f`$ onto a compact subset of this discrete space, which is finite; since $`C_f`$ meets every left $`\Gamma_{I_\kappa,f}`$-orbit, this image is all of $`\mathcal C_S`$, so $`\mathcal C_S`$ is finite. Moreover, the [Bessel coordinate set](../definitions/grh_bessel_coord.md) $`I_S=\prod_{v\in V_E^\infty}I_v`$ is a finite product of finite sets, because $`E`$ is a number field (so $`V_E^\infty`$ is finite) and each local Bessel system of $`S`$ has a finite coordinate index set $`I_v`$. Hence $`I_S`$ is finite, and therefore $`\mathcal C_S\times I_S`$ is finite.

**Step 1: left invariance (condition 2 of genericity).** Let $`\gamma\in B_Y(E)`$ and $`h\in G`$. Claim 2 with $`\Delta=B_Y(E)`$ gives $`P(\gamma h)=P(h)`$.

*Claim 2. Let $`\Delta\le G`$ be a subgroup and $`P_\Delta(h)=\sum_a\varphi_a\sum_{\gamma'\in\Delta}W^{\mathrm{cut}}_a(\gamma'h)`$. Then $`P_\Delta(\gamma h)=P_\Delta(h)`$ for all $`\gamma\in\Delta`$ and $`h\in G`$.*

*Proof of Claim 2.* Fix $`a`$. Since $`\Delta`$ is a subgroup, $`\gamma'\mapsto\gamma'\gamma`$ is a bijection of $`\Delta`$, with inverse $`\gamma'\mapsto\gamma'\gamma^{-1}`$. The family $`(W^{\mathrm{cut}}_a(\gamma'\gamma h))_{\gamma'\in\Delta}`$ is the family $`(W^{\mathrm{cut}}_a(\gamma''h))_{\gamma''\in\Delta}`$ reindexed by this bijection. Reindexing by a bijection does not change unconditional summability or the unconditional sum. If neither family is summable, both sums are $`0`$ by convention. So the inner sums at $`\gamma h`$ and at $`h`$ agree for every $`a`$. Multiplying by $`\varphi_a`$ and summing over the finitely many $`a\in\mathcal C_S\times I_S`$ (Step 0(f)) gives the claim. $`\square`$

**Step 2: local normal form.** *Claim: for every $`y\in G`$ there is a continuous $`F_y\colon G\to\mathbb C`$ with*

```math
P(nx)=\chi(n)\,F_y(x)\qquad\text{for all }n\in N_Y,\ x\in U_y. \qquad\text{(2.1)}
```

We first prove two auxiliary claims.

*Claim 3. If $`h\in G`$ and $`P(h)\ne0`$, then there is $`r\in B_{Y,f}`$ with $`r\,h_f\in K^{\mathrm{std}}`$.*

*Proof of Claim 3.* $`P(h)`$ is a finite sum over $`a\in\mathcal C_S\times I_S`$ (Step 0(f)), so some $`a=(d,i)`$ has a nonzero inner sum $`\sum_{\gamma\in B_Y(E)}W^{\mathrm{cut}}_a(\gamma h)`$. This sum is not the conventional value $`0`$, so the family is summable, and some term is nonzero: there is $`\gamma\in B_Y(E)`$ with $`W^{\mathrm{cut}}_a(\gamma h)\ne0`$. By the definition of the cut Bessel function,
```math
q\,\gamma_fh_f\in K^{\mathrm{std}},\qquad q=\mathrm{fr}_f^{-1}\bigl(h_d^{-1}\iota_\kappa(\eta)\bigr).
```
We identify $`q`$. Put $`b_d=(1,r_d^{-1}\eta)\in G(E,\mathbf 1_\kappa)`$. By the notation above, $`\mathfrak a(i_Y(b_d))=D(b_d)`$, whose finite component is $`D(r_d^{-1}\eta)`$. Hence $`\mathfrak a(i_Y(b_d))_f=(B^{\mathrm{lat}})^{-1}D(r_d^{-1}\eta)B^{\mathrm{lat}}=\iota_\kappa(r_d^{-1}\eta)`$, and
```math
\mathrm{fr}_f\bigl(i_Y(b_d)_f\bigr)=\iota_\kappa(\eta)^{-1}\iota_\kappa(r_d^{-1}\eta)\,\iota_\kappa(\eta)=\iota_\kappa\bigl(\eta^{-1}(r_d^{-1}\eta)\eta\bigr)=\iota_\kappa(r_d^{-1}\eta)=h_d^{-1}\iota_\kappa(\eta).
```
Here we used that $`\iota_\kappa`$ is a group homomorphism and that $`\eta`$ commutes with $`r_d^{-1}\eta\in G_f(E,\kappa)`$, by the fit. Since $`\mathrm{fr}_f`$ is injective, $`q=i_Y(b_d)_f`$.

Now $`i_Y(b_d)\in B_Y`$. Indeed, by the proof of Claim 1, the columns $`k`$ with $`t(k)\le\mathrm{gr}(k)`$ are string indices. The column $`k`$ of $`b_d\oplus_{\Phi_{\mathfrak s},\Phi_{\mathfrak s}}I_{2\varrho+1}`$ at a string index is the unit vector at $`k`$: the identity block on string rows and the zero mixed block on $`\kappa`$ rows. So $`M_V(i_Y(b_d))_{ik}=\delta_{ik}`$ for all such $`k`$ and all $`i`$. Also $`\gamma\in B_Y(E)\subseteq B_Y`$. Hence $`x':=i_Y(b_d)\gamma\in B_Y`$. Put $`r=x'_f`$. The adelic matrix $`M_V((1,r))`$ has component $`x_{V,v}x_{V,v}^{-1}=1`$ at every infinite place $`v`$, and finite component $`x_{V,f}\,r\,x_{V,f}^{-1}`$, the finite component of $`M_V(x')`$. Every entry condition $`M_V(x')_{ik}=\delta_{ik}`$ defining $`B_Y`$ holds componentwise, hence also for $`M_V((1,r))`$. So $`(1,r)\in B_Y`$, that is, $`r\in B_{Y,f}`$. Finally $`r\,h_f=i_Y(b_d)_f\,\gamma_fh_f=q\,\gamma_fh_f\in K^{\mathrm{std}}`$. $`\square`$

*Claim 4. Every $`x'\in B_Y`$ can be written $`x'=m\,i_Y(a)`$ with $`m\in N_Y`$ and $`a\in G(E,\mathbf 1_\kappa)`$.*

*Proof of Claim 4.* By [the projection of the Bessel group onto the definite factor](grh_exists_bessel_group_proj.md), applied with $`X=\kappa`$ and a chosen enumeration of the finite set $`\kappa`$, there is a group homomorphism $`p\colon B_Y\to G(E,\mathbf 1_\kappa)`$ with $`x'\,i_Y(p(x'))^{-1}\in N_Y`$ for every $`x'\in B_Y`$. Put $`a=p(x')`$ and $`m=x'\,i_Y(a)^{-1}`$. Then $`m\in N_Y`$ and $`x'=m\,i_Y(a)`$. $`\square`$

*Case 1: $`P(nx)=0`$ for all $`n\in N_Y`$ and $`x\in U_y`$.* Then $`F_y=0`$ works.

*Case 2: there are $`n_0\in N_Y`$ and $`x_0\in U_y`$ with $`P(n_0x_0)\ne0`$.*
- By Claim 3 applied to $`h=n_0x_0`$, there is $`r\in B_{Y,f}`$ with $`r\,(n_0)_f(x_0)_f\in K^{\mathrm{std}}`$.
- By the definition of the [finite Bessel subgroup](../definitions/grh_bessel_fin.md), $`(1,r)\in B_Y`$. By Step 0(b), $`n_0\in B_Y`$. So $`b:=(1,r)\,n_0\in B_Y`$, and $`b^{-1}\in B_Y`$.
- By Claim 4 applied to $`b^{-1}`$, there are $`m\in N_Y`$ and $`a=(a_\infty,a_f)\in G(E,\mathbf 1_\kappa)`$ with $`b^{-1}=m\,i_Y(a)`$.

Let $`A`$ be the Weyl-to-Bessel isomorphism, $`\overline\rho_{k_w,0}`$ the complex-conjugate Weyl representation, and $`\cdot`$ the bilinear dot product. These are as in the [normal form of the Bessel Poincaré series](grh_gap_poincare_bessel_normal_form.md). Define

```math
F_y(x)=\chi(m)\;A\bigl(\overline\rho_{k_w,0}(a_\infty^{-1})\,\psi(a_f\eta)\bigr)\cdot W_S\bigl(\mathrm{fr}_\infty((bx)_\infty)\bigr).
```

This is a constant times a finite linear combination (over the finite set $`I_S`$ of Step 0(f)), with fixed coefficients, of the functions in Step 0(d). So $`F_y`$ is continuous.

Now let $`n\in N_Y`$ and $`x\in U_y`$. Then

```math
nx=n\,b^{-1}(bx)=(nm)\,\bigl(i_Y(a)\,(bx)\bigr),
```

and $`nm\in N_Y`$. The finite part of $`bx`$ is

```math
(bx)_f=r\,(n_0)_fx_f=\bigl[r\,(n_0)_f(x_0)_f\bigr]\,\bigl[(y^{-1}x_0)_f\bigr]^{-1}\,\bigl[(y^{-1}x)_f\bigr].
```

Each bracket lies in the subgroup $`K^{\mathrm{std}}`$: the first by the choice of $`r`$, the second because $`x_0\in U_y`$, and the third because $`x\in U_y`$. Hence $`(bx)_f\in K^{\mathrm{std}}`$.

The hypotheses of the normal form now hold: $`S`$ is admissible, $`E`$ carries a Weil datum, $`\psi`$ has level $`K_c`$, $`\varphi`$ is the column coordinates of $`\psi`$, $`nm\in N_Y`$, $`a\in G(E,\mathbf 1_\kappa)`$, and $`(bx)_f\in K^{\mathrm{std}}`$. The normal form gives

```math
P(nx)=\psi_E\bigl(\iota(\lambda)\,\sigma(nm)\bigr)\,A\bigl(\overline\rho_{k_w,0}(a_\infty^{-1})\psi(a_f\eta)\bigr)\cdot W_S\bigl(\mathrm{fr}_\infty((bx)_\infty)\bigr)=\chi(nm)\,\chi(m)^{-1}F_y(x).
```

By Step 0(c), $`\chi(nm)=\chi(n)\chi(m)`$, so $`P(nx)=\chi(n)F_y(x)`$. This proves (2.1). The values of $`\chi`$ lie on the unit circle, so $`\chi(m)^{-1}`$ makes sense.

**Step 3: $`P=F_y`$ on $`U_y`$.** Take $`n=1`$ in (2.1). Since $`\chi(1)=1`$ by Step 0(c), $`P(x)=F_y(x)`$ for every $`x\in U_y`$.

**Step 4: continuity (condition 1).** Let $`y\in G`$. By Step 0(d), $`U_y`$ is an open neighbourhood of $`y`$. On it $`P`$ coincides with the continuous function $`F_y`$ (Step 3). Hence $`P`$ is continuous at $`y`$. As $`y`$ was arbitrary, $`P`$ is continuous.

**Step 5: the shift matrix is $`c_Y`$ times the chain matrix.** Write $`f`$ for the [Bessel frame](../definitions/grh_bessel_frame.md), $`f(a)=e_a`$ for $`a<\varrho`$ and $`f(\varrho)=z`$, and $`e^*_a`$ for the [index](../definitions/grh_e_star.md) $`a`$ of the last block. Define the chain matrix $`C_T\in\mathrm{Mat}_{I_{\mathrm{Bessel}}}(\mathbb A_E)`$ by

```math
(C_T)_{y',x'}=\sum_{a=0}^{\varrho-1}\Bigl([x'=e_a]\,[y'=f(a+1)]+[y'=e^*_a]\,(J_T)_{f(a+1),x'}\Bigr)\qquad(y',x'\in I_{\mathrm{Bessel}}),
```

where $`[\,\cdot\,]`$ is $`1`$ if the condition holds and $`0`$ otherwise, $`y'`$ is the row index and $`x'`$ the column index.

*Claim 5. For every $`u\in U(J_T)`$, $`\mathrm{tr}(C_Tu)=\sigma_T(u)+\overline{\sigma_T(u^{-1})}`$.*

*Proof of Claim 5.* Expanding the trace,
```math
\mathrm{tr}(C_Tu)=\sum_{y',x'}(C_T)_{y',x'}u_{x',y'}=\sum_{a=0}^{\varrho-1}\Bigl(u_{e_a,f(a+1)}+\sum_{x'}(J_T)_{f(a+1),x'}u_{x',e^*_a}\Bigr)=\sum_{a=0}^{\varrho-1}\Bigl(u_{f(a),f(a+1)}+(J_Tu)_{f(a+1),e^*_a}\Bigr),
```
using $`f(a)=e_a`$ for $`a<\varrho`$. Multiplying $`u^{\mathrm H}J_Tu=J_T`$ on the left by $`(u^{-1})^{\mathrm H}=(u^{\mathrm H})^{-1}`$ gives $`J_Tu=(u^{-1})^{\mathrm H}J_T`$. By the block formula of the [split Gram matrix](../definitions/grh_split_gram.md), the column $`e^*_a`$ of $`J_T`$ is the unit vector at $`e_a`$. Hence
```math
(J_Tu)_{f(a+1),e^*_a}=\sum_k\overline{(u^{-1})_{k,f(a+1)}}\,(J_T)_{k,e^*_a}=\overline{(u^{-1})_{e_a,f(a+1)}}=\overline{(u^{-1})_{f(a),f(a+1)}}.
```
Summing over $`a`$, and using that the involution is additive, gives $`\sigma_T(u)+\overline{\sigma_T(u^{-1})}`$ by the definition of the [simple-root sum](../definitions/grh_simple_root_sum.md). $`\square`$

We show

```math
\mathsf L_Y=\iota(c_Y)\,C_T . \qquad\text{(5.1)}
```

For $`b<\varrho`$ we have $`(J_T)_{e_b,x}=[x=e^*_b]`$. We also have $`(J_T)_{z,x}=-N[x=z]`$, because $`T_{z,k}=0`$ for $`k\in\kappa`$ and $`T_{z,z}=-N`$.

Consider the defining sum of $`C_T`$ at an entry $`(y',x')`$. The first kind of term contributes only when $`y'=f(a+1)`$, which lies in the first block or is $`z`$. The second kind contributes only when $`y'=e^*_a`$, in the last block. So at most one term contributes, and the nonzero entries of $`C_T`$ are exactly:
- (C1) $`(f(a+1),e_a)`$ with value $`1`$, for $`0\le a\le\varrho-1`$;
- (C2) $`(e^*_a,e^*_{a+1})`$ with value $`1`$, for $`0\le a\le\varrho-2`$;
- (C3) $`(e^*_{\varrho-1},z)`$ with value $`-N`$, if $`\varrho\ge1`$.

By the definition of the [shift matrix](../definitions/grh_grading_shift.md), the $`\kappa`$ block and the mixed blocks of $`\mathsf L_Y`$ vanish. In the string block the entry at row $`\Phi_{\mathfrak s}(b')`$, column $`\Phi_{\mathfrak s}(b)`$ is nonzero only for $`b'=b+1`$, with $`0\le b\le 2\varrho-1`$. For $`b'=b+1`$ it equals $`\iota(c_Y)`$ times $`-N`$ if $`2b+1=s`$, that is $`b=\varrho`$; otherwise it equals $`\iota(c_Y)`$, because the case $`2b'=s`$ cannot occur ($`s`$ is odd). Using $`\Phi_{\mathfrak s}`$, these entries are:
- $`0\le b\le\varrho-1`$: entry $`(f(b+1),e_b)`$ with value $`\iota(c_Y)`$. Here $`\Phi_{\mathfrak s}(b)=e_b`$, and $`\Phi_{\mathfrak s}(b+1)`$ is $`e_{b+1}`$ or $`z`$, which is $`f(b+1)`$. This is $`\iota(c_Y)`$ times (C1) with $`a=b`$.
- $`b=\varrho`$: entry $`(e^*_{\varrho-1},z)`$ with value $`-\iota(c_Y)N`$. This is $`\iota(c_Y)`$ times (C3).
- $`\varrho+1\le b\le 2\varrho-1`$: entry $`(e^*_{2\varrho-b-1},e^*_{2\varrho-b})`$ with value $`\iota(c_Y)`$. With $`a=2\varrho-1-b\in\{0,\dots,\varrho-2\}`$, this is $`\iota(c_Y)`$ times (C2).

The three ranges of $`b`$ correspond bijectively to (C1), (C3) and (C2). Both matrices are zero for $`\varrho=0`$. This proves (5.1).

**Step 6: the character identity.** Let $`n\in N_Y`$ and put $`u=\mathfrak a(n)\in G_S(\mathbb A_E)=U(J_T)`$, whose matrix is $`M_V(n)`$, and $`\tau=\sigma(n)=\sigma_T(u)`$.
- By (5.1) and Claim 5,

  $`\displaystyle \mathrm{tr}(\mathsf L_YM_V(n))=\iota(c_Y)\mathrm{tr}(C_Tu)=\iota(c_Y)\bigl(\tau+\overline{\sigma_T(u^{-1})}\bigr).`$

- Since $`u\in\mathsf S`$ (Step 0(b)), [the simple-root sum of an inverse](grh_simple_root_sum_inv.md) gives $`\sigma_T(u^{-1})=-\tau`$. Hence

  $`\displaystyle \mathrm{tr}(\mathsf L_YM_V(n))=\iota(c_Y)(\tau-\overline\tau).`$

- Put $`w=\iota(\lambda)\tau`$, so that $`\chi(n)=\psi_E(w)`$. By hypothesis $`\lambda=jc_Y`$. By Step 0(e), the [Weil datum](../definitions/grh_weil_data.md) ($`\overline j=-j`$) and the grading ($`\overline{c_Y}=c_Y`$),

  $`\displaystyle \overline w=\iota(\overline{j}\,\overline{c_Y})\,\overline\tau=-\iota(jc_Y)\,\overline\tau .`$

- Therefore

  $`\displaystyle \iota(1/2)(w+\overline w)=\iota(1/2)\,\iota(j)\,\iota(c_Y)(\tau-\overline\tau)=\iota(j/2)\mathrm{tr}(\mathsf L_YM_V(n)).`$

- By Claim 6 below applied to $`\xi=w`$,

  $`\displaystyle \psi_E\bigl(\iota(j/2)\mathrm{tr}(\mathsf L_YM_V(n))\bigr)=\psi_E\bigl(\iota(1/2)(w+\overline w)\bigr)=\psi_E(w)=\chi(n). \qquad\text{(6.1)}`$

*Claim 6. For every $`\xi\in\mathbb A_E`$, $`\psi_E\bigl(\iota(1/2)(\xi+\overline\xi)\bigr)=\psi_E(\xi)`$.*

*Proof of Claim 6.* Write $`\xi=(\xi_\infty,\xi_f)`$ in $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ ([the adelic ring](../definitions/grh_a.md)). By the definition of $`\psi_E`$,
```math
\psi_E(\xi)=\mathbf e\Bigl(-\sum_{v\in V_E^\infty}2\mathrm{Re}\xi_\infty(v)\Bigr)\,\psi_{E,f}(\xi_f).
```
*Archimedean factor.* The component of $`\iota(1/2)`$ at an infinite place $`v`$ is $`1/2`$, so the $`v`$-component of $`\iota(1/2)(\xi+\overline\xi)`$ is $`\tfrac12(\xi_\infty(v)+\overline{\xi_\infty(v)})=\mathrm{Re}\xi_\infty(v)`$, whose real part is $`\mathrm{Re}\xi_\infty(v)`$. So the archimedean factors agree.

*Finite factor.* First, $`\psi_{E,f}(\overline x)=\psi_{E,f}(x)`$ for $`x\in\mathbb A_{E,f}`$. Indeed, the involution of $`\mathbb A_{E,f}`$ is the continuous extension of the CM involution of $`E`$ (Step 0(e)), and it maps $`\mathcal O_E`$ onto itself. The ring $`\widehat{\mathcal O}_E=\prod_{\mathfrak p}\mathcal O_{\mathfrak p}`$ is open, hence closed, in $`\mathbb A_{E,f}`$, and $`\mathcal O_E`$ is dense in it by the Chinese remainder theorem. So the involution maps $`\widehat{\mathcal O}_E`$ into itself. By the description of the [standard finite additive character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), write $`x=\alpha+\mu`$ with $`\alpha\in E`$ and $`\mu\in\widehat{\mathcal O}_E`$; then $`\psi_{E,f}(x)=\exp(2\pi i\mathrm{Tr}_{E/\mathbb Q}(\alpha))`$. Now $`\overline x=\overline\alpha+\overline\mu`$ with $`\overline\alpha\in E`$ and $`\overline\mu\in\widehat{\mathcal O}_E`$. The CM involution is a field automorphism of $`E`$ over $`\mathbb Q`$, so $`\mathrm{Tr}_{E/\mathbb Q}(\overline\alpha)=\mathrm{Tr}_{E/\mathbb Q}(\alpha)`$. Hence $`\psi_{E,f}(\overline x)=\psi_{E,f}(x)`$.

Now the finite component of $`\iota(1/2)`$ is $`1/2\in\mathbb A_{E,f}`$, which is fixed by the involution. Since the involution is a ring automorphism, $`\tfrac12\overline{\xi_f}=\overline{\tfrac12\xi_f}`$. So
```math
\psi_{E,f}\bigl(\tfrac12(\xi_f+\overline{\xi_f})\bigr)=\psi_{E,f}\bigl(\tfrac12\xi_f\bigr)\,\psi_{E,f}\bigl(\overline{\tfrac12\xi_f}\bigr)=\psi_{E,f}\bigl(\tfrac12\xi_f\bigr)^2=\psi_{E,f}(\xi_f).
```
Multiplying the two factors gives the claim. $`\square`$

**Step 7: the unipotent law (condition 3).** Let $`y\in G`$ and $`n\in N_Y`$. The degree hypothesis on $`M_V(n)-I`$ is not needed. Since $`y\in U_y`$, (2.1) and Step 3 give $`P(ny)=\chi(n)F_y(y)=\chi(n)P(y)`$. By (6.1),

```math
P(ny)=\psi_E\bigl(\iota(j/2)\mathrm{tr}(\mathsf L_YM_V(n))\bigr)\,P(y).
```

Steps 4, 1 and 7 are the three conditions of [genericity](../definitions/grh_grading_is_generic.md), so $`P`$ is generic for $`Y`$. $`\square`$

## Formalization

```lean
lemma Filling.Fits.isGeneric_poincare ψ [S.IsAdmissible] (hjc : WeilData.j * Y.c = -(S.g * S.ϖ :
  E)⁻¹) : Y.IsGeneric (h.poincare (h.columnCoords ψ) Y.ratBessel) :=
```
