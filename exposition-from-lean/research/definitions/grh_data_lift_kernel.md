---
type: definition
title: "Theta kernel for the lift from stage $j$ to stage $j+1$"
status: draft
depends_on: [grh_column_level, grh_data_w, grh_kernel_2, grh_data_x, grh_data_kappa, grh_last_entry, grh_hom_x, grh_chain_char, grh_lift_char, grh_lift_tame_part, grh_theta_kernel_2, grh_data_2, grh_data_tame_char, grh_std_space_2, grh_chosen_level, grh_fin_heis_op, grh_space_finite_part, grh_period_factor, grh_area_scale, grh_rank_twist, grh_pair_weil_finite, grh_pair_weil, grh_weyl_index, grh_schur_jet, grh_jet_series, grh_integrated, grh_space_theta, grh_weight_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.liftKernel"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "40-44"
  statement_hash: "7bace2bc5a94"
  proof_hash: "102ad449ef88"
uses_definitions: [grh_formalization_conventions, grh_jet_scale, grh_parameters_omega_0, grh_data_omega]
---

## Statement

Let $`P`$ be a parameter record, $`D`$ an admissible data record over $`P`$, $`\vartheta`$ a weight-zero tame character of $`D`$, and $`j\in\mathbb N`$. Put $`E=E_D`$, $`X=I_{X_\bullet}(j)`$, and $`Y=I_{X_\bullet}(j+1)`$. For each $`i\in\mathbb N`$, the index set $`I_{X_\bullet}(i)`$ is $`\{0,\ldots,\max(n_D(i)-1,0)-1\}\sqcup\{*\}`$, with $`*`$ marking the last basis vector. Write $`I_X`$ and $`I_Y`$ for the standard definite Hermitian spaces over $`E`$ with these index sets and let $`V=\mathrm{Hom}_E(I_X,I_Y)`$ with the induced Hermitian form and adelic frame. Its coordinates are indexed by $`Y\times X`$, and its Gram matrix and adelic frame are both the identity.

The kernel is indexed by the column multiplicities $`\kappa`$ of $`D`$, the source and target determinant exponents $`\ell_j=e^{\mathrm{det}}_D(j)`$ and $`\ell_{j+1}=e^{\mathrm{det}}_D(j+1)`$, and the source level $`L_j=K^{\mathrm{col}}_D(j)`$. At each infinite place $`\tau`$ of $`E`$, $`\ell_0(\tau)=0`$ and, for $`i>0`$, $`\ell_i(\tau)=\lfloor n_D(i-1)/2\rfloor-w^{\mathrm{stage}}(i,\tau)`$ with the subtraction in $`\mathbb Z`$. By [Definition A.388](grh_column_level.md), $`L_j`$ is the intersection of the principal congruence subgroup at the chosen places $`K_{\mathrm{chosen}}`$ on $`X`$ with the subgroup of integral matrices whose last row is congruent to the last row of the identity modulo the ideal generated in $`\widehat{\mathcal O}_E`$ by the finite adelic image of the chosen $`\pi\in\mathcal O_E`$, where $`\pi\bar\pi=N_{\mathrm{lev}}`$. The representation space is the complex subspace

```math
S=\mathrm{span}_{\mathbb C}\{\varrho_f(x)e_V\mid x\in\mathbb A_{E,f}^{Y\times X}\}\subseteq\mathcal S(V),
```

where $`\varrho_f`$ is the finite Heisenberg operator of $`V`$, $`e_V`$ is the vacuum and $`\mathcal S(V)`$ is the adelic Heisenberg model. Thus $`S`$ is the finite part $`\mathcal W_f(V)`$.

Set $`m=j+1`$ and $`\mu=\mu_m^0\vartheta^m=\mu_D^{\mathrm{ch}}(\vartheta,m)`$, the lift character at index $`m`$ formed with the underlying automorphic character of $`\vartheta^m`$. Let $`\upsilon_1`$ be the restriction to the norm-one ideles of the splitting character of the chosen Weil datum on $`E`$ for $`(P,s_D)`$. Use the ordered pair of characters and the complex jet scale

```math
a=\mu\,\upsilon_1^{\lfloor |X|/2\rfloor},\qquad b=\mu\,\upsilon_1^{\lfloor |Y|/2\rfloor},\qquad c=\overline{\pi_G}\,\mathrm{per}_P(s_D)=\overline{\pi_G}\,\frac{\varpi_{s_D}\,\sqrt{2\pi/\sqrt{d}}}{\Omega_0(P)}.
```

Here $`d`$ is the prime stored in $`P`$. The level element $`\pi_G\in\mathcal O_{K_P}`$ of $`D`$ is viewed in $`\mathbb C`$ before conjugation, where $`K_P`$ is the imaginary quadratic base field of $`P`$, $`\varpi_{s_D}`$ is the normalized period factor of $`P`$ at the exponent $`s_D`$ of $`D`$, and $`\Omega_0(P)`$ is the period chosen for the unit fractional ideal. The defining construction is the theta kernel $`k^\theta_c`$ at scale $`c`$ and level $`L_j`$, with the lift-weight witness given by the column counts at successive ranks at stage $`j`$ and the weight witnesses for $`a`$ and $`b`$ in that order. Indeed, the indexed character formula gives $`\mu_m^0`$ weight $`-w^{\mathrm{stage}}(m,\cdot)`$ and tame part $`\omega_w^m`$ at each finite place $`w`$, where $`\omega_w`$ is the fixed residue character of $`D`$. If $`\psi_w`$ is the tame part of $`\vartheta`$ at $`w`$, then $`\vartheta^m`$ has weight zero and tame part $`\psi_w^m`$. Multiplying the two character formulas on norm-one ideles with integral finite part gives $`\mu`$ weight $`-w^{\mathrm{stage}}(m,\cdot)`$ and local tame part $`\omega_w^m\psi_w^m`$ at $`w`$, supported as a family on the union of the two finite supports. The rank twists preserve this tame part. At each infinite place $`\tau`$, the weight of $`a`$ is $`\lfloor |X|/2\rfloor-w^{\mathrm{stage}}(m,\tau)=\ell_{j+1}(\tau)`$, since $`|X|=n_D(j)`$ and $`m=j+1>0`$. The weight of $`b`$ is $`\ell_b(\tau)=\lfloor |Y|/2\rfloor-w^{\mathrm{stage}}(m,\tau)`$. The column counts give $`|X|<|Y|`$, no columns of height strictly between these ranks, and $`\ell_j(\tau)=\ell_b(\tau)+\kappa_\tau(|X|)`$.

The representation field $`\omega`$ is the finite adelic Weil representation $`\omega^f_{a,b}`$ with characters $`a,b`$. For $`(g,h)\in G_f(E,X)\times G_f(E,Y)`$, where $`G_f`$ denotes the standard finite adelic unitary group, $`\omega(g,h)`$ is the restriction to $`S`$ of the determinant-twisted Weil operator $`\omega_{a,b}((1,g),(1,h))`$ for $`(I_X,I_Y)`$. The two identities are the archimedean components.

For $`A=X,Y`$, write $`W_A=\mathbb C^{I^{\mathrm{Weyl}}(A,\kappa)}`$ for the space of complex-valued functions on the families of chosen standard fillings. The jet-matrix field is the complex-linear map $`J:S\to\mathrm{Hom}_{\mathbb C}(W_X,W_Y)`$ given by

```math
J(f)v=\bigl(\mathcal J_{\kappa}(T_c(\iota f))\bigr)v,
```

where $`\iota:S\hookrightarrow\mathcal S(V)`$ is inclusion and the matrix acts on $`v`$ by matrix-vector multiplication. The scaled series $`T_c`$ is the scaled theta jet series $`T_{V,c}`$ in variables indexed by the infinite places of $`E`$ times $`Y\times X`$. For a multi-index $`\alpha`$, its coefficient is

```math
[z^\alpha]T_c(F)=\frac{c^{|\alpha|}}{\prod_i\alpha_i!}\,\theta_V\bigl(I_V^{\mathrm{int}}(v_\alpha)(F)\bigr),
```

where $`v_\alpha`$ is the Fock vector of the monomial $`z^\alpha`$, $`I_V^{\mathrm{int}}`$ is the integrated archimedean Heisenberg action on the adelic vacuum model of $`V`$, $`\theta_V`$ is the theta functional, and $`i`$ ranges over the variable indices. The row $`u`$, column $`t`$ entry of $`\mathcal J_{\kappa}(T_c(F))`$ is the polynomial jet of $`T_c(F)`$ along the $`(u,t)`$ entry of the Schur matrix $`S_\kappa(z)`$, with rows indexed by $`I^{\mathrm{Weyl}}(Y,\kappa)`$ and columns by $`I^{\mathrm{Weyl}}(X,\kappa)`$.

The equivariance field gives, for every $`\gamma\in U(I_X)(E)`$, $`\delta\in U(I_Y)(E)`$, $`f\in S`$ and $`v\in W_X`$,

```math
J\bigl(\omega(\gamma_f,\delta_f)f\bigr)\bigl(\rho_X(\gamma)v\bigr)=\rho_Y(\delta)\bigl(J(f)v\bigr),
```

where $`\gamma_f,\delta_f`$ are the images under the finite-adelic embeddings of the rational unitary groups and $`\rho_X,\rho_Y`$ are the weight representations at weights $`(\kappa,\ell_j)`$ and $`(\kappa,\ell_{j+1})`$ respectively. The open-stabilizer field states that, for every $`f\in S`$, the subgroup $`\{q\in G_f(E,X)\times G_f(E,Y)\mid\omega(q)f=f\}`$ is open in the product group. This is the right stabilizer of the orbit map $`q\mapsto\omega(q)f`$.

The proof in the formalization also uses the following results.

- [Abstract theta kernel for a pair of finite adelic unitary groups](grh_kernel_2.md)
- [Basis index set of the column Hermitian space at a given stage](grh_data_x.md)
- [Number of columns of a given height at an infinite place](grh_data_kappa.md)
- [Determinant exponent of the weight at an infinite place](grh_last_entry.md)
- The standard Hermitian space of maps from level $`j`$ to level $`j+1`$ [↗](grh_hom_x.md)
- [Chain character used for a lift of the chain](grh_chain_char.md)
- [Lift of a tame character to a norm-one adelic character](grh_lift_char.md)
- [Lifted tame residue-character family](grh_lift_tame_part.md)
- [Theta kernel of the standard definite unitary pair](grh_theta_kernel_2.md)

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L40-L44)

```lean
/-- The theta kernel of lift j + 1, from forms on X_j to forms on X_{j+1} at the levels
`Data.columnLevel`, for the character μ_{j+1} twisted by ϑ^{j+1} and scale
conj(`Data.piG`)·`jetScale`. -/
@[simps! -isSimp ω] def Data.liftKernel (j : ℕ) : Kernel _ (D.X (j + 1)) D.κ (D.lastEntry j)
  (D.lastEntry (j + 1)) (D.columnLevel j) (D.homX j).finitePart := by
  obtain h : (D.chainChar ϑ j.succ).HasWeight .. := D.hasWeight_liftChar
  apply thetaKernel (D.isLiftWeight_kappa j) (star ↑D.piG * P.jetScale D.s)
    (by convert h.hasWeight_rankTwist (n := D.X j); grind [lastEntry]) h.hasWeight_rankTwist
```
