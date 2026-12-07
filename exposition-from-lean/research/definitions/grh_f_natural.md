---
type: definition
title: "Member function: the carrier theta integral of a member choice on the unitary group of the j-th space"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_member_index, grh_space_w, grh_signs_w, grh_g, grh_signed_space, grh_std_space_2, grh_space_neg, grh_space_sum, grh_mod_kernel, grh_untwisted_modulus, grh_prim_add_char, grh_upsilon_u1, grh_mu_flat, grh_big_char, grh_data_h, grh_data_k, grh_data_t, grh_aux_pair, grh_pos_rank, grh_data_basis_vec, grh_reduced_half_gap, grh_space_lift, grh_pair_theta_ker, grh_mod_datum, grh_poly_vector, grh_space_quot_measure, grh_big_index, grh_data_e, grh_data_phi, grh_row_index, grh_weil_data, grh_parameters_e, grh_parameters_k, grh_gal_of_place, grh_cm_type_2]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.fNatural"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "130-134"
uses_definitions: [grh_std_classes, grh_cyclo_conductor]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md) over $`P`$ with tower exponent $`s\in\mathbb N`$, [field](grh_data_e.md) $`E=E(P,s)`$ (the [cyclotomic splitting field](grh_parameters_e.md) over the [imaginary quadratic base field](grh_parameters_k.md) $`K\subseteq\mathbb C`$ of $`P`$), number of lifts $`m`$, [row index set](grh_row_index.md) $`R`$, [column rank](grh_data_k.md) $`k`$, [natural number](grh_data_t.md) $`t`$, [gap](grh_data_h.md) $`h`$, and [infinite places](grh_data_phi.md) $`\Phi`$, and let $`j`$ be in the [lift index set](grh_lift_index.md). Equip $`E`$ with its fixed [CM type](grh_cm_type_2.md) $`(\Phi_\tau)_{\tau\in\Phi}`$, where $`\Phi_\tau=\lambda\circ\sigma_\tau:E\hookrightarrow\mathbb C`$ for the fixed $`K`$-embedding $`\lambda:E\hookrightarrow\mathbb C`$ and the [isomorphism](grh_gal_of_place.md) $`\tau\mapsto\sigma_\tau`$ from $`\Phi`$ to $`\mathrm{Gal}(E/K)`$, so that each $`\Phi_\tau`$ induces $`\tau`$ and extends the inclusion $`K\subseteq\mathbb C`$. Fix once for $`(P,s)`$ the [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E=E(P,s)`$ with this CM type supplied by [Weil data on the cyclotomic field of the parameters](../assets/grh_gap_inst_weil_data_e.md), including its chosen splitting character. Use this same fixed Weil datum $`\mathcal W_E`$ throughout for the restricted splitting character, the carrier datum, the primitive additive character, and both theta kernels. Use the index sets $`C=\mathrm{Fin}(2m)\sqcup\mathrm{Fin}(m)`$, $`F=\mathrm{Fin}(6m+1)`$, $`A=\mathrm{Fin}(2m+(m\mathbin{\dot{-}} j))`$, $`B_0=R\sqcup(\mathrm{Fin}(j)\sqcup A)`$ and $`B_j=B_0\sqcup F`$ of the [member choices](grh_member_index.md) node, with the [double cosets](grh_std_classes.md) defined there. For each double coset $`d`$, let $`g_d\in G_f(F)`$ be the finite adelic representative selected by the fixed choice of representatives in the formalization. Its image in $`G(I_F)`$ is $`(1,g_d)`$.

*Spaces.* Let $`S_{\mathrm{car}}`$ be the [signed diagonal space](grh_signed_space.md) on $`C`$ with signs $`+1`$ on $`\mathrm{Fin}(2m)`$ and $`-1`$ on $`\mathrm{Fin}(m)`$, $`W_j`$ the [signed diagonal space](grh_space_w.md) with [signs](grh_signs_w.md) $`\varepsilon_j`$, $`I_X`$ the [standard definite space](grh_std_space_2.md) on $`X`$, $`I^-_X`$ its [negative](grh_space_neg.md), and
```math
T_j=\bigl(W_j\oplus(I^-_{\mathrm{Fin}(j)}\oplus I_A)\bigr)\oplus I_F
```
the [orthogonal sum](grh_space_sum.md), indexed by $`B_j`$. $`G(\cdot)`$ denotes the [adelic unitary group](grh_g.md) of a space.

*Carrier form.* Let $`\upsilon=\upsilon_{U(1)}`$ be the [restricted splitting character](grh_upsilon_u1.md) attached to $`\mathcal W_E`$ (the restriction of the chosen splitting character of $`\mathcal W_E`$ to $`U(1)(\mathbb A_E)`$). Using the same fixed Weil datum $`\mathcal W_E`$, the carrier $`\mathcal C_m`$ is the [theta lift](grh_space_lift.md) of the constant function $`1`$ on $`G(I^-_{\mathrm{Fin}(m)})`$ along the [pair theta kernel](grh_pair_theta_ker.md) of $`(I^-_{\mathrm{Fin}(m)},S_{\mathrm{car}})`$ with characters $`(\upsilon^m,1)`$ formed with $`\mathcal W_E`$, applied to the [modulus datum](grh_mod_datum.md) formed with $`\mathcal W_E`$ for the unit modulus (ideal $`\mathcal O_E`$), residue function $`1`$, and the [polynomial vector](grh_poly_vector.md) of $`\prod_{\tau\in\Phi}\det\bigl(X_{\tau,\mathrm{inr}a,b}\bigr)_{a,b\in\mathrm{Fin}(m)}^{\,2m}`$. It is a function on $`G(S_{\mathrm{car}})`$.

*Characters.* Let $`e_j=j+\lfloor((t+k)\mathbin{\dot{-}}1)/2\rfloor`$ be the exponent of the [big character](grh_big_char.md) and $`\chi^{\mathrm{car}}_j=\mu^\flat\,\upsilon^{(m+e_j)-jh}`$ (integer exponent), with $`\mu^\flat`$ the [flat character](grh_mu_flat.md).

*Datum.* Let $`R_0=\mathcal O_E/M^2`$ be the residue ring of the [untwisted modulus](grh_untwisted_modulus.md) $`\mathfrak m_{\mathrm{unt}}(2)`$ and $`\psi_0`$ its [primitive additive character](grh_prim_add_char.md) formed with the fixed Weil datum $`\mathcal W_E`$. For $`u\in\mathrm{Mat}_{C\times B_j}(R_0)`$ put $`\Psi_u(y)=\psi_0(\mathrm{tr}(yu))`$ for $`y\in\mathrm{Mat}_{B_j\times C}(R_0)`$.

*Polynomial.* Variables are $`X_{\tau,b,a}`$ with $`\tau\in\Phi`$, $`b\in B_j`$, $`a\in C`$. Let $`p=k+j-1`$ be the [positive rank](grh_pos_rank.md), $`\kappa^+`$ the plus column counts of the untwisted [auxiliary pair](grh_aux_pair.md) $`O_{1,j}`$, $`H`$ the [reduced half-gap](grh_reduced_half_gap.md) and $`e_D`$ the [basis vector map](grh_data_basis_vec.md). Define $`\nu^-:\mathrm{Fin}(m)\to B_0`$ by $`\nu^-(a)=\mathrm{inr}\mathrm{inl}(a)`$ if $`a< j`$ and $`\nu^-(a)=\mathrm{inl}e_D(k+a-1)`$ otherwise, and for $`q< p`$ define $`\nu^+_q:\mathrm{Fin}(2m)\to B_0`$ by $`\nu^+_q(s)=\mathrm{inl}e_D(q+s)`$ if $`q+s< p`$ and $`\nu^+_q(s)=\mathrm{inr}\mathrm{inr}(s)`$ (index $`s`$ of $`A`$) otherwise. With $`\Delta^-_\tau=\det(X_{\tau,\nu^-(a),\mathrm{inr}b})_{a,b\in\mathrm{Fin}(m)}`$ and $`\Delta^+_{\tau,q}=\det(X_{\tau,\nu^+_q(s),\mathrm{inl}s'})_{s,s'\in\mathrm{Fin}(2m)}`$ (rows of $`B_0`$ read in $`B_j`$ through $`\mathrm{inl}`$), put
```math
\Lambda_j=\prod_{\tau\in\Phi}\Bigl[(\Delta^-_\tau)^{\sum_{q< p}\kappa^+(\tau,q)+H+|B_j|+m}\prod_{q< p}(\Delta^+_{\tau,q})^{\kappa^+(\tau,q)}\Bigr].
```
For a line choice $`(d,\lambda)`$, let $`Y_d`$ be the transpose of the matrix underlying the invertible witness selected in the formalization from the [short basis lemma](../assets/grh_exists_short_basis_std_space.md) at $`g_d`$, using the [cyclotomic conductor](grh_cyclo_conductor.md) of $`D`$ and [its membership in the different](../assets/grh_cyclo_conductor_mem_different.md) of $`E/\mathbb Q`$. This is the short-row matrix used in the [line multiplier](grh_line_multiplier.md) node. Put
```math
\Pi_{(d,\lambda)}=\prod_{\tau\in\Phi}\prod_{b\in\mathrm{Fin}(H)}\det\Bigl(\eta_{\tau,b}\,\bigl(X_{\tau,\mathrm{inr}f,\mathrm{inl}s}\bigr)_{f\in F,\,s\in\mathrm{Fin}(2m)}\Bigr),\qquad(\eta_{\tau,b})_{s,f}=\Phi_\tau\bigl((Y_d)_{\lambda_{\tau,b}(s),f}\bigr).
```
Here $`\Phi_\tau:E\hookrightarrow\mathbb C`$ is the embedding inducing $`\tau`$ in the [CM type](grh_cm_type_2.md) fixed for $`E`$ in the formalization. It extends the fixed embedding of the imaginary quadratic base field.
For a member choice $`i=(u,(d,\lambda))`$ let $`Q_{j,i}=\Lambda_j\,\Pi_{(d,\lambda)}`$.

*Definition.* For $`g\in G(W_j)=G(E,\varepsilon_j)`$ the member function is
```math
F^\natural_{j,i}(g)=\int_{G(S_{\mathrm{car}})}\mathcal C_m(x)\ \theta^{S_{\mathrm{car}},T_j}_{\upsilon^m,\chi^{\mathrm{car}}_j}\bigl[\Psi_u,Q_{j,i}\bigr]\bigl(x,\ \mathrm{diag}(\mathrm{diag}(g,1),(1,g_d))\bigr)\,d\mu_{S_{\mathrm{car}}}(x),
```
with the [theta kernel](grh_mod_kernel.md) formed with the same fixed Weil datum $`\mathcal W_E`$ for the modulus $`\mathfrak m_{\mathrm{unt}}(2)`$, the identity on the padding block, and $`\mu_{S_{\mathrm{car}}}`$ the [quotient measure](grh_space_quot_measure.md) of $`S_{\mathrm{car}}`$ (Bochner integral, $`0`$ for a non-integrable integrand).

## Formalization

```lean
def fNatural (i : MemberIndex j) g := ∫ x, carrierForm _ _ x * modKernel (signedSpace ..)
    (((D.spaceW j).sum ((stdSpace ..).neg.sum (stdSpace ..))).sum (stdSpace ..)) (upsilonU1 ^ D.m)
  (carrierChar j) _ (traceChar i.1) (renameRowsCols inl id (linePoly j) * renameRowsCols inr id
  (pairedDetProd (.X ⟨·, ·, inl ·⟩) fun w k ↦ ((D.shortRows i.2).map (Φ w)).submatrix (i.2.2 w k)
  id)) x (.sum (.sum (g, 1), i.2.1.out)) ∂(signedSpace ..).quotMeasure
```
