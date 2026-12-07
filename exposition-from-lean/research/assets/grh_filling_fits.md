---
type: lemma
title: "The filling data fit the space and lattice at stage zero"
status: draft
source:
  kind: note
depends_on: [grh_exists_bessel_system, grh_is_cusp_kernel_param_w, grh_exists_space_y, grh_nat_le_of_has_log_bound, grh_has_gap_signs_y_param_w, grh_has_gap_grid_param, grh_card_row_index, grh_has_log_bound_rules, grh_has_log_bound_scales]
uses_definitions: [grh_filling, grh_param_w, grh_data_kappa, grh_grading_y, grh_lattice_scale, grh_graded_lattice_basis, grh_data_shape, grh_bessel_index_equiv, grh_bessel_lattice_basis, grh_parameters_2, grh_data_2, grh_data_x, grh_bessel_index, grh_space_y, grh_signs_y, grh_filling_is_bessel, grh_weyl_index, grh_to_bessel_h, grh_frame_equiv_2, grh_ds_kernel, grh_lat_basis, grh_index_equiv_y, grh_chosen_place, grh_idele_a, grh_pi_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.filling_fits"
  module: "New.Seesaw.BesselGeneric"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/BesselGeneric.lean"
  lines: "14-22"
  statement_hash: "d69364c42a83"
  proof_hash: "2f43b0fa4393"
---

## Statement

For every [parameter record](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, let $`E`$ be the field of $`D`$, $`\mathfrak s=\mathrm{shape}(D)`$ its [shape](../definitions/grh_data_shape.md), $`X=X_0`$ the [basis index set](../definitions/grh_data_x.md) at stage $`0`$, and $`I=I_{\mathrm{Bessel}}`$ the [Bessel index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$. Let $`\rho=\varrho`$ be the number of hyperbolic planes of $`\mathfrak s`$, $`S=\mathrm{filling}(D)`$ the [filling datum](../definitions/grh_filling.md) of $`D`$, $`V=Y_0`$ the [chosen space](../definitions/grh_space_y.md), and $`Y=\mathcal Y_0`$ its [chosen grading](../definitions/grh_grading_y.md). For each infinite place $`v`$ of $`E`$, put $`l_v=l_W(v)`$, the [doubled row parameter](../definitions/grh_param_w.md), viewed as a doubled Harish–Chandra parameter with the [signs](../definitions/grh_signs_y.md) $`\varepsilon=\epsilon_{Y_0}`$, and let $`c_v=\kappa_v:\mathbb N\to\mathbb N`$ be the [number of columns of each height](../definitions/grh_data_kappa.md) at $`v`$. Write $`R=\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its subring of integral finite adeles, and $`\nu=u_0`$ for the [unitary lattice scale](../definitions/grh_lattice_scale.md) at index $`0`$, a norm-one finite idele. The filling $`S`$ fits $`V`$ with parameters $`(l,c)`$, grading $`Y`$, and twist $`\eta=(\nu I_X)^{-1}\in U_X(R)`$, where $`U_X`$ is the unitary group of the identity form on the coordinates indexed by $`X`$. This means all five conditions below hold.

1. For every infinite place $`v`$, the specified local Bessel system $`S_v`$ of $`S`$ is a [Bessel system of type](../definitions/grh_filling_is_bessel.md) $`(l_v,c_v)`$. Explicitly, its degree is

   $`\displaystyle \deg S_v=\frac{\displaystyle\prod_{i\in I}\prod_{j\in I:\,l_v(j)< l_v(i)}(l_v(i)-l_v(j))/2}{\displaystyle\prod_{q=0}^{|I|-1}q!},`$

   where each factor in the numerator is the half-difference. Write $`W_v`$ for the full function of $`S_v`$ and $`I_v`$ for its coordinate index set, and let $`T_v=I_{X,c_v}`$ be the [Weyl index set](../definitions/grh_weyl_index.md) for $`X`$ and the weight $`c_v`$ over a one-point index set. There are complex matrices $`A`$ and $`A'`$ of sizes $`T_v\times I_v`$ and $`I_v\times T_v`$, respectively, with $`AA'=I_{T_v}`$ and $`A'A=I_{I_v}`$, such that for every $`g\in U_X(\mathbb C)`$ and $`y\in G_1`$,

   $`\displaystyle A W_v(\iota_{\mathfrak s,1}(g)y)=\mathrm{schur}_{c_v}(g^{\mathsf T})^{\mathsf T} A W_v(y).`$

   Here $`\iota_{\mathfrak s,1}`$ is the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) of the identity-form unitary group, $`G_1`$ is the complex unitary group of the split form of $`\mathfrak s`$ with middle block $`\mathrm{diag}(I_X,-1)`$, and the Schur matrix uses the one-point family with value $`g^{\mathsf T}`$. If $`F`$ is the [group isomorphism attached to the sign frame](../definitions/grh_frame_equiv_2.md) $`\mathcal F_{Y_0,D}`$, the chosen unitary frame with the signs of $`Y_0`$, then for every $`y\in G_1`$ and $`i\in I_v`$,

   $`\displaystyle \int_{U(\mathrm{diag}\varepsilon)(\mathbb C)} e_{l_v}(x) W_v(yF^{-1}(x))_i\,dx=W_v(y)_i,`$

   where $`e_{l_v}`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md) of $`l_v`$ and the integral uses the measure in the definition of a Bessel system of type $`(l_v,c_v)`$.

2. The index map of $`Y`$ is the [Bessel index bijection](../definitions/grh_bessel_index_equiv.md) $`\Phi_{\mathfrak s}`$. It fixes $`X`$ and sends the string indices $`0,\ldots,2\rho`$ in order to $`e_0,\ldots,e_{\rho-1},z,e^*_{\rho-1},\ldots,e^*_0`$.

3. On $`G_\infty=\prod_{v\mid\infty} U(\mathrm{diag}\varepsilon)(\mathbb C)`$, the kernel $`e(x)=\prod_{v\mid\infty}e_{l_v}(x_v)`$ is continuous and integrable for the specified measure, satisfies $`e(g^{-1})=\overline{e(g)}`$ for every $`g\in G_\infty`$ and $`e(1)\ne0`$, and for every $`x,y\in G_\infty`$ satisfies

   $`\displaystyle \int_{G_\infty}e(z)e((zx)^{-1}y)\,dz=\frac{e(x^{-1})}{e(1)}e(y).`$

4. There exists $`k\in\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ whose entrywise reduction is the identity in the residue field at every $`w\in\mathcal P_i`$, the chosen places of $`S`$ above $`g_i`$, for each $`i\in\{0,1\}`$, and for this $`k`$ there exists $`u\in R^\times`$ such that

   $`\displaystyle x_{V,f}=u\,\iota_{\mathfrak s,N}(\eta)\,B^{\mathrm{lat}}\,k.`$

   Here $`x_{V,f}`$ is the finite part of the point of $`V`$, $`B^{\mathrm{lat}}`$ is the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$, the level $`N`$ of $`S`$ is viewed in $`R`$, $`\iota_{\mathfrak s,N}`$ acts on the $`X`$ coordinates and fixes the other basis vectors, and $`u`$ acts by scalar multiplication.

5. For every $`a\in U_X(R)`$, one has $`\eta a=a\eta`$.

## Proof

For each infinite place $`v`$, [the existence of an archimedean Bessel system](grh_exists_bessel_system.md) supplies a Bessel system of type $`(l_v,c_v)`$ with the signs and frame used here. By the definition of $`\mathrm{filling}(D)`$, $`S_v`$ is the witness selected from this very existence theorem, so its witness property gives condition 1. By the definition of $`\mathcal Y_0`$, the index map of $`Y`$ is the [index bijection](../definitions/grh_index_equiv_y.md) $`\sigma_0`$, whose defining zero case is exactly $`\Phi_{\mathfrak s}`$. This gives condition 2. At each infinite place $`v`$, the [gap for the signs](grh_has_gap_signs_y_param_w.md) of $`Y_0`$ follows from the [grid gap theorem](grh_has_gap_grid_param.md) with flag false, indices $`(0,0)`$ and offset $`o=0`$. The zero offset satisfies the theorem's side condition. At this node there are no added blocks or parity shift, so the grid signs are $`\varepsilon`$ and the doubled parameter is $`l_v`$. Write $`r=|I|`$ for the [cardinality of the row index set](grh_card_row_index.md) and put $`h=2r^8`$. The gap gives injectivity of $`l_v`$, evenness of $`l_v(i)+r-1`$ for every $`i`$, and $`|l_v(i)-l_v(j)|\ge 2h`$ whenever $`\varepsilon(i)\ne\varepsilon(j)`$. Thus [the cusp-kernel lemma](grh_is_cusp_kernel_param_w.md) applies to these signs at every infinite place. Its idempotent-kernel conclusion gives condition 3.

Write $`\xi=\log x`$ for the logarithm of the first scale. The constant $`1`$ has upper exponent $`0`$ by [the constant rule, part 3](grh_has_log_bound_rules.md), and the number $`m`$ of theta lifts has lower exponent $`\xi/2`$ by [the scale bounds, part 4](grh_has_log_bound_scales.md). The scale inequalities give $`0<10^{12}c\le\log\log b\le\xi/100`$, where $`c\ge64`$ is the parameter constant. Hence $`0<\xi/2`$, and [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le m`$, equivalently $`0< m`$. Apply the below-$`m`$ clause of [the existence of a Hermitian space](grh_exists_space_y.md) for $`Y_j`$ with a prescribed finite adelic frame at zero. Since $`V`$ is the space selected from that theorem, this gives an integral invertible matrix $`k`$ with identity reduction at every pair $`(i,w)`$ with $`w\in\mathcal P_i`$, the set of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$, and gives the matrix equality $`x_{V,f}=Mk`$, where $`M=\mathbf B_{e_Y}(\alpha_G,p,\nu)`$ is the [graded lattice basis matrix](../definitions/grh_graded_lattice_basis.md) at zero, with $`\alpha_G`$ the [Weil idele divided by the conjugate level generator](../definitions/grh_idele_a.md) and $`p=\pi`$ the [principal finite idele](../definitions/grh_pi_idele.md) of $`\pi`$. The chosen places of $`S`$ above $`g_i`$ are the places underlying $`\mathcal P_i`$ by the construction of $`S`$. Thus the reduction property holds for the same $`k`$ in condition 4.

Let $`L=B^{\mathrm{lat}}`$ be the lattice basis matrix of $`S`$. Use $`\Phi_{\mathfrak s}`$ to write both matrices in the basis consisting of the $`e_a`$, the $`X`$ vectors $`x_i`$, the vector $`z`$, and the $`e_a^*`$. The distinguished $`X`$ index $`k_0`$ is the last index of $`X`$. Since the string has odd length $`2\rho+1`$, the odd branch of the definition of $`\mathbf B_{e_Y}`$ is diagonal apart from the entry in the row $`z`$ and column $`x_{k_0}`$. Indeed, the only string index fixed by reversal $`b\mapsto 2\rho-b`$ is $`\rho`$, corresponding to $`z`$. The diagonal entries of $`M`$ on $`X`$ are $`1`$ except for $`\bar p^{-1}`$ at $`k_0`$, its string diagonal entries are $`\nu`$, and the extra entry is $`\nu(p\bar p)^{-1}`$.

The finite idele of $`S`$ is $`p`$ by the [definition of the filling](../definitions/grh_filling.md). By the definition of the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md) $`B^{\mathrm{lat}}(p)`$, $`L`$ has the same $`X`$ diagonal entries, string diagonal entries $`1`$, and extra entry $`(p\bar p)^{-1}`$ in the row $`z`$ and column $`x_{k_0}`$. By the definition of $`\iota_{\mathfrak s,N}`$, the matrix $`\iota_{\mathfrak s,N}(\eta)`$ is block diagonal, with block $`\nu^{-1}I_X`$ on $`X`$ and the identity on the string coordinates. Consequently $`\nu\,\iota_{\mathfrak s,N}(\eta)`$ has diagonal entries $`1`$ on $`X`$ and $`\nu`$ on the string. Left multiplication by it leaves the $`X`$ rows of $`L`$ as they are and multiplies every string row by $`\nu`$, including the extra entry in the row $`z`$. Hence $`M=\nu\,\iota_{\mathfrak s,N}(\eta)L`$. Substitution into $`x_{V,f}=Mk`$ gives the asserted equality of underlying matrices. An invertible matrix is determined by its underlying matrix, so this is also an equality in $`\mathrm{GL}_I(R)`$. Taking $`u`$ to be $`\nu`$, regarded as a unit of $`R`$, completes condition 4.

Finally, $`R`$ is commutative, so the scalar matrix $`\nu I_X`$ commutes with every matrix in $`U_X(R)`$, as in the commutation of norm-one scalar matrices with unitary matrices. Its inverse commutes with those matrices as well. This gives condition 5 and completes the proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/BesselGeneric.lean#L14-L22)

```lean
/-- The filling data of D fit the space Y₀ with its lattice, in the sense of `Filling.Fits`. -/
lemma Data.filling_fits : D.filling.Fits _ D.paramW D.κ (D.gradingY 0) (scalarFin _
  (D.latticeScale 0))⁻¹ := ⟨(D.exists_besselSystem · |>.choose_spec), rfl, D.isCuspKernel_paramW.1,
  ((D.exists_spaceY 0).choose_spec.2 D.nat_le_of_hasLogBound).2.imp fun _ ⟨b, e⟩ ↦ ⟨(b ⟨·, ·⟩),
  Unitary.toUnits (D.latticeScale 0),
  Units.ext (e ▸ congrArg (· * _) (show gradedLatticeBasis D.shape.besselIndexEquiv _ _ _ = _ by
  rw [Units.val_mul, Units.val_smul, val_toBesselH_apply_coe, ← map_inv]
  simp [← Matrix.ext_iff, Shape.besselIndexEquiv, filling, gradedLatticeBasis, besselLatticeBasis,
    Matrix.diagonal_apply, Units.smul_def, scalarFin, ← Unitary.star_eq_inv]
  and_intros <;> grind [Unitary.mem_iff]))⟩, (commute_scalarFin · |>.inv_left)⟩
```
