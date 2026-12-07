---
type: definition
title: "Line multiplier vectors of a member choice"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_tame_char, grh_lift_index, grh_member_index, grh_big_char, grh_upsilon_u1, grh_data_chi, grh_data_u1d52a, grh_untwisted_modulus, grh_prim_add_char, grh_mod_kernel, grh_std_space_2, grh_space_neg, grh_std_class_sum, grh_aux_pair, grh_weyl_index, grh_nabla_basis, grh_hook_number, grh_pos_rank, grh_reduced_half_gap, grh_big_index, grh_data_e, grh_data_k, grh_data_phi, grh_place_embedding, grh_row_index, grh_space_gamma_f, grh_std_classes, lib_fischer_pairing]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.lineMultiplier"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "179-183"
uses_definitions: [grh_incl_matrix, grh_kf, grh_mod_kernel_i, grh_cyclo_conductor]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), $`D`$ an [admissible datum](grh_data_2.md) over $`P`$ with field $`E`$, number of lifts $`m`$ and row index set $`R`$, $`\vartheta`$ a [tame character](grh_data_tame_char.md) of $`D`$ with set of places $`Q_\vartheta`$ and underlying character $`\mu_\vartheta`$, and $`j`$ in the [lift index set](grh_lift_index.md). Use the index sets $`C=\mathrm{Fin}(2m)\sqcup\mathrm{Fin}(m)`$, $`F=\mathrm{Fin}(6m+1)`$, $`A=\mathrm{Fin}(2m+(m\mathbin{\dot{-}} j))`$, $`B_j=(R\sqcup(\mathrm{Fin}(j)\sqcup A))\sqcup F`$ of the [member choices](grh_member_index.md) node, and put $`L_j=A\sqcup(F\sqcup C)`$. For a finite index set $`X`$ write $`I_X`$ for the [standard definite space](grh_std_space_2.md), $`G_f(X)`$ for its finite adelic unitary group and $`K_0(X)=G_f(X)\cap\mathrm{GL}_X(\widehat{\mathcal O}_E)`$; $`I^-_{\mathrm{Fin}(j)}`$ is the [negative](grh_space_neg.md) of $`I_{\mathrm{Fin}(j)}`$. For an injection $`v`$, $`\mathrm{Inc}(v)`$ is the matrix whose column $`x`$ is the standard basis vector at $`v(x)`$.

*Kernels.* For spaces $`S`$ (index set $`n`$) and $`I_{n'}`$, characters $`a,b`$, a modulus $`\mathfrak n`$, a function $`\Psi`$ on $`n'\times n`$ matrices modulo $`\mathfrak n`$ and a polynomial $`Q`$ in variables $`X_{\tau,x,y}`$ ($`\tau`$ infinite, $`x\in n'`$, $`y\in n`$), write $`\theta^{S,n'}_{a,b;\mathfrak n}[\Psi,Q](g,h)=\theta^{S,I_{n'}}_{a,b}[\Psi,Q](g,(1,h))`$ for the [theta kernel](grh_mod_kernel.md) at $`g`$ and at the point of the group of $`I_{n'}`$ with identity archimedean component and finite component $`h\in G_f(n')`$.

*Moduli and characters.* Let $`\mathfrak a=\mathfrak m(\vartheta,2)`$ be the [modulus](grh_data_u1d52a.md) with ideal $`M^2\mathfrak q_\vartheta`$ and $`R_\vartheta=\mathcal O_E/M^2\mathfrak q_\vartheta`$; let $`R_0=\mathcal O_E/M^2`$ be the residue ring of the [untwisted modulus](grh_untwisted_modulus.md) $`\mathfrak m_{\mathrm{unt}}(2)`$, $`\pi_\vartheta:R_\vartheta\to R_0`$ the quotient map and $`\psi_0`$ the [chosen primitive additive character](grh_prim_add_char.md) of $`R_0`$. Let $`\upsilon=\upsilon_{U(1)}`$ be the [restricted splitting character](grh_upsilon_u1.md), $`\beta=\beta_{\vartheta,j}`$ the [big character](grh_big_char.md), and $`\chi_{\vartheta,j}=\chi^j\mu_\vartheta`$ with $`\chi`$ the [fixed character](grh_data_chi.md) of $`D`$.

*Carrier function.* For $`c\in G_f(C)`$ put
```math
\Xi^\circ(c)=\sum_{x\in\Gamma_{I_{\mathrm{Fin}(m)},f}\backslash G_f(\mathrm{Fin}(m))/K_0(\mathrm{Fin}(m))}\frac{\theta^{I_{\mathrm{Fin}(m)},C}_{\chi_{\vartheta,j},1;(1)}[1,1]\bigl((1,g_x),c\bigr)}{\#\Gamma_x},
```
the [standard class sum](grh_std_class_sum.md) at level $`K_0(\mathrm{Fin}(m))`$, with the unit modulus (ideal $`\mathcal O_E`$), $`\Psi=1`$ and polynomial $`1`$.

*Datum.* For $`u\in\mathrm{Mat}_{C\times B_j}(R_0)`$ let $`\Phi_u`$ be the function on $`\mathrm{Mat}_{B_j\times L_j}(R_\vartheta)`$ given by $`\Phi_u(z)=0`$ unless the columns of $`z`$ indexed by $`A`$ and by $`F`$ are the standard inclusion columns $`\mathrm{Inc}(a\mapsto\mathrm{inl}\mathrm{inr}\mathrm{inr}a)`$ and $`\mathrm{Inc}(f\mapsto\mathrm{inr}f)`$, and in that case
```math
\Phi_u(z)=\sum_{g\in\mathrm{GL}_C(R_0)}\psi_0\bigl(\mathrm{tr}(\pi_\vartheta(z_C)\,g\,u)\bigr),
```
with $`z_C`$ the $`B_j\times C`$ block of $`z`$.

*Polynomials.* Let $`p=k+j-1`$ be the [positive rank](grh_pos_rank.md), $`\kappa^+=k^+_{O_{1,j}}`$ the plus column counts of the untwisted [auxiliary pair](grh_aux_pair.md) $`O_{1,j}`$, $`H`$ the [reduced half-gap](grh_reduced_half_gap.md), and $`\Phi_\tau`$ the chosen embedding at the infinite place $`\tau`$. For a line choice $`(d,\lambda)`$ let $`g_d\in G_f(F)`$ be the fixed quotient representative of $`d`$ selected in the formalization and $`Y_d=Y^{\mathsf T}`$, where $`Y\in\mathrm{GL}_F(E)`$ is the matrix chosen in the formalization for $`g_d`$ by the [short basis lemma](../assets/grh_exists_short_basis_std_space.md) (with the [cyclotomic conductor](grh_cyclo_conductor.md) of $`D`$, the product of $`N_1`$ evaluated at the exponent of $`D`$ and the prime parameter of $`P`$). Let $`\epsilon:\mathrm{Fin}(2m)\sqcup B_j\to\mathrm{Fin}(p)\sqcup L_j`$ be the fixed bijection obtained in the formalization by applying Lean’s finite-type equivalence construction to the equality of these cardinalities. At each $`\tau`$ consider the $`2m\times(\mathrm{Fin}(p)\sqcup L_j)`$ complex matrices $`\eta_{\tau,\iota}`$, indexed by $`\iota\in\{(q,c):q< p,\ c<\kappa^+(\tau,q)\}\sqcup\mathrm{Fin}(H)`$:
 for $`\iota=(q,c)`$, row $`s`$ of $`\eta_{\tau,\iota}`$ is the standard basis vector at $`\mathrm{inl}(q+s)`$ if $`q+s< p`$ and at $`\mathrm{inr}\mathrm{inl}(s)`$ (index $`s`$ of the block $`A`$) otherwise;
 for $`\iota=b\in\mathrm{Fin}(H)`$, row $`s`$ of $`\eta_{\tau,b}`$ is zero outside the block $`F`$ and equals the row $`\lambda_{\tau,b}(s)`$ of $`\Phi_\tau(Y_d)`$ on $`F`$.
Let $`\Delta_{\tau,\iota}`$ be the determinant of the square matrix obtained by stacking $`\eta_{\tau,\iota}`$ over the variable matrix $`(X_{\tau,x,y})_{x\in B_j,\,y\in\mathrm{Fin}(p)\sqcup L_j}`$ and ordering the columns by $`\epsilon`$, and $`\Delta=\prod_\tau\prod_\iota\Delta_{\tau,\iota}`$. View $`\Delta`$ as a polynomial in the variables $`y_{\tau,x,q}=X_{\tau,x,\mathrm{inl}q}`$ with coefficients in $`\mathbb C[X_{\tau,x,\mathrm{inr}l}:l\in L_j]`$. For $`l\in I_{B_j,\kappa^+}`$ (the [Weyl index set](grh_weyl_index.md)) let
```math
Q_{(d,\lambda),l}=\frac{1}{h_{\kappa^+}}\bigl\langle\Delta,\ b_l\bigr\rangle_{\mathrm{Fock}},
```
where $`b_l`$ is the [blockwise tableau-minor polynomial](grh_nabla_basis.md) of $`l`$ in the variables $`y`$, $`\langle P_1,P_2\rangle_{\mathrm{Fock}}=P_1(\partial)P_2|_{y=0}`$ is the Fock pairing in the $`y`$-variables, and $`h_{\kappa^+}`$ is the [hook number](grh_hook_number.md) of $`\kappa^+`$ in rank $`|B_j|`$; so $`Q_{(d,\lambda),l}`$ is a polynomial in the variables $`X_{\tau,x,l'}`$, $`x\in B_j`$, $`l'\in L_j`$.

*Definition.* For a member choice $`i=(u,(d,\lambda))`$, $`h\in G_f(B_j)`$ and $`l\in I_{B_j,\kappa^+}`$, the line multiplier is
```math
y_{\vartheta,j,i}(h)_l=\theta^{I^-_{\mathrm{Fin}(j)},B_j}_{\upsilon^j,\beta;\mathfrak a}\bigl[\mathbf 1_{\mathrm{Inc}(q\mapsto\mathrm{inl}\mathrm{inr}\mathrm{inl}q)},1\bigr](1,h)\cdot
\sum_{c\in\Gamma_{I_C,f}\backslash G_f(C)/K_0(C)}\frac{\Xi^\circ(g_c)\,\theta^{I_{L_j},B_j}_{\beta,\beta;\mathfrak a}\bigl[\Phi_u,Q_{(d,\lambda),l}\bigr]\bigl((1,\mathrm{diag}(1_A,g_d,g_c)),h\bigr)}{\#\Gamma_c},
```
where $`\mathbf 1_{x}`$ is the indicator of the single residue matrix $`x`$, the first kernel is evaluated at the identity of the group of $`I^-_{\mathrm{Fin}(j)}`$, and the sum is the [standard class sum](grh_std_class_sum.md) over $`G_f(C)`$ at level $`K_0(C)`$. In both class sums, $`g_x`$ and $`g_c`$ are the respective fixed quotient representatives of $`x`$ and $`c`$ selected in the formalization. Thus $`y_{\vartheta,j,i}(h)\in\mathbb C^{I_{B_j,\kappa^+}}`$.

## Formalization

```lean
def lineMultiplier (i : MemberIndex j) h l :=
  modKernelI (stdSpace ..).neg (upsilonU1 ^ j.1) (bigChar ϑ j) (D.𝔪 ϑ 2)
  (Pi.single (inclMatrix _ (inl ∘ inr ∘ inl)) 1) 1 1 h * stdClassSum (Kf ..) fun c ↦ carrierXi D.m
  (twistedChi ϑ j) c * modKernelI (stdSpace ..) (bigChar ϑ j) (bigChar ϑ j) _ (lPlusDatum ϑ j i.1)
  ((linePolyCoords j i.2) l) (1, U.blockSumOne (1, U.blockSumOne (i.2.1.out, c))) h
```
