---
type: lemma
title: "Frame theorem for the Kisin module of a jump lattice"
status: draft
source:
  kind: note
depends_on: [grh_ainf_lattice_eq_span_basis, grh_frob_group_smul_smul, grh_equivariant_iff_basis_values, grh_is_unit_smul_of_dvd_mu, grh_frob_e_eq, grh_phi_pow_smul, grh_mem_value_field_of_fixed, grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd, grh_not_frob_e_dvd_frob_e_of_ne, grh_phi_inv_to_bd_r_mem_value_field, grh_exists_functional_extend, grh_sum_map_mem_of_value_field, grh_tau_dvd_of_theta_frob_end, grh_frob_e_dvd_iff, grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff, grh_frob_e_dvd_phi_pow_tau, grh_smul_mem_frac_span, grh_kisin_ainf_le_frac_span, grh_frob_kisin_ainf_zero, grh_frob_group_phi_smul, grh_frob_e_unit_pow_smul, grh_frob_e_zpow_mem_hodge_fil, grh_gap_exists_is_period_matrix, grh_gap_exists_frame, grh_gap_frob_end_mem_bicommutant, grh_gap_exists_mem_bicommutant_of_fixed, grh_gap_radius_lemma, grh_exists_jump_bound]
uses_definitions: [lib_ainf_cyclotomic_elements, lib_ainf, grh_value_field_points, grh_frac_span, grh_hodge_fil, grh_kisin_ainf, grh_kisin_module, grh_jump_bound, grh_crys_forms, lib_amax_bmax, grh_ainf_lattice, grh_frob_e_unit, grh_frob_group_phi, grh_ambient, grh_diag_tensor_mk, lib_bdr, grh_frob_gal, grh_jump_lattice_forms, grh_basis_values, grh_kummer_chart, grh_kummer_chart_coeffs, grh_jump_lattice, grh_chart_s, grh_chart_e, grh_jump, grh_bicommutant, grh_value_field, grh_in_class, grh_coord0, grh_over_gp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.frame_theorem"
  module: "Lib.PadicHodge.WachKisin.FrameTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/FrameTheorem.lean"
  lines: "52-162"
  statement_hash: "4d66f73596bd"
  proof_hash: "6ab97e9e75f8"
---

## Statement

Let $`p\in\mathbb N`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Fix a [Kummer chart](../definitions/grh_kummer_chart.md) $`k`$ for this group, a [coefficient datum](../definitions/grh_kummer_chart_coeffs.md) $`O`$ for $`k`$, and a [jump lattice](../definitions/grh_jump_lattice.md) $`L`$ over $`O`$. Write $`\Gamma'`$ for the subgroup of the chart, $`T`$ for the underlying lattice of $`L`$, and $`\rho`$ for its representation. Let $`S\subseteq A_{\inf}=W(\mathcal O^\flat)`$ be the [image subalgebra](../definitions/grh_chart_s.md) of the chart, $`e\in\mathbb N`$ its exponent, and $`E\in S`$ its [chart element](../definitions/grh_chart_e.md). Let $`h=w_{\max}(L)`$ be the [jump bound](../definitions/grh_jump_bound.md), the least natural number such that every Hodge–Tate jump of the restricted $`\mathbb Z_p`$-representation of $`\Gamma'`$ at the canonical map $`\mathbb Z_p\to C_p`$ lies in $`[-h,h]`$. Here a jump is an integer $`u`$ at which the [jump multiplicity](../definitions/grh_jump.md) $`\dim\mathrm{HT}_u`$ is nonzero. The least bound is zero when there are no jumps.

Let $`X=W(C^\flat)\otimes_{\mathbb Z_p}T`$ be the [ambient module](../definitions/grh_ambient.md), with $`A_{\inf}`$ acting on the first factor. Write $`\varphi`$ for the action of Witt Frobenius on the first factor and the identity on $`T`$, and put $`\tau=[\varepsilon^{1/p}]-1`$, the [Teichmüller difference](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md). Denote the structure maps $`A_{\inf}\to B^+`$ and $`B^+\to B_{\mathrm{dR}}`$ by $`\iota=\iota_{B^+/A_{\inf}}`$ (the structure map) and $`\beta`$, and write $`\gamma=\beta\circ\iota`$. Here $`B^+=A_{\max}[1/p]`$ and $`B=B^+[1/([\varepsilon]-1)]`$ is the crystalline period ring used in the definition of the forms. Let $`S_B`$ be the [bicommutant](../definitions/grh_bicommutant.md), the subalgebra of $`B^+`$ consisting of the elements whose multiplication endomorphisms commute with every $`S`$-linear endomorphism of $`B^+`$ that preserves the image of $`A_{\max}`$. For $`n\in\mathbb Z`$ let $`\mathrm{Fil}^nB_{\mathrm{dR}}=t^nB_{\mathrm{dR}}^+\subseteq B_{\mathrm{dR}}`$ be the [de Rham filtration](../definitions/grh_hodge_fil.md).

Let $`\mathcal F_L`$ be the set of [forms](../definitions/grh_jump_lattice_forms.md), the $`A_{\inf}`$-linear maps $`\mu\colon X\to B_{\mathrm{dR}}`$ such that $`\mu(1\otimes\rho(g)u)=j(g)\cdot\mu(1\otimes u)`$ for every $`u\in T`$ and $`g\in\Gamma'`$. Let the [crystalline forms](../definitions/grh_crys_forms.md) $`\mathcal F_L^{\mathrm{cris}}`$ consist of the $`\mu\in\mathcal F_L`$ for which $`u\mapsto\mu(1\otimes u)`$ is the composite of a $`\mathbb Z_p`$-linear map $`T\to B`$ with the structure map $`B\to B_{\mathrm{dR}}`$. For an $`A_{\inf}`$-submodule $`Q\subseteq X`$, let $`Q_{\mathcal K_0}`$ be its [submodule of points with values in the value field](../definitions/grh_value_field_points.md),

```math
Q_{\mathcal K_0}=\{x\in Q\mid \forall\mu\in\mathcal F_L,\ \mu(x)\in\mathcal K_0\},
```

where the [value field](../definitions/grh_value_field.md) $`\mathcal K_0`$ is generated by $`\beta(S_B)`$ and $`\gamma(S)`$ over the fixed field of $`j(\Gamma')`$ in $`\overline{\mathbb Q}_p`$, viewed inside $`B_{\mathrm{dR}}`$. Write $`A_{\inf}\otimes_{\mathbb Z_p}T`$ for the $`A_{\inf}`$-span [↗](../definitions/grh_ainf_lattice.md) of $`1\otimes T`$ in $`X`$ and $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ for its [saturation](../definitions/grh_frac_span.md) by the nonzero elements of $`A_{\inf}`$. Let the [Kisin submodule](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}`$ consist of the $`x\in X`$ such that $`\tau^n x\in A_{\inf}\otimes_{\mathbb Z_p}T`$ for some $`n\in\mathbb N`$ and $`\mu(\varphi^{m+1}x)\in \mathrm{Fil}^0B_{\mathrm{dR}}`$ for every $`m\in\mathbb N`$ and $`\mu\in\mathcal F_L`$. Set $`\mathfrak M=(\mathfrak M_{\inf})_{\mathcal K_0}`$, the [Kisin module](../definitions/grh_kisin_module.md), and $`\varphi^\ell(\mathfrak M_{\inf})=\{x\in X\mid\varphi^{-\ell}x\in \mathfrak M_{\inf}\}`$ for $`\ell\in\mathbb N`$.

1. For every $`S`$-linear map $`f\colon A_{\inf}\to S`$, every finite index set $`I`$, and families $`(v_i)_{i\in I}`$ in $`X`$ and $`(c_i)_{i\in I}`$ in $`A_{\inf}`$, if each $`v_i\in\bigl((A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}\bigr)_{\mathcal K_0}`$ and $`\sum_{i\in I}c_iv_i=0`$, then $`\sum_{i\in I}f(c_i)v_i=0`$.
2. For every $`\ell,A,\delta\in\mathbb N`$, if $`3e\le p^\ell`$ and $`eA\le p^\ell\delta`$, then every $`x\in\bigl(\varphi^\ell(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}`$ satisfies

   $`\displaystyle p^{4\delta}x\in\mathrm{span}_S\{y\in\bigl(\varphi^\ell(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}\mid \forall\mu\in\mathcal F_L,\ \forall g\in\Gamma',\ j(g)\cdot\mu(y)-\mu(y)\in \mathrm{Fil}^AB_{\mathrm{dR}}\},`$

   where $`p^{4\delta}`$ acts by natural-number scalar multiplication and $`A`$ is viewed as an integer in $`\mathrm{Fil}^AB_{\mathrm{dR}}`$.
3. $`\mathfrak M_{\inf}=\mathrm{span}_{A_{\inf}}\mathfrak M`$ inside $`X`$.
4. For every $`\mu\in\mathcal F_L^{\mathrm{cris}}`$ and every $`y\in \mathfrak M`$, there exists $`s\in S_B`$ such that $`\gamma(E)^h\mu(y)=\beta(s)`$.
5. For every $`d\in A_{\inf}`$, suppose that for every $`m\in\mathbb N`$ and $`r\in A_{\inf}`$, the divisibility $`\iota(d)\mid\iota(E^m r)`$ in $`B^+`$ implies $`d\mid r`$ in $`A_{\inf}`$. Then every $`x\in \mathfrak M_{\inf}`$ satisfying $`\gamma(E)^{2h}\mu(x)\in\beta(B^+)\gamma(d)`$ for every $`\mu\in\mathcal F_L^{\mathrm{cris}}`$ belongs to $`d\mathfrak M_{\inf}=\{dy\mid y\in \mathfrak M_{\inf}\}`$. The premise applies as stated also for $`d=0`$.
6. $`\tau^h\mathfrak M_{\inf}\subseteq A_{\inf}\otimes_{\mathbb Z_p}T`$.
7. $`\tau^h(A_{\inf}\otimes_{\mathbb Z_p}T)\subseteq \mathfrak M_{\inf}`$.
8. For every $`x\in \mathfrak M`$, one has $`\varphi^0(E)^h\cdot(\varphi x)\in \mathfrak M`$, where $`\varphi^0(E)`$ is the image of $`E`$ viewed as a [unit](../definitions/grh_frob_e_unit.md) of $`W(C^\flat)`$.

## Proof

The coefficient ring is finite and free over $`\mathbb Z_p`$, and $`T`$ is finite and free over that ring. Thus $`T`$ is finite free over $`\mathbb Z_p`$. Use a fixed chosen $`\mathbb Z_p`$-basis $`(u_i)_{i\in I}`$ and define the $`A_{\inf}`$-linear map $`s\colon A_{\inf}^I\to X`$ by $`s(c)=\sum_i c_i(1\otimes u_i)`$. Its image is $`A_{\inf}\otimes_{\mathbb Z_p}T`$ because the $`A_{\inf}`$-lattice [is spanned by tensors of the chosen basis](grh_ainf_lattice_eq_span_basis.md). The admissibility part of the condition that $`L`$ [lies in its class](../definitions/grh_in_class.md) gives crystalline admissibility on $`\Gamma'`$. Indeed, admissibility is preserved under refinement of filters, which passes from the supremum filter in the class condition to the image of the top filter on $`\Gamma'`$. Eventual fixedness for that image filter is fixedness by every element of $`\Gamma'`$. Restricting coefficient scalars to $`\mathbb Z_p`$ preserves the diagonal action on $`B\otimes_{\mathbb Z_p}T`$. Next, we check that $`\Gamma'`$ with $`j|_{\Gamma'}\colon\Gamma'\to G_p`$ is a [group](../definitions/grh_over_gp.md) over $`G_p`$, i.e., that $`j(\Gamma')`$ is open in $`G_p`$. By the filter condition in the definition of a [Kummer chart](../definitions/grh_kummer_chart.md), there is a neighborhood of $`1`$ in $`G_p`$ whose preimage under $`j`$ lies in $`\Gamma'`$, and shrinking it yields an open neighborhood $`V`$ of $`1`$ in $`G_p`$ with $`j^{-1}(V)\subseteq\Gamma'`$. Since $`j(\Gamma)`$ is open in $`G_p`$ and contains $`1`$, the intersection $`V'=V\cap j(\Gamma)`$ is an open neighborhood of $`1`$ in $`G_p`$. Every $`y\in V'`$ has the form $`y=j(g)`$ for some $`g\in\Gamma`$, so $`g\in j^{-1}(V)\subseteq\Gamma'`$ and hence $`y\in j(\Gamma')`$; thus $`V'\subseteq j(\Gamma')`$. Since $`j(\Gamma')`$ is a subgroup of the topological group $`G_p`$, for every $`y\in j(\Gamma')`$ the translate $`yV'`$ is an open neighborhood of $`y`$ contained in $`j(\Gamma')`$, so $`j(\Gamma')`$ is open in $`G_p`$. Applying [boundedness of Hodge–Tate jumps](grh_exists_jump_bound.md) to the restricted $`\mathbb Z_p`$-representation of $`\Gamma'`$ on the finitely generated $`\mathbb Z_p`$-module $`T`$ (for the canonical map $`\mathbb Z_p\to C_p`$) shows that some bound exists, so the least bound $`h`$ satisfies both jump inequalities for this restricted representation.

Apply the [existence of a period matrix for a chart](grh_gap_exists_is_period_matrix.md) with the chart property of $`k`$ for $`j|_{\Gamma'}`$, the restricted representation, the chosen basis, and the bounds $`h,h`$. It gives an invertible matrix $`P`$ over $`B`$, a matrix $`U`$ over $`B^+`$, and a unit $`v\in A_{\inf}^{\times}`$. If $`[\rho(g)]_u`$ is the matrix of $`\rho(g)`$ in the chosen basis, then $`[\rho(g)]_u(j(g)\cdot P)=P`$ for every $`g\in\Gamma'`$. [The remaining data](grh_gap_exists_is_period_matrix.md) give $`E\tau v=[\varepsilon]-1`$ in $`A_{\inf}`$, $`U=(E\tau)^hP`$ after mapping to $`B`$, and that $`U`$ is a period matrix with exponent $`h+h`$ and unit $`v^h`$. Applying the [frame construction for period matrices](grh_gap_exists_frame.md) gives matrices $`Q,Q'`$ over $`A_{\inf}`$, $`Z,Z'`$ over $`B^+`$, and $`H`$ over $`S`$ with

```math
QQ'=\tau^{2h}1,\qquad UZ=\iota(E)^{2h}\iota(Q),\qquad Z'Z=\iota(E)^{2h}1,\qquad \varphi(Q)=v^h QH.
```

All maps on matrices and columns here and below act entrywise. The entries of $`Z`$ lie in $`S_B`$. The same frame result says that for every $`\sigma\in G_p`$ fixing the chart's Witt coefficient ring and $`\theta(z)`$, there is a matrix $`G`$ over $`A_{\inf}`$ with $`\sigma\cdot Z=Z\iota(G)`$.

For $`m\ge0`$, let $`Q_m,Z_m,Z'_m`$ be the entrywise $`m`$-fold Frobenius transforms in their respective rings. Write $`E_m=\varphi^m(E)`$, $`\tau_m=\varphi^m(\tau)`$, and let $`P_m`$ be the image in $`B_{\mathrm{dR}}`$ of the $`m`$-fold Frobenius transform of $`P`$ in $`B`$. In particular, $`E_0=E`$. Since $`\tau`$ is not divisible by $`p`$ and Witt vectors indivisible by $`p`$ become units, $`\tau`$ is a unit of $`W(C^\flat)`$. Its Frobenius transforms are units there as well. Define an $`A_{\inf}`$-linear map $`\nu_m\colon A_{\inf}^I\to X`$ by $`\nu_m(c)=\tau_m^{-h}s(Q_m c)`$. [Semilinearity of the Frobenius–Galois action](grh_frob_group_smul_smul.md), with Frobenius fixing $`1\otimes u_i`$, gives $`\nu_m(\varphi^m c)=\varphi^m\nu_0(c)`$. The identity for $`QQ'`$ gives

```math
\nu_0(Q'c)=\tau^h s(c)\qquad(c\in A_{\inf}^I).
```

For an $`A_{\inf}`$-linear functional $`\mu\colon X\to B_{\mathrm{dR}}`$, let $`\mathrm{ev}_{1\otimes u}(\mu)`$ be the row of [basis values](../definitions/grh_basis_values.md), with entries $`\mu(1\otimes u_i)`$. Frobenius and the Galois action commute on $`B`$ by the product action of the [Frobenius–Galois monoid](../definitions/grh_frob_gal.md) $`\varphi^{\mathbb N}\times G_p`$. Frobenius fixes the image of $`\mathbb Z_p`$ in $`A_{\inf}`$ and hence in $`B`$ by compatibility of the period-ring maps with Frobenius. Thus the relation for $`[\rho(g)]_u`$ and $`P`$ gives $`[\rho(g)]_u(j(g)\cdot P_m)=P_m`$ using the Galois equivariance of $`B\to B_{\mathrm{dR}}`$. By [equivariance on a jump lattice from its basis values](grh_equivariant_iff_basis_values.md), $`\mu`$ belongs to $`\mathcal F_L`$ exactly when $`\mathrm{ev}_{1\otimes u}(\mu)P_m`$ is fixed entrywise by every $`j(g)`$ with $`g\in\Gamma'`$. Indeed, for a given $`g`$, equivariance on the basis reads $`\mathrm{ev}_{1\otimes u}(\mu)[\rho(g)]_u=j(g)\cdot \mathrm{ev}_{1\otimes u}(\mu)`$. Right multiplication by $`j(g)\cdot P_m`$ turns it into the fixed-row identity. This multiplication is reversible because $`P_m`$ is invertible. Since [fixed de Rham periods lie in the zeroth filtration step and value field](grh_mem_value_field_of_fixed.md), the entries of this fixed row belong to both $`\mathrm{Fil}^0B_{\mathrm{dR}}`$ and $`\mathcal K_0`$.

For every $`m\ge0`$, every such functional $`\mu`$, and every $`c\in A_{\inf}^I`$, we have

```math
\gamma(E_m)^h\mu(\nu_m(c))=\mathrm{ev}_{1\otimes u}(\mu)P_m\,\beta(Z_m\iota(c)).
```

To obtain the formula, apply Frobenius in $`B^+`$ to the identity for $`UZ`$ and map to $`B_{\mathrm{dR}}`$. Use $`U=(E\tau)^hP`$ in $`B`$ to express the image of the Frobenius transform of $`U`$ as $`\gamma(E_m\tau_m)^hP_m`$. Compatibility with Frobenius on $`A_{\inf}`$ follows from the compatibility of iterated Frobenius on $`B^+`$ with the structure map and the [compatibility of iterated chart Frobenius with the ambient action](grh_frob_e_eq.md) on $`E`$. Multiply the resulting matrix identity on the left by $`\mathrm{ev}_{1\otimes u}(\mu)`$ and on the right by $`\gamma(c)`$. Since $`\tau_m^h\nu_m(c)=s(Q_mc)`$ and $`\mu`$ is $`A_{\inf}`$-linear, this gives

```math
\gamma(E_m\tau_m)^h \mathrm{ev}_{1\otimes u}(\mu)P_m\,\beta(Z_m\iota(c))
=\gamma(E_m)^{2h}\gamma(\tau_m)^h\mu(\nu_m(c)).
```

As $`E\tau`$ divides $`[\varepsilon]-1`$, [Frobenius translates of divisors](grh_is_unit_smul_of_dvd_mu.md) of $`[\varepsilon]-1`$ are units after localization, which makes the image of $`E_m\tau_m`$ a unit in $`B`$, hence also in $`B_{\mathrm{dR}}`$. Cancelling its $`h`$-th power proves the formula.

We will use the following consequence for any $`B^+`$-submodule $`W\subseteq B_{\mathrm{dR}}`$. If $`\mu(\nu_m(c))\in W`$ for every $`\mu\in\mathcal F_L^{\mathrm{cris}}`$, then $`\gamma(E_m^{2h}c_i)\in W`$ for every $`i`$. For each row index $`r`$, prescribe the $`r`$-th row of $`\varphi^m(P^{-1})`$ over $`B`$ as the basis values of a $`\mathbb Z_p`$-linear map $`T\to B`$. Compose with $`B\to B_{\mathrm{dR}}`$, then extend to an $`A_{\inf}`$-linear functional $`\lambda_r`$ by [extension of a lattice functional to the Witt-vector tensor product](grh_exists_functional_extend.md). The row $`\mathrm{ev}_{1\otimes u}(\lambda_r)P_m`$ is the $`r`$-th coordinate row. Its entries are zero or one and are therefore fixed by $`j(\Gamma')`$. The equivariance criterion makes $`\lambda_r`$ a member of $`\mathcal F_L`$, and the prescribed values in $`B`$ make it crystalline. Evaluating the functional-value formula at $`\lambda_r`$ shows that the $`r`$-th entry of $`\beta(Z_m\iota(c))`$ belongs to $`W`$, since $`\gamma(E_m)^h`$ acts through $`B^+`$. Multiply this column by $`\beta(Z'_m)`$. Each resulting entry is a $`B^+`$-linear combination of entries in $`W`$, and $`Z'_m Z_m=\iota(E_m)^{2h}1`$ identifies the $`i`$-th entry as $`\gamma(E_m^{2h}c_i)`$.

For assertion 1, put $`x'=\sum_i f(c_i)v_i`$. The saturation $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ is an $`A_{\inf}`$-submodule, so $`x'\in (A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$. Choose a nonzero $`r\in A_{\inf}`$ with $`rx'\in A_{\inf}\otimes_{\mathbb Z_p}T`$. Since $`s`$ has image $`A_{\inf}\otimes_{\mathbb Z_p}T`$, the formula for $`\nu_0(Q'c)`$ supplies a column $`a\in A_{\inf}^I`$ with $`\nu_0(a)=\tau^h rx'`$, where this column is indexed by the chosen basis. For each $`\mu\in\mathcal F_L^{\mathrm{cris}}`$, applying $`\mu`$ to the original relation gives $`\sum_i\gamma(c_i)\mu(v_i)=0`$. Each $`\mu(v_i)`$ lies in $`\mathcal K_0`$. The specialization of [value-field weighted sums preserve submodule membership](grh_sum_map_mem_of_value_field.md) at index zero and the zero submodule gives $`\sum_i\gamma(f(c_i))\mu(v_i)=0`$. Consequently $`\mu(x')=0`$ and $`\mu(\nu_0(a))=0`$. The coordinate implication with $`W=0`$ and $`m=0`$ gives $`\gamma(E^{2h}a_i)=0`$ for every basis index $`i`$. The map $`\gamma`$ is injective by the faithful scalar actions on the period rings, and $`E\ne0`$ since the Frobenius iterates of the chart element are nonzero. Since $`A_{\inf}`$ is a domain, $`a=0`$. Now $`\tau^h rx'=0`$, and torsion-freeness of $`X`$ over $`A_{\inf}`$ gives $`x'=0`$ because $`\tau`$ and $`r`$ are nonzero.

Let $`\mathbf e_i`$ be the standard columns for the basis index set and set $`n_i=\nu_0(\mathbf e_i)`$. Each $`n_i`$ belongs to $`\mathfrak M_{\inf}`$. First, $`\tau^h n_i=s(Q\mathbf e_i)\in A_{\inf}\otimes_{\mathbb Z_p}T`$. Next, for $`m\ge1`$, the functional-value formula gives $`\gamma(E_m)^h\mu(\varphi^m n_i)\in \mathrm{Fil}^0B_{\mathrm{dR}}`$ for each $`\mu\in\mathcal F_L`$. The row $`\mathrm{ev}_{1\otimes u}(\mu)P_m`$ lies in $`\mathrm{Fil}^0B_{\mathrm{dR}}`$ entrywise, and the entries of $`\beta(Z_m)`$ also lie in $`\mathrm{Fil}^0B_{\mathrm{dR}}`$ because $`B^+`$ maps through $`B_{\mathrm{dR}}^+`$. By [nondivisibility of distinct Frobenius iterates of the chart element](grh_not_frob_e_dvd_frob_e_of_ne.md), $`E_0`$ does not divide $`E_m`$. The filtration equivalence of [preservation of the Hodge filtration under powers of an inverse Frobenius image](grh_mul_mem_hodge_fil_iff_of_not_frob_e_dvd.md) at index zero therefore removes the factor $`\gamma(E_m)^h`$. This proves the defining filtration condition of $`\mathfrak M_{\inf}`$. For every $`m\ge0`$, the entries of $`Z_m`$ lie in $`S_B`$ by iterating the [stability](grh_gap_frob_end_mem_bicommutant.md) of $`S_B`$ under Frobenius. Thus the same formula gives $`\gamma(E_m)^h\mu(\varphi^m n_i)\in\mathcal K_0`$. Since $`E_m\in S`$ and $`E_m\ne0`$, its image is a nonzero element of the field $`\mathcal K_0`$. Dividing there proves that $`\varphi^m n_i\in\bigl(\varphi^m(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}`$.

We now show $`\mathfrak M_{\inf}=\mathrm{im}\nu_0`$. The image is generated over $`A_{\inf}`$ by the $`n_i`$ and hence is contained in $`\mathfrak M_{\inf}`$. Conversely, take $`x\in \mathfrak M_{\inf}`$ and choose $`q\ge0`$ with $`\tau^q x\in A_{\inf}\otimes_{\mathbb Z_p}T`$. The identity for $`\nu_0(Q'c)`$ gives a column $`c`$ with $`\nu_0(c)=\tau^{h+q}x`$. We show by induction on $`n`$ that any equality $`\nu_0(c)=\tau^n x`$ with $`x\in \mathfrak M_{\inf}`$ implies $`x\in\mathrm{im}\nu_0`$. The case $`n=0`$ follows from the equality. Suppose $`n\ge1`$. For every $`m\ge1`$ and $`\mu\in\mathcal F_L`$, semilinearity gives

```math
\mu(\nu_m(\varphi^m c))=\gamma(\tau_m)^n\mu(\varphi^m x)\in \mathrm{Fil}^1B_{\mathrm{dR}}.
```

In fact, $`\mu(\varphi^m x)\in \mathrm{Fil}^0B_{\mathrm{dR}}`$ by membership in $`\mathfrak M_{\inf}`$. The [divisibility of Frobenius iterates](grh_frob_e_dvd_phi_pow_tau.md) of $`\tau`$ by chart Frobenius iterates at indices $`0,m`$ gives $`E\mid\tau_m`$. Since $`n\ge1`$, $`\gamma(\tau_m)^n`$ is a product of $`\gamma(E)`$ with an element of $`\gamma(A_{\inf})\subseteq \mathrm{Fil}^0B_{\mathrm{dR}}`$. By [integer powers of the inverse Frobenius image of the chart element lie in the de Rham filtration](grh_frob_e_zpow_mem_hodge_fil.md) at index zero, $`\gamma(E)\in \mathrm{Fil}^1B_{\mathrm{dR}}`$, and multiplicativity of the de Rham filtration gives the claimed membership. Apply the coordinate implication with $`W=\mathrm{Fil}^1B_{\mathrm{dR}}`$, which is a $`B^+`$-submodule by restriction of scalars from $`B_{\mathrm{dR}}^+`$. We obtain $`\gamma(E_m^{2h}\varphi^m(c_i))\in \mathrm{Fil}^1B_{\mathrm{dR}}`$ for each $`i`$. Apply the [divisibility criterion for the first de Rham filtration step](grh_phi_inv_to_bd_r_mem_hodge_fil_one_iff.md) and [divisibility by the Frobenius iterate of a chart element](grh_frob_e_dvd_iff.md), both at index zero, to obtain $`\theta(E_m^{2h}\varphi^m(c_i))=0`$. The same divisibility criterion gives $`\theta(E_m)\ne0`$ because $`E_0`$ does not divide $`E_m`$. Since $`\mathcal O_C`$ is a domain, $`\theta(\varphi^m(c_i))=0`$ for every $`m\ge1`$. Now [divisibility](grh_tau_dvd_of_theta_frob_end.md) by $`\tau`$ from vanishing under Fontaine’s map at all positive Frobenius iterates shows that $`\tau`$ divides each $`c_i`$. Write $`c=\tau c'`$ with $`c'\in A_{\inf}^I`$. By linearity of $`\nu_0`$ and the invertibility of the action of $`\tau`$ on $`X`$, cancelling $`\tau`$ gives $`\nu_0(c')=\tau^{n-1}x`$. The induction hypothesis concludes the proof of the image description.

The Frobenius actions on $`A_{\inf}`$ and $`X`$ are bijective. Thus $`\varphi^m(\mathfrak M_{\inf})=\mathrm{im}\nu_m`$ by the semilinear identity. We claim that $`\bigl(\varphi^m(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}=\nu_m(S^I)`$. Since $`\nu_m(\mathbf e_i)=\varphi^m n_i\in\bigl(\varphi^m(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}`$, the $`S`$-module property gives the inclusion from right to left. For the reverse inclusion, write $`x\in\bigl(\varphi^m(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}`$ as $`x=\sum_i c_i\varphi^m n_i`$ with $`c_i\in A_{\inf}`$. We have $`\mathfrak M_{\inf}\subseteq (A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ since [the Kisin module lies in the saturation of the lattice span](grh_kisin_ainf_le_frac_span.md), and [Frobenius–Galois stability of the saturated lattice span](grh_smul_mem_frac_span.md) shows that $`(A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$ is stable under $`\varphi^m`$. Hence $`\varphi^m(\mathfrak M_{\inf})\subseteq (A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}`$, and all the vectors in this relation belong to $`\bigl((A_{\inf}\otimes_{\mathbb Z_p}T)^{\mathrm{sat}}\bigr)_{\mathcal K_0}`$. Apply assertion 1 with the finite family consisting of $`x`$ with coefficient $`-1`$ and the $`\varphi^m n_i`$ with coefficients $`c_i`$. Take $`f=\lambda_0`$, the [distinguished coordinate](../definitions/grh_coord0.md), an $`S`$-linear map $`A_{\inf}\to S`$ with $`f(1)=1`$. Since $`f(-1)=-1`$, this gives $`x=\sum_i f(c_i)\varphi^m n_i`$, proving the claim. At $`m=0`$ the claim gives $`n_i\in \mathfrak M\subseteq \mathfrak M_{\inf}`$, so $`\mathfrak M_{\inf}=\mathrm{im}\nu_0`$ is the $`A_{\inf}`$-span of $`\mathfrak M`$, as in assertion 3. Also $`\tau^h\nu_0(c)=s(Qc)`$ gives assertion 6, and $`\nu_0(Q'c)=\tau^h s(c)`$ gives assertion 7.

For assertion 4, let $`\mu\in\mathcal F_L^{\mathrm{cris}}`$ and write $`y=\nu_0(c)`$ with $`c\in S^I`$. Let $`b_B`$ be the row of basis values of a map $`T\to B`$ witnessing that $`\mu`$ is crystalline. The image of $`b_BP`$ in $`B_{\mathrm{dR}}`$ is the fixed row $`\mathrm{ev}_{1\otimes u}(\mu)P_0`$. Since $`B\to B_{\mathrm{dR}}`$ is injective and Galois equivariant, every entry of $`b_BP`$ is fixed by $`j(\Gamma')`$ in $`B`$. Using the chart property for $`j|_{\Gamma'}`$, apply the [lifting of fixed elements](grh_gap_exists_mem_bicommutant_of_fixed.md) of $`B`$ to the bicommutant entrywise to choose a row $`a`$ with entries in $`S_B`$ mapping to $`b_BP`$. The functional-value formula gives $`\gamma(E)^h\mu(y)=\beta(aZ\iota(c))`$. Both $`a`$ and $`Z`$ have entries in $`S_B`$. Moreover, every endomorphism in the definition of the [bicommutant](../definitions/grh_bicommutant.md) $`S_B`$ is $`S`$-linear and therefore commutes with multiplication by $`\iota(s)`$ for every $`s\in S`$, giving $`\iota(S)\subseteq S_B`$. Since $`c\in S^I`$, every entry of $`\iota(c)`$ lies in $`S_B`$. Because $`S_B`$ is a subalgebra of $`B^+`$, closure under finite sums and products gives $`aZ\iota(c)\in S_B`$, as required.

For assertion 5, fix $`d`$ satisfying the stated implication and take $`x=\nu_0(c)\in \mathfrak M_{\inf}`$ with the required functional divisibility. Put $`W=\beta(B^+)\gamma(d)`$. By $`A_{\inf}`$-linearity, $`\mu(\nu_0(E^{2h}c))=\gamma(E)^{2h}\mu(x)\in W`$ for every crystalline form $`\mu`$. Apply the coordinate implication to the column $`E^{2h}c`$ at $`m=0`$. This gives $`\gamma(E^{4h}c_i)\in W`$ for every $`i`$. For each $`i`$ there is consequently some $`w_i\in B^+`$ such that $`\gamma(E^{4h}c_i)=\beta(w_i)\gamma(d)`$. By injectivity of $`\beta`$ and $`\gamma=\beta\circ\iota`$, we have $`\iota(E^{4h}c_i)=w_i\iota(d)`$ in $`B^+`$. The implication for $`d`$ applied with $`m=4h`$ and $`r=c_i`$ gives $`d\mid c_i`$. The divisibility witnesses give a column $`c'`$ with $`c=dc'`$. Therefore $`x=d\nu_0(c')\in d\mathfrak M_{\inf}`$. This argument also applies under the stated premise for $`d=0`$.

For assertion 8, write $`x=\nu_0(c)`$ with $`c\in S^I`$. By the [scalar action of powers of the Frobenius unit](grh_frob_e_unit_pow_smul.md), $`\varphi^0(E)^h`$ acts on $`X`$ by multiplication by $`E^h`$. The identities $`\varphi(Q)=v^hQH`$ and $`\varphi(\tau)=[\varepsilon]-1=E\tau v`$ give, by semilinearity,

```math
\varphi^0(E)^h\cdot\bigl(\varphi(\nu_0(c))\bigr)
=E^h(E\tau v)^{-h}s(v^h QH\varphi(c))
=\tau^{-h}s(QH\varphi(c))
=\nu_0(H\varphi(c)).
```

These inverses are taken in $`W(C^\flat)`$, where $`E`$, $`\tau`$, and $`v`$ are units. Frobenius preserves $`S`$ and $`H`$ has entries in $`S`$, so $`H\varphi(c)\in S^I`$ and the resulting vector belongs to $`\mathfrak M`$.

Finally, fix $`\ell,A,\delta`$ satisfying the two inequalities in assertion 2. Choose $`g_1\in\Gamma'`$ by the last condition in the definition of a Kummer chart, applied with exponent $`1`$. Its image $`\sigma=j(g_1)`$ fixes the chart's Witt coefficient ring and $`\theta(z)`$ and satisfies $`\sigma\cdot z=[\varepsilon]z`$. The frame relation for $`Z`$ at $`\sigma`$ provides the matrix $`G`$ required by the [radius lemma for charts](grh_gap_radius_lemma.md). Apply the lemma using $`Z'Z=\iota(E)^{2h}1`$, the bound $`3e\le p^\ell`$, and the parameter $`b=h`$. It yields $`V\in\mathrm{GL}_I(A_{\max})`$ and a matrix $`D`$ over $`B^+`$ fixed by every element fixing the Witt coefficient ring. In particular, $`D`$ is fixed by $`j(\Gamma')`$. Writing $`V_+`$ for the image of $`V`$ over $`B^+`$, the lemma gives

```math
Z_\ell=\iota(E_\ell)^h D V_+.
```

For every $`c\in S^I`$, the bound $`eA\le p^\ell\delta`$ and the same lemma place $`p^{4\delta}c`$ in the $`S`$-span of those $`y\in S^I`$ for which there are columns $`r\in\mathbb N^I`$ and $`w\in(B^+)^I`$ with

```math
V_+\iota(y)=\overline r+\iota(E)^A w.
```

Here $`\overline r`$ is the entrywise natural-number cast into $`B^+`$, and the entries of $`w`$ are the divisibility witnesses supplied by the radius lemma.

For such a $`y`$ and $`\mu\in\mathcal F_L`$, substitute both matrix identities into the functional-value formula at $`m=\ell`$. Cancel the nonzero scalar $`\gamma(E_\ell)^h`$ to obtain

```math
\mu(\nu_\ell(y))=\mathrm{ev}_{1\otimes u}(\mu)P_\ell\,\beta(D\overline r)+\gamma(E)^A \mathrm{ev}_{1\otimes u}(\mu)P_\ell\,\beta(Dw).
```

For $`g\in\Gamma'`$, the Galois action of $`j(g)`$ on $`B^+`$ fixes the natural-number casts in $`\overline r`$ because it acts by unital ring automorphisms. It also fixes $`D`$, so it fixes $`D\overline r`$ entrywise. The specialization of the scalar action commuting with the algebra map to $`B^+\to B_{\mathrm{dR}}`$ gives $`\beta(j(g)\cdot b)=j(g)\cdot\beta(b)`$ for every $`b\in B^+`$. Applying this entrywise and using the fixedness of $`\mathrm{ev}_{1\otimes u}(\mu)P_\ell`$ shows that the first summand is fixed. The second summand lies in $`\mathrm{Fil}^AB_{\mathrm{dR}}`$ because $`\gamma(E)^A\in \mathrm{Fil}^AB_{\mathrm{dR}}`$ by [integer powers of the inverse Frobenius image of the chart element lie in the de Rham filtration](grh_frob_e_zpow_mem_hodge_fil.md) at index zero, while the entries of $`\mathrm{ev}_{1\otimes u}(\mu)P_\ell`$ and $`\beta(Dw)`$ lie in $`\mathrm{Fil}^0B_{\mathrm{dR}}`$. The membership follows by multiplicativity of the de Rham filtration and closure under finite sums. By Galois stability of the de Rham filtration, the translate of the second summand also lies in $`\mathrm{Fil}^AB_{\mathrm{dR}}`$. Subtraction therefore gives $`j(g)\cdot\mu(\nu_\ell(y))-\mu(\nu_\ell(y))\in \mathrm{Fil}^AB_{\mathrm{dR}}`$ for every $`\mu\in\mathcal F_L`$ and $`g\in\Gamma'`$.

Given $`x\in\bigl(\varphi^\ell(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}`$, write $`x=\nu_\ell(c)`$ with $`c\in S^I`$. Apply the $`S`$-linear map $`\nu_\ell`$ to the radius lemma's span containment for $`p^{4\delta}c`$. The image of each generating column $`y`$ belongs to $`\bigl(\varphi^\ell(\mathfrak M_{\inf})\bigr)_{\mathcal K_0}`$ and satisfies the filtration condition just proved. The image of $`p^{4\delta}c`$ is $`p^{4\delta}x`$, which proves assertion 2.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/FrameTheorem.lean#L52-L162)

```lean
/-- Frame theorem, h the least bound of |jumps|: M = A_inf N, τ^h M ⊂ A_inf⊗L, τ^h(A_inf⊗L) ⊂ M,
E^h φN ⊂ N. Also: S-linear maps A_inf → S keep relations, crystalline forms test
divisibility in M, and for 3e ≤ p^l, eA ≤ p^l δ the vectors invariant modulo t^A span the
`valueFieldPoints` of φ^l(M) up to p^{4δ}.

Known result: Kisin lattice (Breuil–Kisin module) of a crystalline lattice. -/
lemma frame_theorem : ((∀ (f : _ →ₗ[k.S] k.S) {ι : Type} [Fintype ι] (v : ι → _) (c : ι → Ainf),
  (∀ i, v i ∈ L.valueFieldPoints fracSpan) → ∑ i, c i • v i = 0 → ∑ i, f (c i) • v i = 0) ∧ (∀ l A
  δ, 3 * k.e ≤ p ^ l → k.e * A ≤ p ^ l * δ → ∀ x ∈ L.valueFieldPoints (frobKisinAinf l), p ^ (4 * δ)
  • x ∈ span k.S {y ∈ L.valueFieldPoints (frobKisinAinf l) | ∀ μ ∈ forms, ∀ g : Γ', toGp g.1 • μ y -
  μ y ∈ hodgeFil A}) ∧ L.kisinAinf = span _ L.kisinModule ∧ (∀ μ ∈ crysForms, ∀ y ∈ L.kisinModule,
  ∃ s ∈ k.bicommutant, k.E.1 ^ L.jumpBound • μ y = algebraMap _ _ s) ∧ ∀ d, (∀ {m r}, ainfToBPlus
  d ∣ ainfToBPlus (k.E.1 ^ m * r) → d ∣ r) → ∀ x ∈ kisinAinf, (∀ μ ∈ L.crysForms, k.E.1 ^
  (2 * L.jumpBound) • μ x ∈ BPlus ∙ algebraMap _ _ d) → x ∈ d • kisinAinf) ∧ (∀ x ∈ kisinAinf, tau ^
  L.jumpBound • x ∈ L.ainfLattice) ∧ (∀ x ∈ ainfLattice, tau ^ L.jumpBound • x ∈ L.kisinAinf) ∧
  ∀ x ∈ L.kisinModule, k.frobEUnit 0 ^ L.jumpBound • FrobGroup.φ • x ∈ kisinModule := by
  set a := L.jumpBound
  let e := finBasis ℤ_[p] L.Carrier
  obtain ⟨M, U, v, hM, hv, hU, eU⟩ := isChartOf.exists_isPeriodMatrix a a (ρ := .comp (overZp _) _)
    (L.inClass.1.mono le_sup_right :) e (Nat.sInf_mem exists_jump_bound)
  obtain ⟨Q, Q', Z, Y, B, hQ, hZ, eZ, X, hB, hG⟩ := hU.exists_frame
  let s := Fintype.linearCombination Ainf (M := L.Ambient) (DiagTensor.mk 1 ∘ e)
  have hs : ainfLattice = s.range := by simp [ainfLattice_eq_span_basis, s, e]
  choose n hn using by simpa [← map_pow] using (((isUnit_WittCFlat_of_not_p_dvd not_p_dvd_tau).pow
    a).smul_bijective.2 <| s <| Qᵀ ·)
  let ν m := Fintype.linearCombination Ainf ((FrobGroup.φ • ·)^[m] ∘ n)
  have hν m t : (FrobGroup.φ ^ m • tau ^ a) • ν m t = s (Q.map (FrobGroup.φ ^ m • ·) *ᵥ t) := by
    simp [ν, smul_sum, smul_comm _ (t _), ← frobGroup_smul_smul, hn, ↓mulVec_eq_sum, -smul_pow']
    simp [s, smul_sum]
  have hν₀ := by simpa [ν] using hν 0
  let ψ m := (algebraMap _ BdR).comp (toRingHom FrobGal Bcris (.ofAdd m, 1))
  have I m {μ} : μ ∈ L.forms ↔ _ := forall_comm.trans (forall_congr' fun g ↦
    (equivariant_iff_basisValues (M.isUnit.map
    (ψ m).mapMatrix) (by simpa [ψ, smul_smul, ↓map_mul,
    @MulAction.compHom_smul_def _ _ Bcris] using! congr((ψ m).mapMatrix $(hM g)))).trans funext_iff)
  have G' μ m t : (k.frobE m).1 ^ a • μ (ν m t) = basisValues μ ᵥ* (ψ m).mapMatrix M ⬝ᵥ (↑) ∘
    (Z.map frobEnd^[m] *ᵥ ainfToBPlus ∘ t) := by
    have F := congr((k.frobE m).1 ^ (a + a) • μ $(hν m t) - basisValues μ ⬝ᵥ (ψ m).mapMatrix
      ($(eZ).map (↑)) *ᵥ t • 1)
    rw [Matrix.map_mul, eU, map_mul, ← mulVec_mulVec, dotProduct_mulVec] at F
    apply (((isUnit_smul_of_dvd_mu 1 ⟨_, hv.symm⟩).pow a).map (ψ m)).mul_left_cancel
    linear_combination (norm := (simp [s, ψ, smul_def', ↓map_apply, e, frobE_eq,
      FrobGroup.phi_pow_smul, mul_sum,
      ↓RingHom.mapMatrix_apply, FrobGal.smul_def, sum_mul, mul_comm (μ _)]; ring_nf)) F
  have G := by simpa [ν, smul_def'] using (G' · · <| Pi.single · 1)
  have K m {μ ν} hμ := mem_valueField_of_fixed ((@I m μ).1 hμ · ν)
  have hN i : n i ∈ L.kisinAinf := ⟨⟨_, ⟨a, rfl⟩, by simp [*]⟩, fun m μ hμ ↦
    (mul_mem_hodgeFil_iff_of_not_frobE_dvd (not_frobE_dvd_frobE_of_ne m.succ_pos.ne) a).1 (by
    simpa [G] using! sum_mem fun ν _ ↦ mul_mem_hodgeFil (K _ hμ).1 algebraMap_mem_hodgeFil_zero)⟩
  have hP l i : FrobGroup.φ ^ l • n i ∈ valueFieldPoints (frobKisinAinf l) := ⟨by
    simp [frobKisinAinf, *], fun μ hμ ↦ by simpa using (div_mem (G μ l i ▸ sum_mem fun ν _ ↦ mul_mem
    (K l hμ).2 (Subfield.subset_closure (.inr ⟨(⟨_, Set.MapsTo.iterate @k.frobEnd_mem_bicommutant l
    (hZ ν i)⟩, 1), by simp⟩)) :) (phiInvToBdR_mem_valueField (k.frobE l ^ a)))⟩
  have H m (W : Submodule BPlus _) t (H : ∀ μ ∈ L.crysForms, μ (ν m t) ∈ W) i :
    phiInvToBdR 0 (k.frobE m ^ (a + a) * t i) ∈ W := by
    choose μ hμ using (exists_functional_extend <| .comp (algHom ..).toLinearMap <| e.constr ℕ <|
      frobEnd^[m] ∘ M.2 ·)
    have R ν : basisValues (μ ν) ᵥ* (ψ m).mapMatrix M = (1 : Matrix ..) ν := funext fun l ↦ by
      simpa [ψ, FrobGal.smul_def, *, e, Matrix.mul_apply] using! congr(ψ m ($(M.4) ν l))
    convert sum_smul_mem W (Y.map frobEnd^[m] i) fun ν _ ↦ W.smul_of_tower_mem ((k.frobE m).1 ^ a)
      (H _ ⟨by simp [I m, ↓R], _, hμ ν⟩)
    simpa [-mulVec, ↓G', ↓R, ↓map_mul, ← mulVec_mulVec, frobE_eq, algebraMap_eq_diagonal,
      FrobGroup.phi_pow_smul, ↓mulVec.eq_1 (Y.map _), smul_def'] using
      congr(((((frobEnd ^ m).mapMatrix $X.symm *ᵥ ainfToBPlus ∘ t) i :) : BdR))
  have h₂ x : x ∈ L.ainfLattice → ∃ t, ν 0 t = tau ^ a • x := hs ▸ fun ⟨α, h⟩ ↦ ⟨_, by
    simpa [h, hQ, pow_add] using! hν₀ (Q' *ᵥ α)⟩
  refine and_assoc.2 ⟨?X, ?_⟩
  exact fun f _ _ v c hv e ↦ (fracSpan.sum_smul_mem (f <| c ·) (t := univ) fun i _ ↦ (hv i).1).elim
    fun r ⟨hr, E⟩ ↦ (h₂ _ E).rec fun t E ↦ by simpa [ν, by simpa using hr, by simpa using (H 0 ⊥
    t fun μ J ↦ by simp [E, smul_def', by simpa using (sum_map_mem_of_valueField f _ _ (hv · |>.2 _
    J.1) (W := ⊥) (by simpa [smul_def'] using congr(μ $e)))])] using E.symm
  have S := @mem_span_range_iff_exists_fun.{0}
  have K' w t h := (pi_dvd_iff.2 h : (fun _ ↦ w) ∣ t).imp fun s e ↦ (congr(ν 0 $e).trans
    (map_smul ..)).symm
  have e₀ := L.kisinAinf.span_eq_of_le (Set.range_subset_iff.2 hN) fun x f@⟨⟨_, ⟨N, rfl⟩, h⟩, _⟩ ↦
    (by
    rw [smul_smul, ← pow_add, S]
    induction' a + N with N ih <;> simp [pow_succ', ν]
    exact fun t h ↦ ih (by simpa [h, ν] using (K' _ t fun i ↦ tau_dvd_of_theta_frobEnd fun m ↦ by
      simpa [frobE_dvd_iff, FrobGroup.phi_pow_smul, mt frobE_dvd_iff.2 (not_frobE_dvd_frobE_of_ne
        m.succ_pos.ne)] using! phiInvToBdR_mem_hodgeFil_one_iff.1 (H (m + 1)
      ((hodgeFil 1).restrictScalars _) (FrobGroup.φ ^ (m + 1) • t ·) (by
      simp [h, ν, ← frobGroup_smul_smul, ← smul_sum]
      simpa [smul_def'] using (mul_mem_hodgeFil (phiInvToBdR_mem_hodgeFil_one_iff.2
        (frobE_dvd_phi_pow_tau m.succ_pos)) <| (smul_mem _ (tau ^ N)
      f).2 m · ·.1)) i))) : _ → _) (h₂ _ h)
  have D l := (valueFieldPoints _).span_eq_of_le (Set.range_subset_iff.2 (hP l)) fun x hx ↦
    have ⟨t, e⟩ := (S _).1 (e₀.ge hx.1)
    (S _).2 ⟨_, by simpa [add_eq_zero_iff_eq_neg'] using (?X k.coord₀ (Option.rec _ _)
      (FrobGroup.φ ^ l • ·.elim (-1) t) (.imp_left ((show frobKisinAinf l ≤ fracSpan from fun _
      h ↦ by simpa using smul_mem_fracSpan (FrobGroup.φ ^ l) (kisinAinf_le_fracSpan
      h)) ·) <| ·.rec hx (hP l)) (by simp [← frobGroup_smul_smul, ← smul_sum, e]))⟩
  simp only [↓← D, ↓← by simpa [frobKisinAinf_zero] using D 0, span_span_of_tower, ← e₀,
    forall_exists_index,
    mem_smul_pointwise_iff_exists, S, forall_apply_eq_imp_iff, exists_exists_eq_and]
  refine ⟨⟨fun l A δ b d c ↦ ?_, ⟨⟩, fun μ ⟨hμ, l, E⟩ c ↦ ?_, fun d D t h ↦ K' _ t fun i ↦ D
    (map_dvd _ (D ((mem_span_singleton.1 (H 0 _ ((_ : Ainf) • t) (by simpa [-map_sum] using! h)
    i)).imp fun y h ↦ algebraMap_injective _ BdR (by simpa [frobE, commutes y, smul_def'] using
    h.symm))))⟩, by simp [*], h₂, fun c ↦ ⟨B *ᵥ k.φ ∘ c, by
    simpa [mul_comm _ v.1, mul_comm _ tau, frobGroup_phi_smul, hB, ← hv, ← hν₀, ← mulVec_mulVec,
      mul_pow, ↓frobEUnit_pow_smul, Units.smul_def, smul_sum (r := FrobGroup.φ), «φ», frobE,
      ν] using (hν 1 (FrobGroup.φ • c ·)).symm⟩⟩
  obtain ⟨V, D, hD, eV, R⟩ := radius_lemma (fixes _) (by simpa using
    (exists_smul_z 1).choose_spec) hZ X (hG _ (fixes _)).choose_spec b a
  refine (map_nsmul (Fintype.linearCombination ..) ..).subst (mapsTo_span (fun y ↦ Exists.rec
    fun r h ↦ ⟨⟨y, rfl⟩, fun μ hμ g ↦ ?_⟩) (R A δ d c))
  choose w f using h
  simpa [by simpa [-mulVec, -mulVec_add, ν, eV, ← mulVec_mulVec, eq_add_of_sub_eq' (funext f : _ =
    (_ : BPlus) • w), algebraMap.smul, ← smul_sum] using G' μ l (y ·), ↓mulVec_add, mul_add, frobE,
    smul_sum, ← by simpa using (I l).1 hμ g, by simpa [← ext_iff] using hD _ (fixes g).1] using
    (fun F ↦ sub_mem (smul_mem_hodgeFil (toGp g) F) F) (sum_mem
    fun ν _ ↦ mul_mem_hodgeFil (K l hμ).1 (mul_mem_hodgeFil (frobE_zpow_mem_hodgeFil 0 A)
    (@algebraMap_mem_hodgeFil_zero _ _ ↑(D ν ⬝ᵥ w))))
  choose s f S using (isChartOf.exists_mem_bicommutant_of_fixed (b := ∑ i,
    l (e i) * M i ·) fun g ↦ by simpa [E, ψ, ← map_mul, ← map_sum] using ((I 0).1 hμ g _).symm)
  exact ⟨s ⬝ᵥ Z *ᵥ ainfToBPlus ∘ (c ·), by simp (maxDischargeDepth := 4) [sum_mem, mul_mem, *], by
    simpa [E, e, ψ, ← map_mul, ← map_sum, ← S] using! G' μ 0 (c ·)⟩
```
