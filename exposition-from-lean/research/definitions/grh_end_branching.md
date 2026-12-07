---
type: definition
title: "The branching matrix at the terminal grid nodes"
status: draft
depends_on: [grh_end_weight_data, grh_grid_index, grh_grid_signs, grh_grid_param, grh_grid_diag_equiv, grh_weyl_index_fam, grh_std_tableau, grh_weyl_rep, grh_weyl_gram, grh_alg_form, grh_of_alg_form, grh_weight_rep, grh_gram_form, grh_highest_vector, grh_conj_weyl_rep, grh_std_form_2, grh_space_quot_measure, grh_std_level_index, grh_class_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endBranching"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "204-206"
  statement_hash: "1d22d1008cc4"
  proof_hash: "10f12b2bc88e"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum and $`D\in\mathrm{Data}(P)`$ an admissible datum. Write $`E`$ for the CM field of $`D`$, $`m`$ for its number of theta lifts, and let $`\Phi`$ be the set of infinite places of $`E`$. For $`z\in\{-,+\}`$, use the Boolean values $`\mathrm{false}`$ and $`\mathrm{true}`$, respectively. Put $`I_z=I_z(m,m)`$, the [index set](grh_grid_index.md) of the grid node $`(z,m,m)`$, let $`s_z=\epsilon^{0}_{z,m,m}`$ be its [signs](grh_grid_signs.md) at offset zero, and let $`L_z=-l^{0}_{z,m,m}`$, where $`l^{0}_{z,m,m}`$ is the [doubled Harish–Chandra parameter](grh_grid_param.md) at that node. Thus $`-`$ labels the $`V`$ grid and $`+`$ labels the $`Z`$ grid. Write $`\kappa_z=\kappa^{\mathrm{end}}_z\colon\Phi\times\mathbb N\to\mathbb N`$ for the column multiplicities of the [end weight data](grh_end_weight_data.md) for grid $`z`$, and $`e_z=e^{\mathrm{end}}_{z,m}\colon\Phi\to\mathbb Z`$ for the exponent family from that same datum evaluated at $`m`$. Let $`\sigma=\sigma^{\mathrm{diag}}_m\colon I_-\sqcup\{*\}\to I_+`$ be the specified [bijection between the diagonal index sets](grh_grid_diag_equiv.md). It carries the concatenation of $`s_-`$ with the singleton sign $`s_*(*)=(-1)^m`$ to $`s_+`$.

Let $`W_z=I_{I_z,\kappa_z}`$ be the [Weyl coordinate index set](grh_weyl_index_fam.md) for the constant row set $`I_z`$ and the multiplicities $`\kappa_z`$. An index is a family, one member at each $`\tau\in\Phi`$, of fillings from the [chosen set of standard tableaux](grh_std_tableau.md) $`\mathcal T^{\mathrm{std}}(I_z,|I_z|,\kappa_z(\tau,\cdot))`$, with row labels in $`I_z`$ and $`\kappa_z(\tau,h)`$ columns of each height $`0\le h<|I_z|`$. We write $`B^{\mathrm{end}}\in\mathbb Z^{W_-\times W_+}`$ for the branching matrix at the terminal grid nodes: a classically chosen integer matrix, chosen together with a certificate of the two conditions below; put $`B=B^{\mathrm{end}}`$. For a field $`R`$, let $`B_R`$ denote the entrywise image of $`B`$ in $`R`$ and put $`b_{B,R}(v_-,v_+)=v_-^{\mathsf T}B_Rv_+`$. This pairing uses the ordinary bilinear dot product. Write $`U_S(J)`$ for the invertible matrices over a commutative ring $`S`$ with involution that preserve $`J`$ under conjugate transpose, and $`\mathrm{blk}_\sigma(g,u)`$ for the block diagonal matrix with blocks $`g,u`$, relabelled along $`\sigma`$. Let $`\rho_{z,R}=\rho_{\kappa_z,e_z}`$ be the [determinant-twisted Weyl representation](grh_weyl_rep.md) of weight $`(\kappa_z,e_z)`$ over $`R`$, which multiplies the Schur matrix of a family $`(A_\tau)_{\tau\in\Phi}`$ by $`\prod_{\tau\in\Phi}\det(A_\tau)^{e_z(\tau)}`$. Put

```math
q=\sum_{\tau\in\Phi}\sum_{0\le h<|I_+|}h\,\kappa_+(\tau,h).
```

The first condition is that there exists $`N\colon\Phi\to\mathbb Z`$ satisfying the following three requirements.

1. For every commutative ring $`S`$ with involution, every characteristic-zero field $`R`$, every family of unital ring homomorphisms $`f_\tau\colon S\to R`$ indexed by $`\tau\in\Phi`$, every $`g\in U_S(1_{I_-})`$ and $`u\in U_S(1_{\{*\}})`$, and every $`v_-\in R^{W_-}`$ and $`v_+\in R^{W_+}`$, one has

   $`\displaystyle \begin{aligned} &b_{B,R}\!\left(\rho_{-,R}((f_\tau(g))_\tau)v_-,\;\rho_{+,R}((f_\tau(\mathrm{blk}_\sigma(g,u)))_\tau)v_+\right)\\ &\qquad=\left(\prod_{\tau\in\Phi}\det(f_\tau(u))^{N(\tau)}\right)b_{B,R}(v_-,v_+). \end{aligned}`$

   Each $`f_\tau`$ acts entrywise on the indicated invertible matrix. Determinants are taken in $`R^\times`$, with integer powers, and the product acts as a scalar in $`R`$.

2. For every $`\tau\in\Phi`$, $`|N(\tau)|\le q+|e_+(\tau)|`$, where both absolute values are natural numbers.

3. For every $`M\in\mathbb N`$ with $`q\le M`$ and every $`v_-\in\mathbb C^{W_-}`$ and $`v_+\in\mathbb C^{W_+}`$, one has

   $`\displaystyle |b_{B,\mathbb C}(v_-,v_+)|\le (M^M)^3\,\sqrt{\mathrm{Re}(v_-^*H_-v_-)}\,\sqrt{\mathrm{Re}(v_+^*H_+v_+)}.`$

   Here $`H_z=G_{I_z,\kappa_z}`$ is the integer [Weyl Gram matrix](grh_weyl_gram.md) for $`(I_z,\kappa_z)`$, viewed over $`\mathbb C`$, and $`v_z^*`$ is conjugate transpose. The powers of $`M`$ are taken in $`\mathbb N`$ before passing to $`\mathbb R`$, with $`0^0=1`$. The real square root is zero on negative inputs.

For the second condition, write $`G_\infty(E,s)=\prod_{\tau\in\Phi}U_{\mathbb C}(\mathrm{diag}s)`$ for the archimedean group on the index set of $`s`$, $`G_f(E,I)=U_{\mathbb A_{E,f}}(1_I)`$ for the finite adelic group, and $`G_z=G_\infty(E,s_z)\times G_f(E,I_z)`$. For each [algebraic form](grh_alg_form.md) $`\alpha\in\mathcal A^{\mathrm{sm}}_{\kappa_z,e_z}(I_z)`$, let $`F_\alpha`$ be its [highest-vector coefficient](grh_of_alg_form.md) for the parameter $`L_z`$ and the signs $`s_z`$. These algebraic forms are $`\mathbb C^{W_z}`$-valued functions on $`G_f(E,I_z)`$ with open right stabilizer and the rational left equivariance given by the [weight representation](grh_weight_rep.md) $`\rho^{I_{I_z}}_{\kappa_z,e_z}`$ of the [standard definite space](grh_std_space_2.md) $`I_{I_z}`$. At $`y=(y_\infty,y_f)`$, the coefficient $`F_\alpha(y)`$ applies the functional $`\langle v^+_{\kappa_z,L_z},\cdot\rangle_{H_z}`$, the [Gram form](grh_gram_form.md) against the [highest weight vector](grh_highest_vector.md) $`v^+_{\kappa_z,L_z}`$, to the action of the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) $`\overline\rho_{\kappa_z,e_z}(y_\infty^{-1})`$ on $`\alpha(y_f)`$. Here $`\langle a,b\rangle_{H_z}=a^*H_zb`$.

For every $`g_\infty\in G_\infty(E,s_+)`$ there exists $`c\in\mathbb C`$ such that the following identity holds for every standard space $`V`$ on $`I_-`$ with signs $`s_-`$, every $`\eta\in\mathcal A^{\mathrm{sm}}_{\kappa_-,e_-}(I_-)`$ and $`\varphi\in\mathcal A^{\mathrm{sm}}_{\kappa_+,e_+}(I_+)`$, every $`u\in G_f(E,\{*\})`$, and every level $`K\le G_f(E,I_-)`$. A space here consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`a`$ satisfying $`a^*J_{\mathbb A_E}a=J_{s_-,\mathbb A}`$, with $`J_{\mathbb A_E}`$ the diagonal adelic image of $`J`$ and $`J_{s_-,\mathbb A}`$ the [standard adelic sign form](grh_std_form_2.md). The standard form has diagonal $`s_-`$ at infinity and is the identity at the finite places. The standardness conditions on $`V`$ are $`s_-=1`$ and $`a=1`$. A level is an open subgroup of $`G_f(E,I_-)`$ contained in its standard lattice stabilizer $`K_0`$. For $`x\in G_-`$, let $`\iota_u(x)`$ be the image of $`(x,(1,u))`$ under the block diagonal embedding with singleton sign $`s_*`$, followed by relabelling along $`\sigma`$. Set $`A(h)=b_{B,\mathbb C}\bigl(\eta(h),\varphi(\mathrm{blk}_\sigma(h,u))\bigr)`$ for $`h\in G_f(E,I_-)`$. With $`\Gamma_f=\Gamma_{I_-,f}`$, the finite adelic image of the rational unitary group of the identity form, the identity is

```math
\int_{G_-}F_\eta(x)\,F_\varphi\!\left(\iota_u(x)(g_\infty,1)\right)\,d\mu_V(x)
=\frac{c}{[K_0:K\cap K_0]}\int_{\Gamma_f\backslash G_f(E,I_-)}A(h)\,dh_K.
```

Here $`\mu_V`$ is the [cutoff-weighted measure](grh_space_quot_measure.md) on $`G_-`$, obtained by weighting Haar measure by the chosen cutoff for counting measure on the rational points of $`V`$. The integral is the Bochner integral, with value zero in the nonintegrable case. The [level index](grh_std_level_index.md) $`[K_0:K\cap K_0]`$ is recorded as zero if infinite and viewed in $`\mathbb C`$ in the displayed quotient. For $`H=K\cap\mathrm{Stab}_R(A)`$, where $`k`$ lies in the right stabilizer $`\mathrm{Stab}_R(A)`$ when $`A(hk)=A(h)`$ for every $`h`$, the [class integral](grh_class_integral.md) normalized at $`K`$ is the class sum at level $`H`$ multiplied by the rational inverse of $`[K:H]`$. The class sum uses chosen representatives $`a_d`$ of the double cosets in $`\Gamma_f\backslash G_f(E,I_-)/H`$ and the terms $`A(a_d)/\#(\Gamma_f\cap a_dHa_d^{-1})`$. This is a finite-support sum, defined as zero for infinite support. Natural cardinalities and subgroup indices take value zero in the infinite case, and inversion and division by zero take value zero.

The definition makes its choice from [the existence of a branching pairing](../assets/grh_exists_branching_pairing.md) between the smaller and larger index sets $`I_-,I_+`$ with parameters $`l=-L_-`$ and $`l'=L_+`$. The smaller index set is nonempty since its cardinality is $`r+2mt`$, where $`r`$ and $`t`$ are the natural numbers of $`D`$, and $`r`$ is a positive power of $`3`$. At $`j=m`$, [sign compatibility of the diagonal bijection](../assets/grh_grid_diag_equiv_spec.md) supplies sign compatibility, [the equality of the grid signs at offset zero](../assets/grh_grid_signs_eq_one.md) to $`+1`$ supplies $`s_+=1`$, and the two certificates of the end weight data supply the Harish–Chandra conditions for $`L_+`$ and $`L_-`$. [The interlacing of the grid parameters](../assets/grh_grid_param_interlace.md) supplies the required count difference in $`\{0,1\}`$ at every infinite place and integer threshold, with the larger count taken from $`L_+`$ and the smaller count from $`-L_-`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L204-L206)

```lean
/-- The branching matrix: the chosen integer matrix that pairs the weights at the nodes (m, m)
of the grids V and Z. -/
def endBranching := Classical.indefiniteDescription _
  (exists_branching_pairing (D.gridDiagEquiv_spec le_rfl) (D.gridSigns_eq_one le_rfl)
  ((D.endWeightData _).2.2.2 _ le_rfl) ((D.endWeightData _).2.2.2 _ le_rfl) D.gridParam_interlace)
```
