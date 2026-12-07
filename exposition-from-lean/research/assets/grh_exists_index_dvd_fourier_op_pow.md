---
type: lemma
title: "An index-divisibility bound for a power of the split-level Fourier operator"
status: draft
source:
  kind: note
depends_on: [grh_is_split_level_non_induced_places, grh_exists_mul_mem_integral_above, grh_of_det_dvd, grh_weyl_gauge_emb_fin, grh_weyl_gauge_mul, grh_mem_integral_above_of_incl_gl_eq, grh_at_places_conj_mem_mirabolic, grh_schur_diagonal, grh_adele_extension_map_diag_n, grh_norm_schur_mul_vec_le, grh_fourier_op_mem_column, grh_weyl_gauge_sum_le, grh_sum_tableau_weight, grh_sum_height_mul_kappa_le, grh_finrank_level_space_smooth_form_rep, grh_class_aut_column_level_eq_bot, grh_card_x, grh_le_of_has_log_bound, lib_finite_class_number, grh_index_dvd_comap, grh_weyl_gauge_le_one_iff, grh_norm_map_psi0, grh_weyl_gauge_smul, grh_schur_mul_left, grh_fits_ranks_refl, grh_k_pos, grh_has_log_bound_scales, grh_has_log_bound_good_idempotent, grh_has_log_bound_rules, grh_round_up_mem_icc, lib_integral_finite_adeles_compact_open, grh_mem_column_level, grh_principal_level_le_column_level, grh_pi_g_bar_ne_zero, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_data_2, grh_data_f, grh_data_b, grh_column, grh_index_dvd, grh_integral_forms_at, grh_diag_point_n, grh_non_induced_rep, grh_data_u3f1, grh_data_n_2, grh_column_level, grh_weyl_index, grh_data_x, grh_data_kappa, grh_tableau_weight, grh_is_split_level_diag_n, grh_init_index, grh_weyl_gauge, grh_schur_2, grh_weyl_rep, grh_last_entry, grh_pi_places, grh_non_induced_places, grh_conj_embed_gl, grh_parameters_2, grh_data_e, grh_data_stage, grh_fourier_op, grh_std_classes, grh_is_split_level_psi_n, grh_std_lattice_psi0, grh_data_x_2, grh_parameters_c, grh_data_n1, grh_tower_deg, grh_data_a, grh_formalization_conventions, grh_kf, grh_data_pi, grh_principal_level, grh_padic_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_indexDvd_fourierOp_pow"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "128-169"
  statement_hash: "ee0b2f4629a6"
  proof_hash: "60e224ffb107"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`N`$ for its [level prime](../definitions/grh_data_n_2.md), $`E`$ for its [CM field](../definitions/grh_data_e.md), and $`I_{X_0}`$ for its stage-zero [basis index set](../definitions/grh_data_x.md), with last index $`*`$. Fix an $`N`$-adic place $`\iota_N\colon\mathbb C\hookrightarrow\mathbb C_N`$, and put $`\mathcal O_{\iota_N}=\{z\in\mathbb C:|\iota_N(z)|_N\le 1\}`$. Let $`S_N`$ be the set of [conjugates of the places induced](../definitions/grh_non_induced_places.md) by the CM-type embeddings followed by $`\iota_N`$. Fix a split-level structure on $`(S_N,N)`$; by default it is the one given by [the split-level property of the conjugates of the induced places](grh_is_split_level_non_induced_places.md).

Let $`\mathcal A^{\mathrm{sm}}_0`$ be the [space of smooth algebraic forms](../definitions/grh_data_stage.md) of weight $`(\kappa,0)`$ on the standard unitary group with row index set $`I_{X_0}`$, where $`\kappa=(\kappa_\tau)_\tau`$ is the [column count](../definitions/grh_data_kappa.md) of $`D`$, and let $`\mathcal C_D`$ be the [space of level-invariant columns](../definitions/grh_column.md), the subspace fixed by right translation under the [column congruence subgroup](../definitions/grh_column_level.md) $`K^{\mathrm{col}}_0`$. For a finite adelic unitary point $`z`$, let $`L_z=(\mathcal C_D)^{\mathrm{int}}_{\iota_N,z}`$ be the [submodule of forms integral](../definitions/grh_integral_forms_at.md) at $`z`$. This is the $`\mathcal O_{\iota_N}`$-submodule of forms $`\phi\in\mathcal C_D`$ for which the [Weyl gauge](../definitions/grh_weyl_gauge.md) $`\lVert\phi(g)\rVert_{\iota_N,gz}`$ is at most $`1`$ for every finite adelic unitary point $`g`$. Set $`Q=d_{N,0}`$, the [diagonal finite adelic unitary element at level](../definitions/grh_diag_point_n.md) $`N`$, and let $`F=\mathsf F_{\pi^{\mathrm{nonind}}_0}`$ be the [Fourier operator](../definitions/grh_fourier_op.md) of the [right-translation representation at the non-induced places](../definitions/grh_non_induced_rep.md) $`\pi^{\mathrm{nonind}}_0`$. It is the endomorphism of $`\mathcal A^{\mathrm{sm}}_0`$ formed from the local general linear group acting by right translation through the split embedding conjugated by $`Q`$.

Let $`m`$ be the number of lifts of $`D`$, $`f`$ the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, $`b`$ the [scale](../definitions/grh_data_b.md) $`b`$, and $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ the [truncated half-count of lifts](../definitions/grh_data_u3f1.md). There exists $`e\in\mathbb N`$ with $`e\le 4mfb\dim_{\mathbb C}\mathcal C_D`$, where the inequality is over $`\mathbb R`$, such that the [index](../definitions/grh_index_dvd.md) of $`(F^{\varrho+1})^{-1}(L_Q)`$ in $`L_1`$ divides $`N^e`$:
```math
\bigl[L_1:(F^{\varrho+1})^{-1}(L_Q)\bigr]\mid N^e.
```
Here the half-count and the natural-valued dimension use items 7–8 and 14, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md). The inverse image is taken in $`\mathcal A^{\mathrm{sm}}_0`$ after restricting scalars to $`\mathcal O_{\iota_N}`$. Explicitly, for every $`n\in\mathbb N`$ and every family $`(\phi_j)_{0\le j< n}`$ in $`L_1`$, there is an $`n\times n`$ matrix $`M`$ over $`\mathcal O_{\iota_N}`$ such that $`\det M`$ divides $`N^e`$ in $`\mathcal O_{\iota_N}`$ and $`F^{\varrho+1}(\sum_{j=0}^{n-1}M_{ij}\phi_j)\in L_Q`$ for every $`0\le i< n`$.

## Proof

Write $`G_f`$ for the finite adelic unitary group and $`\Gamma`$ for the image of the standard rational unitary group under the finite adelic embedding $`\gamma\mapsto\gamma_f`$. The [integral finite adeles, part 1](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md) form a compact open subring $`\widehat{\mathcal O}_E`$ because $`E`$ is a number field. The integral general linear group is open by the conditions on the entries of $`g`$ and $`g^{-1}`$ and compact by the closed equation $`gh=I`$ on pairs of integral matrices $`(g,h)`$. The unitary equation $`g^*g=I`$ is closed, so the [integral unitary subgroup](../definitions/grh_kf.md) $`K_f`$ is compact and open in $`G_f`$. Inside $`K_f`$, the [local membership criterion at stage zero](grh_mem_column_level.md) requires identity reduction at the chosen places and agreement of the last row with the identity modulo $`\pi\mathcal O_w`$ at each $`w`$ dividing $`(\pi)`$, where $`\pi`$ is the [chosen level element](../definitions/grh_data_pi.md). These are inverse images of clopen sets under continuous reductions to finite discrete rings. There are finitely many chosen places, all above the two chosen primes, and the last-row condition is automatic away from the finitely many divisors of $`(\pi)`$.

By [principal level containment](grh_principal_level_le_column_level.md) for $`D`$ at stage zero, $`K^{\mathrm{col}}_0`$ contains the [principal congruence subgroup](../definitions/grh_principal_level.md) of modulus $`\overline{\pi_G}\pi`$. This modulus is nonzero by [nonvanishing of the conjugate of the chosen element over the base field](grh_pi_g_bar_ne_zero.md) and $`\pi\overline\pi=N\ne0`$. Multiplication by this modulus is a homeomorphism of the finite adeles, so its multiple of $`\widehat{\mathcal O}_E`$ is open. The principal subgroup is then open by the entrywise congruence conditions, and $`K^{\mathrm{col}}_0`$ is open as a union of its cosets. An open subgroup is closed, so $`K^{\mathrm{col}}_0`$ is also compact inside $`K_f`$.

The standard space has identity Gram matrix and is definite. The [definite-level finite-type result, part 6](grh_adelic_cutoff_finite_volume_level.md), therefore gives finiteness of the double coset set $`\Xi=\Gamma\backslash G_f/K^{\mathrm{col}}_0`$. The verified compact-open hypothesis also lets us apply the class-number theorem, which shows that [the standard space has finitely many classes at every level](../library/borel_finiteness_properties/assets/lib_finite_class_number.md). Write $`r_c`$ for the chosen representative of $`c\in\Xi`$, $`I=I_{n,\kappa}`$ with $`n=I_{X_0}`$ for the [Weyl coordinate set](../definitions/grh_weyl_index.md), and $`\Phi`$ for the set of infinite places of $`E`$. For $`i\in I`$ and $`a\in I_{X_0}`$, put
```math
\beta_i(a)=\sum_{\tau\in\Phi}\mathrm{wt}_i(\tau,a),\qquad
T(a)=\sum_{(c,i)\in\Xi\times I}\beta_i(a),\qquad T_*=T(*),
```
where $`\mathrm{wt}_i(\tau,a)`$ is the [multiplicity of the row label](../definitions/grh_tableau_weight.md) $`a`$ in the tableau. Let $`K_N`$ be the subgroup of elements with integral invertible components at all places above $`N`$. For a finite set $`B`$ of finite places, let $`\delta_B`$ be the [diagonal matrix at the selected split-level places](../definitions/grh_is_split_level_diag_n.md) at stage zero. Its component is diagonal with entry $`N`$ at the last index $`*`$ and $`1`$ in all other diagonal entries at places in $`S_N\cap B`$, and it is the identity at the other places of $`S_N`$. Let $`\iota_{S_N}`$ be the split-level homomorphism and set $`d_B=\iota_{S_N}(\delta_B)^{-1}`$. With $`\mathcal P_\pi`$ the set of [finite places dividing](../definitions/grh_pi_places.md) $`\pi`$, we have $`Q=\iota_{S_N}(\delta_{\mathcal P_\pi})`$ and $`Qd_{\mathcal P_\pi}=1`$.

We first show that for every $`B`$,
```math
[L_{Qd_B}:L_Q]\mid N^{T_*}.
```
For each $`c\in\Xi`$, use [weak approximation for simultaneous integrality above a prime](grh_exists_mul_mem_integral_above.md) with $`r_cQd_B`$ and $`d_B`$ to choose a rational unitary element $`\gamma_c`$ such that, on writing $`x_c=(\gamma_c)_fr_c`$ and $`u_c=x_cQd_B`$, both $`u_c`$ and $`d_Bu_cd_B^{-1}`$ belong to $`K_N`$. Consider the $`\mathcal O_{\iota_N}`$-linear evaluation map $`\mathcal E\colon\mathcal A^{\mathrm{sm}}_0\to\mathbb C^{\Xi\times I}`$ given by $`\mathcal E(\phi)_{c,i}=\phi(x_c)_i`$. For $`\phi\in L_{Qd_B}`$, the gauge of $`\phi(x_c)`$ at $`u_c`$ is at most $`1`$. Since $`u_c\in K_N`$, [the description of the Weyl gauge unit ball](grh_weyl_gauge_le_one_iff.md) gives $`\mathcal E(\phi)\in\mathcal O_{\iota_N}^{\Xi\times I}`$.

On $`\mathcal O_{\iota_N}^{\Xi\times I}`$ take the diagonal matrix $`A`$ with entry $`N^{\beta_i(*)}`$ at $`(c,i)`$. These entries belong to $`\mathcal O_{\iota_N}`$ because $`\iota_N`$ fixes $`N`$ and $`|N|_N=N^{-1}<1`$. Its determinant is $`N^{T_*}`$ by the diagonal determinant formula. The ring $`\mathcal O_{\iota_N}`$ is a valuation domain, since it is the valuation ring of the $`N`$-adic absolute value pulled back along $`\iota_N`$. On the finite index set $`\Xi\times I`$, [determinant divisibility](grh_of_det_dvd.md) therefore gives the index divisibility from $`\mathcal O_{\iota_N}^{\Xi\times I}`$ to the image of $`A`$ at $`N^{T_*}`$. Applying the coordinatewise inclusion to each transformed family preserves the same determinant witness, so the divisibility also holds between the images of these two modules in $`\mathbb C^{\Xi\times I}`$. To pull it back along $`\mathcal E`$, using that [index divisibility is preserved under preimages](grh_index_dvd_comap.md), it remains to show that a form $`\phi\in L_{Qd_B}`$ whose evaluation lies in the image of $`A`$ belongs to $`L_Q`$.

Write $`\phi(x_c)_i=N^{\beta_i(*)}y_{c,i}`$ with $`y_{c,i}\in\mathcal O_{\iota_N}`$. Take any $`g\in G_f`$. By factorization through a chosen double coset representative, write $`g=\eta_fr_ck`$ with $`k\in K^{\mathrm{col}}_0`$. Right $`K^{\mathrm{col}}_0`$-invariance and rational equivariance of $`\phi`$, given by the transformation law for smooth forms in a level space, and covariance of the gauge under rational translation, given by [the invariance of the Weyl gauge under the rational unitary group](grh_weyl_gauge_emb_fin.md), identify the gauge of $`\phi(g)`$ at $`gQ`$ with the gauge of $`\phi(x_c)`$ at $`x_ckQ`$. Indeed both are the gauge of $`\phi(r_c)`$ at $`r_ckQ`$. Put $`k'=Q^{-1}kQ`$. By [the diagonal conjugation of the column-level subgroup into the local mirabolic subgroup](grh_at_places_conj_mem_mirabolic.md), the projection of $`k'`$ to $`S_N`$ lies in the image of the local integral general linear group. Thus $`k'\in K_N`$ by [integrality at all places above a split level](grh_mem_integral_above_of_incl_gl_eq.md). Now
```math
x_ckQ=d_B^{-1}(d_Bu_cd_B^{-1})k'.
```
Both factors after $`d_B^{-1}`$ are in $`K_N`$, so [the right invariance of the Weyl gauge under elements integral above](grh_weyl_gauge_mul.md) $`N`$ reduces the gauge to that of $`\phi(x_c)`$ at $`d_B^{-1}`$.

The gauge at $`d_B^{-1}`$ applies the Weyl action of $`d_B`$ to $`\iota_N\circ\phi(x_c)`$ and takes the supremum norm. Since the [determinant exponent](../definitions/grh_last_entry.md) $`e_0`$ is zero at stage zero, this action has no determinant twist. By [the adelic extension of the split-level diagonal matrix](grh_adele_extension_map_diag_n.md), the matrix used for $`d_B`$ at $`\tau`$ is diagonal with all entries $`1`$ except for a last entry $`\iota_N(N)^{-1}`$ if $`\overline{\mathfrak P_\tau}\in B`$, where $`\mathfrak P_\tau`$ is the prime induced by the chosen CM-type embedding for $`\tau`$ followed by $`\iota_N`$, and is the identity otherwise. By [the Schur matrices of diagonal inputs](grh_schur_diagonal.md), the $`i`$-th coordinate after this action is therefore
```math
\iota_N(N)^{\displaystyle\sum_{\tau\in\Phi\,:\,\overline{\mathfrak P_\tau}\notin B}\mathrm{wt}_i(\tau,*)}\,\iota_N(y_{c,i}).
```
The exponent is nonnegative and $`|\iota_N(y_{c,i})|_N\le1`$. Hence the gauge is at most $`1`$ for every $`g`$, which proves $`\phi\in L_Q`$ and completes the pullback of the index divisibility along $`\mathcal E`$.

We next show that $`F(L_Q)\subseteq L_{Qd_{S_N}}`$. By [the preservation of the stage-zero columns by the Fourier operator](grh_fourier_op_mem_column.md), $`F`$ preserves $`\mathcal C_D`$. To check the gauge, expand the definition of $`F`$. The summation is over $`y\in((\mathbb Z/N\mathbb Z)^{S_N})^{I_{X_0}}`$ for which $`y_*`$ is a unit. Let $`A_y`$ be the chosen integral invertible lift in that formula, included into the local general linear group, and put $`h_y=\iota_{S_N}(A_y)`$. The local projection of $`h_y`$ is $`A_y`$ because restriction to the split places recovers the original matrix, so $`h_y\in K_N`$ by [integrality at all places above a split level](./grh_mem_integral_above_of_incl_gl_eq.md). The initial local factor is $`\delta_{S_N}^{-1}`$. Consequently the summand at $`g`$ is
```math
\psi_N(y_*)\,\phi(gQd_{S_N}h_yQ^{-1}).
```
For $`\phi\in L_Q`$ its value without the scalar has gauge at most $`1`$ at $`(gQd_{S_N}h_yQ^{-1})Q=gQd_{S_N}h_y`$. This is the same gauge as at $`gQd_{S_N}`$ by the right invariance of the Weyl gauge. For $`w\in S_N`$, let $`r_w`$ be the least nonnegative integer representing $`y_*(w)`$. By [the definition](../definitions/grh_is_split_level_psi_n.md) of $`\psi_N`$, the scalar is $`\psi_0(z_y)`$, where $`\psi_0`$ is the [character attached to the Weil data](../definitions/grh_std_lattice_psi0.md) of $`E`$ and $`z_y`$ is the finite adele with components $`-r_w/N`$ in $`E_w`$ for $`w\in S_N`$ and zero elsewhere. The embedding $`\iota_N`$ preserves multiplication and $`1`$, so [the unit norm of multiplicative images of the finite adelic character](grh_norm_map_psi0.md) gives $`|\iota_N(\psi_0(z_y))|_N=1`$. Thus [the homogeneity of the Weyl gauge](grh_weyl_gauge_smul.md) gives the same bound for each summand, and [the ultrametric bound for the Weyl gauge of a finite sum](grh_weyl_gauge_sum_le.md) gives it for the sum.

For $`j\ge0`$, set $`M_j=(F^j)^{-1}(L_Q)`$ with scalars restricted to $`\mathcal O_{\iota_N}`$. Taking $`B=\mathcal P_\pi`$ in the first index divisibility gives $`[L_1:M_0]\mid N^{T_*}`$. If $`x\in M_j`$, then $`F^jx\in L_Q`$, so $`F^{j+1}x\in L_{Qd_{S_N}}`$. Take $`B=S_N`$ and apply [pullback of index divisibility](grh_index_dvd_comap.md) along $`F^{j+1}`$. The inclusion just proved verifies the source condition, and $`F^{j+1}x\in L_Q`$ gives $`x\in M_{j+1}`$ by definition. Hence $`[M_j:M_{j+1}]\mid N^{T_*}`$. Composing the two successive matrix witnesses multiplies their determinants, so each step multiplies the divisibility bound by $`N^{T_*}`$. At $`j=\varrho+1`$ the resulting exponent from $`L_1`$ to $`M_{\varrho+1}`$ is $`e=(\varrho+2)T_*`$.

To bound $`T_*`$, first take $`a,b'\in I_{X_0}`$ and let $`P_{a,b'}`$ be the permutation matrix interchanging them. Let $`D_a`$ be the diagonal integer matrix with entry $`2`$ at $`a`$ and $`1`$ elsewhere. Use these matrices at every infinite place and write $`\mathcal S`$ for their [Schur matrices](../definitions/grh_schur_2.md) $`S_\kappa`$ in weight $`\kappa`$. Since ranks agree, [the compatibility of Schur matrices with left multiplication](grh_schur_mul_left.md) and [the reflexivity of the rank-fit condition](grh_fits_ranks_refl.md) give
```math
\mathcal S(D_aP_{a,b'})\mathcal S(P_{a,b'}^{-1})=\mathcal S(D_a),\qquad
\mathcal S(P_{a,b'}^{-1})\mathcal S(D_aP_{a,b'})=\mathcal S(D_{b'}).
```
The determinants of the two products agree. By the [Schur matrices of diagonal inputs](./grh_schur_diagonal.md) this gives $`2^{\sum_{i\in I}\beta_i(a)}=2^{\sum_{i\in I}\beta_i(b')}`$ over the integers. Equality of the exponents, followed by summation over $`c\in\Xi`$, proves $`T(a)=T(b')`$.

Let $`k`$ be the column rank of $`D`$ and let $`A_0`$ be the natural number $`a`$ of $`D`$. By [the cardinality of the basis index set](grh_card_x.md) and the stage-zero rank formula, $`|I_{X_0}|=k`$, and [the positivity of the rank](grh_k_pos.md) gives $`k>0`$. Interchange the finite sums and use [the sum of the tableau weights](grh_sum_tableau_weight.md) and [the bound on the height-weighted column count](grh_sum_height_mul_kappa_le.md). For each $`(c,i,\tau)`$ the sum over $`a\in I_{X_0}`$ is $`\sum_{h=0}^{k-1}h\,\kappa_\tau(h)\le A_0`$. Thus
```math
kT_*=\sum_{a\in I_{X_0}}T(a)\le |\Xi|\,|I|\,fA_0=(\dim_{\mathbb C}\mathcal C_D)fA_0.
```
The last equality is [the dimension of the level space of smooth forms with trivial double-coset stabilizers](grh_finrank_level_space_smooth_form_rep.md), applied to the injective rational adelic embedding with trivial level character and finite-dimensional Weyl coordinate space $`\mathbb C^I`$. The column level is compact and open with finitely many classes as above, and the stabilizer hypothesis holds by [the trivial rational stabilizers at the initial column level](grh_class_aut_column_level_eq_bot.md).

Put $`X=\log x`$ for the [first scale](../definitions/grh_data_x_2.md) and $`\beta=\log b`$. Write $`N_0`$ for the modulus of $`P`$ and $`c`$ for its [parameter constant](../definitions/grh_parameters_c.md). The defining sum for $`c`$ includes $`N_0`$ and has nonnegative terms, so $`c\ge N_0\ge1`$. The scale inequalities give $`10^{12}c\le\log\beta\le X/100`$ and $`\beta\ge10^{12}X`$. In particular $`X\ge100`$.

For the [rounded parameter bound, part 18](grh_has_log_bound_scales.md), write the [rounding modulus](../definitions/grh_data_n1.md) as $`N_1=N_0T`$, where $`T`$ is the [tower degree](../definitions/grh_tower_deg.md) at the datum's exponent $`s`$. The [tower degree bound, part 10](grh_has_log_bound_scales.md), together with $`N_0\le c\le\exp(c)`$, gives
```math
N_1\le\exp\!\left(c+11X+\frac{\log\beta}{5}\right)\le \exp(X+\beta)=xb.
```
Indeed $`c\le X`$, $`(\log\beta)/5\le X`$, and $`12X\le\beta`$. The [rounded value](../definitions/grh_data_a.md) $`A_0`$ is obtained by rounding $`xb`$ up to a multiple of $`N_1`$. Since $`xb=\exp(X+\beta)`$, the [rounding interval](grh_round_up_mem_icc.md) applies with lower exponent $`X+\beta`$ and gives $`A_0\le xb+N_1\le2xb\le\exp(X+\beta+1)`$.

The [half-count bound, part 1](grh_has_log_bound_good_idempotent.md) gives upper exponent $`X/2+2`$ for $`\varrho`$. Adding $`1`$ twice, each with exponent zero by the [unit bound, part 3](grh_has_log_bound_rules.md), gives upper exponent $`X/2+4`$ for $`\varrho+2`$ by the [addition rule, part 6](grh_has_log_bound_rules.md). The [product rule, part 5](grh_has_log_bound_rules.md) now gives upper exponent $`\beta+3X/2+5`$ for $`(\varrho+2)A_0`$.

The [lift-count bound, part 4](grh_has_log_bound_scales.md) and the [rank bound, part 7](grh_has_log_bound_scales.md) give lower exponents $`X/2`$ for $`m`$ and $`5X-2`$ for $`k`$. The [numeral bound, part 2](grh_has_log_bound_rules.md) gives lower exponent zero for $`4`$, and the [exponential bound, part 4](grh_has_log_bound_rules.md) gives exponent $`\beta`$ for $`b=\exp(\beta)`$. The [product rule, part 5](grh_has_log_bound_rules.md) gives lower exponent $`\beta+11X/2-2`$ for $`4mbk`$. The lower exponent exceeds the upper one by $`4X-7>0`$, so [the comparison of logarithmic bounds](grh_le_of_has_log_bound.md) yields $`(\varrho+2)A_0\le4mbk`$. Multiplying the bound for $`kT_*`$ by $`\varrho+2`$ and dividing by the positive $`k`$ now gives $`e\le4mfb\dim_{\mathbb C}\mathcal C_D`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L128-L169)

```lean
/-- At an embedding ι : ℂ → ℂ_N, the ι-integral columns have index (`IndexDvd`) dividing N^e, for
some e ≤ 4mfb·dim(columns), relative to the smooth forms that F^{ϱ+1} sends to columns
integral at `Data.diagPointN`; F = `IsSplitLevel.fourierOp` of `Data.nonInducedRep`. -/
lemma Data.exists_indexDvd_fourierOp_pow {P} {D : Data P} [PadicPlace _] (l :=
  D.isSplitLevel_nonInducedPlaces) : ∃ e : ℕ, e ≤ 4 * D.m * D.f * D.b * Module.finrank ℂ D.Column ∧
  IndexDvd (integralFormsAt D.Column 1) ((integralFormsAt D.Column (D.diagPointN 0)).comap
  ((fourierOp (D.nonInducedRep 0) ^ (D.ϱ + 1)).restrictScalars _)) (D.N ^ e) := by
  let t a := ∑ i : StdClasses (D.columnLevel 0) × WeylIndex (D.X 0) D.κ, ∑ τ, tableauWeight i.2 τ a
  let d S := (l.embedGL (diagN (D.InitIndex 0) S))⁻¹
  have h b : IndexDvd (integralFormsAt D.Column (D.diagPointN 0 * d b))
    (integralFormsAt D.Column (D.diagPointN 0)) (D.N ^ t (.inr ()))
  choose γ h h' using fun c ↦ exists_mul_mem_integralAbove D.N (c * (D.diagPointN 0 * d b)) (d b)
  use ((IndexDvd.of_det_dvd (det_diagonal.trans (prod_pow_eq_pow_sum ..)).dvd le_rfl).map
    ((Algebra.linearMap
    ..).compLeft _) le_sup_left le_rfl).comap ⟨⟨fun φ x ↦ φ.1 (stdEmbFin (γ x.1.out) * x.1.out)
    x.2, by tauto⟩, by tauto⟩ (fun _ H ↦ ⟨(⟨_, (weylGauge_le_one_iff _ (by simp_all [mul_assoc])).1
    (H.2 _) ·.2⟩), ⟨⟩, rfl⟩) fun φ ⟨H, _⟩ ⟨_, ⟨y, _, rfl⟩, e⟩ ↦ ⟨H, fun g ↦ ?_⟩
  obtain ⟨c, _, k, rfl⟩ := exists_eq_map_mul_rep_mul stdEmbFin (D.columnLevel 0) Quotient.out_eq g
  erw [levelSpace_smoothFormRep_apply H, one_smul, mul_assoc, mul_assoc, weylGauge_embFin,
    ← weylGauge_embFin, ← φ.2.2 (γ c.out), ← weylGauge_mul _ (inv_mem (mul_mem (h' c.out)
    (mem_integralAbove_of_inclGL_eq (D.atPlaces_conj_mem_mirabolic k).choose_spec.2))), weylGauge,
    show ιₚ ∘ _ = schur _ (fun _ ↦ diagonal (1 ⊕ᵥ D.N)) *ᵥ (ιₚ <| y ⟨c, ·⟩) by
    ext; simpa [schur_diagonal, prod_pow_eq_pow_sum] using congr(ιₚ ($e (c, _))).symm]
  simp [weylRep, lastEntry, mul_assoc, d, adeleExtension_map_diagN, -coe_units_inv]
  grw [norm_schur_mulVec_le .refl, pi_norm_le_iff_of_nonempty]; use (y ⟨c, ·⟩ |>.2)
  intro; split <;> simp [← map_inv, diagonal_apply, apply_ite (‖·‖ ≤ 1), norm_p_lt_one.le,
    NeZero.ne]
  use t (.inr ()) * (D.ϱ + 1 + 1), ?_
  induction _ + 1; simpa [d] using! h D.piPlaces
  simp [pow_succ', mul_add, pow_add] at *
  use .trans ‹_› ((h D.nonInducedPlaces).comap _ (fun _ H ↦ ?_) (by tauto)); use
    D.fourierOp_mem_column H.1; intro
  conv in fourierOp .. => unfold fourierOp
  simp; apply weylGauge_sum_le; simp; intros
  erw [weylGauge_smul, P.norm_map_psi₀,
    ← weylGauge_mul _ (mem_integralAbove_of_inclGL_eq (l.atPlaces_embedGL _).symm)]
  simpa [conjEmbedGL, ← mul_assoc] using! H.2 (_ / D.diagPointN 0)
  have s a b : t a = t b := by simpa [t, schur_diagonal, prod_pow_eq_pow_sum, swap_apply_eq_iff,
    ← submatrix_mul, Fintype.sum_prod_type] using det_mul_comm (schur D.κ fun _ ↦ (diagonal (if · =
    a then (2 : ℤ) else 1)).submatrix id (swap a b)) (schur _ fun _ ↦ submatrix 1 (swap a b) id)
  have a : ∑ a, t a ≤ _ := sum_comm_cycle.ge.trans (by grw
    [(sum_tableauWeight · · |>.trans_le (sum_height_mul_kappa_le ..))])
  simp [finrank_levelSpace_smoothFormRep, classAut_columnLevel_eq_bot, ↓card_X, n, ← @Nat.cast_le ℝ,
    ← le_div_iff₀', -Fintype.card_pi, -MonoidHom.coe_range, s _ (.inr ())] at *
  grw [a]; field; use D.le_of_hasLogBound
```
