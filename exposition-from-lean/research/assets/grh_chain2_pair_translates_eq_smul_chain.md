---
type: lemma
title: "A uniform scalar comparison of paired Heisenberg translates and Fourier-transformed theta lifts"
status: draft
source:
  kind: note
depends_on: [grh_is_split_level_non_induced_places, grh_pair_weil_finite_name, grh_translate_sum_eq_sum_name, grh_is_split_level_pi_places, grh_diag_n_eq_sdiff_mul, grh_data_space_char_rank_twist, grh_det_char_at_incl_gl, grh_char_unramified_at_rank_twist_of_n_mem, grh_nat_cast_mem, grh_last_row_datum_conj_u0, grh_card_x, grh_mem_ramified_of_mem_ramified_columns, grh_norm_det_char_at_diag_n_le, grh_m_eq_two_mul_varrho_add_two, grh_norm_det_char_at_diag_n_anti, grh_n_mono, grh_gap_comp_up_to_pairs_eq_smul, grh_lift_integral_fn_mul, grh_adelic_cutoff_finite_volume_level, lib_class_sum_compact_at_infinity, grh_principal_level_le_column_level, grh_pi_g_bar_ne_zero, grh_pi_mul_star, grh_n_mod_eq_one]
uses_definitions: [grh_data_2, grh_data_n_2, grh_data_f, grh_data_b, grh_ramified_columns, grh_chain2, grh_data_lift_kernel, grh_pair_translates, grh_pi_places, grh_data_u3f1, grh_chain_2, grh_diag_point_n, grh_is_split_level_name, grh_last_col_datum, grh_fourier_op, grh_non_induced_rep, grh_lift_in_pairs, grh_conj_embed_gl, grh_char_datum, grh_is_split_level_reduction, grh_last_row_datum, grh_diag_n_inv, grh_parameters_2, grh_data_tame_char, grh_g_prod, grh_non_induced_places, grh_data_stage, grh_last_entry, grh_column_level, grh_column, grh_proj_on_fin_part, grh_kernel_lift, grh_is_split_level_diag_n, grh_chain_char, grh_det_char_at, grh_is_split_level_psi_n, grh_ramified, grh_class_integral, grh_principal_level, grh_padic_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chain₂_pairTranslates_eq_smul_chain"
  module: "New.Columns.TwistedHeckeType"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/TwistedHeckeType.lean"
  lines: "82-106"
  statement_hash: "a199d1699b4a"
  proof_hash: "f4cac9354787"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Write $`E`$ for its CM field, $`N`$ for the [chosen prime level](../definitions/grh_data_n_2.md), $`m`$ for the number of theta lifts, $`f`$ for the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, and $`b=\exp(\log b)`$ for the [scale](../definitions/grh_data_b.md) of $`D`$. Fix a ring homomorphism $`\iota_N\colon\mathbb C\to\mathbb C_N`$ and a [weight-zero tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ of $`D`$. Thus $`\vartheta`$ contains an automorphic character of $`U(1)(\mathbb A)`$ of weight zero and its family of residue characters, trivial outside a finite set $`Q`$ disjoint from its conjugate, with $`\prod_{w\in Q}q_w`$ coprime to $`gN`$, where $`g`$ is the [product of the two level primes](../definitions/grh_g_prod.md) of $`D`$.

Let $`S=S_N`$ be the [set of conjugates of the places induced](../definitions/grh_non_induced_places.md) by composing the chosen CM embeddings with $`\iota_N`$. Fix split-level data $`l`$ for $`(S,N)`$, for instance the data given by the fact that [the conjugates of the induced places form a split level](grh_is_split_level_non_induced_places.md). This means that $`S`$ is disjoint from its conjugate, every $`w\in S`$ has residue field of order $`N`$ and uniformizer $`N`$, and the places dividing $`N`$ are exactly $`S\cup\overline S`$. Write $`T=\mathcal P_\pi`$ for the [places dividing the chosen element](../definitions/grh_pi_places.md) $`\pi\in\mathcal O_E`$ with $`\pi\bar\pi=N`$. Set $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ and $`p=\varrho+1`$.

For each $`j\in\mathbb N`$, let $`X_j=\{0,\ldots,\max(n_j-1,0)-1\}\sqcup\{*\}`$ with distinguished last index $`*`$, where $`n_j`$ is the rank of $`D`$ at stage $`j`$. Let $`W_j`$ be the finite part of the Weil model for the Hermitian space $`\mathrm{Hom}(I_{X_j},I_{X_{j+1}})`$ of the standard definite spaces. This is the complex span of the finite Heisenberg translates of its vacuum. Let $`V_j=\mathcal A^{\mathrm{sm}}_j`$ be the [space of smooth algebraic forms](../definitions/grh_data_stage.md) of weight $`(\kappa,e_j)`$ on the standard definite unitary group of $`X_j`$, where $`e_j`$ is the [determinant exponent](../definitions/grh_last_entry.md). Write $`k_j=\mathcal K^X_{\vartheta,j}`$ for the [theta kernel](../definitions/grh_data_lift_kernel.md) with datum space $`W_j`$ and input level $`K^{\mathrm{col}}_j`$, the [column congruence subgroup](../definitions/grh_column_level.md), and write $`\omega_j`$ for its finite Weil action. The [column space](../definitions/grh_column.md) $`\mathcal C_D`$ is the subspace of $`V_0`$ fixed by $`K^{\mathrm{col}}_0`$. Its [ramified subspace](../definitions/grh_ramified_columns.md) $`\mathcal C_{\mathrm{ram}}`$ is the image on columns of $`\prod_{w\in T}(1-z_w)`$, where $`z_w`$ is the action of the chosen central generator $`z^{\mathrm{ad}}_w`$ at $`w`$.

For a family $`v=(v_j)_{j\in\mathbb N}`$ with $`v_j\in W_j`$, let $`\Pi_j`$ be the [projection onto the vacuum](../definitions/grh_proj_on_fin_part.md) at $`T`$, restricted to the finite part $`W_j`$. Define $`\mathcal T_i(v)=\mathrm{Pair}_D((\Pi_jv_j)_j,i)`$, the [sum of paired translates](../definitions/grh_pair_translates.md). This is the sum over $`y\in((\mathbb Z/N\mathbb Z)^T)^{X_{2i+1}}`$ of the tensor of $`\Pi_{2i}v_{2i}`$ translated by last column $`-y/N`$ and $`\Pi_{2i+1}v_{2i+1}`$ translated by last row $`-\overline{y/N}`$. Here $`y/N`$ is formed componentwise from the least nonnegative representatives and extended by zero outside $`T`$.

Let $`d_j=d_{N,j}`$ be the [diagonal finite adelic unitary element](../definitions/grh_diag_point_n.md), the image under $`l`$ of the local diagonal matrix that has last entry $`N`$ at $`S\cap T`$ and is the identity at the other places of $`S`$. On $`X_{j+1}\times X_j`$ matrices over $`\prod_{w\in S}E_w`$, let $`\Xi_j=\mathbf 1^{\mathrm{col}}_{e_*}`$ be the [indicator](../definitions/grh_last_col_datum.md) of integral matrices whose last column reduces to the last standard basis vector $`e_*`$ of $`X_{j+1}`$. Put $`\Psi_j(v)=\omega_j(d_j,d_{j+1})\,\mathcal N_S(\Xi_j)v_j`$, where $`\mathcal N_S`$ is the [split-level naming map](../definitions/grh_is_split_level_name.md) for $`l`$. Let $`\mathsf F=\mathsf F_{\pi^{\mathrm{nonind}}_0}`$ be the [Fourier operator](../definitions/grh_fourier_op.md) of the [representation](../definitions/grh_non_induced_rep.md) $`\pi^{\mathrm{nonind}}_0`$, an endomorphism of $`V_0`$. The representation $`\pi^{\mathrm{nonind}}_0`$ acts by right translation through the split embedding for $`S`$ conjugated by $`d_0`$.

There exists $`t\in\mathbb C`$ with $`\|\iota_N(t)\|_N\le N^{2mfb}`$ such that, for every family $`v=(v_j)_{j\in\mathbb N}`$ with $`v_j\in W_j`$ and every $`\phi\in\mathcal C_D`$ with $`\phi\in\mathcal C_{\mathrm{ram}}`$, one has in $`V_{2p}`$
```math
C_p(\phi)
=t\,\bigl(\Theta_{k_{2p-1}}(\Psi_{2p-1}(v))\circ\cdots\circ\Theta_{k_0}(\Psi_0(v))\bigr)(\mathsf F^p\phi).
```
Here $`C_p`$ is the [chain of paired theta lifts](../definitions/grh_chain2.md) for the kernels $`(k_j)_j`$ and the data $`(\mathcal T_i(v))_i`$, and the right side is the [chain of theta lifts](../definitions/grh_chain_2.md) for the kernels $`(k_j)_j`$ and the data $`(\Psi_j(v))_j`$ at stage $`2p`$, which composes the single-stage [theta lifts](../definitions/grh_kernel_lift.md) in increasing stage order. In $`C_p`$, the map at pair $`i`$ is the linear extension of the rule sending a pure tensor $`w\otimes w'`$ to $`\Theta_{k_{2i+1}}(w')\circ \Theta_{k_{2i}}(w)`$. The column $`\phi`$ is viewed in $`V_0`$ in both expressions.

## Proof

Put $`n_j=|X_j|`$, the rank at stage $`j`$, by the [cardinality of the basis index set](grh_card_x.md). For $`I`$ a finite set of places, let $`A_j(I)=\mathrm{diag}(1_{n_j-1},N_{S\cap I})`$ be the [diagonal matrix](../definitions/grh_is_split_level_diag_n.md) on $`X_j`$ over $`\prod_{w\in S}E_w`$, with last diagonal entry $`N`$ at $`w\in S\cap I`$ and $`1`$ elsewhere. Set $`A_j=A_j(T)`$, $`B_j=A_j(S\setminus T)`$ and $`U_j=A_j(S)^{-1}`$. By the [factorization of the split-level diagonal matrix](grh_diag_n_eq_sdiff_mul.md), $`A_j(S)=B_jA_j`$, so $`A_jU_j=B_j^{-1}`$. Write $`R_j(x)`$ for right translation on $`V_j`$ by the split adelic image of a local matrix $`x`$. The local action $`\rho_j=\pi^{\mathrm{nonind}}_j`$ of the [right-translation representation at the non-induced places](../definitions/grh_non_induced_rep.md) is given by $`\rho_j(x)=R_j(A_jxA_j^{-1})`$.

For each $`j`$, let $`\chi_j`$ be the Hecke character obtained by base change from the [chain character](../definitions/grh_chain_char.md) $`\mu^0_{j+1}\vartheta^{j+1}`$. For a local invertible matrix $`x`$ of either rank, set $`\Delta_{j,k}(x)=(\chi_j\lvert\cdot\rvert^{-k/2})_S(\det x)\in\mathbb C^\times`$, the [norm-twisted determinant character](../definitions/grh_det_char_at.md), and define
```math
q_j(x,h)=\frac{\Delta_{j,n_j}(h)}{\Delta_{j,n_{j+1}}(x)}
```
for $`x`$ on $`X_j`$ and $`h`$ on $`X_{j+1}`$. Fix any family $`v`$ as in the statement. For a complex function $`G`$ on the local $`X_{j+1}\times X_j`$ matrices, define maps $`M_j(G),L_j(G)\colon V_j\to V_{j+1}`$ by
```math
\begin{aligned}
M_j(G)&=\Theta_{k_j}\bigl(\mathcal N_S(G)v_j\bigr),\\
L_j(G)&=\Theta_{k_j}\bigl(\omega_j(d_j,d_{j+1})\mathcal N_S(G)v_j\bigr)
       =R_{j+1}(A_{j+1})M_j(G)R_j(A_j)^{-1}.
\end{aligned}
```
To see the last equality, take finite adelic elements $`x,h`$ in the source and target groups, respectively, and write $`(R(a)f)(g)=f(ga)`$ in either group. Let $`J_j`$ be the jet matrix of $`k_j`$. At a target point $`y`$, the integrand for $`\Theta_{k_j}(\omega_j(x,h)\Phi)(R(x)\phi)`$ is
```math
J_j\bigl(\omega_j(g,y)\omega_j(x,h)\Phi\bigr)\bigl(\phi(gx)\bigr)
=J_j\bigl(\omega_j(gx,yh)\Phi\bigr)\bigl(\phi(gx)\bigr)
```
by the representation law. This is the integrand for $`\Theta_{k_j}(\Phi)\phi`$ at $`yh`$, evaluated at $`gx`$. That integrand is left invariant under the rational source group $`\Gamma`$ by the rational equivariance of $`J_j`$ and the transformation law of $`\phi`$. Its right stabilizer is open because it contains the intersection of the open stabilizers of $`\phi`$ and of $`\Phi`$ under the source action. The source is definite, and $`K=K^{\mathrm{col}}_j`$ is an open subgroup of the finite adelic unitary group contained in the integral subgroup $`K_0=K_f(E,X_j)`$: containment $`K^{\mathrm{col}}_j\le K_0`$ holds by definition of the [column level](../definitions/grh_column_level.md), while setting $`\alpha=\overline{\pi_G}\pi\in\mathcal O_E`$ (nonzero since [the conjugate level element is nonzero](grh_pi_g_bar_ne_zero.md) and [the norm identity](grh_pi_mul_star.md) gives $`\pi\overline\pi=N\ne 0`$), $`\alpha`$ is a unit in $`\mathbb A_{E,f}`$ so $`\alpha\widehat{\mathcal O}_E`$ is open in $`\mathbb A_{E,f}`$, making the [principal congruence subgroup](../definitions/grh_principal_level.md) $`K(\alpha)\le K_0`$ open in the finite adelic unitary group (cut out by finitely many continuous entry conditions inside the open subgroup $`K_0`$); since [the principal congruence subgroup is contained in the column level](grh_principal_level_le_column_level.md), $`K(\alpha)\le K^{\mathrm{col}}_j`$, so $`K^{\mathrm{col}}_j`$ is a union of open cosets of $`K(\alpha)`$ and hence open. Thus [the finite-type result for definite levels, part 6](grh_adelic_cutoff_finite_volume_level.md) applies. With $`H`$ the intersection of $`K`$ and the right stabilizer of the integrand, the [class integral](../definitions/grh_class_integral.md) assigns each double coset $`\Gamma g_c H`$ weight $`[K:H]^{-1}/|\Gamma\cap g_c H g_c^{-1}|`$. Since $`H`$ is compact open and $`\mathrm{vol}(K)=1`$, these are the quotient Haar weights by the [class-sum formula for groups compact at infinity](../library/gross_algebraic_modular_forms/assets/lib_class_sum_compact_at_infinity.md). The source unitary group is unimodular, so the quotient measure is right invariant. Substitution $`g'=gx`$ therefore gives
```math
\Theta_{k_j}(\omega_j(x,h)\Phi)(R(x)\phi)=R(h)\bigl(\Theta_{k_j}(\Phi)\phi\bigr).
```
Replacing $`\phi`$ by $`R(x^{-1})\phi`$ and taking $`(x,h)=(d_j,d_{j+1})`$ and $`\Phi=\mathcal N_S(G)v_j`$ gives the displayed formula for $`L_j(G)`$.

Suppose $`G`$ is the lift of a function on residue matrices, extended by zero on nonintegral matrices. By the definition of $`k_j`$, the two Weil characters at stage $`j`$ are the rank twists of $`\mu^0_{j+1}\vartheta^{j+1}`$ for $`X_j`$ and $`X_{j+1}`$. The corresponding space characters are both $`\chi_j`$, since [the rank-twisted space character of a chain lift equals its base change](grh_data_space_char_rank_twist.md). Thus, by the [finite Weil action on named operators](grh_pair_weil_finite_name.md), acting on $`\mathcal N_S(G)v_j`$ by the split images of $`(x,h)`$ gives $`q_j(x,h)`$ times the named datum for $`X\mapsto G(h^{-1}Xx)`$. Applying lift equivariance and dividing by this nonzero character value gives
```math
M_j\bigl(G(h^{-1}(\cdot)x)\bigr)
=q_j(x,h)^{-1}R_{j+1}(h)M_j(G)R_j(x)^{-1}.
```
Conjugating the translations by the $`A`$ matrices in the formula for $`L_j`$ yields
```math
L_j\bigl(G(h^{-1}(\cdot)x)\bigr)
=q_j(x,h)^{-1}\rho_{j+1}(h)L_j(G)\rho_j(x)^{-1}.
```

These identities give both conditions of the split-level lift law for $`L_j`$, an integral condition and a diagonal condition. For the integral condition, let $`a`$ and $`c`$ be integral invertible matrices on $`X_j`$ and $`X_{j+1}`$, respectively. Every $`w\in S`$ divides $`N`$, since [the level belongs to every prime in the split set](grh_nat_cast_mem.md). Hence, since [the rank-twisted chain characters are unramified at the places dividing the level](grh_char_unramified_at_rank_twist_of_n_mem.md) and [the twisted determinant character is trivial on integral matrices](grh_det_char_at_incl_gl.md), $`q_j(a,c^{-1})=1`$. If $`G`$ lifts a residue function $`\bar G`$, then $`G(cXa)`$ is the lift of $`\bar G(\bar cX\bar a)`$ by the [equivariance of the integral matrix lift](grh_lift_integral_fn_mul.md). Here the bars on the integral matrices denote entrywise residue reduction. Substituting $`x=a`$ and $`h=c^{-1}`$ and multiplying by the integral translations gives
```math
\rho_{j+1}(c)L_j\bigl(G(c(\cdot)a)\bigr)\rho_j(a)=L_j(G).
```
For the diagonal condition, take $`G`$ to be the [last-row indicator](../definitions/grh_last_row_datum.md) $`\mathbf 1^{\mathrm{row}}_j=\mathbf 1^{\mathrm{row}}`$ on $`X_{j+1}\times X_j`$, and use $`(x,h)=(U_j,U_{j+1})`$. The fact that [diagonal rescaling exchanges the last-row and last-column indicators](grh_last_row_datum_conj_u0.md) identifies $`\mathbf 1^{\mathrm{row}}_j(U_{j+1}^{-1}XU_j)`$ with $`\Xi_j(X)`$, including the integral support. It follows that
```math
\rho_{j+1}(U_{j+1})L_j(\mathbf 1^{\mathrm{row}}_j)=\gamma_jL_j(\Xi_j)\rho_j(U_j),
\qquad
\gamma_j=q_j(U_j,U_{j+1})
=\frac{\Delta_{j,n_{j+1}}(A_j(S))}{\Delta_{j,n_j}(A_{j+1}(S))}.
```
The expression with positive diagonal powers uses multiplicativity of the two determinant characters.

To identify the paired maps, fix $`i`$ and write $`\ell=2i`$. For a residue vector $`y\in((\mathbb Z/N\mathbb Z)^S)^{X_{\ell+1}}`$, write $`\mathbf 1^{\mathrm{col}}_{y}`$ for the integral last-column indicator at $`y`$ on $`X_{\ell+1}\times X_\ell`$. Write $`\psi^{\mathrm{row}}_y`$ for the [last-row character function](../definitions/grh_char_datum.md) at $`y`$ on $`X_{\ell+2}\times X_{\ell+1}`$, which on integral matrices takes the value $`\psi_N(r\cdot y)`$ for the reduced last row $`r`$, and is zero on other matrices. Here $`\psi_N`$ is the [additive character at level](../definitions/grh_is_split_level_psi_n.md) $`N`$. Use the fact that [the places dividing](grh_is_split_level_pi_places.md) $`\pi`$ form a split level at $`N`$ (with $`N\equiv 1\pmod{N_1d}`$ by [the congruence of the chosen level modulo the cyclotomic conductor](grh_n_mod_eq_one.md)) and the [expression of the translation sum as a sum of names](grh_translate_sum_eq_sum_name.md) on $`v_\ell,v_{\ell+1}`$. This replaces $`\mathcal T_i(v)`$ by the sum over these $`y`$ of the named tensor factors for $`\mathbf 1^{\mathrm{col}}_{y}(XA_\ell)`$ and $`\psi^{\mathrm{row}}_y(B_{\ell+2}X)`$ applied to $`v_\ell`$ and $`v_{\ell+1}`$, respectively. By the defining rule for the [two-step transition map](../definitions/grh_lift_in_pairs.md) $`b^{(2)}_i`$, the resulting paired map is the sum of the compositions of the two corresponding single-stage lifts.

In the formula for $`M_\ell`$, take $`(x,h)=(A_\ell,1)`$ for the first factor. In the formula for $`M_{\ell+1}`$, take $`(x,h)=(1,B_{\ell+2}^{-1})`$ for the second. Their inverse character factors multiply to
```math
c_i=\Delta_{\ell,n_{\ell+1}}(A_\ell)\,\Delta_{\ell+1,n_{\ell+1}}(B_{\ell+2}).
```
The paired map is therefore
```math
c_i R_{\ell+2}(B_{\ell+2}^{-1})\left(\sum_y M_{\ell+1}(\psi^{\mathrm{row}}_y)M_\ell(\mathbf 1^{\mathrm{col}}_{y})\right)R_\ell(A_\ell)^{-1}.
```
In the corresponding sum $`\sum_y L_{\ell+1}(\psi^{\mathrm{row}}_y)L_\ell(\mathbf 1^{\mathrm{col}}_{y})`$, the two middle translations by $`A_{\ell+1}`$ cancel. Multiplying the sum on the left by $`\rho_{\ell+2}(U_{\ell+2})`$ changes the surviving output translation from $`R_{\ell+2}(A_{\ell+2})`$ to $`R_{\ell+2}(A_{\ell+2}U_{\ell+2})=R_{\ell+2}(B_{\ell+2}^{-1})`$. Consequently the paired map is exactly
```math
c_i\rho_{\ell+2}(U_{\ell+2})\sum_y L_{\ell+1}(\psi^{\mathrm{row}}_y)L_\ell(\mathbf 1^{\mathrm{col}}_{y}).
```

Since [ramified columns give ramified vectors](grh_mem_ramified_of_mem_ramified_columns.md), the image of $`\phi`$ in $`V_0`$ is [ramified](../definitions/grh_ramified.md) for $`\rho_0`$. Apply [the comparison of paired compositions with single-stage compositions for maps satisfying the split-level lift law](grh_gap_comp_up_to_pairs_eq_smul.md), with the verified lift laws, the coefficients $`c_i`$, and $`p`$ pairs. For each $`i`$, let $`a_i`$ be the number of $`y\in((\mathbb Z/N\mathbb Z)^S)^{X_{2i+1}}`$ with at least one unit coordinate at each $`w\in S`$. This comparison replaces the composition of the paired maps on $`\phi`$ by the composition of $`L_j(\Xi_j)`$ for $`0\le j<2p`$ on $`\mathsf F^p\phi`$, multiplied by
```math
t=\prod_{i=0}^{p-1}\left(c_i\,a_i\prod_{j=0}^{2i+1}\gamma_j\right),
```
where $`a_i`$ is viewed as a complex number. By the definition of $`L_j`$, its specialization at $`\Xi_j`$ is the single-stage lift with datum $`\Psi_j(v)`$. This proves the asserted identity. The displayed scalar depends only on the fixed data, since its determinant characters, diagonal matrices, and cardinalities are independent of $`v`$ and $`\phi`$.

It remains to bound the scalar. Since $`n_j\le n_{j+1}`$ by the [monotonicity of the rank sequence](grh_n_mono.md), the fact that the $`N`$-adic [norm of the determinant character is nonincreasing in the weight](grh_norm_det_char_at_diag_n_anti.md), applied to the numerator and denominator of $`\gamma_j`$, gives $`\|\iota_N(\gamma_j)\|_N\le1`$. The denominator has positive norm because it is a unit mapped by a unital ring homomorphism. The ultrametric bound for natural numbers gives $`\|\iota_N(a_i)\|_N\le1`$. For $`i< p`$, the [formula](grh_m_eq_two_mul_varrho_add_two.md) $`m=2\varrho+2`$ gives $`2i+1\le 2i+2\le 2p=m\le 2m`$. The two factors in $`c_i`$ use the chain characters at $`2i+1`$ and $`2i+2`$. Applying the [upper bound for the norm of the determinant character on the split diagonal element](grh_norm_det_char_at_diag_n_le.md) at these indices, with place subsets $`T`$ and $`S\setminus T`$, bounds each factor after $`\iota_N`$ by $`N^{2fb}`$. Multiplicativity of the norm now gives
```math
\|\iota_N(t)\|_N\le (N^{4fb})^p=N^{4pfb}=N^{2mfb}.
```
This establishes the bound for the same scalar that works for all the families and ramified columns.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/TwistedHeckeType.lean#L82-L106)

```lean
/-- Some t with ‖ι t‖ ≤ N^{4fb(ϱ+1)} serves all data v_j and ramified columns φ: the chain of ϱ+1
pairs `Data.pairTranslates` of projected v_j at φ is t times the chain with data ω(d_j,
d_{j+1})(𝐛 ⊗ v_j) at F^{ϱ+1}φ (`IsSplitLevel.lastColDatum` of the last basis vector,
`Data.diagPointN`, `IsSplitLevel.fourierOp`). -/
lemma Data.chain₂_pairTranslates_eq_smul_chain {P} (D : Data P) [PadicPlace _] ϑ (l :=
  D.isSplitLevel_nonInducedPlaces) : ∃ t, ‖ιₚ t‖ ≤ D.N ^
  (2 * D.m * D.f * D.b) ∧ ∀ᵉ (v : ∀ _, _) (φ ∈ D.ramifiedColumns),
  chain₂ (D.liftKernel ϑ) (D.pairTranslates (projOnFinPart _ D.piPlaces <| v ·)) (D.ϱ + 1) φ = t •
  chain (D.liftKernel ϑ) (fun j ↦ (D.liftKernel ϑ j).ω (D.diagPointN j, D.diagPointN _) <| l.name
  (lastColDatum lastBasisVector) (v j)) _ ((fourierOp (D.nonInducedRep 0) ^ (D.ϱ + 1)) φ) := by
  refine ⟨_, ?_, fun v φ a ↦ have o j f g k := eq_inv_smul_iff.2 (congr($(D.liftKernel_ω ϑ j) _ _
    ).trans (l.pairWeilFinite_name g f _ _ k (v j))).symm
    have w j a b Φ φ := by simpa using
      (D.liftKernel ϑ j).lift_equivariant a b Φ (smoothFormRep _ _ a⁻¹ φ)
    .trans (congrArg (compUpTo · _ _) (by ext; simp [TensorChain.liftInPairs,
      l.translateSum_eq_sum_name D.isSplitLevel_piPlaces, conjEmbedGL, diagN_eq_sdiff_mul
      D.piPlaces, pairTranslates, lastColDatum, charDatum, smul_sum, smul_smul, w,
      by simpa [↓spaceChar_rankTwist] using And.intro (o · · · 1) (o · · 1 ·⁻¹)]; rfl))
      (compUpTo_pairs_eq_smul D.nonInducedRep (L := fun j ↦ (D.liftKernel ϑ j).lift ∘ₗ _ ∘ₗ .applyₗ
      _ ∘ₗ name) (fun j ↦ ⟨fun b c f ↦ by simp [↓← funext (liftIntegralFn_mul (M := ·) l.reduction f
      b c), w, conjEmbedGL, by simpa [detCharAt_inclGL _ (D.charUnramifiedAt_rankTwist_of_N_mem _ _
      _ · <| l.natCast_mem _ ·)] using o j f (inclGL b) (inclGL c)⁻¹], fun φ ↦ by
    simp [← funext lastRowDatum_conj_u₀, lastRowDatum, w,
      conjEmbedGL, by simpa [↓spaceChar_rankTwist, ↓card_X] using (o j · l.diagNInv l.diagNInv)]
    exact (inv_smul_smul (_ : ℂˣ) _).symm⟩) (mem_ramified_of_mem_ramifiedColumns _ a) _)⟩
  simp; grw [norm_detCharAt_diagN_le, norm_detCharAt_diagN_le,
    IsUltrametricDist.norm_natCast_le_one, mul_inv_le_one_of_le₀] <;>
    (try gcongr) <;> simp [← rpow_mul_natCast, ← sq, m_eq_two_mul_varrho_add_two, prod_nonneg,
    norm_detCharAt_diagN_anti, D.n_mono _] <;> grind
```
