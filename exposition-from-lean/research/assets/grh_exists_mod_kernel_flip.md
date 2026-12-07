---
type: lemma
title: "Fourier transform under the flip of adelic theta kernels"
status: draft
source:
  kind: note
depends_on: [grh_lift_fn_single, grh_generator_spec, grh_disjoint_places_star, grh_pair_weil_name_on, grh_exists_pair_theta_flip, grh_mod_kernel_bilin_apply, grh_pair_weil_integrated_fin, grh_pair_theta_mul, grh_name_char_eq_translate_proj_on, grh_real_map_flip_coords_poly_vector, grh_local_inner_lift_fn, grh_name_box_indicator, grh_proj_on_vac_elem, grh_data_inner_vac_elem_vac_elem, grh_data_inner_name, grh_schrodinger_act_idem, grh_name_schrodinger_act_box_indicator, grh_apply_fin_vec, grh_map_u3f1, grh_map_vac_elem, grh_std_map_integrated, grh_reduction_surjective, grh_data_inner_omega, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_a, grh_mod_kernel, grh_prim_add_char, grh_flip_poly, grh_flip_scalar, grh_vec_to_mat, grh_modulus_generator, grh_mod_datum, grh_is_schwartz_bruhat_2, grh_pair_theta, grh_flip_coords, grh_mat_to_vec, grh_weil_data, grh_space_hom, grh_name, grh_integrated, grh_pair_weil, grh_modulus_lift_fn, grh_det_on_2, grh_space_char, grh_data_inner, grh_flip_idele, grh_std_map, grh_fin_vec_2, grh_poly_vector, grh_gf_at_place, grh_modulus_places, grh_modulus_reduction]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.exists_modKernel_flip"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "296-324"
  statement_hash: "52e6c683093d"
  proof_hash: "728a5db9c6e1"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$. Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Thus $`E`$ contains a primitive $`5040`$th root of unity and the data include $`j\in E`$ and a finite idele $`\alpha`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_\tau(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. At every finite place $`w`$ the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is $`\exp(\mathrm{mult}_w\mathfrak D_{E/\mathbb Q})`$ in the multiplicative value group. The data also include a continuous circle-valued Hecke character $`\upsilon`$, trivial on principal ideles, with $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ and $`\upsilon(x)=\prod_\tau x_\tau/|x_\tau|`$ whenever the finite part of $`x`$ is a unit of the integral finite adeles $`\widehat{\mathcal O}_E`$. Its value on the local idele of the chosen uniformizer at each conjugation-fixed finite place is $`-1`$. Write $`\upsilon_1`$ for its restriction to the norm-one ideles.

Let $`I,J`$ be finite index sets with $`N=|I|`$ and $`M=|J|`$, and let $`s:I\to\{\pm1\}`$ and $`t:J\to\{\pm1\}`$. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ such that $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\not\subseteq\bar w`$ for each finite place $`w`$, viewed as a prime ideal. Write $`R=\mathcal O_E/\mathfrak m`$ for the residue ring and $`q=|R|`$. Take framed Hermitian spaces $`S`$ and $`T`$ with index sets and signs $`(I,s)`$ and $`(J,t)`$. A framed Hermitian space $`W`$ with index set $`L`$ and signs $`r`$ consists of a matrix $`J_W`$ over $`E`$ and an adelic frame $`x_W\in\mathrm{GL}_L(\mathbb A_E)`$ with $`x_W^*J_Wx_W`$ equal to $`\mathrm{diag}(r)`$ at every infinite place and to the identity at the finite places. Here the entries of $`J_W`$ are embedded diagonally. Write $`G_E(r)`$ for the adelic unitary group of that standard form.

Let $`c\in\widehat{\mathcal O}_E^\times`$ satisfy $`\bar c c=-1`$. Take a framed Hermitian space $`V`$ with index set $`J`$ and signs $`-t`$, with $`x_V=(1,c)x_T`$, where $`(1,c)`$ acts by scalar multiplication on the matrix. For every pair $`a,b`$ of continuous circle-valued characters of the norm-one ideles trivial on rational points, there exists $`C\in\mathbb C`$ with
```math
|C|^2q^{MN}=1
```
such that, for every $`D:\mathrm{Mat}_{I,J}(R)\to\mathbb C`$, every complex polynomial $`P`$ in the variables $`X_{\tau,i,j}`$ indexed by the infinite places and $`(i,j)\in I\times J`$, every $`g\in G_E(t)`$, and every $`h\in G_E(s)`$,
```math
\theta^{V,S}_{a,b}[D,P](\mathrm{neg}(g),h)
=C\,\theta^{S,T}_{b^{-1}\upsilon_1^N,\,a^{-1}\upsilon_1^M}[\widehat D_{\psi'},P'](h,gu).
```
Here $`\theta^{S,T}_{a,b}[\Psi,P]`$ is the [theta kernel for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) at $`\mathfrak m`$, the pair theta kernel evaluated on the datum formed from the polynomial's Fock vector, the lifted residue function at the places dividing $`\mathfrak m`$, and the vacuum elsewhere. The map $`\mathrm{neg}:G_E(t)\to G_E(-t)`$ acts as the identity on underlying adelic matrices. If $`t_{\mathfrak m}`$ is the [chosen finite idele generating the kernel of reduction modulo](../definitions/grh_modulus_generator.md) $`\mathfrak m`$, then $`u=(1,(\overline{t_{\mathfrak m}\alpha}/(t_{\mathfrak m}\alpha))1_J)`$, with $`1_J`$ the identity matrix. The polynomial $`P'`$ is obtained by the complex-algebra substitution $`X_{\tau,i,j}\mapsto-s_it_jX_{\tau,j,i}`$. With $`\mathrm{red}_{\mathfrak m}`$ the chosen reduction on integral finite adeles, $`\psi_{\mathfrak m}`$ the [primitive additive character](../definitions/grh_prim_add_char.md) of $`R`$, and $`\psi'(r)=\psi_{\mathfrak m}(\mathrm{red}_{\mathfrak m}(-\bar c)r)`$, the finite Fourier transform on $`\rho\in\mathrm{Mat}_{J,I}(R)`$ is
```math
\widehat D_{\psi'}(\rho)=\sum_{v\in\mathrm{Mat}_{I,J}(R)}D(v)\,\psi_{\mathfrak m}\!\left(\mathrm{red}_{\mathfrak m}(-\bar c)\mathrm{tr}(\rho v)\right).
```

## Proof

Put $`A=\mathrm{places}(\mathfrak m)`$, the set of finite places dividing $`\mathfrak m`$, let $`e_A`$ be the finite adelic idempotent equal to $`1`$ on $`A`$ and $`0`$ elsewhere, and write $`X=\mathrm{Hom}(V,S)`$ and $`Y=\mathrm{Hom}(S,T)`$ for the [Hermitian Hom spaces](../definitions/grh_space_hom.md). Since [the finite places dividing a modulus are disjoint from their conjugates](grh_disjoint_places_star.md), $`A\cap\bar A=\varnothing`$. Write $`e_X,e_Y`$ for the respective vacuum vectors. On each space write $`\mathcal N_A`$ for its [naming map](../definitions/grh_name.md) and $`I_X(v)f`$, $`I_Y(v)f`$ for its [integrated Heisenberg action](../definitions/grh_integrated.md). Write $`\omega_{a,b}`$ and $`\theta^{V,S}_{a,b}`$ for the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) and the [pair theta kernel](../definitions/grh_pair_theta.md) of $`(V,S)`$, and use the corresponding notation for $`(S,T)`$.

Fix a residue matrix $`v\in\mathrm{Mat}_{I,J}(R)`$ and let $`\delta_v`$ be its point indicator. By [surjectivity of reduction modulo a modulus](./grh_reduction_surjective.md), choose an entrywise lift $`W`$ of $`v`$ with entries in $`\widehat{\mathcal O}_E`$. Use matrix entries as coordinates on the finite vector spaces. Let $`B=\mathbf 1_{\Lambda_A}`$ be the indicator of matrices integral at every place of $`A`$, and put
```math
L_v=\mathcal N_A(\mathrm{infl}_{\mathfrak m}(\delta_v))e_X,\qquad B_v=\mathcal N_A\bigl(Z\mapsto B(Z-t_{\mathfrak m}^{-1}W)\bigr)e_X,
```
where $`\mathrm{infl}_{\mathfrak m}`$ is the [inflation of residue functions](../definitions/grh_modulus_lift_fn.md) in the matrix coordinates. Let $`k_-=(1,(\bar t_{\mathfrak m}/t_{\mathfrak m})1_J)\in G_E(-t)`$. Its finite part is supported on $`A\cup\bar A`$, since [the specification of the chosen finite idele of a modulus](grh_generator_spec.md) gives $`t_{\mathfrak m}=1`$ off $`A`$ and conjugation interchanges the corresponding components. At each place of $`A`$, $`\bar t_{\mathfrak m}=1`$. It follows that the pullback of $`Z\mapsto B(Z-t_{\mathfrak m}^{-1}W)`$ by right multiplication by the finite part of $`k_-`$ is the indicator of $`t_{\mathfrak m}^{-1}(Z-W)`$ being integral at $`A`$. Since [lifting a residue-class point mass gives a coset indicator](grh_lift_fn_single.md), this is $`\mathrm{infl}_{\mathfrak m}(\delta_v)`$.

The translated box indicator is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`A`$, since the box indicator is and translation preserves this property. The [finite adelic action of the twisted Weil representation on a Schwartz–Bruhat name](grh_pair_weil_name_on.md), applied with the finite part of $`k_-`$ on the first factor and the identity on the second, gives
```math
\omega_{a,b}(k_-,1)B_v=\kappa L_v.
```
The coefficient is independent of $`v`$. Explicitly, if $`d=\det_A(k_{-,f})`$ is the [determinant idele supported](../definitions/grh_det_on_2.md) on $`A`$ of the finite part $`k_{-,f}`$ of $`k_-`$, then $`\kappa=(\sqrt{|d|_{\mathbb A}})^N/\chi_{b,N}(d)`$, where $`\chi_{b,N}(x)=b(x/\bar x)\upsilon(x)^{-N}`$ is the [twisted base change](../definitions/grh_space_char.md) of $`b`$. The other determinant in the action formula is the identity.

Use the zero lift for $`v=0`$. Then $`B_0=e_X`$, since [the integral-box indicator names the adelic projection](grh_name_box_indicator.md) and [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md). The [Hermitian form](../definitions/grh_data_inner.md) $`\langle\cdot,\cdot\rangle_X`$ gives $`\langle e_X,e_X\rangle_X=1`$ by the [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md). By the [factorization of the mixed-model inner product](grh_data_inner_name.md), the self-pairing of $`L_0`$ is the local self-pairing of $`\mathrm{infl}_{\mathfrak m}(\delta_0)`$ times the self-pairing of the projected vacuum, which is $`1`$. The lift is Schwartz–Bruhat above $`A`$ by part 6 of [completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md). Its local self-pairing is $`1/q^{MN}`$ by the [local inner product of lifted residue-ring functions](grh_local_inner_lift_fn.md), since the residue-space sum of $`|\delta_0|^2`$ is $`1`$ and the space of residue matrices has $`q^{MN}`$ elements. By definition of $`\omega_{a,b}`$, the operator $`\omega_{a,b}(k_-,1)`$ is the underlying Weil operator on $`X`$ for the pair $`(k_-,1)`$ multiplied by the circle-valued scalar $`a(\det 1)\,b(\det k_-)^{-1}`$ of modulus one. By sesquilinearity of $`\langle\cdot,\cdot\rangle_X`$ and the fact that [Weil operators preserve the adelic model inner product](grh_data_inner_omega.md), this scalar cancels in the self-pairing and the underlying Weil operator preserves $`\langle\cdot,\cdot\rangle_X`$, so $`\langle\omega_{a,b}(k_-,1)B_0,\omega_{a,b}(k_-,1)B_0\rangle_X=\langle B_0,B_0\rangle_X=1`$. Taking self-pairings in the action formula at $`v=0`$ and using sesquilinearity on the right-hand side therefore gives
```math
1=|\kappa|^2/q^{MN}.
```
In particular, $`\kappa\ne0`$.

Apply [flipping the two spaces in the adelic theta kernel](grh_exists_pair_theta_flip.md) with source pair $`(V,S)`$, flipped pair $`(S,T)`$, unit $`-c`$, and $`\ell=(1,(\bar\alpha/\alpha)1_J)\in G_E(t)`$. The target sign vector on $`J`$ is $`t=-(-t)`$, and $`\overline{-c}(-c)=-1`$. For the frame condition, the definition of the [flip idele](../definitions/grh_flip_idele.md) gives $`\overline{\mathfrak f_{-c,1}}=(1,-\bar c\bar\alpha/\alpha)`$. Its scalar action on $`x_V=(1,c)x_T`$ gives $`x_T\ell`$, since $`-\bar c c=1`$. Thus the result supplies $`z\in\mathbb C`$ of modulus one and the linear transport $`\mathcal F`$ from the model on $`X`$ to that on $`Y`$, the [semilinear transport](../definitions/grh_std_map.md) under the [adelic coordinate flip](../definitions/grh_flip_coords.md) for the unit $`-c`$. Put $`a'=b^{-1}\upsilon_1^N`$ and $`b'=a^{-1}\upsilon_1^M`$. For every datum $`f`$ on $`X`$, the result yields
```math
\theta^{S,T}_{a',b'}(\mathcal F f)(h,gu)=z\,\theta^{V,S}_{a,b}(f)(\mathrm{neg}(g)k_-,h).
```
Indeed, the matrix condition for the flipped argument follows because reversing all signs preserves the underlying adelic matrix and by multiplicativity of the matrix map. The matrix of $`\ell`$ times that of $`\mathrm{neg}(g)k_-`$ is the matrix of $`g`$ multiplied by the two scalar factors $`\bar\alpha/\alpha`$ and $`\bar t_{\mathfrak m}/t_{\mathfrak m}`$, both with infinite component $`1`$. These commute with $`g`$ and their product is the factor in $`u`$.

To compute the transported datum, put $`y_v=-e_At_{\mathfrak m}^{-1}W`$. Since [the Schrödinger action of the part supported](grh_schrodinger_act_idem.md) on $`A`$ is translation, the translated box defining $`B_v`$ is the Schrödinger action at $`y_v`$ on $`B`$. By the [formula for the operator associated to a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md), and since the projection fixes the vacuum vector,
```math
B_v=\varrho_X(\lambda_f(y_v))e_X.
```
The idempotent for $`A\cup\bar A`$ fixes $`y_v`$ because $`y_v`$ is supported on $`A`$. Here $`\lambda_f(y)`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), the adelic vector with infinite part zero and finite part $`\alpha y`$.

Set $`U_v=-\bar cW^{\mathsf T}`$ and $`z_v=\overline{e_At_{\mathfrak m}^{-1}U_v}`$. The entries of $`U_v`$ are integral. In finite coordinates the pullback map of the coordinate flip sends a matrix $`Z`$ on $`Y`$ to $`-c\bar Z^{\mathsf T}`$ on $`X`$. At $`Z=z_v`$ this equals $`c\bar c\,e_At_{\mathfrak m}^{-1}W=y_v`$. By the [action of a standard adelic coordinate change on finite adelic vectors](grh_apply_fin_vec.md), since [adelic coordinate transport intertwines the Heisenberg operators](grh_map_u3f1.md) and [preserves the vacuum vector](grh_map_vac_elem.md), it follows that $`\mathcal F B_v=\varrho_Y(\lambda_f(z_v))e_Y`$. Applying [the name of a residue character is a Heisenberg translate of the lattice projection](grh_name_char_eq_translate_proj_on.md) to $`U_v`$, and again using that the projection fixes the vacuum vector, identifies this vector with $`\mathcal N_A(\mathrm{infl}_{\mathfrak m}(\chi_v))e_Y`$, where
```math
\chi_v(\rho)=\psi_{\mathfrak m}\!\left(\sum_{j\in J}\sum_{i\in I}\rho_{ji}(\mathrm{red}_{\mathfrak m} U_v)_{ji}\right)
=\psi_{\mathfrak m}\!\left(\mathrm{red}_{\mathfrak m}(-\bar c)\mathrm{tr}(\rho v)\right).
```
This is the finite Fourier transform $`\widehat{(\delta_v)}_{\psi'}`$ of $`\delta_v`$, with the indicated multiplicative shift of the additive character.

Write $`v_P`$ for the [polynomial Fock vector](../definitions/grh_poly_vector.md) of $`P`$ on $`X`$. The real transport sends $`v_P`$ to the Fock vector $`v_{P'}`$ on $`Y`$ by the [archimedean coordinate flip on polynomial Fock vectors](grh_real_map_flip_coords_poly_vector.md), with source signs on $`J`$ given by $`-t`$ and flipped signs given by $`t`$. In coordinates, the real pullback transposes and conjugates the variable and multiplies it by $`-s_it_j`$. The Fock convention conjugates the coordinate of positive sign and leaves that of negative sign as it is. Since the signs on the two sides at corresponding indices are opposite, the pullback multiplies the transposed Fock coordinate by $`-s_it_j`$ and preserves the Gaussian. Thus, since [semilinear transport intertwines the integrated Heisenberg actions](grh_std_map_integrated.md),
```math
\mathcal F\bigl(I_X(v_P)B_v\bigr)=I_Y(v_{P'})\,\mathcal N_A(\mathrm{infl}_{\mathfrak m}(\chi_v))e_Y.
```

The purely finite action of $`(k_-,1)`$ commutes with $`I_X(v_P)`$ because [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md). The action formula for $`B_v`$ and the [right translation of the theta kernel by the pair Weil representation](grh_pair_theta_mul.md) therefore give
```math
\theta^{V,S}_{a,b}\bigl(I_X(v_P)B_v\bigr)(\mathrm{neg}(g)k_-,h)
=\kappa\,\theta^{V,S}_{a,b}[\delta_v,P](\mathrm{neg}(g),h).
```
Substitute this and the transported datum into the theta flip. By the definition of the theta kernel for a residue-matrix function, this gives $`\theta^{S,T}_{a',b'}[\chi_v,P'](h,gu)=z\kappa\,\theta^{V,S}_{a,b}[\delta_v,P](\mathrm{neg}(g),h)`$. Take $`C=(z\kappa)^{-1}`$. The norm computation gives $`|C|^2q^{MN}=1`$, and $`C`$ was fixed independently of the residue matrix, polynomial, and group arguments. Finally, $`D=\sum_vD(v)\delta_v`$. By the [evaluation of the bilinear theta kernel at a modulus](grh_mod_kernel_bilin_apply.md) the kernels are linear in their residue-function argument, and linearity of the finite Fourier transform gives $`\widehat D_{\psi'}=\sum_vD(v)\chi_v`$. Summing the identity for the point indicators proves the claimed formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L296-L324)

```lean
/-- Let c ∈ Ô, cc̄ = −1, T of rank m, V of opposite signs with point (1,c) times that of T, n = rk
S. Then θ^{V,S}_{a,b}[D,P](g,h) = C θ^{S,T}_{b⁻¹υⁿ,a⁻¹υᵐ}[D̂,P′](h,gu), |C|² = N𝔪^(−nm), C
independent of D, P, g, h; D̂(ρ) = ∑_v D(v)ψ_𝔪(−c̄ tr ρv), P′ = `flipPoly` of P,
u = `Modulus.flipScalar`. -/
lemma Modulus.exists_modKernel_flip (c : (Ô E)ˣ) (hc : star c.1.1 * c = -1) V
  (hl : ((1, c) : 𝔸 E) • T.x.1 = V.x) a b : ∃ C, ‖C‖ ^ 2 * card 𝔪.ResRing ^ (card m * card n) = 1 ∧
    ∀ D P g h, modKernel V S a b 𝔪 D P (.neg g) h = C * modKernel S T (b⁻¹ * upsilonU1 ^ card n)
  (a⁻¹ * upsilonU1 ^ card m) 𝔪 (matrixFourier (𝔪.primAddChar.mulShift (𝔪.reduction (-star c))) D)
  (flipPoly t s P) h (g * (1, 𝔪.flipScalar m)) := by
  have H w := congr(_ • name _ _ $((𝔪.liftFn_single w).trans (by
    ext; simp [boxIndicator, mem_integralBox, mem_Ô, vecToMat, scalarFin, idem_apply]
    congr! 6; grind [generator_spec, disjoint_places_star])) _).trans (pairWeil_name_on (a :=
    a) (b := b) 𝔪.disjoint_places_star (Ψ := (boxIndicator _ 𝔪.places <| · + -𝔪.generator⁻¹.1 •
    (↑) ∘ w)) (g := scalarFin _ (divStar (star 𝔪.generator))) (by simp_all [Gf.atPlace, scalarFin,
    generator_spec, map_mul, Units.ext_iff, map_zero]) (one_mem _) (V.hom S).vacElem).symm
  choose z _ hF using exists_pairTheta_flip (c := -c) (by simpa) (by simp) V S T (1, scalarFin _
    (divStar (star α))) (by simp [← hl, val_flipIdele, smul_smul, Prod.star_def]; grind) b
  constructor; use ?hN; introv
  nth_rw 1 [eq_inv_mul_iff_mul_eq₀ (b := z * _) (by simpa [·] using ?hN), pi_eq_sum_univ' D]
  simp [matrixFourier.eq_unfold, ← modKernelBilin_apply, Finset.smul_sum, ← smul_eq_mul,
    ← Pi.smul_def, ← Finset.sum_fn, smul_comm _ (D _)]; rcongr v
  erw [← (𝔪.reduction_surjective.comp_left.comp_left v).choose_spec, modKernelBilin_apply,
    modKernel, modDatum, Pi.single_comp_equiv (.curry ..), smul_eq_mul, ← map_smul, ← map_smul,
    ← map_smul, H, ← isSchwartzBruhat_boxIndicator.schrodingerAct_idem,
    name_schrodingerAct_boxIndicator, ← pairWeil_integrated_fin, ← pairTheta, ← pairTheta_mul, ← hF,
    projOn_vacElem, map_integrated, ← (apply_finVec (flipCoords ..) _).trans (congrArg _ ?_), map_ϱ,
    map_vacElem, ← projOn_vacElem, ← 𝔪.name_char_eq_translate_projOn _
    (-star c.1 • matToVec _ ∘ .swap), realMap_flipCoords_polyVector]; congr with x
  simp [dotProduct, sum_prod_type, mul_left_comm (x _), ← Finset.mul_sum]; rfl
  any_goals simp [flipCoords, starCoordEquiv, funext_iff, hc, flipScalar, -map_mul, smul_smul]
  iterate 2 grind [idem_mul_self, idem_mul_star, idem_conjClosure_eq_add_star, disjoint_places_star]
  simpa [localInner_liftFn, name_boxIndicator, field,
    mul_comm, *] using congr(‖dataInner _ $(H 0) $(H 0)‖⁻¹)
```
