---
type: definition
title: "Adelic datum for the lift from $Y_j$ to $Y_{j+1}$"
status: draft
depends_on: [grh_space_y, grh_poly_vector, grh_grid_harmonic, grh_upsilon_y, grh_data_tame_char, grh_space_hom, grh_signs_y, grh_grid_param, grh_is_joint_harmonic, grh_name, grh_adelic_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.datumY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "80-81"
  statement_hash: "b69a5ccda25b"
  proof_hash: "1ff10a773d05"
uses_definitions: [grh_formalization_conventions, grh_parameters_alpha, grh_theta_kernel_y, grh_scale_idele, grh_integrated]
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, let $`\vartheta`$ be a [tame character](grh_data_tame_char.md) of $`D`$, and let $`j\in\mathbb N`$. Write $`E`$ for the CM field of $`D`$ and use the [chosen framed Hermitian spaces](grh_space_y.md) $`Y_a`$. Put $`H=\mathrm{Hom}(Y_j,Y_{j+1})`$, the [Hermitian Hom space](grh_space_hom.md). Its Gram matrix is $`J_{j+1}\otimes(J_j^{-1})^{\mathsf T}`$, and its adelic frame is $`x_{j+1}\otimes(x_j^{-1})^{\mathsf T}`$. If $`I_a`$ is the basis index set of $`Y_a`$ and $`\epsilon_{Y_a}`$ are its [signs](grh_signs_y.md), then $`H`$ has index set $`I=I_{j+1}\times I_j`$ and signs $`s_H(b,a)=\epsilon_{Y_{j+1}}(b)\epsilon_{Y_j}(a)`$.

Set $`\iota=V_E^\infty\times I`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\epsilon(v,b,a)=s_H(b,a)`$. Take the polynomial

```math
G_j=P^{\mathrm{grid}}_{0,\mathrm{false},\mathrm{true},j}\bigl((\mathrm{false},0,j),(\mathrm{false},0,j+1)\bigr)\in\mathbb C[X_q:q\in\iota],
```

the [grid polynomial](grh_grid_harmonic.md). This is the product over infinite places $`v`$ of the chosen local joint harmonic polynomials, with each factor placed in the variables indexed by $`v`$. For the two nodes $`(0,a)`$ with $`a=j,j+1`$, the weights are $`\gamma_a(v)=\lfloor |I_a|/2\rfloor-w_{j+1}(v)`$, where $`w_n(v)`$ is the weight at $`v`$, the parameters are the [doubled Harish–Chandra parameters](grh_grid_param.md) $`\lambda_a(v)=l^{0}_{\mathrm{false},0,a}(v)`$, and the signs are $`\epsilon_{Y_a}`$. The local factor at $`v`$ is chosen [jointly harmonic](grh_is_joint_harmonic.md) for the standard oscillator datum $`\mathrm{std}(\epsilon_{Y_{j+1}},\epsilon_{Y_j},\gamma_j(v),-\gamma_{j+1}(v))`$ and the parameters $`\lambda_{j+1}(v),-\lambda_j(v)`$. If no such polynomial exists at a place, the choice there is arbitrary by item 21 of the [total-function conventions](grh_formalization_conventions.md). The archimedean vector is the [polynomial vector](grh_poly_vector.md)

```math
v_j(y)=G_j\bigl((\zeta_q(y))_{q\in\iota}\bigr)\exp\!\left(-\frac12\sum_{q\in\iota}|y_q|^2\right),\qquad y\in\mathbb C^\iota,
```

where $`\zeta_q(y)=\overline{y_q}`$ for $`\epsilon(q)=1`$ and $`\zeta_q(y)=y_q`$ for $`\epsilon(q)=-1`$.

Let $`\mathfrak m=\mathfrak m_{\vartheta,1}`$ be the level modulus. Its ideal is the product of the prime ideals of the chosen places and those of the finite set $`Q`$ carried by $`\vartheta`$. Over $`\mathcal O_E/\mathfrak m`$, let $`B_j`$ be the block inclusion matrix whose column $`a\in I_j`$ is the standard basis vector at the first-summand image of $`a`$ in $`I_{j+1}`$. Let $`F_j`$ be the function on finite adelic matrices obtained by reducing entrywise modulo $`\mathfrak m`$ and taking the indicator of $`B_j`$, with value zero if any entry is nonintegral at a place dividing $`\mathfrak m`$. Let $`d`$ be the prime in $`P`$, let $`K=\mathbb Q(i\sqrt d)\subset\mathbb C`$ with its inclusion embedding, and let $`s`$ be the exponent in $`D`$, so $`E=E(P,s)`$. At each infinite place $`v`$ use the embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing $`v`$ and extending this inclusion. Write $`\sqrt{-d}\in E`$ for the image of $`i\sqrt d\in K`$. Fix the [Weil datum attached](../assets/grh_gap_inst_weil_data_e.md) to $`P`$ and $`s`$, with element $`j_W=-(\sqrt{-d})^{-1}`$, [finite idele](grh_parameters_alpha.md) $`\alpha(P,s)`$, and chosen splitting character $`\upsilon`$. With this datum, the [finite vector](grh_upsilon_y.md) $`\Upsilon^Y_{\vartheta,j}`$ is $`\mathcal N_S(F_j)`$ applied to the vacuum of $`H`$, where $`\mathcal N_S`$ is the [naming map](grh_name.md) for the set $`S`$ of places dividing $`\mathfrak m`$. It belongs to the complex span of the finite Heisenberg translates of that vacuum.

Let $`\rho_H`$ be the adelic Heisenberg representation for this CM type and Weil datum on $`\mathcal S(H)`$, the $`L^1`$ vacuum reproducing model used by the [theta kernel](grh_theta_kernel_y.md) for $`Y_j`$ and $`Y_{j+1}`$. In the corresponding [orthogonal-sum coordinates](grh_adelic_sum.md), the embedding $`\iota_\infty(y)=\Sigma_{s_H}(y,0)`$ has zero finite part. At $`v`$ it multiplies each $`y_{v,b,a}`$ by the component $`(2\pi\mathrm{Im}\Phi_v(j_W))^{-1/2}`$ of the [scaling idele](grh_scale_idele.md), with $`\mathrm{Im}\Phi_v(j_W)=1/\sqrt d>0`$. The [integrated Heisenberg action](grh_integrated.md) gives the vector

```math
\varphi^Y_{\vartheta,j}=\int_{\mathbb C^\iota}v_j(y)\,\rho_H\bigl(\iota_\infty(y)\bigr)\Upsilon^Y_{\vartheta,j}\,d\mu_\infty(y)\in\mathcal S(H),
```

where $`\mu_\infty`$ is Lebesgue measure on $`\mathbb C^\iota`$ divided by $`\pi^{|\iota|}`$ and the integral is taken in the Banach space $`\mathcal S(H)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L80-L81)

```lean
/-- The datum φ ⊗ Υ on Hom(Y_j, Y_{j+1}) of lift j + 1: the joint harmonic at infinity and the
finite datum `Data.upsilonY`. -/
abbrev Data.datumY := ((D.spaceY j).hom (D.spaceY (j + 1))).integrated
  (polyVector _ (D.gridHarmonic 0 false true j false 0 j 0 _)) (upsilonY ϑ j)
```
