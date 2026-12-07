---
type: lemma
title: "Forward and reverse theta lifts for consecutive spaces in the Y-chain"
status: draft
source:
  kind: note
depends_on: [grh_params_correspond_grid, grh_is_edge_joint_harmonic, grh_mu0_has_weight, grh_splitting_char_u1_weights, grh_pair_weil_integrated, grh_exists_level_pair_weil, grh_pair_weil_integrated_fin, grh_lift_mul_right, grh_gap_mem_rapid_functions]
uses_definitions: [grh_is_arrow, grh_theta_kernel_y, grh_type_kernel, grh_param_y, grh_datum_y, grh_upsilon_y, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_data_e, grh_data_y, grh_space_y, grh_signs_y, grh_ds_kernel, grh_rapid_functions, grh_space_quot_measure, grh_grid_index, grh_grid_weight, grh_params_correspond, grh_data_w, grh_poly_vector, grh_is_edge_2, grh_real_pair_weil, grh_grid_harmonic, grh_chain_char, grh_lift_char, grh_rank_twist, grh_space_finite_part, grh_integrated, grh_is_half_edge, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isArrow_datumY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "86-89"
  statement_hash: "19b4d43db8db"
  proof_hash: "b743be5e0ffb"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta`$ be a [tame character](../definitions/grh_data_tame_char.md) of $`D`$. Let $`j\in\mathbb N`$ satisfy $`j< m`$, where $`m`$ is the number of theta lifts. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$ and, for $`k=j,j+1`$, let $`I_{Y_k}`$ be the [basis index set](../definitions/grh_data_y.md), $`Y_k`$ the [chosen framed Hermitian space](../definitions/grh_space_y.md), $`\epsilon_{Y_k}`$ its [sign vector](../definitions/grh_signs_y.md), and $`l_{Y_k}`$ its family of [doubled Harish–Chandra parameters](../definitions/grh_param_y.md). Put $`G_k=G(E,\epsilon_{Y_k})`$ and let $`e_k=e_{l_{Y_k},\epsilon_{Y_k}}`$ be the [type kernel](../definitions/grh_type_kernel.md) on $`G_\infty(E,\epsilon_{Y_k})`$. Thus $`e_k(x)=\prod_{\tau\mid\infty}e_{\lambda_{k,\tau}}(x_\tau)`$, where $`l_{Y_k}(\tau)=2\lambda_{k,\tau}`$ and $`e_\lambda`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md).

Let $`K=\mathcal K^Y_{\vartheta,j}`$ be the [theta kernel](../definitions/grh_theta_kernel_y.md) and $`\phi=\varphi^Y_{\vartheta,j}\in\mathcal S(\mathrm{Hom}(Y_j,Y_{j+1}))`$ the [adelic datum](../definitions/grh_datum_y.md). Every form of type $`e_j`$ on $`Y_j`$ belongs to the space $`\mathcal A^{\mathrm{rd}}(Y_j)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md), and its theta lift with $`K`$ and $`\phi`$ is a form of type $`e_{j+1}`$ on $`Y_{j+1}`$. Every form of type $`\overline{e_{j+1}}`$ on $`Y_{j+1}`$ belongs to $`\mathcal A^{\mathrm{rd}}(Y_{j+1})`$, and its theta lift with $`K^{\mathrm{swap}}`$ and the same $`\phi`$ is a form of type $`\overline{e_j}`$ on $`Y_j`$. The bars denote pointwise complex conjugation, and $`K^{\mathrm{swap}}`$ interchanges the two group arguments of $`K`$.

A form of type $`u`$ on $`Y_k`$ is a bounded complex-valued automorphic function on $`G_k`$ for $`Y_k`$ that is fixed by the archimedean convolution operator $`R_\infty(u)`$ whenever $`u`$ is integrable. For a source space $`V`$ and a theta kernel with representation $`\omega`$ and functional $`\theta`$, the lift of $`F`$ is the function
```math
h\longmapsto \int \theta\bigl(\omega(g,h)\phi\bigr)F(g)\,\mathrm d\mu_V(g),
```
where $`\mu_V`$ is the [cutoff-weighted measure for the adelic unitary quotient](../definitions/grh_space_quot_measure.md) and the integral is taken over the source adelic group, using item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md) for the Bochner integral.

## Proof

Apply the [parameter correspondence for a single step in either grid](grh_params_correspond_grid.md) with direction flag $`d=\mathrm{false}`$, grid flag $`z=\mathrm{false}`$, offset $`o=0`$, and source node $`(0,j)`$. In this direction the required tuple equality selects $`c=\mathrm{true}`$, weight index $`j`$, and target node $`(0,j+1)`$. The target bounds are $`0\le m`$ and $`j+1\le m`$, the latter following from $`j< m`$. The offset condition holds because $`o=0`$.

For $`k=j,j+1`$, the [index set of the grid node](../definitions/grh_grid_index.md) $`I_{\mathrm{false}}(0,k)`$ reduces to $`I_{Y_k}`$. Its first two block counts are zero, and its final $`k`$ blocks each have size $`t`$. The grid parameters and signs are therefore $`l_{Y_k}`$ and $`\epsilon_{Y_k}`$ by the definitions of $`l_{Y_k}`$ and $`\epsilon_{Y_k}`$. The direction flag leaves the parameters unchanged under the conditional negation $`(-1)^d`$. Since the weight flag is true, the [grid weight](../definitions/grh_grid_weight.md) $`\mathrm{wt}_{\mathrm{true},j}`$ shows that $`l_{Y_j}`$ and $`l_{Y_{j+1}}`$ [correspond](../definitions/grh_params_correspond.md) for $`\epsilon_{Y_j},\epsilon_{Y_{j+1}},\gamma_j,\gamma_{j+1}`$, where
```math
\gamma_k(\tau)=\left\lfloor\frac{|I_{Y_k}|}{2}\right\rfloor-w_{j+1}(\tau)
\quad(k=j,j+1),
```
with $`w_{j+1}(\tau)`$ the [weight](../definitions/grh_data_w.md) at the infinite place $`\tau`$. Both index sets are finite unions of finite blocks, and the inclusion of the nonempty first block gives an index in each. By [the product of local joint harmonics gives an edge for the real Weil representation](grh_is_edge_joint_harmonic.md), the Fock vector $`v=v_G`$ obtained by applying the [polynomial vector map](../definitions/grh_poly_vector.md) to the joint harmonic $`G`$ for these weights, parameters, and signs is an [edge](../definitions/grh_is_edge_2.md) for the [archimedean pair Weil representation](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{\gamma_j,\gamma_{j+1}}`$ from $`e_j`$ to $`e_{j+1}`$. Expanding the definition of the [grid polynomial](../definitions/grh_grid_harmonic.md) $`P^{\mathrm{grid}}`$ at the grid nodes and flags just used identifies this polynomial with the one used in the definition of $`\varphi^Y_{\vartheta,j}`$.

Set $`\nu=\mu^0_{j+1}\vartheta^{j+1}`$, the [chain character](../definitions/grh_chain_char.md). This is the [lift](../definitions/grh_lift_char.md) $`\mu_{j+1}`$ applied to the tame character $`\vartheta^{j+1}`$ at index $`j+1`$. The [weight](grh_mu0_has_weight.md) of $`\mu^0_{j+1}`$ at $`\tau`$ is $`-w_{j+1}(\tau)`$. The tame factor $`\vartheta^{j+1}`$ has weight zero, so multiplying the character formulas leaves this weight unchanged and multiplies their tame parts. Let $`a`$ and $`b`$ be the [rank twists](../definitions/grh_rank_twist.md) of $`\nu`$ by $`I_{Y_j}`$ and $`I_{Y_{j+1}}`$, respectively. By part 5 of the [rank-twist weight formula](grh_splitting_char_u1_weights.md), twisting by the finite index set $`I_{Y_k}`$ adds $`\lfloor |I_{Y_k}|/2\rfloor`$ to the weight and preserves the tame part. Hence $`a`$ and $`b`$ have precisely the weights $`\gamma_j`$ and $`\gamma_{j+1}`$ needed for the edge just obtained.

Take $`f`$ to be the underlying vector of the [vacuum datum](../definitions/grh_upsilon_y.md) $`\Upsilon^Y_{\vartheta,j}`$. By construction $`f`$ lies in the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(\mathrm{Hom}(Y_j,Y_{j+1}))`$. Put $`H=\mathrm{Hom}(Y_j,Y_{j+1})`$ and write $`I_H`$ for the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md). By construction $`K`$ is the pair kernel for $`a,b`$ and $`\phi=I_H(v)f`$. Write $`\Omega=\omega^\infty_{\gamma_j,\gamma_{j+1}}`$. Since $`a,b`$ have these weights, the [archimedean action on integrated vectors](grh_pair_weil_integrated.md) gives
```math
\omega_K\bigl((x,1),(y,1)\bigr)I_H(u)f_0
=I_H\bigl(\Omega(x,y)u\bigr)f_0
```
for every pair of real group elements $`x,y`$, every Fock vector $`u`$, and every $`f_0\in\mathcal S(H)`$. Exchanging the group arguments gives the required intertwining for $`K^{\mathrm{swap}}`$ with the real action $`(y,x)\mapsto\Omega(x,y)`$.

Since $`f`$ belongs to the finite part, [open-subgroup invariance for the twisted Weil action](grh_exists_level_pair_weil.md) gives open subgroups $`J_j,J_{j+1}`$ of the respective finite adelic groups whose product fixes $`f`$ under $`\omega_K`$. Indeed, $`f`$ is a finite linear combination of finite Heisenberg translates of the vacuum. One takes a product of open subgroups in the common stabilizer of those translates for the untwisted action and in the kernel of the finite determinant twist. For $`p=((1,k),(1,k'))`$ with $`(k,k')\in J_j\times J_{j+1}`$, [commutation with the finite action](grh_pair_weil_integrated_fin.md) gives $`\omega_K(p)\phi=I_H(v)(\omega_K(p)f)=\phi`$. Taking $`k=1`$ in the [right-translation identity for the lift](grh_lift_mul_right.md) therefore gives right $`J_{j+1}`$-invariance of the forward lift. Taking $`k'=1`$ and applying the same identity to $`K^{\mathrm{swap}}`$ gives right $`J_j`$-invariance of the reverse lift.

Apply the lift clause of each [half-edge](../definitions/grh_is_half_edge.md), taking the auxiliary polynomial vector to be the image of the zero polynomial. For a source form of type $`e_j`$, the intertwining identity and right $`J_{j+1}`$-invariance give a forward lift of type $`e_{j+1}`$. For a source form of type $`\overline{e_{j+1}}`$, the swapped identity and right $`J_j`$-invariance give a reverse lift of type $`\overline{e_j}`$. The two half-edges also say that their respective source kernels $`e_j`$ and $`\overline{e_{j+1}}`$ are cusp kernels of order zero. Thus [rapid decay for forms of cusp-kernel type](grh_gap_mem_rapid_functions.md) applies to each bounded source form on its own space, so its absolute value times every natural power of the source height is bounded. This proves both [arrow](../definitions/grh_is_arrow.md) assertions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L86-L89)

```lean
/-- For j < m the datum of lift j + 1 satisfies `IsArrow` both ways: the kernel has moderate
growth, forms are rapid, the lift sends forms on Y_j to forms on Y_{j+1}, and the descent
sends conjugate forms on Y_{j+1} to conjugate forms on Y_j. -/
lemma Data.isArrow_datumY {j} (hj : j < D.m) : IsArrow (thetaKernelY ϑ j) (typeKernel (D.paramY j)
  _) (typeKernel (D.paramY _) _) (datumY ϑ j) ∧ IsArrow (thetaKernelY ϑ j).swap
  (star (typeKernel (D.paramY _) _)) (star (typeKernel (D.paramY j) _)) (datumY ϑ j) :=
  (D.paramsCorrespond_grid false _ _ _ _ rfl).isEdge_jointHarmonic.isArrow _ _ (upsilonY ..).2
```
