---
type: definition
title: "Index-normalized theta lift from forms on Yⱼ to forms on Yⱼ₊₁"
status: draft
depends_on: [grh_form_y, grh_std_level_index, grh_level_y, grh_form_lift, grh_theta_kernel_y, grh_datum_y, grh_parameters_2, grh_data_tame_char, grh_space_y, grh_pair_theta_ker, grh_grid_harmonic, grh_upsilon_y, grh_vacuum_datum, grh_integrated, grh_space_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.liftY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "93-94"
  statement_hash: "0057e7c0eb24"
  proof_hash: "1527456c0142"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md), let $`D`$ be admissible data over $`P`$, let $`\vartheta`$ be a [tame character](grh_data_tame_char.md) of $`D`$, and let $`j\in\mathbb N`$. For $`i=j,j+1`$, let $`Y_i`$ be the [chosen framed Hermitian space](grh_space_y.md) over the CM field $`E`$ of $`D`$. Write $`F_i=\mathcal F(Y_i)`$ for the [complex vector space](grh_form_y.md) of bounded automorphic functions on the adelic unitary group of $`Y_i`$ that satisfy $`R(e_i)f=f`$ whenever $`e_i`$ is integrable. Here $`R(e_i)`$ is archimedean convolution, and $`e_i`$ is the product over the infinite places of the discrete-series kernels specified by the doubled parameters $`l_{Y_i}`$ and signs $`\epsilon_{Y_i}`$.

Let $`K_{0,j}`$ be the standard finite adelic lattice stabilizer for $`Y_j`$. Let $`\mathcal J_j=K^Y_{\vartheta,j}`$ be its [subgroup](grh_level_y.md) consisting of elements that reduce to the identity at every chosen place above $`g_0`$ or $`g_1`$ and every place in the finite set $`Q`$ carried by $`\vartheta`$. Put $`I_j=[K_{0,j}:\mathcal J_j]`$ as a natural number, the [standard level index](grh_std_level_index.md). By convention it is $`0`$ for an infinite index.

Let $`K_j=\mathcal K^Y_{\vartheta,j}`$ be the [theta kernel](grh_theta_kernel_y.md) for the ordered pair $`(Y_j,Y_{j+1})`$, the [pair theta kernel](grh_pair_theta_ker.md) $`\mathcal K^{Y_j,Y_{j+1}}_{a,b}`$ acting on $`\mathcal S(\mathrm{Hom}(Y_j,Y_{j+1}))`$. In the same order its two characters are $`a=\nu\upsilon^{\lfloor n_j/2\rfloor}`$ and $`b=\nu\upsilon^{\lfloor n_{j+1}/2\rfloor}`$, where $`n_i=\dim_E Y_i`$, $`\nu=\mu^0_{j+1}\vartheta^{j+1}`$ is the chain character, and $`\upsilon`$ is the splitting character restricted to the norm-one ideles. Let $`H_j=P^{\mathrm{grid}}_{0,\mathrm{false},\mathrm{true},j}\bigl((\mathrm{false},0,j),(\mathrm{false},0,j+1)\bigr)`$ be the joint-harmonic [grid polynomial](grh_grid_harmonic.md), as in the [adelic datum](grh_datum_y.md). Its Fock vector is $`v_{H_j}(x)=H_j(\zeta(x))\exp(-\lVert x\rVert^2/2)`$, with $`\zeta(x)`$ given by conjugating the positive coordinates and retaining the negative coordinates. Let $`\Upsilon_j=\Upsilon^Y_{\vartheta,j}`$ be the [finite datum](grh_upsilon_y.md), obtained by the [vacuum datum](grh_vacuum_datum.md) construction with modulus $`\mathfrak m_{\vartheta,1}`$ and the indicator of the residue matrix of the block inclusion $`\binom{1}{0}`$. The theta datum is $`\phi_j=\varphi^Y_{\vartheta,j}=I_V(v_{H_j})\Upsilon_j`$ on $`V=\mathrm{Hom}(Y_j,Y_{j+1})`$, where $`I_V`$ is the [integrated Heisenberg action](grh_integrated.md) $`(v,f)\mapsto\int_{W_\infty} v(y)\,\varrho_V(\Sigma_s(y,0))f\,d\mu_\infty(y)`$, with the scaled archimedean embedding $`y\mapsto\Sigma_s(y,0)`$ and normalized measure $`\mu_\infty`$ of that definition.

We write $`\theta^Y_{\vartheta,j}`$ for the complex-linear map $`F_j\to F_{j+1}`$ with value at every $`f\in F_j`$ given by

```math
\theta^Y_{\vartheta,j}(f)=I_j\,\Theta^{\mathrm{form}}_{K_j}(\phi_j,f),
```

with $`I_j`$ viewed in $`\mathbb C`$ and the form lift taken with source type $`e_j`$ and target type $`e_{j+1}`$. The chosen bilinear [form lift](grh_form_lift.md) $`\Theta^{\mathrm{form}}_{K_j}`$ applies a chosen linear left inverse of the inclusion of rapidly decaying automorphic functions into all source functions to the underlying function of $`f`$. It then applies the bilinear theta lift for $`K_j`$ with datum $`\phi_j`$, followed by a chosen linear left inverse of the inclusion of $`F_{j+1}`$ into all target functions. Thus it agrees with the [theta lift](grh_space_lift.md) $`\Theta_{K_j}`$ whenever $`f`$ is rapidly decaying and its theta lift belongs to $`F_{j+1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L93-L94)

```lean
/-- Lift j + 1, from forms on Y_j to forms on Y_{j+1}: the theta lift with datum `Data.datumY`,
multiplied by the index [K₀ : 𝒥_j], 𝒥_j = `Data.levelY`. -/
def Data.liftY : D.FormY j →ₗ[ℂ] D.FormY (j + 1) :=
  (stdLevelIndex (levelY ϑ j) : ℂ) • formLift (thetaKernelY ϑ j) _ _ (datumY ϑ j)
```
