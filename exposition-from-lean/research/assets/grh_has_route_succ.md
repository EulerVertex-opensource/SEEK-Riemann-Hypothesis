---
type: lemma
title: "A route of cost $4j+2$ from stage $j$ to stage $j+1$"
status: draft
source:
  kind: note
depends_on: [grh_t_odd, grh_grid_space_subdiag, grh_exists_mod_kernel_flip_line, grh_exists_square_law_grid, grh_descent_past_grid_path_map, grh_seesaw_periods, grh_is_edge_family_grid, grh_integrable_moderate_mul_forms, grh_mod_datum_eq_sum, grh_mod_kernel_sum_left, grh_mod_kernel_reindex, grh_grid_diag_equiv_spec, grh_grid_space_diag, grh_mod_kernel_sum_right, grh_grid_path_map_congr, grh_card_grid_index, grh_gap_exists_square_move, grh_theta_kernel_is_moderate, grh_costs_squares_mul, grh_height_sum_le, grh_card_u1d52a, grh_twist_one_spec, grh_height_le_prod]
uses_definitions: [grh_has_route, grh_grid_space, grh_data_e, grh_grid_index, grh_grid_modulus, grh_grid_char, grh_flip_scalar, grh_grid_path, grh_leg_edges, grh_grid_diag_equiv, grh_data_e0, grh_is_admissible_family, grh_data_path, grh_is_tidy, grh_reindex, grh_diagonal_period_form, grh_data_u1d52a, grh_moderate_weight, grh_mod_kernel, grh_signed_space, grh_upsilon_u1, grh_pair_theta, grh_pair_theta_ker, grh_grid_form, grh_period_pairing, grh_grid_path_map, grh_level_index, grh_parameters_2, grh_data_2, grh_m_fold_twist, grh_grid_signs, grh_grid_period, grh_costs_squares, grh_grid_datum, grh_flip_poly, grh_edge_char, grh_grid_harmonic, grh_is_short_sum, grh_is_fit_family, grh_height_le]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasRoute_succ"
  module: "New.Exchange.CrudeRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeRows.lean"
  lines: "52-104"
  statement_hash: "20cc1aba2fb1"
  proof_hash: "1ecaca57ec9b"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with number of lifts $`m`$ and CM field $`E`$, and let $`j\in\mathbb N`$ satisfy $`j< m`$. Write $`\mathcal T=\mathrm{Twist}^{(m)}`$ for the set of $`m`$-fold [twists](../definitions/grh_m_fold_twist.md), $`\mathcal F_z(a,b)`$ for the [space of forms at the grid node](../definitions/grh_grid_form.md) $`(z,a,b)`$, and $`G_i^\infty=G_\infty(E,\epsilon^{0}_{\mathrm{true},i,i})`$, with $`\epsilon^{0}_{\mathrm{true},i,i}`$ the [signs](../definitions/grh_grid_signs.md) at $`(\mathrm{true},i,i)`$. Set $`\mathcal X=\mathcal T\times(\mathcal F_{\mathrm{false}}(0,m)\times\mathcal F_{\mathrm{true}}(0,m))`$. For a family $`\Lambda`$ of grid data, write $`\mathscr P_i(\Lambda;x,g)`$ for the [grid period](../definitions/grh_grid_period.md) evaluated on $`\Lambda`$, $`x\in\mathcal X`$, and $`g\in G_i^\infty`$, with the bound $`i\le m`$.

There exists a function $`d\colon\mathcal T\to\mathbb C^\times`$ that [costs](../definitions/grh_costs_squares.md) $`4j+2`$ squares, where the function is viewed as complex-valued in this predicate, with the following property. For every $`n\in\mathbb N`$ and every family $`\Lambda=(\Lambda_\vartheta)_{\vartheta\in\mathcal T}`$ with $`\Lambda_\vartheta\in(\mathbb C^{\mathcal S_\vartheta})^{*}`$ a [grid datum](../definitions/grh_grid_datum.md) [tidy](../definitions/grh_is_tidy.md) of order $`n`$ on the stage-$`j`$ [path edges](../definitions/grh_data_path.md) $`\mathsf E_j`$ for each $`\vartheta`$, there exists a family $`\Phi`$ of grid data tidy of order $`n+4j+2`$ on $`\mathsf E_{j+1}`$ for each $`\vartheta`$. For every function $`T\colon\mathcal X\to\mathbb C`$, if
```math
\forall g'\in G_{j+1}^\infty\;\exists\beta'\in\mathbb C\;\forall x\in\mathcal X,\qquad
\mathscr P_{j+1}(\Phi;x,g')=\beta' T(x),
```
then
```math
\forall g\in G_j^\infty\;\exists\beta\in\mathbb C\;\forall x\in\mathcal X,\qquad
\mathscr P_j(\Lambda;x,g)=\beta\,\frac{T(x)}{d(\vartheta_x)},
```
where $`\vartheta_x`$ is the twist component of $`x`$.

## Proof

Use $`0`$ and $`1`$ for the two grid labels. At offset zero, denote the following nodes, and also their Hermitian spaces, by
```math
 p=(0,j,j),\quad v=(0,j,j+1),\quad H=(0,j+1,j),\quad w=(0,j+1,j+1),
 \qquad q=(1,j,j),\quad U=(1,j,j+1),\quad W=(1,j+1,j+1).
```
The inequality $`j< m`$ gives $`j+1\le m`$. By [the description of the diagonal grid spaces](grh_grid_space_diag.md), $`q`$ and $`W`$ are the reindexed sums $`p\oplus L_j`$ and $`w\oplus L_{j+1}`$, where $`L_i`$ is the signed line of sign $`(-1)^i`$. Use the [diagonal reindexings](../definitions/grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_j`$ and $`\sigma^{\mathrm{diag}}_{j+1}`$ for these identifications. By [the description of the subdiagonal grid spaces](grh_grid_space_subdiag.md), $`U`$ is a sign-preserving reindexing of $`H`$. Let $`e\colon G(U)\to G(H)`$ be the inverse group reindexing. It is continuous, and $`\mathrm{ht}_H(e(y))=\mathrm{ht}_U(y)`$ since heights are invariant under reindexing.

For a twist $`\vartheta`$, write $`R_\vartheta`$ for the residue ring of its [grid modulus](../definitions/grh_grid_modulus.md) $`\mathfrak m_\vartheta`$, $`\mathsf f_{\mathfrak m_\vartheta}`$ for the rank-one [flip scalar](../definitions/grh_flip_scalar.md), and $`b_i=(1,\mathsf f_{\mathfrak m_\vartheta}^i)\in G(L_i)`$. Let $`a_0(I)=\mu^{\mathrm{false}}_{\vartheta,j,I}`$ and $`a_1(I)=\mu^{\mathrm{true}}_{\vartheta,j,I}`$ be the [grid characters](../definitions/grh_grid_char.md) for a finite index set $`I`$. When the argument is a node, use its basis index set. [The cardinality formula for grid index sets](grh_card_grid_index.md) and the oddness of $`t=5r`$ give odd ranks for $`p`$ and $`w`$, and give $`q`$ and $`W`$ one more coordinate than $`p`$ and $`w`$, respectively. Thus the ceiling exponent in $`a_0`$ gives $`a_0(q)=a_0(p)`$, and the floor exponent in $`a_1`$ gives $`a_1(W)=a_1(w)\upsilon_{U(1)}`$, with $`\upsilon_{U(1)}`$ the splitting character on norm-one ideles. These characters depend on the index set through its cardinality, so their values at $`U`$ and $`H`$ agree.

Apply [the descent past the grid path map](grh_descent_past_grid_path_map.md) with $`a=b=j`$, first in grid $`0`$ and then in grid $`1`$. For each grid $`z`$ it supplies a constant $`\kappa_z`$ and a unit-valued function $`c_z(\vartheta)`$ costing $`j`$ squares, chosen before the order and grid data. Apply [the square law in the grid](grh_exists_square_law_grid.md) to the square in grid $`0`$ with lower indices $`(j,j)`$. It supplies an index equivalence, a constant $`\kappa_*`$, and a unit-valued function $`c_*`$ costing one square. Its square law has scalar $`\kappa_*/c_*(\vartheta)`$.

Apply [the flip of a theta kernel across a line](grh_exists_mod_kernel_flip_line.md) to $`H`$, with sign $`(-1)^{j+1}`$, modulus $`\mathfrak m_\vartheta`$, characters $`a_0(H)`$ and $`a_1(H)`$, and finite line point $`\mathsf f_{\mathfrak m_\vartheta}^j`$. It gives an additive character $`\psi_\vartheta`$ of $`R_\vartheta`$ and a unit $`c(\vartheta)`$ with
```math
 |c(\vartheta)|^2\,|R_\vartheta|^{|I_H|}=1,
```
where $`I_H`$ is the basis index set of $`H`$. The sign on the line on the other side of the flip is $`(-1)^j`$. The polynomial changes by the [signed transposition of variables](../definitions/grh_flip_poly.md) $`\mathrm{sw}`$ (for the signs of the two sides), and the line point on the flipped side is $`b_{j+1}`$ because $`\mathsf f_{\mathfrak m_\vartheta}^j\mathsf f_{\mathfrak m_\vartheta}=\mathsf f_{\mathfrak m_\vartheta}^{j+1}`$. The norm identity gives $`|c(\vartheta)^{-1}|^2=|R_\vartheta|^{|I_H|}`$. Write $`N(\vartheta)=\prod_{w\in Q(\vartheta)}|k_w|`$, where $`k_w`$ is the residue field at $`w`$. Apply the [residue-ring cardinality formula](grh_card_u1d52a.md) at the [grid modulus exponent](../definitions/grh_data_b1.md) to $`\vartheta`$ and to the [trivial twist](grh_twist_one_spec.md). The factor from the chosen places is the same in both cases, and $`Q(1)=\varnothing`$, so $`|R_\vartheta|=|R_1|N(\vartheta)`$. Thus the normalized inverse squared norm is
```math
\left|\frac{c(\vartheta)^{-1}}{c(1)^{-1}}\right|^{-2}
=\left(\frac{|R_1|}{|R_\vartheta|}\right)^{|I_H|}
=N(\vartheta)^{-|I_H|}.
```
For any [fit family](../definitions/grh_is_fit_family.md) $`\mathfrak t`$ and index $`\iota=(\ell,\varphi)`$, condition 1 makes $`N(\mathfrak t(\iota))`$ coprime to $`\ell`$. Since $`\varphi`$ fixes rational numbers, the displayed power at $`\vartheta=\mathfrak t(\iota)`$ has $`\ell`$-adic norm $`1`$ after applying $`\varphi`$. It therefore has the same local norm as the constant family $`1`$, the empty product in the [finite-product height bound](grh_height_le_prod.md). Explicitly, the [height bound](../definitions/grh_height_le.md) holds with scaling factor $`1`$, archimedean exponent $`0`$, and exponent zero at each finite prime. Every conjugate of the scaling factor has norm $`1`$, and the sum of the exponents is $`0`$ for every cutoff. Hence $`c^{-1}`$ costs zero squares. [The multiplication rule for square costs](grh_costs_squares_mul.md) now gives cost at most $`4j+2`$ for
```math
 d(\vartheta)=c_0(\vartheta)c_1(\vartheta)c_*(\vartheta)c(\vartheta)^{-1},
```
since the sum of the individual costs is $`j+j+1+0=2j+1\le4j+2`$.

Fix $`n`$ and a tidy family $`\Lambda`$ as in the statement. In the first row-ladder application the edges in the other grid satisfy the untouched-edge hypothesis. In the second application every edge contributed by the first lies entirely in grid $`0`$, so the same hypothesis holds in grid $`1`$. Each application raises the order by $`2j`$. Write $`\Lambda_2`$ for the family obtained after both applications. It has order $`n+4j`$ on the union of the two paths to $`(j,j+1)`$, with the two extra edges $`p\to v`$ and $`q\to U`$. Denote the union without those two edges by $`\mathcal E`$.

Use [the square move for tidy grid data](grh_gap_exists_square_move.md) with $`(p,v,r,Q,U,R)=(p,v,w,q,U,W)`$ in its node arguments. Its three reindexings are the identification $`I_H\simeq I_U`$ and the two diagonal identifications with a line summand. The required relation at $`W`$ is part of admissibility. The simultaneous updates at $`p`$ and $`q`$ preserve admissibility because the value at $`q`$ is updated by the block extension of the new value at $`p`$. Neither update is at a terminal node $`(z,0,m)`$, since $`j< m`$. The nodes $`U,W,v,w`$ have both coordinates at most $`m`$ and avoid $`p,q`$. The edges of $`\mathcal E`$ have no source at $`p,q`$ and no target at $`p,q,w,W`$. Indeed, their vertical legs have first coordinate $`0`$ and second coordinate at least $`j+1`$, while their row edges lie at second coordinate $`j+1`$ and end at first coordinate at most $`j`$. The edges $`p\to v`$ and $`U\to W`$ are $`\mu`$-edges, and $`q\to U`$ and $`v\to w`$ are untwisted edges. All four use exponent $`j+1`$ in their [edge characters](../definitions/grh_edge_char.md) $`\chi_e`$. Hence the two opposite pairs have equal characters and the square-law character is the inverse product of the two incoming characters, as required. These checks apply also at $`j=0`$.

The square move supplies $`\Phi`$ of order $`n+4j+2`$ on $`\mathcal E\cup\{v\to w,U\to W\}`$, which is exactly $`\mathsf E_{j+1}`$. Use the same $`\Phi`$ for every subsequent target $`T`$. Fix such a $`T`$, assume its stage-$`j+1`$ proportionality, and fix an old translate $`g\in G_j^\infty`$. For $`x=(\vartheta,F_0,F_1)`$ and an edge tuple $`S`$, let $`Y`$ and $`F`$ be the images of $`[\mathrm{GL}_{I_{p_0}}(R_\vartheta):\bar K_{\vartheta,p_0}]\,F_0`$ and $`F_1`$ under the paths to $`v`$ and $`U`$, respectively, where $`p_0=(0,0,m)`$ and the factor is the [index of the node level](../definitions/grh_level_index.md). They depend only on $`S`$ along $`\mathcal E`$, by [the congruence property of the grid path map](grh_grid_path_map_congr.md). Below, an edge lift or descent uses the point mass at the matrix on that edge and the [grid harmonic](../definitions/grh_grid_harmonic.md) $`P^{\mathrm{grid}}`$ for the edge, except where a different polynomial is explicitly chosen.

For clarity, [the see-saw identity for periods](grh_seesaw_periods.md) has the following matching condition. For a lift edge $`S_0\to T_0`$ and a descent along $`T'_0\to S'_0`$, let $`y_i`$ and $`f_i`$ be forms on $`S_0`$ and $`S'_0`$ and let $`\nu_i`$ be a moderate weight from $`S_0`$ to $`T'_0`$. For each polynomial in a spanning set for the descent kernel, one must choose a lift polynomial, finite data, and weights $`\lambda_i`$ from $`S'_0`$ to $`T_0`$. At every real translate of $`T_0`$, the sums of the $`\lambda_i`$-weighted periods of $`f_i`$ against the lifts of $`y_i`$ must be proportional to the chosen target function. The scalar at each translate is common to all outer indices $`x`$. The other condition is the pointwise identity
```math
 M_{\nu_i}(a)\,K_{\rm desc}(j_{\nu_i}(a),b)
 =M_{\lambda_i}(b)\,K_{\rm lift}(a,j_{\lambda_i}(b))
```
for $`a\in G(S_0)`$ and $`b\in G(S'_0)`$, where $`M_\nu`$ is the weight function and $`j_\nu`$ the group map of a moderate weight $`\nu`$ (the subscripted $`j_\nu`$ is unrelated to the stage $`j`$). The conclusion is proportionality of the $`\nu_i`$-weighted periods of $`y_i`$ against the descents of $`f_i`$ at the specified real translate of $`T'_0`$. In each application here the outer index is $`x\in\mathcal X`$, the inner indices are edge tuples for its twist, and the requisite finite weighted evaluation formulas come from the [short-sum](../definitions/grh_is_short_sum.md) conditions of $`\Lambda_2`$ and $`\Phi`$, respectively. The edge-family hypotheses are [the edge-family property of the grid](grh_is_edge_family_grid.md), with flag true for the row lift and false for the vertical descent.

The first application uses the lift $`p\to H`$ and the descent $`q\leftarrow U`$. Its $`y_i`$ is the descent of $`Y`$ along $`p\leftarrow v`$, and its $`f_i`$ is $`F`$. Its weight $`\nu_i`$ is the diagonal weight from $`p`$ to $`q`$, with weight function $`1`$ and group map $`a\mapsto a\oplus b_j`$ in reindexed coordinates. Here and below the diagonal weights are those of the [diagonal period pairing](../definitions/grh_diagonal_period_form.md). Their height bounds follow from [the height bound for a direct sum](grh_height_sum_le.md) and the invariance of heights under reindexing, with the line point fixed.

For the spanning condition in this application, split polynomial variables for $`q\to U`$ into the columns for $`p`$ and the column for $`L_j`$, and relabel the rows by $`I_H`$. Products of polynomials $`A,B`$ in the two respective sets of variables span the entire polynomial space. This follows by factoring each monomial into the two sets of variables. For a fixed product, pull the matrix at $`q\to U`$ back to the same coordinates and write it as $`[J\mid u]`$, so $`J`$ has rows $`I_H`$ and columns $`I_p`$ and $`u`$ is a column. Choose the lift polynomial $`A`$ and finite datum $`\delta_J`$ for $`p\to H`$. For a scalar $`z`$ and a function $`\Psi`$ on row matrices over $`R_\vartheta`$, define a weight from $`U`$ to $`H`$ by the group map $`e`$ and the weight function
```math
 K_{z,\Psi}(b)=z\,\theta^{H,L_{j+1}}_{a_1(H),\upsilon_{U(1)}}
       [\Psi,\mathrm{sw}B](e(b),b_{j+1}),
```
where $`\theta^{S,T}_{a,b}`$ is the [theta kernel](../definitions/grh_mod_kernel.md) and the suppressed modulus is the grid modulus. This weight is continuous by continuity of the theta kernel and of $`e`$. [The moderate growth of the theta kernel](grh_theta_kernel_is_moderate.md), applied with the line argument fixed, bounds its absolute value by a constant times a power of $`\mathrm{ht}_H(e(b))`$. The height identity for $`e`$ verifies both moderate growth on $`U`$ and the group-map height bound with constant $`1`$.

Take $`\lambda_i=K_{c(\vartheta),\widehat{\delta_u}}`$, where $`\widehat{\delta_u}`$ is the finite Fourier transform of $`\delta_u`$ with respect to $`\psi_\vartheta`$. To verify the first pointwise matching condition, evaluate the $`q\to U`$ kernel at $`(a\oplus b_j,b)`$ with polynomial the renamed product $`AB`$ and datum $`\delta_{[J\mid u]}`$. By [the reindexing rule](grh_mod_kernel_reindex.md) and [the left sum rule](grh_mod_kernel_sum_left.md) for theta kernels this equals the product of the $`p\to H`$ kernel with data $`(A,\delta_J)`$ at $`(a,e(b))`$ and the $`L_j\to H`$ kernel with data $`(B,\delta_u)`$ at $`(b_j,e(b))`$. The line character in this splitting is $`1`$, since $`a_0(q)=a_0(p)`$. The rank-one flip identifies the second factor with $`K_{c(\vartheta),\widehat{\delta_u}}(b)`$. This is the specified identity with $`M_{\nu_i}=1`$ and $`j_{\lambda_i}=e`$.

To verify the other matching condition, fix any real translate $`r_H`$ of $`H`$. For each row $`k`$ indexed by $`I_H`$, the Fourier coefficient of $`\widehat{\delta_u}`$ at $`k`$ is $`\psi_\vartheta(\mathrm{tr}(ku))`$. By [the expansion of a modular datum as a sum](grh_mod_datum_eq_sum.md) and complex linearity of the theta kernel in its datum, the period with weight $`K_{z,\widehat{\delta_u}}`$ is $`z`$ times the sum of the periods with weights $`K_{1,\delta_k}`$ and coefficients $`\psi_\vartheta(\mathrm{tr}(ku))`$. Integration commutes with this finite sum and scalar multiplication by [the integrability of moderate weights against forms](grh_integrable_moderate_mul_forms.md) and the definition of the [period pairing](../definitions/grh_period_pairing.md), in which the second form is evaluated at $`e(b)(r_H,1)`$. Pulling $`c(\vartheta)`$ through the linear functional $`\Lambda_{2,\vartheta}`$ leaves the sum on the incoming side of the square-move identity. Its vertical matrix is the matrix at $`p\to v`$, its row-lift matrix is $`J`$, and its Fourier variable is the unused column $`u`$. In that identity take the auxiliary argument to be $`Y`$ and the linear functional on forms at $`H`$ given by pairing with $`F`$ at $`r_H`$ using $`K_{1,\delta_k}`$. For each $`k`$ these auxiliary data depend on the tuple only along $`\mathcal E`$. The square-move identity therefore gives $`c(\vartheta)\kappa_*/c_*(\vartheta)`$ times the following sum against $`\Phi_{\vartheta}`$.

In this sum, pull the matrix at $`U\to W`$ back to a column index set $`I_H`$ and the split row index set $`I_w\sqcup I_{L_{j+1}}`$. Write its two row blocks as $`J'`$ and $`k'`$. The form $`Y`$ is lifted along $`v\to w`$, then descended along $`w\to H`$ with datum $`\delta_{J'}`$. The result is paired with $`F`$ using $`K_{1,\delta_{k'}}`$ and translate $`r_H`$, in the order $`F`$ first and the descended form second. This is the outgoing side of the square identity: its two column blocks for the grid-$`0`$ square are the matrix on $`v\to w`$ and $`J'`$, and the line row $`k'`$ supplies the auxiliary argument previously indexed by $`k`$.

Apply the see-saw identity a second time to this sum, with lift $`U\to W`$ and descent $`H\leftarrow w`$. The two forms before lifting or descending are $`F`$ on $`U`$ and the lift of $`Y`$ on $`w`$. The descent-period weight is $`K_{1,\delta_{k'}}`$. For every descent polynomial $`C`$ on the variables of $`H\to w`$, choose the lift polynomial obtained by putting $`C`$ in the $`w`$ row block and $`\mathrm{sw}B`$ in the line row block, multiplying, and reindexing to $`U\to W`$. Take the finite datum for that lift to be the point mass at the matrix on $`U\to W`$. The weight on the lift-period side is the diagonal weight from $`w`$ to $`W`$.

In the second pointwise matching condition, the product on the descent side is the $`H\to w`$ kernel with $`(C,\delta_{J'})`$ at $`(e(b),a)`$ times the $`H\to L_{j+1}`$ kernel with $`(\mathrm{sw}B,\delta_{k'})`$ at $`(e(b),b_{j+1})`$, for $`b\in G(U)`$ and $`a\in G(w)`$. By [the right sum rule](grh_mod_kernel_sum_right.md) and the reindexing rule, this equals the $`U\to W`$ kernel with the chosen lift data at $`(b,a\oplus b_{j+1})`$ in diagonal coordinates. Here the target character is $`a_1(w)\upsilon_{U(1)}=a_1(W)`$, and the two row point masses multiply to the point mass of the full matrix. This verifies the identity for each $`C`$, which gives the entire polynomial span. For each real translate on $`W`$, the sum on the lift-period side is exactly $`\mathscr P_{j+1}(\Phi;x,g')`$. In fact the two row lifts complete the two paths to stage $`j+1`$, and the weight is its diagonal weight. Thus the assumed proportionality verifies the remaining hypothesis. The second see-saw gives the outgoing sum as $`\gamma T(x)`$ for a common scalar $`\gamma`$ at $`r_H`$.

Consequently the first application has the required lift-period proportionality at every $`r_H`$, with target function $`x\mapsto T(x)/(c_*(\vartheta_x)/c(\vartheta_x))`$. Its scalar there is $`\kappa_*\gamma`$. Applying the first see-saw at $`g`$ now gives the $`\Lambda_2`$-period of the two vertical descents, paired diagonally at stage $`j`$, as $`\beta_2 T(x)/(c_*(\vartheta_x)/c(\vartheta_x))`$ with $`\beta_2`$ common to all $`x`$.

Finally, apply the two row-ladder period identities to the original diagonal pairing. Use the pairing as a linear functional in the first form for the first identity and in the second form for the second. In each case the other form depends only on the edges left untouched by that row-ladder move. The starting level factor stays on the grid-$`0`$ form throughout. The two identities express the original period as the period just obtained, multiplied by $`\kappa_0\kappa_1/(c_0(\vartheta_x)c_1(\vartheta_x))`$. Thus
```math
 \mathscr P_j(\Lambda;x,g)
 =\kappa_0\kappa_1\beta_2\,\frac{T(x)}{d(\vartheta_x)}.
```
All the twist-dependent divisors are units. The scalar $`\kappa_0\kappa_1\beta_2`$ can depend on the chosen translate $`g`$ and is independent of $`x`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeRows.lean#L52-L104)

```lean
/-- For j < m there is a `Data.HasRoute` of cost 4j + 2 from path j to path j + 1: tidy data of
order n give tidy data of order n + 4j + 2, and if the new periods are multiples of T, the
old are multiples of T/d. -/
lemma Data.hasRoute_succ {j} (h : j < D.m) : D.HasRoute (j := j + 1) h.le h (4 * j + 2) := by
  obtain ⟨⟨t, o⟩, ⟨ι, ν, s⟩, H, κ₀, σ, c₃, g₃, Q⟩ := D.t_odd, gridSpace_subdiag j,
    exists_modKernel_flip_line (gridSpace ..) (-(-1) ^ j), exists_squareLaw_grid false h h
  rw [neg_neg, ← mul_neg_one (_ ^ j), ← pow_succ] at H
  generalize flipPoly (E := D.E) _ _ = τ at H
  choose κ₁ c₁ g₁ H₁ using (descent_past_gridPathMap h · .refl); let N := D.GridIndex false j.succ j
  choose ψ c hc H using fun ϑ ↦
    H (gridModulus ϑ) (gridChar ϑ false j N) (gridChar ϑ true j N) (Modulus.flipScalar _ ^ j)
  use c₁ false * c₁ true * c₃ * c⁻¹,
    (((g₁ _).mul (g₁ _) .refl).mul g₃ .refl).mul (.of_norm_sq_eq_mul_card_zpow _ 1
    (card N) (by simpa [field, eq_comm] using hc)) (by omega), fun n Λ hΛ ↦ ?_
  choose Φ₁ q₁ e₁ using (H₁ _ · _ _ _ (by simp [gridPath, legEdges]) (hΛ _))
  choose Φ₂ q₂ e₂ using (H₁ _ · _ _ _ (by simp [gridPath, legEdges]) (q₁ _))
  simp [↓Finset.insert_union] at q₂
  let u := D.gridDiagEquiv
  choose Φ₀ q₀ e₀ using (q₂ · |>.exists_square_move (_, _, _) ι.symm (u _) (u _) (ψ _) (Q _) (R :=
    (_, _, _)) (by simp [IsAdmissibleFamily, update, h.ne']; clear * -; bound)
    (by simp [gridPath, legEdges]; clear * - h; grind))
  use Φ₀, by simpa +arith [path, gridPath, Finset.range_add_one] using q₀, fun T X g ↦ ?_
  choose _ _ _ _ _ _ E using @IsTidy.isShortSum _ D; let e := (G.reindex (E := D.E) _ ν).symm
  have : Continuous e := G.continuous_reindex _ (by simp [← ν, comp_def])
  have t x := by simpa [e, ← s] using (gridSpace ..).height_reindex _ ν (e x)
  refine (seesaw_periods _ (c := fun x ↦ T x / (c₃ / c) x.1) (T := gridSpace ..) (E <|
    q₂ ·.1) (isEdgeFamily_grid (·.1) true rfl) (isEdgeFamily_grid _ false rfl) fun P _ ↦ mul_le.2 ?_
    (mem_rename_range_mul (.map id (.map ι.symm (u _ ∘ .inl))) (.map id (.map ι.symm (u _ ∘ .inr)))
    (by simp [reindex_equiv (u _)]) P)).imp' (κ₁ false * κ₁ true * ·) fun β b x ↦
    ((e₁ _ _ (fun S ↦ diagonalPeriodForm _ _ g _) ?_).trans congr(_ * $((e₂ _ _ (fun S ↦
    (diagonalPeriodForm _ h.le g).flip _) ?_).trans congr(_ * $(b x))))).trans (by simp [field])
  rintro _ ⟨A, rfl⟩ _ ⟨B, rfl⟩
  let K 𝔪 a z Ψ : ModerateWeight (gridSpace ..) (gridSpace ..) := ⟨⟨fun x ↦
    z * modKernel (gridSpace ..) (signedSpace _ fun _ ↦ (-1) ^ j.succ) a WeilData.upsilonU1 𝔪 Ψ
    (τ B) (e x) (1, 𝔪.flipScalar ^ j * 𝔪.flipScalar), by fun_prop [modKernel]⟩, ⟨e, ‹_›⟩, ⟨_, _, (by
    simp; grw [modKernel, pairTheta, ((pairThetaKer ..).isModerate ..).choose_spec.choose_spec, t ·,
      mul_assoc])⟩, 1, by simp [t, e]⟩
  have Z 𝔪 a z ψ x r G (F y : GridForm ..) : periodPairing G (K 𝔪 a z (matrixFourier ψ (Pi.single
    x 1))) r F y = z * ∑ k, ψ (k * x).trace * periodPairing G (K 𝔪 a 1 (Pi.single k 1)) r F y := by
    simp [periodPairing, ← integral_const_mul, ← integral_finsetSum,
      (integrable_moderate_mul_forms G ..).const_mul]
    simp [K, modKernel, pairTheta, modDatum_eq_sum _ _ (matrixFourier _ _), matrixFourier,
      Finset.sum_mul, Finset.mul_sum]; ac_rfl
  refine' subset_span ⟨A, _, _, fun r ↦ (seesaw_periods _ (E <| q₀ ·.1) (isEdgeFamily_grid _ true
    rfl) (isEdgeFamily_grid _ false rfl) fun _ _ ↦ subset_span ⟨_, _, _, X, fun _ _ _ _ ↦ _⟩).imp'
    (κ₀ * ·) fun β b o ↦ (congrArg _ (funext fun S ↦ Z ..)).trans ((map_smul _ (c o.1).1 _).trans
    (congr(_ * $((e₀ _ (fun S k ↦ (gridPathMap S _ j _ (levelIndex .. • o.2.1),
    periodPairing _ (K _ (gridChar o.1 true j N) 1 (Pi.single k 1)) r (gridPathMap S _ j
    _ o.2.2))) _).trans congr(_ * $(b o)))).trans (by simp [field]))), fun _ _ _ _ ↦ _⟩
  on_goal 4 => simp [K]; erw [← H, eq_comm, mul_comm, ← modKernel_sum_left,
    ← modKernel_reindex (u _) (D.gridDiagEquiv_spec h.le) _ ν, ← gridSpace_diag h.le, ← s]; congr 1
  on_goal 2 => simp [K]; erw [mul_comm, ← modKernel_sum_right, ← modKernel_reindex _ ν
    (u _) (D.gridDiagEquiv_spec h), ← gridSpace_diag h, ← s]; congr! -closePost 1
  any_goals exact (by simp +contextual [gridPathMap_congr · ·])
  all_goals clear * - o e u; simp [gridChar, card_gridIndex, mul_assoc, ← pow_succ, *, e,
    funext_iff, ← ext_iff, reindex_equiv ι.symm, reindex_equiv (u _), Prod.map_comp_map] <;> grind
```
