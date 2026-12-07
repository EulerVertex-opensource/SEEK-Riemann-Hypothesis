---
type: lemma
title: "Nonvanishing of an unfolding stage forces nearby lattice lines"
status: draft
source:
  kind: note
depends_on: [grh_has_near_lines_step, grh_spans_lattice_grading_y, grh_filling_fits, grh_level_of_le_kf, grh_pi_idele_spec, grh_is_admissible_comb_name, grh_proj_on_vac_elem, grh_generator_spec, grh_valued_generator, grh_span_pi_g_bar, grh_fin_heis_op_comm, grh_fin_heis_op_vac_elem, grh_mem_std_lattice_iff_psi0, grh_has_degree_ge_two_of_odd, grh_is_generic_unfold_stage, grh_exists_eq_sub_central_gen, grh_unfold_stage_even, grh_unfold_stage_update, grh_evaluated_datum_out, grh_incl_x_inr, grh_scalar_fin_central_gen_mem, grh_max_compact_at_le_level_of, grh_not_is_chosen_of_n_mem, grh_level_norm_mem_and_not_mem_of_mem_q, grh_is_split_level_pi_places, grh_char_unramified_at_rank_twist_of_n_mem, grh_mem_std_principal_level_iff, grh_rat_coord_matrix_incl_x, grh_mem_bessel_group_iff, grh_snd_mem_bessel_fin, grh_v_chosen_idele, grh_pi_g_bar_mul_star, grh_gap_exists_mem_bessel_fin, grh_exists_bessel_group_proj, lib_class_sum_compact_at_infinity]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_tame_char, grh_ramified_columns, grh_chosen_level, grh_data_u3f1, grh_unfold_stage, grh_grading_y, grh_idele_a, grh_space_y, grh_signs_y, grh_chosen_idele, grh_modulus_generator, grh_data_u1d52a, grh_chosen_place, grh_upsilon_y, grh_datum_y, grh_const_term_at_t, grh_pair_eval_y, grh_middle_pair, grh_data_lift_kernel, grh_pair_weil_finite, grh_alg_form_coeff, grh_chain2, grh_two_kernel_action, grh_central_rep, grh_central_gen, grh_level_y, grh_level_of_2, grh_data_level_places, grh_bessel_fin, grh_unipotent, grh_supported_on, grh_lattice_scale, grh_weil_data, grh_stably_unram, grh_is_split_squarefree, grh_pi_places, grh_pi_idele, grh_std_lattice_2, grh_fin_heis_op, grh_incl_x_fin, grh_rank_twist, grh_rat_bessel, grh_incl_h_fin, grh_to_bessel_h, grh_filling_h, grh_graded_lattice_basis, grh_grading_2, grh_space_2, grh_class_integral, grh_kernel_lift, grh_lift_in_pairs, grh_evaluated_datum]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.hasNearLines_of_unfoldStage_ne_zero"
  module: "New.Seesaw.UnfoldingStages"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/UnfoldingStages.lean"
  lines: "72-112"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, with $`m`$ theta lifts, CM field $`E`$ and $`\varrho`$ the [truncated half-count of lifts](../definitions/grh_data_u3f1.md). Let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$ with finite set of places $`Q`$, let $`\phi\in\mathcal C_{\mathrm{ram}}`$ be a [ramified column](../definitions/grh_ramified_columns.md), and for every $`k`$ let $`\xi_k\in G_\infty(E,\epsilon_{Y_k})`$ and $`y_k\in G_f(E,I_k)`$, where $`Y_k`$ is the [chosen space](../definitions/grh_space_y.md) with [signs](../definitions/grh_signs_y.md) $`\epsilon_{Y_k}`$. Assume $`y_0\in K_{\mathrm{chosen}}`$, the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md). Let $`k\in\mathbb N`$ with $`k\le 2\varrho+1`$, let $`\mathcal Y_k`$ be the [chosen grading](../definitions/grh_grading_y.md) of $`Y_k`$, with string length $`s`$, and let $`g\in G_k`$ be such that the [unfolding stage](../definitions/grh_unfold_stage.md) $`F^{\mathrm{unf}}_{k,\mathcal Y_k}`$ built from $`\vartheta`$, $`\phi`$, $`(\xi_k)`$ and $`(y_k)`$ satisfies $`F^{\mathrm{unf}}_{k,\mathcal Y_k}(g)\ne0`$. Put $`a=\alpha_G`$, the [finite idele](../definitions/grh_idele_a.md) of $`D`$, and $`n=\lfloor (m-k+1)/2\rfloor`$ with truncated subtraction. Then $`\mathcal Y_k`$ has near lines at $`g_f`$: there are a matrix $`b\in\mathrm{GL}(I_k,\mathbb A_{E,f})`$ and finite ideles $`\beta_i`$, indexed by the string indices $`i`$ of $`\mathcal Y_k`$, such that

1. $`b`$ is block triangular for the flag order of the indexing of $`\mathcal Y_k`$, $`b^{-1}x_{Y_k,f}\,g_f\in\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$ (the integral general linear group), where $`x_{Y_k,f}`$ is the finite frame of $`Y_k`$, and the diagonal entry of $`b`$ at the $`i`$th string index is $`\beta_i`$;
2. for every string index $`i`$ and every finite place $`w`$ of $`E`$,

```math
\Bigl|\mathrm{ord}_w(\beta_i)-\mathrm{ord}_w\bigl((a/\bar a)^n c_i\bigr)\Bigr|\le\begin{cases}k,& w\in Q\text{ or }\bar w\in Q,\\ 0,&\text{otherwise,}\end{cases}
```

where $`\mathrm{ord}_w`$ is the logarithmic valuation at $`w`$ and $`c_i=1`$ if $`s`$ is odd, $`c_i=a^{-1}`$ if $`s`$ is even and $`2i< s`$, and $`c_i=\bar a`$ otherwise.

## Proof

**Conventions.** $`\vartheta,\phi,(\xi_k),(y_k)`$ are fixed. For $`k\le2\varrho+1`$ write $`F_k=F^{\mathrm{unf}}_{k,\mathcal Y_k}`$ for the [unfolding stage](../definitions/grh_unfold_stage.md) built from these data. Put $`a=\alpha_G`$ and $`n_k=\lfloor(m-k+1)/2\rfloor`$ (truncated subtraction). Let $`\ell_k`$ be the string length of $`\mathcal Y_k`$ and $`x_k=(\xi_k,y_k)`$. For a finite place $`w`$, $`\mathrm{ord}_w`$ is the normalized additive valuation of the $`w`$-component. The logarithmic valuation $`\log v_w`$ of the statement equals $`-\mathrm{ord}_w`$. The conditions in the statement involve only absolute values of differences, so they read the same with $`\mathrm{ord}_w`$. We use "adapted basis" and "$`Y`$ has near lines $`(a,Q,n,k)`$ at $`y`$" in the sense of [one unfolding step](grh_has_near_lines_step.md). In this language the conclusion of the statement reads: *$`\mathcal Y_k`$ has near lines $`(a,Q,n_k,k)`$ at $`g_f`$.*

We prove by induction on $`k`$ the claim

```math
\mathrm C(k):\qquad\text{for every }g\in G_k,\quad F_k(g)\ne0\ \Longrightarrow\ \mathcal Y_k\text{ has near lines }(a,Q,n_k,k)\text{ at }g_f,
```

for all $`k\le2\varrho+1`$.

**Step 0: parity.** By the definition of [admissible data](../definitions/grh_data_2.md), $`m=2^{q+1}`$ for some $`q\in\mathbb N`$. So $`m\ge2`$ is even, $`\varrho=m/2-1`$ and $`2\varrho+1=m-1`$. By the definition of the [chosen grading](../definitions/grh_grading_y.md), $`\ell_k=2\varrho+1-k=m-1-k`$. Let $`k\le2\varrho=m-2`$. Then $`m-k\ge2`$, so no truncation occurs in $`n_k`$ or $`n_{k+1}`$, and $`\ell_{k+1}+1=\ell_k`$. If $`\ell_k`$ is odd, then $`m-k`$ is even and $`n_k=(m-k)/2=n_{k+1}`$. If $`\ell_k`$ is even, then $`m-k`$ is odd and $`n_k=(m-k+1)/2=n_{k+1}+1`$.

**Step 1: $`k=0`$.** By the [definition of the unfolding stage](../definitions/grh_unfold_stage.md), $`F_0(g)=\sum_{\mathbf a}v_{\mathbf a}\sum'_{\gamma\in\Delta}W^{\mathrm{cut}}_{\mathbf a}(\gamma g)`$. Here $`v=\mathrm{coord}_D(\phi)`$, $`\Delta=B_{\mathcal Y_0}(E)=\Gamma_{Y_0}\cap B_{\mathcal Y_0}`$ is the [rational Bessel subgroup](../definitions/grh_rat_bessel.md) of $`\mathcal Y_0`$, and the primed sum is the unconditional sum, with value $`0`$ for a nonsummable family. The index $`\mathbf a=(d,i)`$ runs over pairs of a class $`d`$ and a Bessel coordinate $`i`$. The seeds come from the fit of the filling of $`D`$ to $`(Y_0,\mathcal Y_0)`$ given by [the filling fits](grh_filling_fits.md). For this fit, $`W^{\mathrm{cut}}_{(d,i)}(h)`$ is the class cutoff at $`d`$ times the $`i`$-th Bessel coordinate, both evaluated at the archimedean frame change of $`h_\infty`$, when $`\mathfrak f^{-1}\bigl(h_d^{-1}\iota_\kappa(\eta)\bigr)h_f\in K^{\mathrm{std}}`$, and $`W^{\mathrm{cut}}_{(d,i)}(h)=0`$ otherwise. In this condition:

- $`\kappa=X_0`$ is the definite index set and $`\iota_\kappa`$ the [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md), $`\iota_\kappa(h)=(B^{\mathrm{lat}})^{-1}D(h)B^{\mathrm{lat}}`$, where $`D`$ is the [block-diagonal embedding](../definitions/grh_to_bessel_h.md);
- $`\eta`$ is the finite scalar matrix of the fit, central in $`G_f(E,\kappa)`$;
- $`h_d=\iota_\kappa(r_d)`$ for the chosen representative $`r_d`$ of $`d`$, by the [definition](../definitions/grh_filling_h.md) of $`h_d`$;
- $`\mathfrak f`$ is the finite frame change of the fit, $`\mathfrak f(t)=\iota_\kappa(\eta)^{-1}(B^{\mathrm{lat}})^{-1}x_ftx_f^{-1}B^{\mathrm{lat}}\iota_\kappa(\eta)`$ for $`t\in G_f(E,I_0)`$ with $`x_f=x_f(Y_0)`$, as in [the standard principal level criterion](grh_mem_std_principal_level_iff.md).

The standard principal level $`K^{\mathrm{std}}`$ is the subgroup of integral elements whose reductions at the chosen places are the identity. That is the [congruence level](../definitions/grh_level_of_2.md) of the family of chosen places with trivial subgroup (Lean `Filling.stdPrincipalLevel`, New/Filling/PoincareSeries.lean:36-37). Hence $`K^{\mathrm{std}}\le K_0`$ by [the congruence level is integral](grh_level_of_le_kf.md).

*Claim A (a Bessel translate into the principal level).* If $`F_0(g)\ne0`$, there is $`r\in B_{\mathcal Y_0,f}`$ with $`rg_f\in K^{\mathrm{std}}`$.

*Proof of Claim A.* Since $`F_0(g)\ne0`$, some $`\mathbf a=(d,i)`$ has $`\sum'_{\gamma\in\Delta}W^{\mathrm{cut}}_{\mathbf a}(\gamma g)\ne0`$. The zero family has sum $`0`$, and so does a nonsummable family. So some $`\gamma\in\Delta`$ has $`W^{\mathrm{cut}}_{\mathbf a}(\gamma g)\ne0`$, and therefore $`\mathfrak f^{-1}(h_d^{-1}\iota_\kappa(\eta))(\gamma g)_f\in K^{\mathrm{std}}`$. Put $`c=(1,r_d^{-1}\eta)\in G(E,\mathbf 1_\kappa)`$ and $`i_0=i_{\mathcal Y_0}`$. The grading $`\mathcal Y_0`$ has the Bessel indexing: $`\sigma_0`$ keeps $`X_0=\kappa`$ and sends the string to $`e_0,\dots,e_{\varrho-1},z,e^*_{\varrho-1},\dots,e^*_0`$. So by [the rational-coordinate matrix of the definite factor](grh_rat_coord_matrix_incl_x.md), $`M_{Y_0}(i_0(c))=c\oplus_{\sigma_0,\sigma_0}I_{2\varrho+1}`$. Its finite component is $`x_f\,i_0(c)_f\,x_f^{-1}=D(r_d^{-1}\eta)`$. Since $`\iota_\kappa`$ is a homomorphism and $`\eta`$ is central,

```math
\mathfrak f\bigl(i_0(c)_f\bigr)=\iota_\kappa(\eta)^{-1}\,\iota_\kappa(r_d^{-1}\eta)\,\iota_\kappa(\eta)=\iota_\kappa(r_d^{-1}\eta)=h_d^{-1}\iota_\kappa(\eta).
```

Hence $`\mathfrak f^{-1}(h_d^{-1}\iota_\kappa(\eta))=i_0(c)_f`$. The matrix $`c\oplus_{\sigma_0,\sigma_0}I_{2\varrho+1}`$ is block diagonal with identity string block, so its $`(j,l)`$ entry is $`\delta_{jl}`$ whenever $`j`$ or $`l`$ is a string index. By [the Bessel membership criterion](grh_mem_bessel_group_iff.md), $`i_0(c)\in B_{\mathcal Y_0}`$. Also $`\gamma\in\Delta\subseteq B_{\mathcal Y_0}`$. By [finite components of Bessel elements](grh_snd_mem_bessel_fin.md), $`i_0(c)_f,\gamma_f\in B_{\mathcal Y_0,f}`$. So $`r=i_0(c)_f\gamma_f\in B_{\mathcal Y_0,f}`$ and $`rg_f=i_0(c)_f(\gamma g)_f\in K^{\mathrm{std}}`$. $`\square`$

By [the chosen gradings span the graded lattice](grh_spans_lattice_grading_y.md) at $`k=0`$, $`x_f=\mathbf B_{\sigma_0}(a,\pi,u_0)K'`$ with $`K',K'^{-1}`$ integral. Here $`\mathbf B_{\sigma_0}`$ is the [graded lattice basis matrix](../definitions/grh_graded_lattice_basis.md) and $`u_0=(a/\bar a)^{\lfloor(\max(m,0)+1)/2\rfloor}=(a/\bar a)^{n_0}`$ is the [lattice scale](../definitions/grh_lattice_scale.md). The definite index set $`X_0=\{0,\dots,\max(n_0'-1,0)-1\}\sqcup\{\ast\}`$ (with $`n_0'`$ the rank at stage $`0`$) has the form $`X'\sqcup\{\ast\}`$.

*Claim B (exact lines at stage $`0`$).* If $`r\in B_{\mathcal Y_0,f}`$ and $`rg_f\in K^{\mathrm{std}}`$, then $`\mathcal Y_0`$ has near lines $`(a,Q,n_0,0)`$ at $`g_f`$.

*Proof of Claim B.* Write $`\ell=\ell_0`$, $`B_e=\mathbf B_{\sigma_0}(a,\pi,u_0)`$, and let $`o`$ be the flag order: $`o(\sigma_0(p))=4p+1`$ for a string index $`p`$ and $`o(\sigma_0(t))=2\ell`$ for $`t\in X_0`$. Call a matrix $`A`$ *triangular* if $`A_{jl}=0`$ whenever $`o(l)< o(j)`$. A product of triangular matrices is triangular. Its diagonal entry at a string index $`j=\sigma_0(p)`$ is the product of the two diagonal entries there, because $`o(j)=4p+1`$ is odd and differs from $`o`$ of every other index (the indices of $`X_0`$ have the even value $`2\ell`$).

(i) $`B_e`$ is triangular with diagonal entry $`u_0c_p`$ at $`\sigma_0(p)`$. By definition of $`\mathbf B_{\sigma_0}`$, the only entry off the diagonal that can be nonzero sits, for odd $`\ell`$, in row $`\sigma_0((\ell-1)/2)`$ and column $`\sigma_0(\ast)`$, where $`o=2\ell-1<2\ell`$. The string diagonal entry is $`u_0`$ times $`1`$, $`a^{-1}`$ or $`\bar a`$, which is $`u_0c_p`$.

(ii) $`M:=x_fr^{-1}x_f^{-1}`$ is triangular with string diagonal entries $`1`$. Indeed $`r^{-1}\in B_{\mathcal Y_0,f}`$, so $`(1,r^{-1})\in B_{\mathcal Y_0}`$ by the definition of the [finite Bessel subgroup](../definitions/grh_bessel_fin.md), and $`M`$ is the finite component of $`M_{Y_0}((1,r^{-1}))`$. By [the Bessel membership criterion](grh_mem_bessel_group_iff.md), $`M_{jl}=\delta_{jl}`$ whenever $`\mathrm{gr}(j)\le\mathrm{gr}(l)`$ and $`j`$ or $`l`$ is a string index, where $`\mathrm{gr}(\sigma_0(p))=\ell-1-2p`$ and $`\mathrm{gr}=0`$ on $`X_0`$. Let $`o(l)< o(j)`$ with $`j,l`$ not both in $`X_0`$. If both are string indices $`\sigma_0(p_j),\sigma_0(p_l)`$, then $`p_l< p_j`$, so $`\mathrm{gr}(j)<\mathrm{gr}(l)`$. If $`j\in X_0`$ and $`l=\sigma_0(p)`$, then $`4p+1<2\ell`$ gives $`2p\le\ell-1`$, so $`\mathrm{gr}(l)\ge0=\mathrm{gr}(j)`$. If $`j=\sigma_0(p)`$ and $`l\in X_0`$, then $`2\ell<4p+1`$ gives $`2p\ge\ell`$, so $`\mathrm{gr}(j)<0=\mathrm{gr}(l)`$. In each case $`M_{jl}=0`$. Also $`M_{jj}=1`$ at string indices.

(iii) Put $`B=MB_e`$. It is invertible and triangular, with diagonal entry $`\beta_p=u_0c_p=(a/\bar a)^{n_0}c_p`$ at $`\sigma_0(p)`$. Moreover $`B^{-1}x_fg_f=B_e^{-1}x_frx_f^{-1}x_fg_f=K'(rg_f)`$. Elements of $`K^{\mathrm{std}}\le K_0`$ are integral unitary matrices, whose inverses (their conjugate transposes) are integral too. So $`K'(rg_f)\in\mathrm{GL}_{I_0}(\widehat{\mathcal O}_E)`$. Thus $`(B,\beta)`$ is an adapted basis at $`g_f`$ with $`\mathrm{ord}_w(\beta_p)=\mathrm{ord}_w((a/\bar a)^{n_0}c_p)`$ for all $`p`$ and $`w`$, which is near lines $`(a,Q,n_0,0)`$. $`\square`$

If $`F_0(g)\ne0`$, Claims A and B show that $`\mathcal Y_0`$ has near lines $`(a,Q,n_0,0)`$ at $`g_f`$. This is $`\mathrm C(0)`$.

**Step 2: from $`k`$ to $`k+1`$.** Assume $`\mathrm C(k)`$ and $`k+1\le2\varrho+1`$, and let $`g\in G_{k+1}`$ with $`F_{k+1}(g)\ne0`$. Put $`H=\mathrm{Hom}(Y_k,Y_{k+1})`$ and $`\Upsilon_k=\Upsilon^Y_{\vartheta,k}`$ (the [vacuum datum](../definitions/grh_upsilon_y.md)). Let $`C(\cdot,\cdot)`$ be the [constant term at the string map](../definitions/grh_const_term_at_t.md) $`C^{\mathsf T}_{\mathcal Y_k,\mathcal Y_{k+1}}`$ for the characters $`\alpha_k`$ and the [datum](../definitions/grh_datum_y.md) $`I_H(v_k)(\Upsilon_k)`$. By definition,

```math
F_{k+1}(g)=\int_{B(\mathcal Y_k)}F_k(rx_k)\,C(rx_k,g)\,d\mu_{\mathcal Y_k}(r),
```

a Bochner integral that is $`0`$ when the integrand is not integrable. If the integrand vanished identically, the integral would be $`0`$. So there is $`r\in B(\mathcal Y_k)`$ with $`F_k(rx_k)\ne0`$ and $`C(rx_k,g)\ne0`$. Since $`k\le2\varrho+1`$, $`\mathrm C(k)`$ at the point $`rx_k\in G_k`$ shows that $`\mathcal Y_k`$ has near lines $`(a,Q,n_k,k)`$ at $`(rx_k)_f`$.

Let $`\mathfrak m=\mathfrak m_{\vartheta,1}`$ be the [level modulus](../definitions/grh_data_u1d52a.md) and $`b=t_{\mathfrak m}`$ its [idele generator](../definitions/grh_modulus_generator.md). This finite idele $`b`$ is not the matrix $`b`$ of the statement. We apply [one unfolding step](grh_has_near_lines_step.md) with:

- $`V=Y_k`$, $`V'=Y_{k+1}`$, $`Y=\mathcal Y_k`$, $`Y'=\mathcal Y_{k+1}`$ (both with parameter $`N`$), $`s=\ell_k`$, $`s'=\ell_{k+1}`$;
- $`x=rx_k`$, $`x'=g`$;
- $`\mu=\alpha_k`$, $`t=v_k`$, $`f=\Upsilon_k`$;
- $`m=n_k`$, $`m'=n_{k+1}`$ and this $`b`$.

Hypotheses 1 and 5 were just shown, and 2 and 3 hold by Step 0, since $`k\le2\varrho`$. Hypothesis 4 is Claim C below. Hypotheses 6, 7 and 8 are Steps 3, 4 and 5–6 below.

*Claim C (hypothesis 4).* Let $`c_{\mathcal Y_k}`$ be the constant of $`\mathcal Y_k`$. Then $`v_w(c_{\mathcal Y_k})=v_w((a\bar a)_w)`$ for every finite place $`w`$, with $`v_w`$ the multiplicative valuation.

*Proof of Claim C.* By the [definition of the chosen grading](../definitions/grh_grading_y.md), $`c_{\mathcal Y_k}=-(j\,g_{\mathrm{prod}}\,\varpi)^{-1}`$. Here $`j`$ is the element of the [Weil datum](../definitions/grh_weil_data.md), $`g_{\mathrm{prod}}=g_0g_1`$, and $`\varpi`$ is the fixed generator of the different ideal $`\mathfrak D`$ of $`\mathcal O_E`$ over $`\mathbb Z`$. Let $`m_w`$ be the exponent of $`\mathfrak p_w`$ in $`\mathfrak D`$. A uniformizer has value $`\exp(-1)`$, so $`v_w(\varpi)=\exp(-m_w)`$. The Weil datum gives $`v_w((j\alpha\bar\alpha)_w)=\exp(m_w)`$. Hence $`v_w((\alpha\bar\alpha)_w)=v_w(j\varpi)^{-1}`$.

For a finite idele $`t`$, the component $`\bar t_w`$ is the image of $`t_{\bar w}`$ under the conjugation $`E_{\bar w}\to E_w`$, so $`v_w(\bar t_w)=v_{\bar w}(t_{\bar w})`$. The same holds for elements of $`E`$. By [the local valuations of the chosen idele](grh_v_chosen_idele.md), $`v_u((\varpi_{\bar G})_u)=v_u(\overline{\pi_G})`$ at every finite place $`u`$. Applying this at $`u=w`$ and at $`u=\bar w`$,

```math
v_w\bigl((\varpi_{\bar G}\overline{\varpi_{\bar G}})_w\bigr)=v_w(\overline{\pi_G})\,v_{\bar w}(\overline{\pi_G})=v_w\bigl(\overline{\pi_G}\cdot\overline{\overline{\pi_G}}\bigr)=v_w(g_{\mathrm{prod}}),
```

by [the conjugate-product identity](grh_pi_g_bar_mul_star.md). Since $`a=\alpha\,\overline{\varpi_{\bar G}}^{\,-1}`$, we have $`a\bar a=\alpha\bar\alpha\,(\varpi_{\bar G}\overline{\varpi_{\bar G}})^{-1}`$. So

```math
v_w((a\bar a)_w)=v_w(j\varpi)^{-1}v_w(g_{\mathrm{prod}})^{-1}=v_w\bigl((j\,g_{\mathrm{prod}}\,\varpi)^{-1}\bigr)=v_w(c_{\mathcal Y_k}),
```

as $`v_w(-1)=1`$. $`\square`$ The lemma then shows that $`\mathcal Y_{k+1}`$ has near lines $`(a,Q,n_{k+1},k+1)`$ at $`g_f`$, which is $`\mathrm C(k+1)`$.

**Step 3: hypothesis 6.** By the [definition](../definitions/grh_idele_a.md) of $`\alpha_G`$, $`\alpha/a=\overline{\varpi_{\bar G}}`$, so $`\overline{\alpha/a}=\varpi_{\bar G}`$. By the [definition of the chosen idele](../definitions/grh_chosen_idele.md), $`\mathrm{ord}_w(\varpi_{\bar G})=\mathrm{mult}_{\mathfrak p_w}((\overline{\pi_G}))`$. By [the valuation of the idele generator](grh_valued_generator.md), $`\mathrm{ord}_w(b)=\mathrm{mult}_{\mathfrak p_w}(\mathfrak m)`$. With exponent $`1`$, the ideal of $`\mathfrak m`$ is $`\prod_{(i,w')}\mathfrak p_{w'}\cdot\prod_{q\in Q}\mathfrak p_q`$, the first product over the [chosen places](../definitions/grh_chosen_place.md) $`\mathcal P_0\sqcup\mathcal P_1`$. Now $`\mathcal P_i`$ is exactly the set $`W_i`$ of [the factorization](grh_span_pi_g_bar.md) of $`\overline{\pi_G}`$, so the first product is $`(\overline{\pi_G})`$. Hence $`\mathfrak m=(\overline{\pi_G})\prod_{q\in Q}\mathfrak p_q`$, with the $`\mathfrak p_q`$ ($`q\in Q`$) distinct primes. Unique factorization of ideals in $`\mathcal O_E`$ gives $`\mathrm{mult}_{\mathfrak p_w}(\mathfrak m)=\mathrm{mult}_{\mathfrak p_w}((\overline{\pi_G}))+[w\in Q]`$. Thus $`\mathrm{ord}_w(b)=\mathrm{ord}_w(\overline{\alpha/a})+[w\in Q]`$, and hypothesis 6 holds with equality.

**Step 4: hypothesis 7.** Let $`S`$ be the set of places dividing $`\mathfrak m`$ and $`I=I_{k+1}\times I_k`$. By definition $`\Upsilon_k=\mathcal N_S(\widetilde\Psi)\varphi^\circ_H`$, where $`\Psi`$ is the indicator of the block inclusion matrix. We apply [admissible expansion of a named vector](grh_is_admissible_comb_name.md) with these choices:

- $`V=H`$, the modulus $`\mathfrak m`$ and this $`\Psi`$;
- $`p`$ false and $`B=0`$ (the size condition is vacuous);
- $`u=v=\varphi^\circ_H`$, allowed because $`P^S_H\varphi^\circ_H=\varphi^\circ_H`$ by [the averaging operator fixes the vacuum](grh_proj_on_vac_elem.md);
- $`g=0`$ and $`q=1`$, so $`gq=0\in\mathfrak m`$, and every value $`\Psi(A)\in\{0,1\}`$ is integral away from $`1`$;
- $`d=b`$, which lies in $`\widehat{\mathcal O}_E`$ by [the generator specification](grh_generator_spec.md); there $`\mathrm{red}_{\mathfrak m}(b\cdot1)=0`$ because $`b^{-1}b=1\in\widehat{\mathcal O}_E`$.

This gives a finitely supported $`r`$ with

```math
\Upsilon_k=\sum_{x\in\mathrm{supp}r}r(x)\,\varrho_f(x)\varphi^\circ_H .
```

For every $`x\in\mathrm{supp}r`$ and $`i\in I`$, $`\bar b\,x_i`$ is integral at every finite place whose prime does not contain $`1`$, that is, at every finite place. So $`\bar bx\in\widehat{\mathcal O}_E^{\,I}`$. Let $`y\in\widehat{\mathcal O}_E^{\,I}`$. Then $`by\in\widehat{\mathcal O}_E^{\,I}`$ because $`\widehat{\mathcal O}_E`$ is a ring. For $`x\in\mathrm{supp}r`$, [the commutation rule](grh_fin_heis_op_comm.md) and [integral translations fix the vacuum](grh_fin_heis_op_vac_elem.md) give

```math
\varrho_f(by)\varrho_f(x)\varphi^\circ_H=\psi_0\Bigl(\sum_i\overline{x_i}\,b\,y_i\Bigr)\varrho_f(x)\varrho_f(by)\varphi^\circ_H=\psi_0\Bigl(\sum_i\overline{\bar bx_i}\,y_i\Bigr)\varrho_f(x)\varphi^\circ_H .
```

Since $`y\in\widehat{\mathcal O}_E^{\,I}`$ and $`\bar bx\in\widehat{\mathcal O}_E^{\,I}`$, the forward direction of [the lattice criterion](grh_mem_std_lattice_iff_psi0.md) gives $`\psi_0(\sum_i\overline{\bar bx_i}\,y_i)=1`$. By linearity of $`\varrho_f(by)`$, $`\varrho_f(by)\Upsilon_k=\Upsilon_k`$.

**Step 5: hypothesis 8, reduction.** The [Weil datum](../definitions/grh_weil_data.md) requires a primitive $`5040`$-th root of unity in $`E`$, so $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`\pi`$ be the [principal idele](../definitions/grh_pi_idele.md) and $`\mathcal P_\pi`$ the [places dividing](../definitions/grh_pi_places.md) $`\pi`$. By [the specification of the principal idele](grh_pi_idele_spec.md), $`\pi`$ is [split squarefree](../definitions/grh_is_split_squarefree.md) for $`\mathcal P_\pi`$ and $`N`$: $`N=\pi\bar\pi`$, $`\mathrm{ord}_u(\pi)=[u\in\mathcal P_\pi]`$ for every finite place $`u`$, and $`u\in\mathcal P_\pi`$ implies $`\bar u\notin\mathcal P_\pi`$. Hence $`\mathrm{ord}_u(N)=[u\in\mathcal P_\pi]+[\bar u\in\mathcal P_\pi]`$. For a finite index set $`n`$ and a finite place $`w`$ put $`K_w(n)=K_0(E,n)\cap G_{f,\{w\}}`$, the integral elements of $`G_f(E,n)`$ [supported on](../definitions/grh_supported_on.md) $`\{w\}`$. Write $`i=i_{\mathcal Y_{k+1}}`$ and $`i_f=i_{\mathcal Y_{k+1},f}`$ for the inclusion of the definite factor and its [finite part](../definitions/grh_incl_x_fin.md). By Claim D below, hypothesis 8 holds once we know the following. *If $`\ell_{k+1}`$ is odd, then there are no $`\nu\in B_{\mathcal Y_{k+1},f}`$ and $`w\in\mathcal P_\pi`$ with*

```math
(\nu g_f)^{-1}\,i_f(h)\,(\nu g_f)\in K_w(I_{k+1})\qquad\text{for all }h\in K_w(X_{k+1}).\qquad(\ast)
```

*Claim D (reversed lines are nonnegative).* Write $`Y=\mathcal Y_{k+1}`$ with grading bijection $`e`$, $`X=X_{k+1}`$, $`\iota=I_{k+1}`$, $`\ell=\ell_{k+1}`$, $`J`$ the Gram matrix of $`Y_{k+1}`$, $`x_V=x_{Y_{k+1},f}`$ its finite frame, and $`x=g_f`$. For a string index $`p`$ put $`p^{\mathrm{rev}}=\ell-1-p`$. Assume that, if $`\ell`$ is odd, there are no $`\nu\in B_{Y,f}`$ and $`w\in\mathcal P_\pi`$ with $`(\ast)`$. Then every adapted basis $`(B,\beta)`$ of $`Y`$ at $`x`$ satisfies $`\mathrm{ord}_w(\beta_p)+\mathrm{ord}_{\bar w}(\beta_{p^{\mathrm{rev}}})\ge0`$ for every string index $`p`$ and every finite place $`w`$.

*Proof of Claim D.* Let $`o`$ be the flag order of $`e`$ and call a matrix triangular when its $`(j,l)`$ entry vanishes whenever $`o(l)< o(j)`$. For $`y\in\mathbb A_{E,f}^\times`$ and a finite place $`u`$, $`\mathrm{ord}_u(\bar y)=\mathrm{ord}_{\bar u}(y)`$.

(D1) *Triangular matrices.* As in the proof of Claim B, products of triangular matrices are triangular, and at a string index $`e(p)`$ the diagonal entry of a product is the product of the diagonal entries. If $`A`$ is triangular and invertible, then $`A^{-1}=\det(A)^{-1}\mathrm{adj}(A)`$, and $`\mathrm{adj}(A)`$ is a polynomial in $`A`$ by the Cayley–Hamilton theorem. So $`A^{-1}`$ is triangular, with diagonal entry $`A_{e(p)e(p)}^{-1}`$ at $`e(p)`$.

(D2) *Comparison.* Let $`M_1,M_2\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$, and for $`t=1,2`$ let $`B_t`$ be invertible and triangular with $`B_t^{-1}M_t\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$ and diagonal entries $`\beta^t_p`$ at $`e(p)`$. If $`(M_1^{-1}M_2)_u`$ is integral at a finite place $`u`$, then $`\mathrm{ord}_u(\beta^2_p)\ge\mathrm{ord}_u(\beta^1_p)`$ for all $`p`$. Indeed $`B_1^{-1}B_2=(B_1^{-1}M_1)(M_1^{-1}M_2)(B_2^{-1}M_2)^{-1}`$ is integral at $`u`$. By (D1) it is triangular with diagonal entry $`(\beta^1_p)^{-1}\beta^2_p`$ at $`e(p)`$, and this entry is therefore integral at $`u`$. If $`(M_1)_u=(M_2)_u`$, applying this both ways gives equality. An adapted basis at $`x'\in G_f(E,\iota)`$ is such a pair $`(B_t,\beta^t)`$ for $`M_t=x_Vx'`$.

(D3) *Gram inequalities.* Let $`(B,\beta)`$ be an adapted basis at $`x'\in G_f(E,\iota)`$ and $`M=x_Vx'`$. Since $`x_V^*Jx_V=I`$ (definition of a [space](../definitions/grh_space_2.md)) and $`x'^*x'=I`$, we have $`M^*JM=I`$. Hence $`Z:=M^{-1}B`$ satisfies $`Z^*Z=B^*(MM^*)^{-1}B=B^*JB`$. As $`Z=(B^{-1}M)^{-1}`$ is integral, so is $`B^*JB`$. Its entry at $`(e(p),e(p^{\mathrm{rev}}))`$ is $`\sum_{j,l}\overline{B_{j,e(p)}}J_{jl}B_{l,e(p^{\mathrm{rev}})}`$. A nonzero term needs $`o(j)\le4p+1`$, $`o(l)\le4p^{\mathrm{rev}}+1`$ and $`J_{jl}\ne0`$. By the [grading](../definitions/grh_grading_2.md), $`J_{jl}\ne0`$ forces $`j=l\in e(X)`$ or $`(j,l)=(e(q),e(q^{\mathrm{rev}}))`$. The first is impossible: $`2\ell\le4p+1`$ and $`2\ell\le4(\ell-1-p)+1`$ add up to $`4\ell\le4\ell-2`$. In the second, $`q\le p`$ and $`q^{\mathrm{rev}}\le p^{\mathrm{rev}}`$ force $`q=p`$. So the entry is $`\overline{\beta_p}\beta_{p^{\mathrm{rev}}}`$ if $`p\ne p^{\mathrm{rev}}`$, and $`-N\,\overline{\beta_p}\beta_p`$ if $`p=p^{\mathrm{rev}}`$. Integrality at a finite place $`u`$ gives:

- (G1) if $`p\ne p^{\mathrm{rev}}`$: $`\mathrm{ord}_{\bar u}(\beta_p)+\mathrm{ord}_u(\beta_{p^{\mathrm{rev}}})\ge0`$;
- (G2) if $`p=p^{\mathrm{rev}}`$: $`\mathrm{ord}_u(N)+\mathrm{ord}_{\bar u}(\beta_p)+\mathrm{ord}_u(\beta_p)\ge0`$.

(D4) *Existence of adapted bases.* Let $`M\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and fix a total order on $`\iota`$ refining $`o`$. At each finite place $`u`$, column operations in $`\mathrm{GL}_\iota(\mathcal O_{E_u})`$ make $`M_u`$ upper triangular for this order. Take the last row, move an entry of minimal order to the last column by a column swap, and clear the rest of that row by subtracting integral multiples of the last column. Then repeat on the remaining rows and columns. This gives $`T_u`$ upper triangular with $`T_u^{-1}M_u\in\mathrm{GL}_\iota(\mathcal O_{E_u})`$. For the almost all $`u`$ with $`M_u`$ integral and invertible over $`\mathcal O_{E_u}`$, take $`T_u=I`$ instead. Then $`T=(T_u)_u\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ is triangular and $`T^{-1}M\in\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$. Its diagonal entries at string indices are finite ideles, being nonzero at every place and $`1`$ at almost all places. So every $`x'\in G_f(E,\iota)`$ has an adapted basis.

(D5) *The easy cases.* Let $`(B,\beta)`$ be an adapted basis at $`x`$, $`p`$ a string index and $`w`$ a finite place. If $`p\ne p^{\mathrm{rev}}`$, (G1) with $`u=\bar w`$ is the claim. Otherwise $`\ell`$ is odd and $`p=p_0:=(\ell-1)/2`$. The claim reads $`S:=\mathrm{ord}_w(\beta_{p_0})+\mathrm{ord}_{\bar w}(\beta_{p_0})\ge0`$, which is symmetric in $`w`$ and $`\bar w`$. If $`w,\bar w\notin\mathcal P_\pi`$, then $`\mathrm{ord}_w(N)=0`$ and (G2) gives $`S\ge0`$. Otherwise, after swapping $`w`$ and $`\bar w`$, we may assume $`w\in\mathcal P_\pi`$. Then $`\bar w\notin\mathcal P_\pi`$, so $`\bar w\ne w`$ and $`\mathrm{ord}_w(N)=\mathrm{ord}_{\bar w}(N)=1`$, and (G2) gives $`S\ge-1`$. Suppose $`S=-1`$. We derive a contradiction.

(D6) *A diagonal basis.* Put $`\gamma_q=\beta_q`$ for $`q\le p_0`$ and $`\gamma_q=\overline{\beta_{q^{\mathrm{rev}}}}^{\,-1}`$ for $`q>p_0`$. Let $`d`$ be the diagonal matrix with entry $`1`$ at $`e(X)`$ and $`\gamma_q`$ at $`e(q)`$. Then $`d`$ is triangular and $`d^{-1}d=I`$, so $`(d,\gamma)`$ is a pair as in (D2) for $`M=d`$. The matrix $`d^*Jd`$ has entries $`\overline{d_j}J_{jl}d_l`$. It has entry $`1`$ at $`(e(t),e(t))`$ for $`t\in X`$. At $`(e(q),e(q^{\mathrm{rev}}))`$ with $`q\ne p_0`$ its entry is $`\overline{\gamma_q}\gamma_{q^{\mathrm{rev}}}=1`$, by the choice of $`\gamma`$. Its entry at $`(e(p_0),e(p_0))`$ is $`-N\overline{\beta_{p_0}}\beta_{p_0}`$, whose order at $`\bar w`$ is $`\mathrm{ord}_{\bar w}(N)+\mathrm{ord}_w(\beta_{p_0})+\mathrm{ord}_{\bar w}(\beta_{p_0})=1+S=0`$. All other entries vanish. So $`(d^*Jd)_{\bar w}`$ is integral.

(D7) *A point.* As $`\bar w\ne w`$, there is $`y\in G_f(E,\iota)`$ with $`y_w=x_{V,w}^{-1}d_w\,x_w^{-1}`$, with $`y_{\bar w}`$ the conjugate transpose inverse of $`y_w`$ carried to $`E_{\bar w}`$, and with $`y_u=I`$ at every other place. The relation $`y^*y=I`$ holds at each place, and only two components differ from $`I`$. Put $`x'=yx`$ and $`M'=x_Vx'`$. Then $`M'_w=d_w`$, and $`M'_u=(x_Vx)_u`$ for $`u\notin\{w,\bar w\}`$. By (D4), let $`(B',\beta')`$ be an adapted basis at $`x'`$.

(D8) *Valuations.* We compare $`\beta'`$ with $`\beta`$ place by place.

- At $`u\notin\{w,\bar w\}`$, (D2) for $`(B,\beta)`$ and $`(B',\beta')`$ gives $`\mathrm{ord}_u(\beta'_q)=\mathrm{ord}_u(\beta_q)`$ for all $`q`$.
- At $`w`$, (D2) for $`(d,\gamma)`$ and $`(B',\beta')`$ gives $`\mathrm{ord}_w(\beta'_q)=\mathrm{ord}_w(\gamma_q)`$. This equals $`\mathrm{ord}_w(\beta_q)`$ for $`q\le p_0`$ and $`-\mathrm{ord}_{\bar w}(\beta_{q^{\mathrm{rev}}})`$ for $`q>p_0`$.
- At $`\bar w`$, first $`M'^{-1}=M'^*J`$, and $`(M'^*)_{\bar w}`$ is the conjugate transpose of $`M'_w=d_w`$, which is $`(d^*)_{\bar w}`$. So $`(M'^{-1}d)_{\bar w}=(d^*Jd)_{\bar w}`$ is integral by (D6). Then (D2) for $`(B',\beta')`$ and $`(d,\gamma)`$ gives $`\mathrm{ord}_{\bar w}(\beta'_q)\le\mathrm{ord}_{\bar w}(\gamma_q)=\mathrm{ord}_{\bar w}(\beta_q)`$ for $`q\le p_0`$. Conversely, let $`q< p_0`$. Then (G1) for $`(B',\beta')`$ with $`u=w`$, together with the previous item, gives $`\mathrm{ord}_{\bar w}(\beta'_q)\ge-\mathrm{ord}_w(\beta'_{q^{\mathrm{rev}}})=\mathrm{ord}_{\bar w}(\beta_q)`$. For $`q=p_0`$, (G2) for $`(B',\beta')`$ with $`u=w`$ gives $`\mathrm{ord}_{\bar w}(\beta'_{p_0})\ge-1-\mathrm{ord}_w(\beta_{p_0})=\mathrm{ord}_{\bar w}(\beta_{p_0})`$, using $`S=-1`$. Hence $`\mathrm{ord}_{\bar w}(\beta'_q)=\mathrm{ord}_{\bar w}(\beta_q)`$ for $`q\le p_0`$.

Since $`\ell`$ is odd, $`q\le q^{\mathrm{rev}}`$ means $`q\le p_0`$. So $`\mathrm{ord}_u(\beta'_q)=\mathrm{ord}_u(\beta_q)`$ for every finite place $`u`$ and every $`q`$ with $`q\le q^{\mathrm{rev}}`$.

(D9) *Contradiction.* $`E`$ is stably unramified. By [points with equally valued adapted bases differ by the finite Bessel subgroup](grh_gap_exists_mem_bessel_fin.md), there is $`\theta\in K_0(E,\iota)`$ with $`\nu:=x'\theta x^{-1}\in B_{Y,f}`$. Then $`\nu x=yx\theta`$. Let $`h\in K_w(X)`$ and $`c=(yx)^{-1}i_f(h)(yx)`$. By [the rational-coordinate matrix of the definite factor](grh_rat_coord_matrix_incl_x.md) and [the inclusion on finite elements](grh_incl_x_inr.md), $`x_Vi_f(h)x_V^{-1}=h\oplus_{e,e}I_\ell`$. At $`u\notin\{w,\bar w\}`$ we have $`h_u=I`$, hence $`i_f(h)_u=I`$ and $`c_u=I`$. At $`w`$,

```math
c_w=M'^{-1}_w(h_w\oplus_{e,e}I_\ell)M'_w=d_w^{-1}(h_w\oplus_{e,e}I_\ell)d_w=h_w\oplus_{e,e}I_\ell,
```

because $`d`$ is diagonal with entries $`1`$ on $`e(X)`$. Since $`h`$ is integral and unitary, $`h_w`$ and $`h_w^{-1}=(h^*)_w`$ are integral, so $`c_w`$ and $`c_w^{-1}`$ are integral. As $`c`$ is unitary, $`c_{\bar w}=((c^{-1})^*)_{\bar w}`$ is the conjugate transpose of $`(c^{-1})_w`$ carried to $`E_{\bar w}`$, which is integral. So $`c\in K_w(\iota)`$. Since $`\theta\in K_0(E,\iota)`$, the element $`(\nu x)^{-1}i_f(h)(\nu x)=\theta^{-1}c\theta`$ is integral and unitary, and equal to $`I`$ at every $`u\notin\{w,\bar w\}`$. So it lies in $`K_w(\iota)`$ for every $`h\in K_w(X)`$. As $`\ell`$ is odd and $`w\in\mathcal P_\pi`$, this contradicts the assumption. Hence $`S\ge0`$. $`\square`$

**Step 6: hypothesis 8, contradiction.** Suppose $`\ell_{k+1}`$ is odd and $`\nu,w`$ satisfy $`(\ast)`$. We show $`F_{k+1}(g)=0`$, contradicting the choice of $`g`$.

(a) *Parity.* $`\ell_{k+1}=m-2-k`$ is odd and $`m`$ is even, so $`k`$ is odd. Write $`k=2j+1`$. Then $`k+1=2j+2\le2\varrho+1`$ gives $`j<\varrho`$, and in particular $`2j<2\varrho+1`$.

(b) *Reduction to a definite translate.* By definition of the [finite Bessel subgroup](../definitions/grh_bessel_fin.md), $`(1,\nu)\in B_{\mathcal Y_{k+1}}`$, hence $`(1,\nu)^{-1}\in B_{\mathcal Y_{k+1}}`$. By [the projection of the Bessel group onto the definite factor](grh_exists_bessel_group_proj.md), there is a homomorphism $`p\colon B_{\mathcal Y_{k+1}}\to G(E,\mathbf 1_{X_{k+1}})`$ with $`r\,i(p(r))^{-1}\in N_{\mathcal Y_{k+1}}`$ for every $`r\in B_{\mathcal Y_{k+1}}`$, where $`N_{\mathcal Y_{k+1}}`$ is the [unipotent subgroup](../definitions/grh_unipotent.md). Put $`h_0=p((1,\nu)^{-1})\in G(E,\mathbf 1_{X_{k+1}})`$ and $`u=(1,\nu)^{-1}i(h_0)^{-1}\in N_{\mathcal Y_{k+1}}`$. Then $`(1,\nu)^{-1}=u\,i(h_0)`$. So $`g=u\,i(h_0)\,g'`$ with $`g'=(1,\nu)g=(g_\infty,x_0)`$, where $`x_0=\nu g_f`$. As $`\ell_{k+1}`$ is odd, [degree at least two](grh_has_degree_ge_two_of_odd.md) shows that $`M(u)-I`$ raises grades by at least $`2`$. By [genericity of the stages](grh_is_generic_unfold_stage.md) (with $`k+1\le2\varrho+1`$),

```math
F_{k+1}(g)=\psi_E\bigl(\tfrac{\jmath}{2}\mathrm{tr}(\mathsf L\,M(u))\bigr)\,F_{k+1}\bigl(i(h_0)g'\bigr).
```

So it suffices to show $`F_{k+1}(i(h_0)g')=0`$.

(c) *The ramified column.* Since $`\phi\in\mathcal C_{\mathrm{ram}}`$ and $`w\in\mathcal P_\pi`$, [ramified columns are differences](grh_exists_eq_sub_central_gen.md) gives $`\psi\in\mathcal C_D`$ with $`\phi=\psi-T_w\psi`$. Here $`T_w=R_{zI_{X_0}}`$ is right translation by the scalar matrix of $`z=z^{\mathrm{ad}}_w`$, the [chosen central generator](../definitions/grh_central_gen.md).

(d) *The even stage as a chain coefficient.* For a column $`\chi\in\mathcal C_D`$ let $`F^{(\chi)}`$ be the stage-$`(2j+2)`$ unfolded function for $`\mathcal Y_{2j+2}`$ built from $`\vartheta,\chi,\xi,y`$, so $`F_{k+1}=F^{(\phi)}`$. We apply [the even unfolding stage](grh_unfold_stage_even.md) with:

- the family $`\xi'=\xi[2j+2\mapsto g_\infty]`$, $`i=j`$ and $`\mathcal G=\mathcal Y_{2j+2}`$ (definite index set $`X_{2j+2}`$);
- $`R=\mathsf A^{\mathrm{mid}}_j`$, the [middle pair](../definitions/grh_middle_pair.md) on $`\mathcal Y_{2j},\mathcal Y_{2j+1},\mathcal Y_{2j+2}`$ with model data $`(X_{2j+2},\{\ast\})`$;
- $`x=g_\infty`$.

Since $`j<\varrho`$, the first branch of the [finite evaluation](../definitions/grh_pair_eval_y.md) gives $`\mathrm{ev}_j=\mathrm{ev}_R`$, and the embedding $`e_R`$ is the identity. This gives a linear functional $`t`$. Let $`x\in G_f(E,I_{2j+2})`$ and put $`y'=y[2j+2\mapsto x]`$. Then $`y'_0=y_0\in K_{\mathrm{chosen}}`$. By [updates above the stage do not matter](grh_unfold_stage_update.md) (with $`l=2j+2`$), the stage-$`(2j+2)`$ function for $`\xi',y'`$ equals $`F^{(\chi)}`$. Write $`\Phi(x)=\Upsilon^{\mathrm{ev}}(y[2j+2\mapsto x])`$ for the [evaluated data](../definitions/grh_evaluated_datum.md), $`C[\Phi]=C_{j+1}[\Phi]`$ for the [chain of paired lifts](../definitions/grh_chain2.md), and $`F^t_F`$ for the [coefficient map](../definitions/grh_alg_form_coeff.md). Then for all $`\chi\in\mathcal C_D`$, $`x\in G_f(E,I_{2j+2})`$ and $`h\in G(E,\mathbf 1_{X_{2j+2}})`$,

```math
F^{(\chi)}\bigl(i(h)(g_\infty,x)\bigr)=F^t_{C[\Phi(x)](\chi)}(h).\qquad\text{(E1)}
```

Let $`L_{2j+2}=K^Y_{\vartheta,2j+2}`$ be the [level](../definitions/grh_level_y.md). By [the evaluated data depend only on cosets](grh_evaluated_datum_out.md), two families with the same cosets $`y_kL_k`$ have the same fixed representatives, hence the same evaluated data. Therefore

```math
xL_{2j+2}=x'L_{2j+2}\ \Longrightarrow\ \Phi(x)=\Phi(x').\qquad\text{(E2)}
```

(e) *Central scalars act trivially on the data.* For every stage $`r`$ put $`z_r=zI_{X_r}\in G_f(E,X_r)`$, which is unitary since $`z\bar z=1`$. By the [definition of the lift kernel](../definitions/grh_data_lift_kernel.md), $`\omega_r`$ is the [finite Weil representation](../definitions/grh_pair_weil_finite.md) $`\omega^f_{\lambda,\lambda'}`$. Its characters $`\lambda,\lambda'`$ are the [rank twists](../definitions/grh_rank_twist.md) $`\mu^0_{r+1}\vartheta^{r+1}\upsilon_{U(1)}^{\lfloor|X|/2\rfloor}`$ for $`X=X_r`$ and $`X=X_{r+1}`$. So

```math
\omega_r(z_r,z_{r+1})f=\lambda(\det(1,z_{r+1}))\,\lambda'(\det(1,z_r))^{-1}\,\omega_W(1,k_z)f,
```

where $`k_z\colon M\mapsto zMz^{-1}=M`$ is the identity, so $`\omega_W(1,k_z)=\mathrm{id}`$.

It remains to check that each character value is $`1`$. Each value is $`\chi'(\upsilon)`$ with $`\chi'\in\{\lambda,\lambda'\}`$, $`\upsilon=(1,\zeta)`$ and $`\zeta=z^{e}`$, where $`e=|X_r|`$ or $`e=|X_{r+1}|`$. By the [definition](../definitions/grh_central_gen.md) of $`z`$, $`\zeta`$ is integral at every place, $`\zeta\bar\zeta=1`$, and $`\zeta_v=1`$ for $`v\notin\{w,\bar w\}`$. Since $`w\in\mathcal P_\pi`$, [the split level](grh_is_split_level_pi_places.md) gives $`\bar w\notin\mathcal P_\pi`$, so $`\bar w\ne w`$, and $`N\in\mathfrak p_w`$. From $`\zeta_w\overline{\zeta_{\bar w}}=1`$ with both factors integral, $`\zeta_w\in\mathcal O_{E_w}^\times`$. Let $`x^\sharp`$ be the idele with component $`\zeta_w`$ at $`w`$ and $`1`$ at all other places, including the infinite ones. Then $`x^\sharp/\overline{x^\sharp}`$ has component $`\zeta_w`$ at $`w`$ and $`\overline{\zeta_w}^{-1}=\zeta_{\bar w}`$ at $`\bar w`$, and $`1`$ elsewhere, so it equals $`\upsilon`$. By [unramifiedness of the rank twist](grh_char_unramified_at_rank_twist_of_n_mem.md) (with $`N\in\mathfrak p_w`$), $`\chi'(\upsilon)=\mathrm{BC}(\chi')(x^\sharp)=1`$. Hence $`\omega_r(z_r,z_{r+1})=\mathrm{id}`$, and every [two-kernel action](../definitions/grh_two_kernel_action.md) $`\omega^{\otimes}_i(z_\bullet)=\omega_{2i}(z_{2i},z_{2i+1})\otimes\omega_{2i+1}(z_{2i+1},z_{2i+2})`$ is the identity. Claim F below, with $`a_r=z_r`$ and $`p=j+1`$, then gives, for every family $`\Phi`$,

```math
C[\Phi](T_w\psi)=R_{zI_{X_{2j+2}}}\,C[\Phi](\psi).\qquad\text{(E3)}
```

*Claim F (equivariance of the chain).* Let $`G_r=G_f(E,X_r)`$, let $`K_r`$ be the levels and $`L_r(s)=\Theta_{k_r}(s)`$ the one-step [theta lifts](../definitions/grh_kernel_lift.md) of the chain, and let $`b^{(2)}_i`$ be the [two-step maps](../definitions/grh_lift_in_pairs.md). Let $`a=(a_r)_r`$ with $`a_r\in G_r`$. Then for every family $`\Phi`$, every $`p\in\mathbb N`$ and every $`\varphi\in A_0`$,

```math
C_p\bigl[(\omega^{\otimes}_i(a)\Phi_i)_i\bigr](R_{a_0}\varphi)=R_{a_{2p}}\,C_p[\Phi](\varphi).
```

*Proof of Claim F.* (F1) *Right invariance of class integrals.* Let $`n=X_r`$, let $`\Gamma_r`$ be the finite adelic image of $`U(I_n)(E)`$, and let $`F\colon G_r\to W`$ take values in a finite-dimensional complex space. Assume $`F`$ is left $`\Gamma_r`$-invariant with open right stabilizer, and let $`F_a(g)=F(ga)`$ for some $`a\in G_r`$. We show that the [class integrals](../definitions/grh_class_integral.md) at $`K_r`$ agree: $`\int F_a\,dg_{K_r}=\int F\,dg_{K_r}`$. Let $`E^+`$ be the maximal totally real subfield of $`E`$. Then $`G_r=\mathbf G(\mathbb A_f)`$ and $`\Gamma_r=\mathbf G(\mathbb Q)`$ for the connected reductive group $`\mathbf G=\mathrm{Res}_{E^+/\mathbb Q}U(I_n)`$, and $`\mathbf G(\mathbb R)`$ is a product of compact unitary groups. Fix a Haar measure on $`G_r`$. Let $`f`$ be left $`\Gamma_r`$-invariant with open right stabilizer, and put $`H=\mathrm{Stab}_R(f)\cap K_r`$. Then $`H`$ is open in the compact group $`K_r`$, so $`[K_r:H]`$ is finite and $`\mathrm{vol}(K_r)=[K_r:H]\mathrm{vol}(H)`$. By [the class-sum formula for groups compact at infinity](../library/gross_algebraic_modular_forms/assets/lib_class_sum_compact_at_infinity.md) with $`U=H`$, applied coordinatewise in $`W`$,

```math
\int_{\Gamma_r\backslash G_r}f(g)\,dg=\mathrm{vol}(H)\sum_{c}\frac{f(g_c)}{\#(\Gamma_r\cap g_cHg_c^{-1})}.
```

So $`\int f\,dg_{K_r}=\mathrm{vol}(K_r)^{-1}\int_{\Gamma_r\backslash G_r}f(g)\,dg`$. This applies to $`F`$ and to $`F_a`$, whose right stabilizer is $`a^{-1}\mathrm{Stab}_R(F)a`$. As $`G_r`$ is unimodular, the quotient measure on $`\Gamma_r\backslash G_r`$ is invariant under right translation by $`a`$, so the two integrals agree.

(F2) *One lift.* Let $`s\in S_r`$ and $`u\in A_r`$. For $`h'\in G_{r+1}`$ let $`F_{h'}(g)=J_r(\omega_r(g,h')s)(u(g))`$ be the integrand of $`(L_r(s)u)(h')`$. It is left $`\Gamma_r`$-invariant. Indeed, for a rational $`\gamma`$, the kernel identity with $`\delta=1`$ and the automorphy of $`u`$ give $`F_{h'}(\iota_r(\gamma)g)=J_r(\omega_r(\iota_r(\gamma),1)\omega_r(g,h')s)(\rho_r(\gamma)u(g))=F_{h'}(g)`$. Its right stabilizer contains the intersection of the right stabilizer of $`u`$ with the preimage, under $`t\mapsto(t,1)`$, of the right stabilizer of the orbit map of $`s`$, which is open. Since $`\omega_r`$ is a representation of $`G_r\times G_{r+1}`$, the integrand of $`\bigl(L_r(\omega_r(a_r,a_{r+1})s)(R_{a_r}u)\bigr)(h)`$ is

```math
g\mapsto J_r\bigl(\omega_r(ga_r,ha_{r+1})s\bigr)\bigl(u(ga_r)\bigr)=F_{ha_{r+1}}(ga_r).
```

By (F1) its class integral is $`(L_r(s)u)(ha_{r+1})`$. So $`L_r(\omega_r(a_r,a_{r+1})s)(R_{a_r}u)=R_{a_{r+1}}L_r(s)u`$.

(F3) *Two lifts.* Let $`T\in S_{2i}\otimes S_{2i+1}`$ and $`u\in A_{2i}`$. We claim $`b^{(2)}_i(\omega^{\otimes}_i(a)T)(R_{a_{2i}}u)=R_{a_{2i+2}}b^{(2)}_i(T)u`$. Both sides are linear in $`T`$, so it suffices to take $`T=s\otimes t`$. Then (F2) twice gives

```math
L_{2i+1}\bigl(\omega_{2i+1}(a_{2i+1},a_{2i+2})t\bigr)\Bigl(L_{2i}\bigl(\omega_{2i}(a_{2i},a_{2i+1})s\bigr)(R_{a_{2i}}u)\Bigr)=L_{2i+1}\bigl(\omega_{2i+1}(a_{2i+1},a_{2i+2})t\bigr)\bigl(R_{a_{2i+1}}L_{2i}(s)u\bigr)=R_{a_{2i+2}}L_{2i+1}(t)L_{2i}(s)u.
```

(F4) *Induction on $`p`$.* Write $`\Phi'_i=\omega^{\otimes}_i(a)\Phi_i`$. For $`p=0`$ both sides equal $`R_{a_0}\varphi`$. If the claim holds for $`p`$, then by (F3)

```math
C_{p+1}[\Phi'](R_{a_0}\varphi)=b^{(2)}_p(\Phi'_p)\bigl(R_{a_{2p}}C_p[\Phi]\varphi\bigr)=R_{a_{2p+2}}\,b^{(2)}_p(\Phi_p)C_p[\Phi]\varphi=R_{a_{2p+2}}C_{p+1}[\Phi]\varphi.\qquad\square
```

(f) *The level contains the conjugated scalar.* Put $`a_X=zI_{X_{2j+2}}`$. By [the scalar lies in the integral subgroup](grh_scalar_fin_central_gen_mem.md) at $`w`$, $`a_X\in K_w(X_{2j+2})`$. So by $`(\ast)`$, $`\kappa:=x_0^{-1}i_f(a_X)x_0\in K_w(I_{2j+2})`$.

Neither $`w`$ nor $`\bar w`$ is a [level place](../definitions/grh_data_level_places.md). Indeed, $`N\in\mathfrak p_w`$, and $`N\in\mathfrak p_{\bar w}`$ because the conjugate of $`\bar w`$ is $`w\in\mathcal P_\pi`$ (item 4 of [the split level](grh_is_split_level_pi_places.md)). So by [no chosen place contains](grh_not_is_chosen_of_n_mem.md) $`N`$, neither $`w`$ nor $`\bar w`$ is chosen. If $`w`$ or $`\bar w`$ were in $`Q`$, then [places](grh_level_norm_mem_and_not_mem_of_mem_q.md) of $`Q`$ avoid $`N`$, applied at $`w`$ and at $`\bar w`$, would give $`N\notin\mathfrak p_w`$ or $`N\notin\mathfrak p_{\bar w}`$, a contradiction.

By [the integral subgroup at a non-level place lies in the level](grh_max_compact_at_le_level_of.md) for the level-place family and the trivial subgroup, $`K_w(I_{2j+2})\subseteq L_{2j+2}`$. So $`\kappa\in L_{2j+2}`$ and $`i_f(a_X)x_0=x_0\kappa\in x_0L_{2j+2}`$. By (E2), $`\Phi(i_f(a_X)x_0)=\Phi(x_0)=:\Phi_\ast`$.

(g) *Cancellation.* The coefficient map is $`F^t_F(h)=t(\overline\rho(h_\infty^{-1})F(h_f))`$. It is linear in $`F`$ and satisfies $`F^t_{R_cF}(h)=F^t_F(h(1,c))`$. Also $`C[\Phi_\ast]`$ is linear. Using (E1) with $`\chi=\phi`$, $`x=x_0`$, then $`\phi=\psi-T_w\psi`$ and (E3),

```math
F^{(\phi)}\bigl(i(h_0)g'\bigr)=F^t_{C[\Phi_\ast](\psi)}(h_0)-F^t_{C[\Phi_\ast](T_w\psi)}(h_0)=F^t_{C[\Phi_\ast](\psi)}(h_0)-F^t_{C[\Phi_\ast](\psi)}\bigl(h_0(1,a_X)\bigr).
```

To evaluate the last term, apply (E1) with $`\chi=\psi`$ and $`x=x_0`$. Then use that $`i`$ is a homomorphism, that $`i(1,a_X)=(1,i_f(a_X))`$ by [the inclusion on finite elements](grh_incl_x_inr.md), and (E1) again with $`x=i_f(a_X)x_0`$:

```math
F^t_{C[\Phi_\ast](\psi)}\bigl(h_0(1,a_X)\bigr)=F^{(\psi)}\bigl(i(h_0)(g_\infty,i_f(a_X)x_0)\bigr)=F^t_{C[\Phi(i_f(a_X)x_0)](\psi)}(h_0)=F^t_{C[\Phi_\ast](\psi)}(h_0),
```

where the last equality is (f). Hence $`F_{k+1}(i(h_0)g')=F^{(\phi)}(i(h_0)g')=0`$, and by (b) $`F_{k+1}(g)=0`$, the desired contradiction. So hypothesis 8 holds. This completes Step 2 and the induction, and $`\mathrm C(k)`$ for the given $`k\le2\varrho+1`$ is the statement. $`\blacksquare`$

## Formalization

```lean
lemma hasNearLines_of_unfoldStage_ne_zero (φ : D.ramifiedColumns) (y₀ :
  y 0 ∈ chosenLevel) k hk g (e : unfoldStage ϑ φ ξ y k hk.step (gradingY k hk) g ≠ 0) :
  (D.gradingY k).HasNearLines D.ideleA ϑ.Q ((D.m - k + 1) / 2) k g.2 :=
```
