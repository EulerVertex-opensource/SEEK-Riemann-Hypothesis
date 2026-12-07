---
type: lemma
title: "Each bounded grid step gives an edge family"
status: draft
source:
  kind: note
depends_on: [grh_is_edge_family_of_params_correspond, grh_params_correspond_grid, grh_mu0_has_weight, grh_splitting_char_u1_weights]
uses_definitions: [grh_is_edge_family, grh_grid_char, grh_grid_kernel, grh_grid_harmonic, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_grid_index, grh_poly_vector, grh_is_edge_2, grh_real_pair_weil, grh_grid_weight, grh_data_w, grh_grid_tame_part, grh_grid_param, grh_grid_signs, grh_params_correspond, grh_kernel_pair, grh_joint_harmonic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isEdgeFamily_grid"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "125-128"
  statement_hash: "536ecccf3872"
  proof_hash: "aefb6f08eacd"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the CM field of $`D`$ and $`m`$ its number of theta lifts. Fix $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`i,j\in\mathbb N`$. Let $`I`$ be any index set and let $`\vartheta:I\to\mathrm{Twist}^{(m)}`$ be a family of $`m`$-fold [twists](../definitions/grh_m_fold_twist.md). Fix $`d\in\{\mathrm{false},\mathrm{true}\}`$, and take $`c\in\{\mathrm{false},\mathrm{true}\}`$ and $`l,i',j'\in\mathbb N`$. Suppose that

```math
(c,l,i',j')=\begin{cases}
(z,i,i+1,j),&d=\mathrm{true},\\
(\neg z,j,i,j+1),&d=\mathrm{false},
\end{cases}
\qquad i'\le m,\quad j'\le m.
```

Put $`N=I_z(i,j)`$ and $`N'=I_z(i',j')`$, the [index sets of the grid nodes](../definitions/grh_grid_index.md) $`(z,i,j)`$ and $`(z,i',j')`$. For each $`x\in I`$ and each finite index set $`A`$, let $`a_x(A)=\mu^{c}_{\vartheta(x),l,A}`$ be the [grid character](../definitions/grh_grid_char.md). This is the character $`\mu^0_{l+1}\vartheta(x)^{l+1}\upsilon_{U(1)}^{\lfloor |A|/2\rfloor}`$ when $`c`$ is true, and $`\mu^0_{l+1}\upsilon_{U(1)}^{\lceil |A|/2\rceil}`$ when $`c`$ is false. Here the twist is viewed as its underlying automorphic character and $`\upsilon_{U(1)}`$ is the restriction of the splitting character to the norm-one ideles.

Let $`k=e^{\pm}_z(i,j)`$ and $`k'=e^{\pm}_z(i',j')`$ be the two offset-zero [kernel pairs at the grid nodes](../definitions/grh_grid_kernel.md), that is, the [archimedean kernel pairs](../definitions/grh_kernel_pair.md) for the offset-zero [doubled Harish–Chandra parameters](../definitions/grh_grid_param.md) $`L,L'`$ and [sign vectors](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{z,i,j}, \epsilon^{0}_{z,i',j'}`$ at the respective nodes. At each node the pair consists of complex-valued functions on the archimedean unitary group for that node's signs, indexed by a Boolean. Let $`H=P^{\mathrm{grid}}_{0,d,c,l}\bigl((z,i,j),(z,i',j')\bigr)`$ be the [grid polynomial](../definitions/grh_grid_harmonic.md), defined as the [joint harmonic polynomial](../definitions/grh_joint_harmonic.md) evaluated at the source and target [grid weights](../definitions/grh_grid_weight.md) $`\mathrm{wt}_{c,l}(N)`$ and $`\mathrm{wt}_{c,l}(N')`$, the conditionally negated offset-zero parameters $`(-1)^d L`$ and $`(-1)^d L'`$ (where $`(-1)^d=-1`$ if $`d=\mathrm{true}`$ and $`1`$ if $`d=\mathrm{false}`$), and the offset-zero sign vectors $`\epsilon^{0}_{z,i,j}`$ and $`\epsilon^{0}_{z,i',j'}`$. Thus $`H`$ is a complex polynomial with variables indexed by $`V_E^\infty\times(N'\times N)`$, with $`V_E^\infty`$ the set of infinite places of $`E`$, formed as the product over $`v\in V_E^\infty`$ of the local joint harmonic polynomials selected by the same fixed choice operator and relabeled along $`(\xi,\eta)\mapsto(v,(\xi,\eta))`$.

Then $`(a,k,k',d,H)`$ is an [edge family](../definitions/grh_is_edge_family.md). Explicitly, each kernel pair consists of order-zero cusp kernels and its two entries are pointwise complex conjugates. There exist integral weights $`\gamma,\gamma':V_E^\infty\to\mathbb Z`$ and, for every $`x\in I`$, a family $`\psi_x`$ of complex multiplicative characters of the residue fields at the finite places of $`E`$, such that $`a_x(N)`$ has weight $`\gamma`$ and tame part $`\psi_x`$, and $`a_x(N')`$ has weight $`\gamma'`$ and the same tame part $`\psi_x`$. The weights and tame parts can be chosen so that the [Fock vector](../definitions/grh_poly_vector.md) $`v(H)`$ [is an edge](../definitions/grh_is_edge_2.md) for the [archimedean pair Weil representation](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{\gamma,\gamma'}`$ from $`k(d)`$ to $`k'(d)`$.

## Proof

For each finite index set $`A`$, set $`\Gamma_A=\mathrm{wt}_{c,l}(A)`$, the [grid weight](../definitions/grh_grid_weight.md). At an infinite place $`v`$ this is the integer

```math
\Gamma_A(v)=\left\lfloor\frac{|A|+\mathbf 1_{c=\mathrm{false}}}{2}\right\rfloor-w_{l+1}(v),
```

where $`w_{l+1}(v)`$ is the [weight at the infinite place](../definitions/grh_data_w.md) $`v`$. For $`x\in I`$ put $`\psi_x=\psi^{c}_{\vartheta(x),l}`$, the [tame part of the grid character](../definitions/grh_grid_tame_part.md). Put $`q=l+1`$. Applying the [weight formula](grh_mu0_has_weight.md) for $`\mu_q^0`$ to $`D`$ and the natural number $`q`$ gives weight $`-w_q`$ and tame part $`\omega^q`$. Write $`\rho_x`$ for the tame part of the weight-zero twist $`\vartheta(x)`$, which is trivial outside a finite set $`Q_x`$ of finite places. For any norm-one adele $`u`$ with integral finite part $`u_f`$, the conjugate $`u_f^{-1}=\overline{u_f}`$ is also integral, so $`\mathrm{red}_w(u_f)`$ is a unit of the residue field at every finite place $`w`$, and every trivial residue character takes value $`1`$ there. Raising the weight-zero formula for $`\vartheta(x)`$ to the natural power $`q`$ shows that $`\vartheta(x)^q`$ has weight $`0`$ and tame part $`\rho_x^q`$, supported in $`Q_x`$. When $`c`$ is true, multiplying the weight formulas for $`\mu_q^0`$ and $`\vartheta(x)^q`$ over the union of the finite support of $`\omega^q`$ and $`Q_x`$ adds zero to the weight and multiplies the residue characters pointwise, so $`\mu_q^0\vartheta(x)^q`$ has weight $`-w_q`$ and tame part $`\psi_x=\omega^q\rho_x^q`$. When $`c`$ is false, the twist factor is absent and $`\mu_q^0`$ has weight $`-w_q`$ and tame part $`\psi_x=\omega^q`$. In both cases $`\psi_x`$ is trivial outside the union of the finite support of $`\omega^q`$ and $`Q_x`$. Now take $`n=\lfloor(|A|+\mathbf 1_{c=\mathrm{false}})/2\rfloor`$, which equals $`\lfloor|A|/2\rfloor`$ when $`c`$ is true and $`\lceil|A|/2\rceil`$ when $`c`$ is false. Since the character just computed has weight $`-w_q`$ and tame part $`\psi_x`$, part 4 of the [splitting-character weight formulas](grh_splitting_char_u1_weights.md), applied with the Weil datum of $`E`$ and this natural exponent $`n`$, shows that multiplying by $`\upsilon_{U(1)}^n`$ gives $`a_x(A)`$ weight $`v\mapsto n-w_q(v)=\Gamma_A(v)`$ and tame part $`\psi_x`$. Thus $`\Gamma_A`$ is independent of $`x`$, and $`\psi_x`$ is independent of $`A`$.

Write $`L=l^{0}_{z,i,j}`$ and $`L'=l^{0}_{z,i',j'}`$ for the [doubled Harish–Chandra parameters](../definitions/grh_grid_param.md), and $`s=\epsilon^{0}_{z,i,j}`$ and $`s'=\epsilon^{0}_{z,i',j'}`$ for the [sign vectors](../definitions/grh_grid_signs.md). Let $`L_d=-L`$ and $`L'_d=-L'`$ if $`d`$ is true, and $`L_d=L`$ and $`L'_d=L'`$ otherwise. Apply [the parameter correspondence for a single grid step](grh_params_correspond_grid.md) with offset $`o=0`$. Its true branch is the true branch of the assumed tuple equality. In its false branch the character index is $`j+o=j+0=j`$, so the assumed equality also gives that branch. The two endpoint bounds are the assumed inequalities, and the extra condition $`o=0\lor i'=0`$ holds by its first alternative. The resulting correspondence is that

```math
L_d\ \text{and}\ L'_d\ \text{correspond for}\ s,s',\Gamma_N,\Gamma_{N'},
```

in the sense of [corresponding doubled Harish–Chandra parameters](../definitions/grh_params_correspond.md).

By the definition of the grid index sets, each of $`N=I_z(i,j)`$ and $`N'=I_z(i',j')`$ is formed by finitely many finite disjoint unions starting from the row index set $`I_Y`$, which is finite and contains the middle-vector index; hence both $`N`$ and $`N'`$ are finite and nonempty. Moreover, $`E`$ carries its CM type and Weil data from $`P`$ and $`D`$. Hence [the edge family attached to corresponding parameters](grh_is_edge_family_of_params_correspond.md) applies to $`a`$, the Boolean $`d`$, the weight and tame-part assertions above, and this correspondence. It gives an edge family with kernel pairs $`(e^{(b)}_{L,s})_{b}`$ and $`(e^{(b)}_{L',s'})_{b}`$, indexed by a Boolean $`b`$ (the [archimedean kernel pairs](../definitions/grh_kernel_pair.md)), and polynomial $`P^{\mathrm{harm}}_{L_d,L'_d}`$, the [joint harmonic polynomial](../definitions/grh_joint_harmonic.md) for the weights $`\Gamma_N,\Gamma_{N'}`$ and signs $`s,s'`$ (with row index set $`N'`$ and column index set $`N`$). For each Boolean $`b`$, $`e^{(b)}_{L,s}=e_{(-1)^b L,s}`$ matches $`e^{+}_z(i,j)`$ at $`b=\mathrm{false}`$ and $`e^{-}_z(i,j)`$ at $`b=\mathrm{true}`$, so $`(e^{(b)}_{L,s})_b=k`$, and likewise $`(e^{(b)}_{L',s'})_b=k'`$. By definition, the grid polynomial $`H=P^{\mathrm{grid}}_{0,d,c,l}\bigl((z,i,j),(z,i',j')\bigr)`$ is the joint harmonic polynomial evaluated at the offset-zero source and target grid weights $`\Gamma_N,\Gamma_{N'}`$, conditionally negated parameters $`L_d,L'_d`$, and sign vectors $`s,s'`$, with rows $`N'`$ and columns $`N`$. In particular, at every $`v\in V_E^\infty`$, both $`H`$ and $`P^{\mathrm{harm}}_{L_d,L'_d}`$ apply the same fixed choice operator to the identical local joint-harmonicity predicate for $`\bigl(T^{\mathrm{std}}_{\Gamma_N(v),-\Gamma_{N'}(v)},\,L'_d(v),\,-L_d(v)\bigr)`$ and use the same variable relabeling $`(\xi,\eta)\mapsto(v,(\xi,\eta))`$ into $`V_E^\infty\times(N'\times N)`$. Thus $`P^{\mathrm{harm}}_{L_d,L'_d}=H`$ identically by definition, yielding the claimed edge family $`(a,k,k',d,H)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L125-L128)

```lean
/-- Steps of the grids are edges: for a step from (i, j) to (i', j') = (i+1, j) or (i, j+1) with
i', j' ≤ m, and any family ϑ, the characters `Data.gridChar`, types `Data.gridKernel` and
polynomial `Data.gridHarmonic` satisfy `IsEdgeFamily`. -/
lemma isEdgeFamily_grid {I} (ϑ : I → _) d {c l i' j'} (e : (c, l, i', j') = bif d then (z, i, i + 1,
  j) else (!z, j, i, j + 1)) (hi : i' ≤ D.m := by omega) (hj : j' ≤ D.m := by omega) : IsEdgeFamily
  (fun x ↦ gridChar (ϑ x) c l) (D.gridKernel z i j) (D.gridKernel z i' j') d (D.gridHarmonic 0 d c
  l ..) := isEdgeFamily_of_paramsCorrespond _ _ (D.paramsCorrespond_grid _ _ _ _ _ e)
```
