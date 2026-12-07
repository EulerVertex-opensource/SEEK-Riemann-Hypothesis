---
type: lemma
title: "Finite-sum decomposition of the end period under a pairing bound"
status: draft
source:
  kind: note
depends_on: [grh_tensor_chain_pure_smul, grh_mod_datum_vac_vector, grh_pair_weil_mod_datum_single, grh_grid_char_det, grh_class_aut_eq_bot_of_le_chosen_level, grh_end_level_le_principal_level, grh_principal_level_le_chosen_level, grh_pi_g_bar_dvd_grid_level_gen, grh_boxes_end_weight_data_le, grh_exists_linear_chain_eq_pure, grh_m_eq_two_mul_varrho_add_two, grh_chain_equivariant, grh_sum_chain_mem_nsmul, grh_block_emb_fin, grh_std_space_weight_rep_apply, lib_finite_class_number, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_grid_datum, grh_is_tidy, grh_data_path, grh_fixed_by_end_levels, grh_end_kernel, grh_end_datum, grh_end_to_alg_form, grh_end_block_point, grh_end_pairing, grh_end_period, grh_end_level, grh_grid_diag_equiv, grh_tensor_chain_pure, grh_data_node, grh_grid_index, grh_grid_modulus, grh_edge_char_prod, grh_tuple_action, grh_vacuum_datum, grh_leg_edges, grh_grid_path, grh_edge_char, grh_node_level, grh_end_chain, grh_end_branching, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_edge_tuple, grh_weyl_index, grh_end_weight_data, grh_flip_scalar, grh_grid_space, grh_type_kernel, grh_grid_param, grh_grid_signs, grh_tuple_bound, grh_is_short_sum, grh_is_admissible_family, grh_tensor_chain, grh_grid_level_gen, grh_class_integral, grh_is_jointly_invariant, grh_std_classes, grh_data_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endPeriod_mem"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "138-193"
  statement_hash: "d98ddc46fffc"
  proof_hash: "ffda89a1b440"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with number of lifts $`m`$ and CM field $`E`$, and $`\vartheta`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) of $`D`$. Write $`\mathfrak m=\mathfrak m_\vartheta`$ for its [grid modulus](../definitions/grh_grid_modulus.md). Let $`n\in\mathbb N`$, and let $`\Lambda`$ be a complex-linear functional on the complex-valued functions on the set $`\mathcal S_\vartheta`$ of [edge tuples](../definitions/grh_edge_tuple.md). An edge tuple assigns to each ordered pair of grid nodes a matrix over $`\mathcal O_E/\mathfrak m`$, with columns indexed by the source and rows by the target. Assume $`\Lambda`$ is [tidy](../definitions/grh_is_tidy.md) of order $`n`$ on the stage-$`m`$ [path edges](../definitions/grh_data_path.md) $`\mathsf E_m`$. This path consists of the edges $`(z,j,m)\to(z,j+1,m)`$ for $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`0\le j< m`$.

For each Boolean $`z`$ and each $`j\in\mathbb N`$, put $`I_{z,j}=I_z(j,m)`$, the [index set](../definitions/grh_grid_index.md) of the node, $`G_{z,j}=G_f(E,I_{z,j})`$, and $`K_{z,j}=K^{\mathrm{end}}_{z,j}`$, the [end level](../definitions/grh_end_level.md) of $`\vartheta`$. Here $`G_f`$ is the finite adelic unitary group of the identity matrix. Let $`V_{z,j}`$ be the complex coordinate space indexed by the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{I_{z,j},\kappa_z}`$ for the row set $`I_{z,j}`$, where $`\kappa_z=\kappa^{\mathrm{end}}_z`$ is the column-multiplicity component of the [end weight data](../definitions/grh_end_weight_data.md) of grid $`z`$. Write $`k_{z,j}=k^{\mathrm{end}}_{z,j}`$ for the [end kernel](../definitions/grh_end_kernel.md) of $`\vartheta`$, with representation $`\omega_{z,j}`$ and jet map $`J_{z,j}`$, and put $`d_{z,j}(x)=d^{\mathrm{end}}_{z,j}(x)`$, the [end datum](../definitions/grh_end_datum.md), for an edge tuple $`x`$. Write $`b(g)=\mathrm{diag}(g,u_\vartheta^m)`$ for the [end block point](../definitions/grh_end_block_point.md), the point of $`G_{\mathrm{true},m}`$ obtained by adjoining the rank-one block $`\mathsf f_{\mathfrak m}^m`$, a power of the [flip scalar](../definitions/grh_flip_scalar.md), to $`g\in G_{\mathrm{false},m}`$ and reindexing by the [diagonal bijection](../definitions/grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_m`$. Let $`B(v',v)=\langle v',v\rangle_{\mathrm{end}}`$ denote the [end pairing](../definitions/grh_end_pairing.md), the complex bilinear pairing given by the chosen integer branching matrix.

For each $`z`$, let $`y_z`$ be a form on the [grid space](../definitions/grh_grid_space.md) $`V_z(0,m)`$ of type $`e_{-l^{0}_{z,0,m},\,\epsilon^{0}_{z,0,m}}`$, the [product kernel](../definitions/grh_type_kernel.md) for the negative of the [doubled parameter](../definitions/grh_grid_param.md) $`l^{0}_{z,0,m}`$ and the [signs](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{z,0,m}`$. Assume that the algebraic form $`\phi_z=\phi_{y_z}`$ attached by the [endpoint isomorphism](../definitions/grh_end_to_alg_form.md) is fixed by right translation by $`K_{z,0}`$ for each $`z`$, that is, $`y`$ is [fixed by the end levels](../definitions/grh_fixed_by_end_levels.md). Let $`S(z,j,g,v)`$ be a predicate for $`z\in\{\mathrm{false},\mathrm{true}\}`$, $`j\in\mathbb N`$, $`g\in G_{z,j}`$, and $`v\in V_{z,j}`$. Let $`F`$ be a normed field, $`M\in\mathbb C`$, $`R\in\mathbb R`$, and $`\sigma:\mathbb C\to F`$ a unital ring homomorphism. Assume the following.

1. For every edge tuple $`x`$, every Boolean $`z`$, every $`j\in\mathbb N`$ with $`j< m`$, and all $`g\in G_{z,j}`$, $`h\in G_{z,j+1}`$, and $`v\in V_{z,j}`$,

   $`\displaystyle S(z,j,g,v)\ \Longrightarrow\ S\bigl(z,j+1,h,J_{z,j}(\omega_{z,j}(g,h)d_{z,j}(x))v\bigr).`$

2. For every Boolean $`z`$ and every $`g\in G_{z,0}`$, one has $`S(z,0,g,\phi_z(g))`$.

3. For every $`g\in G_{\mathrm{false},m}`$, $`v'\in V_{\mathrm{false},m}`$, and $`v\in V_{\mathrm{true},m}`$,

```math
S(\mathrm{false},m,g,v')\ \Longrightarrow\ S(\mathrm{true},m,b(g),v)\ \Longrightarrow\ \|\sigma(MB(v',v))\|_F\le R.
```

Then there is an $`N\in\mathbb N`$ with $`N\le N_\vartheta^n`$ such that $`\mathscr P^{\mathrm{end}}(\Lambda,y)`$ is a sum of exactly

```math
N\left(\prod_{j=0}^{m}\#\bigl(\Gamma_{\mathrm{false},j}\backslash G_{\mathrm{false},j}/K_{\mathrm{false},j}\bigr)\right)\left(\prod_{j=0}^{m-1}\#\bigl(\Gamma_{\mathrm{true},j}\backslash G_{\mathrm{true},j}/K_{\mathrm{true},j}\bigr)\right)
```

complex numbers $`a`$ satisfying $`\|\sigma(Ma)\|_F\le R`$. The [cardinality bound](../definitions/grh_tuple_bound.md) $`N_\vartheta`$ is $`|\mathcal O_E/\mathfrak m|^{(2n_m)^2}`$, where $`n_m`$ is the [rank](../definitions/grh_data_n.md) of $`D`$ at stage $`m`$. Here the set of standard classes $`\Gamma_{z,j}\backslash G_{z,j}/K_{z,j}`$ is a finite double-coset set, where $`\Gamma_{z,j}`$ is the image of the rational points of the identity-form unitary group. A product over an empty index set is $`1`$, and the sum of zero terms is $`0`$.

## Proof

Write $`A=\{a\in\mathbb C:\|\sigma(Ma)\|_F\le R\}`$. For $`q\in\mathbb N`$, use $`q\cdot A`$ for the $`q`$-fold sumset, with $`0\cdot A=\{0\}`$. For the proof, use subscripts $`0,1`$ for the Boolean indices $`\mathrm{false},\mathrm{true}`$. Tidiness gives a finite set $`W`$ in an index set, edge tuples $`x_i`$, and coefficients $`c_i\in\mathbb C`$ such that

```math
\Lambda(f)=\sum_{i\in W}c_i f(x_i),\qquad |W|\le N_\vartheta^n.
```

By the [short-sum](../definitions/grh_is_short_sum.md) condition, each nonzero $`c_i`$ has finite multiplicative order, and at every $`\mu`$-edge of the path the corresponding matrix of $`x_i`$ has a left inverse. We will use the finite-order assertion in the norm estimate. Set $`N=|W|`$.

Consider a family $`a_{z,j}\in K_{z,j}`$ with $`a_{1,m}=\mathrm{diag}_{\sigma^{\mathrm{diag}}_m}(a_{0,m},1)`$, the block diagonal extension along $`\sigma^{\mathrm{diag}}_m`$. Take the reduction of $`a_{z,j}`$ modulo $`\mathfrak m`$ at the node $`(z,j,m)`$ and the identity at every node whose last coordinate differs from $`m`$. Denote the resulting residue-matrix family by $`r`$. It lies in the prescribed node levels at $`(z,0,m)`$ by the definition of $`K_{z,0}`$. At a diagonal node of index different from $`m`$ both matrices are identities. At diagonal index $`m`$, the compatibility of block extensions with ring maps gives the required block relation for the reductions. Thus $`r`$ is [admissible](../definitions/grh_is_admissible_family.md).

For $`e=(p,q)`$ on the path, let $`\chi_e`$ be its [edge character](../definitions/grh_edge_char.md) and let $`C_e=\chi_e(\det r_q/\det r_p)`$. These are values on units, so each $`C_e`$ is nonzero. Put $`C=\prod_e C_e`$. The tuple action sends the matrix $`x_e`$ to $`r_q^{-1}x_e r_p`$. On the edge $`e=((z,j,m),(z,j+1,m))`$, the vacuum-datum transformation is

```math
\omega_{z,j}(a_{z,j},a_{z,j+1})\,d_{z,j}(r\cdot x)=C_e\,d_{z,j}(x).
```

Indeed, [the Weil action on a single-matrix modular datum](grh_pair_weil_mod_datum_single.md) acts on the indicator of the matrix $`r_q^{-1}x_e r_p`$ and returns the indicator of $`x_e`$ times the pair character. The identification of this datum with the finite-part [vacuum datum](../definitions/grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$ uses [the modular datum of the vacuum vector](grh_mod_datum_vac_vector.md). The rank-dependent vacuum scaling in $`d^{\mathrm{end}}_{z,j}`$ is the same on both sides and passes through the linear action. The pair character evaluates the target determinant with exponent $`+1`$ and the source determinant with exponent $`-1`$ in the character quotient. By [the determinant formula for grid characters](grh_grid_char_det.md), both evaluations use the residue character attached to $`z,j`$, independently of the rank parameter of the grid character. For this row edge the $`\mu`$-edge condition is exactly $`z=\mathrm{true}`$, and the index in the edge character is the source's first natural-number coordinate $`j`$. Hence the pair character gives precisely $`C_e`$.

For a family $`\Psi=(\Psi_{z,j})`$ of kernel data, write $`T_z(\Psi)`$ for the pure tensor $`\Psi_{z,m-1}\otimes\cdots\otimes\Psi_{z,0}`$ in the corresponding [tensor chain](../definitions/grh_tensor_chain.md) $`S^{\otimes}_{< m}`$, using $`1\in\mathbb C`$ at length zero. Let $`\beta_z`$ be any complex-linear map from this tensor space to $`V_{z,m}`$. Define functions on edge tuples by

```math
f_\beta(x)=B\bigl(\beta_0(T_0(d(x))),\beta_1(T_1(d(x)))\bigr),\qquad
f_\beta^a(x)=B\bigl(\beta_0(T_0(a d(x))),\beta_1(T_1(a d(x)))\bigr),
```

where $`(a d(x))_{z,j}=\omega_{z,j}(a_{z,j},a_{z,j+1})d_{z,j}(x)`$. The edge transformation law, [the scaling of pure tensors](grh_tensor_chain_pure_smul.md), and bilinearity give $`f_\beta^a(r\cdot x)=C f_\beta(x)`$. Applying $`\Lambda`$ and using the equivariance condition of tidiness on the left gives $`C\Lambda(f_\beta^a)=C\Lambda(f_\beta)`$. Cancel $`C`$ to obtain

```math
\Lambda(f_\beta^a)=\Lambda(f_\beta).
```

This holds for every pair of linear maps $`\beta_z`$ and every family $`a`$ with the specified endpoint relation.

For all $`j\le m`$ the stabilizers of the standard classes at $`K_{z,j}`$ are trivial. In fact, [the end level lies in the principal congruence subgroup](grh_end_level_le_principal_level.md) of the [grid level generator](../definitions/grh_grid_level_gen.md) $`\overline{\pi_G}^{\,b_1}`$. [The divisibility of the generator](grh_pi_g_bar_dvd_grid_level_gen.md) by $`\overline{\pi_G}`$ and [the inclusion of such principal levels in the chosen level](grh_principal_level_le_chosen_level.md) put that principal level inside the chosen level. The rank bound $`|I_{z,j}|\le 2n_m`$ is the first component of [the bounds at a grid endpoint](grh_boxes_end_weight_data_le.md). Thus [the triviality of rational stabilizers below the chosen level](grh_class_aut_eq_bot_of_le_chosen_level.md) gives $`\Gamma_{z,j}\cap gK_{z,j}g^{-1}=\{1\}`$ for every $`g\in G_{z,j}`$. Each $`K_{z,j}`$ is a level, so [the finiteness of class sets at a level for the standard definite space](../library/borel_finiteness_properties/assets/lib_finite_class_number.md) gives the required finiteness of the class sets.

Let $`\eta_{x,z}=\Theta^{x,\mathrm{end}}_{z,m}(y_z)`$ be the [chain of end lifts](../definitions/grh_end_chain.md) and put $`H_x(g)=\langle \eta_{x,0}(g),\eta_{x,1}(b(g))\rangle_{\mathrm{end}}`$ on $`G_{0,m}`$. Write $`\iota(k)=\mathrm{diag}_{\sigma^{\mathrm{diag}}_m}(k,1)`$ for the identity-block embedding. The block formulas give $`b(gk)=b(g)\iota(k)`$ and $`b(\gamma g)=\iota(\gamma)b(g)`$. Each $`H_x`$ is left invariant under $`\Gamma_{0,m}`$. To see this, represent a rational point in that subgroup by a rational unitary matrix $`\gamma`$. By [the block extension of rational points](grh_block_emb_fin.md), its identity-block extension is the finite image of the corresponding rational matrix in the larger group. The two algebraic forms therefore transform on the left by the standard weight representations of $`\gamma`$ and its block extension. The identity for the [branching matrix](../definitions/grh_end_branching.md) $`B^{\mathrm{end}}`$, evaluated at the complex embeddings composed with CM conjugation as in [the weight representation of the standard space](grh_std_space_weight_rep_apply.md), gives simultaneous invariance of $`\langle\cdot,\cdot\rangle_{\mathrm{end}}`$ under these two operators. The rank-one argument in that branching identity is $`1`$, whose determinant character is $`1`$. Also, the intersection of the right stabilizer of $`\eta_{x,0}`$ with the inverse image under $`\iota`$ of the right stabilizer of $`\eta_{x,1}`$ is open. The two stabilizers are open by smoothness of the algebraic forms, and $`\iota`$ is continuous because the block embedding is a closed embedding, restricted to finite components. The identity for $`b(gk)`$ shows that this open subgroup fixes $`H_x`$ on the right. Hence $`H_x`$ belongs to the space $`C^\infty(\Gamma_{0,m}\backslash G_{0,m};\mathbb C)`$ of smooth left-invariant functions.

Write $`\mathcal I(f)=\int_{\Gamma_{0,m}\backslash G_{0,m}}f\,dg_{K_{0,m}}`$ for the [class integral](../definitions/grh_class_integral.md), with the volume of $`K_{0,m}`$ normalized to one, and let

```math
H(g)=\sum_{i\in W}c_i H_{x_i}(g)=\Lambda(x\mapsto H_x(g)).
```

Put $`G=G_{0,m}`$, $`\Gamma=\Gamma_{0,m}`$, and $`K=K_{0,m}`$. The standard space is definite and $`K`$ is an end level, so [finite type at definite level, part 6](grh_adelic_cutoff_finite_volume_level.md) gives compactness and openness of $`K`$ and finiteness of $`\Gamma\backslash G/K`$. Since $`W`$ is finite and the right stabilizers of the $`H_{x_i}`$ are open, $`L=K\cap\bigcap_{i\in W}\mathrm{Stab}_R(H_{x_i})`$ is open and has finite index in $`K`$. It fixes $`H`$ on the right as well.

For $`f=H`$ or $`f=H_{x_i}`$ with $`i\in W`$, the defining level $`K_f=K\cap\mathrm{Stab}_R(f)`$ contains $`L`$. Within $`\Gamma gK_f`$, the classes $`\Gamma guL`$ are indexed by $`uL\in K_f/L`$ because $`g^{-1}\Gamma g\cap K=\{1\}`$. The same count from $`K`$ to $`L`$ shows that $`\Gamma\backslash G/L`$ is finite. All stabilizer weights are one, and $`f`$ is constant on $`\Gamma gK_f`$. Each value at level $`K_f`$ thus occurs $`[K_f:L]`$ times at level $`L`$. Since $`[K:L]=[K:K_f][K_f:L]`$, the defining sum becomes

```math
\mathcal I(f)=\frac{1}{[K:L]}\sum_{[g]\in\Gamma\backslash G/L} f(g).
```

Substituting the expansion of $`H`$ and interchanging the two finite sums gives $`\mathcal I(H)=\sum_{i\in W}c_i\mathcal I(H_{x_i})`$. By the short-sum formula for $`\Lambda`$ applied to $`x\mapsto\mathcal I(H_x)`$, the latter sum is $`\mathscr P^{\mathrm{end}}(\Lambda,y)`$.

For $`k\in K_{0,m}`$, the point $`\iota(k)`$ lies in $`K_{1,m}`$. Indeed, the reduction of $`k`$ modulo $`\mathfrak b`$, the ideal used for the true triangle modulus, is the identity. The false node level either forces this directly or forces identity already modulo $`\mathfrak m`$. Reduction commutes with forming and reindexing the block by the compatibility of block extensions with ring maps, so the block extension reduces to the identity modulo $`\mathfrak b`$ as required by the true node level. Choose $`a_{0,m}=k`$, $`a_{1,m}=\iota(k)`$, and $`a_{z,j}=1`$ at all other stages. For each fixed $`g`$, [the linear representation of chain evaluations](grh_exists_linear_chain_eq_pure.md) expresses evaluation of the two chains at $`g`$ and $`b(g)`$ by linear maps $`\beta_0`$ and $`\beta_1`$ on their respective tensor spaces. By [the equivariance of chains](grh_chain_equivariant.md) and the initial level hypotheses, applying these maps to the transformed data amounts to evaluating the original chains at $`gk`$ and $`b(g)\iota(k)=b(gk)`$. The proved identity for $`\Lambda`$ now reads $`H(gk)=H(g)`$. This establishes the right invariance needed at $`K_{0,m}`$ for the combined function $`H`$.

Put $`C_z=\prod_{0\le j< m}\#(\Gamma_{z,j}\backslash G_{z,j}/K_{z,j})`$. Fix $`g\in G_{0,m}`$. We apply [the sumset membership for jointly invariant chains](grh_sum_chain_mem_nsmul.md) first to the false chain at $`g`$, with the actual true-chain vectors held fixed. The linear functional for index $`i`$ in this application is $`w'\mapsto c_i \langle w',\eta_{x_i,1}(b(g))\rangle_{\mathrm{end}}`$. Joint invariance for these functionals means invariance against every linear test map on the false tensor space when the false data are transformed by levels whose elements equal $`1`$ at all stages $`j\ge m`$. It follows from the identity for $`\Lambda`$ with the true family set to the identity and the true test map given by evaluation of its chain at $`b(g)`$. The expansion on $`W`$ translates that identity exactly into the sum required by [joint invariance](../definitions/grh_is_jointly_invariant.md). The stabilizer, initial level, kernel propagation, and initial predicate hypotheses of the chain lemma have all been established or assumed.

The terminal test required for that application is that each false test map $`\beta_0`$ giving vectors $`v'_i=\beta_0(T_0(d(x_i)))`$ with $`S(0,m,g,v'_i)`$ for all $`i\in W`$ satisfy

```math
\sum_{i\in W}c_i \langle v'_i,\eta_{x_i,1}(b(g))\rangle_{\mathrm{end}}\in C_1\cdot(N\cdot A).
```

For this, fix such a map and apply the same chain lemma to the true chain at $`b(g)`$, this time with functionals $`w\mapsto c_i \langle v'_i,w\rangle_{\mathrm{end}}`$. Its joint-invariance identity follows by setting the false level family to the identity and using the fixed false test map. Its other hypotheses are the corresponding true-chain hypotheses. For its terminal test, let $`\beta_1`$ give vectors $`v_i=\beta_1(T_1(d(x_i)))`$ with $`S(1,m,b(g),v_i)`$ for every $`i\in W`$. The pairing hypothesis bounds $`\|\sigma(M \langle v'_i,v_i\rangle_{\mathrm{end}})\|_F`$ by $`R`$. If $`c_i=0`$, then $`\|\sigma(c_i)\|_F=0`$. If $`c_i\ne0`$, a positive power of $`c_i`$ is $`1`$. The ring homomorphism preserves this power identity and multiplicativity of the norm then gives $`\|\sigma(c_i)\|_F=1`$. Consequently

```math
\|\sigma(Mc_i \langle v'_i,v_i\rangle_{\mathrm{end}})\|_F
=\|\sigma(c_i)\|_F\,\|\sigma(M \langle v'_i,v_i\rangle_{\mathrm{end}})\|_F\le R.
```

The terminal test sum thus lies in $`N\cdot A`$. The true-chain application gives the required membership in $`C_1\cdot(N\cdot A)`$, and the false-chain application gives $`H(g)\in C_0\cdot(C_1\cdot(N\cdot A))`$.

Finally, the sumset membership of class integrals applies to $`H`$ by its right invariance, the trivial stabilizers at $`K_{0,m}`$, and finiteness of the standard class set there. It adds a factor of $`\#(\Gamma_{0,m}\backslash G_{0,m}/K_{0,m})`$ to the sumset multiplicity. Associativity of addition identifies the resulting sumset with the sum of $`N C_0 C_1\#(\Gamma_{0,m}\backslash G_{0,m}/K_{0,m})`$ copies of $`A`$. This includes stage $`m`$ exactly on the false side and gives the stated multiplicity, with $`N\le N_\vartheta^n`$ from the short-sum expansion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L138-L193)

```lean
/-- If `S` holds at the start, the kernels preserve it and pairings of `S`-vectors satisfy
‖σ(M·a)‖ ≤ R, then `endPeriod` is a sum of N·∏ card `StdClasses` such a, N ≤ `tupleBound ϑ ^ n`. -/
lemma endPeriod_mem {n} {Λ : GridDatum ϑ} (hΛ : IsTidy n (D.path D.m) Λ) {y} (hy :
  FixedByEndLevels ϑ y) (S : ∀ _ _, _ → _ → Prop) {F M R} [NormedField F] (σ : ℂ →+* F) (hs : ∀ x z,
  ∀ j < D.m, ∀ g h v, S z j g v → S z _ h ((endKernel ϑ z j).jetMatrix ((endKernel ϑ z j).ω (g,
  h) (@endDatum _ D ϑ x z j)) v)) (hB : ∀ z g, S z 0 g ((D.endToAlgForm z (y z)).1 g)) (hA :
  ∀ {g v' v}, S _ _ g v' → S _ _ (endBlockPoint ϑ g) v → ‖σ
  (M * D.endPairing v' v)‖ ≤ R) : ∃ N ≤ tupleBound ϑ ^ n, endPeriod Λ y ∈ (N * ∏ z,
  ∏ j ∈ range (D.m + (!z).toNat), .card (StdClasses (endLevel ϑ z j))) • {a | ‖σ (M * a)‖ ≤ R} := by
  -- invariance of the integrand, by the definition of tidy data
  have J (a : ∀ z j, endLevel ϑ z j) (e : (a ..).1 = U.block (D.gridDiagEquiv _) ((a ..).1, 1))
    (β β' : _ →ₗ[ℂ] _) : let F Φ := Λ fun x ↦ D.endPairing (β
      (TensorChain.pure (Φ x false) D.m)) (β' (TensorChain.pure (Φ x true) D.m))
    F (fun x z j ↦ (endKernel ϑ z j).ω (a z j, (a z _).1) (endDatum x z j)) = F endDatum := by
    choose u k f using (a · · |>.2)
    simp_rw [← f] at *
    let g (p : Node) := Pi.mulSingle (M := fun b ↦ GL (D.GridIndex p.1 p.2.1 b) _) _
      ((gridModulus ϑ).reductionK₀ (u ..)) p.2.2
    exact mul_left_cancel₀ (by simp [edgeCharProd, prod_eq_zero_iff, MulChar.apply_eq_zero_iff])
      (((hΛ.equivariant g ⟨by simpa [g] using (k · 0), fun j ↦ by
      obtain rfl | h := em (D.m = j) <;> simp [g, *]
      convert! (e ▸ map_block_eq_blockGL _ _ _ 1).2; simp⟩) _).symm.trans (by
      simpa [-prod_mul_distrib, fun z S ↦ TensorChain.pure_smul (g := fun j ↦ (endKernel ϑ z j).ω (u
        z j, (u z _).1) (endDatum (tupleAction g S) z j)) (endDatum S z) _ D.m fun _ _ ↦ Subtype.ext
        ((map_smul ..).trans (.trans (congrArg _ (by
        simp [vacuumDatum, ← modDatum_vacVector]; apply pairWeil_modDatum_single
        simp [tupleAction, g])) (smul_comm ..))),
        ← Pi.smul_def, -smul_eq_mul, edgeCharProd, legEdges, gridPath, g, prod_union, disjoint_left,
        mul_assoc, gridChar_det, edgeChar, division_def] using! mul_left_comm ..))
  choose X W c s hW hc e using hΛ.isShortSum
  have T z j h := D.classAut_eq_bot_of_le_chosenLevel ((endLevel_le_principalLevel ϑ z j).trans
    (D.principalLevel_le_chosenLevel piGBar_dvd_gridLevelGen)) (boxes_endWeightData_le z h).1
  choose B b using fun z ↦ exists_linear_chain_eq_pure (endKernel ϑ z) _ (D.endToAlgForm z (y z))
  erw [endPeriod, e, ← classIntegral_sum _ (.mulLeft <| c ·) 1 ?_ (by tauto)]
  simp [prod_range_succ, mul_nsmul, -Nat.card_eq_fintype_card]
  exact ⟨_, hW, classIntegral_mem_nsmul (T _ _ .refl) (by
    rintro _ ⟨u, k, rfl⟩ g
    cases map_block_eq_blockGL (gridModulus ϑ).reduction (gridDiagEquiv ..) u 1
    convert J (Bool.rec (Pi.mulSingle _ ⟨u, by tauto⟩) (Pi.mulSingle _ ⟨_, ⟨_, ‹_›⟩, by simp_all
      [Modulus.reductionK₀, nodeLevel, m_eq_two_mul_varrho_add_two, Units.ext_iff, ← submatrix_map],
      rfl⟩)) _ (B _ g) (B _ (endBlockPoint ϑ g)) <;> simp [e, ← b, chain_equivariant, hy _,
      endBlockPoint, ← map_mul]) fun g ↦ IsJointlyInvariant.sum_chain_mem_nsmul (endKernel ϑ _)
    (L := (c · • D.endPairing.flip _)) (fun a _ ↦ by simpa [*] using
    (J (Bool.rec a 1) (by simp [*]) · _)) (T _ · ·.le) (hy _) _ (by tauto) (hB _) fun β h ↦
    IsJointlyInvariant.sum_chain_mem_nsmul (endKernel ϑ _) (L := (c · • D.endPairing _))
    (fun a _ ↦ by simpa [e] using J (Bool.rec 1 a) (by simp [*]) β) (T _ · ·.le) (hy _) _ (by tauto)
    (hB _) fun β' h' ↦ (sum_const {a | _}).le (Set.finsetSum_mem_finsetSum _ _ _ fun x a ↦ by
      simpa [mul_left_comm ‖σ M‖] using (mul_le_of_le_one_left (by bound) (by_cases (by
        simp [·]) (hc x · |>.1 |> σ.isOfFinOrder |>.norm_eq_one.le))).trans (hA (h x a) (h' x a)))⟩
  intro x; have η z := (endChain (s x) z D.m (y z)).2
  refine ⟨?_, (_ ⊓ Subgroup.comap ((U.block (gridDiagEquiv ..)).comp (.inl ..)) _).isOpen_mono
    (fun a x g ↦ ?_) (.and (η _).1 (.preimage_of_continuous (f :=
    (G.blockEmb (s := 1) Sum.elim_one_one.symm ⟨⟨1, ·⟩, 1⟩ |>.2)) (η _).1))⟩
  rintro _ ⟨γ, rfl⟩ _
  simpa [endBlockPoint, ← map_mul, ← block_embFin] using! congr($(((η _).2 ..).trans
    (stdSpace_weightRep_apply ..)) ⬝ᵥ _ *ᵥ $(((η _).2 (U.block _ (γ, 1)) (endBlockPoint ..)).trans
    (stdSpace_weightRep_apply ..))).trans (D.endBranching.2.1.choose_spec.1 ..)
  simpa [endBlockPoint, ← map_mul] using congr(D.endPairing $(x.1 g) $(x.2 (endBlockPoint ..)))
```
