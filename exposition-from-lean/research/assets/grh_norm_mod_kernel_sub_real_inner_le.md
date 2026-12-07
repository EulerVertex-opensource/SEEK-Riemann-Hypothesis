---
type: lemma
title: "Weighted uniform approximation of a Weil matrix coefficient by a theta kernel"
status: draft
source:
  kind: note
depends_on: [grh_has_sum_data_inner, grh_pair_weil_integrated, grh_data_inner_omega_left, grh_space_omega_u3f1, grh_move_vec_at_point, grh_reduction_surjective, grh_name_char_eq_translate_proj_on, grh_proj_on_vac_elem, grh_rho_integrated_real_coord, grh_data_inner_integrated, grh_rho_integrated, grh_proj_real_vac_elem, grh_fin_heis_op_comm, grh_data_inner_rho, grh_data_inner_rho_of_vac_elem, grh_prim_add_char_reduction, grh_modulus_reduction_idem_mul, grh_is_primitive_prim_add_char, grh_mod_kernel_bilin_apply, grh_first_minimum_le, grh_first_minimum_pos, grh_one_le_max_op_norm, grh_map_integrated_eq_integral, grh_conj_model_inner, grh_poly_vector_apply, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_first_minimum, grh_poly_vector, grh_mod_kernel, grh_real_inner, grh_real_pair_weil, grh_max_op_norm, grh_cm_type_2, grh_weil_data, grh_space_2, grh_std_form_2, grh_g, grh_to_rat_coords, grh_aut_char, grh_has_weight, grh_modulus_2, grh_modulus_reduction, grh_space_move, grh_space_hom, grh_modulus_res_ring, grh_g_inf_2, grh_trace_char, grh_base_lattice, grh_vec_at_point, grh_arch_coords, grh_real_coord, grh_pair_hom_inf, grh_vacuum_fn, grh_modulus_generator, grh_mod_datum, grh_fin_heis_op, grh_real_weil]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "norm_modKernel_sub_realInner_le"
  module: "New.Rows.SparseThetaSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/SparseThetaSum.lean"
  lines: "133-171"
---

## Statement

Let $`E`$ be a CM number field with a [CM type](../definitions/grh_cm_type_2.md), given by an embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Write $`\Phi_E`$ for the set of infinite places. Fix [Weil data](../definitions/grh_weil_data.md) with the finite idele $`\alpha`$ and the element $`\jmath\in E`$.

Let $`n,n'`$ be nonempty finite index sets with sign vectors $`s:n\to\{\pm1\}`$ and $`s':n'\to\{\pm1\}`$. Take [Hermitian spaces with adelic frames](../definitions/grh_space_2.md) $`S=(J_S,x_S)`$ and $`T=(J_T,x_T)`$ of the respective indices and signs. The frames carry the adelic Gram forms of $`J_S,J_T`$ to the [standard forms](../definitions/grh_std_form_2.md), with diagonals $`s,s'`$ at each infinite place and identity matrices at the finite places. Let $`g\in G(E,s)`$ and $`h\in G(E,s')`$, the [standard adelic groups](../definitions/grh_g.md) for these signs. [Conjugation by the respective frame](../definitions/grh_to_rat_coords.md) identifies these groups with $`U(S)(\mathbb A)`$ and $`U(T)(\mathbb A)`$. Write $`S\cdot g,T\cdot h`$ for the [translates](../definitions/grh_space_move.md) obtained by replacing the frames with $`x_Sg,x_Th`$, and $`\mathrm{Hom}(S\cdot g,T\cdot h)`$ for their [Hermitian Hom space with its adelic frame](../definitions/grh_space_hom.md).

Let $`a,b`$ be [automorphic characters of the norm-one adeles](../definitions/grh_aut_char.md) with [weights and tame residue characters](../definitions/grh_has_weight.md) $`(\gamma,\psi)`$ and $`(\gamma',\psi')`$, respectively. Let the [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its conjugate. Suppose $`c\in E\setminus\{0\}`$ satisfies $`c\alpha z \in \widehat{\mathcal O}_E`$ whenever $`z\in\widehat{\mathcal O}_E`$ [reduces](../definitions/grh_modulus_reduction.md) to $`0`$ modulo $`\mathfrak m`$. Let $`m>0`$ and $`q\in\mathbb N`$ satisfy $`q>|\Phi_E\times n'\times n|`$ and
```math
m\,|\Phi_w(c)| \le \sqrt{2\pi\mathrm{Im}\Phi_w(\jmath)}\,\lambda_{\mathrm{Hom}(S\cdot g,\,T\cdot h)}
```
for every infinite place $`w`$ (where $`\lambda`$ is the [first minimum](../definitions/grh_first_minimum.md)). Let $`Q`$ be a polynomial homogeneous of degree $`d`$ with [Fock vector](../definitions/grh_poly_vector.md) $`v`$.

Write $`R_{\mathfrak m}=\mathcal O_E/\mathfrak m`$ for the [residue ring](../definitions/grh_modulus_res_ring.md). Then there exists a finite datum $`\Psi:\mathrm{Mat}_{n'\times n}(R_{\mathfrak m})\to\mathbb C`$ such that for all $`u\in G_\infty(E,s)`$ and $`u'\in G_\infty(E,s')`$ in the respective [archimedean unitary groups](../definitions/grh_g_inf_2.md),
```math
\Bigl\|\theta^{\mathrm{mod}}_{S,T,a,b,\mathfrak m}[\Psi, Q]\bigl(g(u,1),\,h(u',1)\bigr) - \langle v,\,\Omega_{\gamma,\gamma'}(u,u')v\rangle\Bigr\| \le M(u')^{3q}\left(\frac{100(d+2q)}{m^2}\right)^q \bigl\|\langle v,v\rangle\bigr\|\,M(u)^{3q},
```
where $`\theta^{\mathrm{mod}}`$ is the [modular theta kernel](../definitions/grh_mod_kernel.md), $`\Omega_{\gamma,\gamma'}`$ is the [archimedean pair Weil representation](../definitions/grh_real_pair_weil.md), and $`M`$ denotes the [maximum operator norm](../definitions/grh_max_op_norm.md). The [complex Fock-space inner product](../definitions/grh_real_inner.md) $`\langle\cdot,\cdot\rangle`$ is conjugate-linear in the first argument.

## Proof

Write $`C_t(r)=\psi_{\mathfrak m}(\mathrm{tr}(rt))`$ for the [trace character](../definitions/grh_trace_char.md) indexed by $`t\in\mathrm{Mat}_{n\times n'}(R_{\mathfrak m})`$. Take $`\Psi`$ to be the average of $`\overline{\theta^{\mathrm{mod}}_{S,T,a,b,\mathfrak m}[C_t,Q](g,h)}\,C_t`$ over $`t`$. Let $`X`$ be the frame of $`\mathrm{Hom}(S,T)`$ and $`A`$ the induced action of $`(g,h)`$ on that space. The frame of $`L=\mathrm{Hom}(S\cdot g,T\cdot h)`$ is $`XA`$.

Put $`v'=\Omega_{\gamma,\gamma'}(u,u')v`$. By the weight hypotheses, the [archimedean action on integrated vectors](grh_pair_weil_integrated.md) replaces $`v`$ by $`v'`$ in the shifted theta value. Apply the [rational Heisenberg summation formula](../assets/grh_has_sum_data_inner.md) to this value times the conjugate of the unshifted value. The common scalar $`a(\det h)b(\det g)^{-1}`$ cancels against its conjugate. For $`y\in E^{n'\times n}`$ with diagonal adelic image $`\iota(y)`$, [moving the Weil operator across the pairing](grh_data_inner_omega_left.md) and applying [Weil covariance](grh_space_omega_u3f1.md) to $`A^{-1}`$ gives the Heisenberg argument
```math
\xi=A^{-1}X^{-1}\iota(y)=(XA)^{-1}\iota(y).
```
These are the [coordinates in the translated frame](grh_move_vec_at_point.md). Put $`z=\alpha^{-1}\xi_f`$ and write $`R(x)=\varrho(0,\alpha x)`$ for finite translation in the adelic model.

Let $`D`$ be the places dividing $`\mathfrak m`$, $`e_D`$ their indicator, and $`\delta`$ the [idele generating the kernel of reduction](../definitions/grh_modulus_generator.md). By [surjectivity of reduction](grh_reduction_surjective.md), choose integral finite adeles $`U_{ji}`$ lifting the entries $`t_{ji}`$ and put $`B_{ij}=e_D\delta^{-1}U_{ji}`$. Since $`D`$ is disjoint from its conjugate, the [translation formula for a named residue character](grh_name_char_eq_translate_proj_on.md) identifies the finite vector in the [modular datum](../definitions/grh_mod_datum.md) as $`f_t=R(\bar B)P^D\varphi^\circ=R(\bar B)\varphi^\circ`$, where $`\varphi^\circ`$ is the adelic vacuum and the [finite-place projection fixes it](grh_proj_on_vac_elem.md).

Write $`Y(y)`$ for the archimedean Fock coordinates of $`\xi`$. By the [action of a translation on an integrated vector](grh_rho_integrated_real_coord.md) and the [integrated pairing formula](grh_data_inner_integrated.md), the summand is
```math
\langle v,\varrho_\infty(Y(y))v'\rangle\,
\langle P^\infty f_t,P^\infty R(z)f_t\rangle.
```
Here $`P^\infty`$ integrates the archimedean Gaussian. Both $`R(z)`$ and $`R(\bar B)`$ have zero archimedean argument, so they [commute with this integral](grh_rho_integrated.md). Since [the real projection fixes the vacuum](grh_proj_real_vac_elem.md), the second factor equals $`\langle R(\bar B)\varphi^\circ,R(z)R(\bar B)\varphi^\circ\rangle`$.

Put $`\chi(x)=\psi_f(\jmath\alpha\bar\alpha x)`$. The [finite Heisenberg commutator](grh_fin_heis_op_comm.md) at $`z,\bar B`$ gives
```math
R(z)R(\bar B)=\chi\!\left(\sum_{i,j} B_{ij}z_{ij}\right)R(\bar B)R(z).
```
Indeed, the [normalized finite operator](../definitions/grh_fin_heis_op.md) at $`x`$ is a unit scalar times $`R(x)`$, and the two normalization scalars occur once on each side and cancel. Now [cancel the common translation](grh_data_inner_rho.md) by $`R(\bar B)`$ in the pairing. The remaining [vacuum coefficient](grh_data_inner_rho_of_vac_elem.md) is the [adelic vacuum function](../definitions/grh_vacuum_fn.md) at $`(0,\alpha z)`$. It vanishes unless every $`z_{ij}`$ is integral at every finite place, and has modulus one on that support.

For integral $`z`$, apply the [residue-character evaluation formula](grh_prim_add_char_reduction.md) to the integral adele $`\sum_{i,j}U_{ji}e_Dz_{ij}`$. The commutator phase is then $`C_t(\mathrm{red}(e_Dz))=C_t(\mathrm{red}z)`$, since [multiplying an integral adele](grh_modulus_reduction_idem_mul.md) by $`e_D`$ preserves its reduction. This phase is the only factor depending on $`t`$. Its average is one if $`\mathrm{red}z=0`$ and zero otherwise. Indeed, for a nonzero entry of $`\mathrm{red}z`$, [primitivity of the residue character](grh_is_primitive_prim_add_char.md) gives a matrix supported in the transposed entry at which the character of $`t`$ is nontrivial. Translating the finite sum by that matrix forces it to vanish.

Thus every surviving $`z_{ij}`$ is integral with zero reduction. The hypothesis on $`c`$ gives $`c\alpha z_{ij}\in\widehat{\mathcal O}_E`$ for every entry. Since $`c\alpha z`$ is the finite component of $`(XA)^{-1}\iota(cy)`$, this puts $`cy`$ in the [base lattice](../definitions/grh_base_lattice.md) of $`L`$. By [bilinearity of the kernel](grh_mod_kernel_bilin_apply.md), the averaged product is $`\theta^{\mathrm{mod}}[\Psi,Q](g(u,1),h(u',1))`$. At $`y=0`$ the phase and vacuum coefficient are both one and the real translation is the identity, giving the term $`\langle v,v'\rangle`$.

In the [adelic coordinates at the frame](../definitions/grh_vec_at_point.md) of $`L`$, the [archimedean Fock coordinates](../definitions/grh_real_coord.md) are $`Y(y)_w=\sqrt{2\pi\mathrm{Im}\Phi_w(\jmath)}\,\xi_w`$. If $`cy`$ is a nonzero base-lattice vector, its [archimedean coordinate norm](../definitions/grh_arch_coords.md) is [at least](grh_first_minimum_le.md) $`\lambda_L`$. At each $`w`$, those coordinates are $`\Phi_w(c)`$ times the corresponding unscaled coordinates of $`y`$. The hypothesis on $`m`$ therefore bounds their combined Euclidean norm above by $`(\lambda_L/m)\|Y(y)\|_2`$. By [positivity](grh_first_minimum_pos.md) of $`\lambda_L`$, this gives $`\|Y(y)\|_2\ge m`$. For distinct such vectors $`y,z`$, the vector $`c(y-z)`$ is nonzero and belongs to the base lattice. Applying the same bound to $`y-z`$ gives $`\|Y(y)-Y(z)\|_2\ge m`$.

Put $`k=|\Phi_E\times n'\times n|`$. The coordinate space has real dimension $`2k\le 2q-2`$. For $`R\ge m`$, let $`N(R)`$ count the nonzero $`y`$ with $`cy`$ in the base lattice and $`\|Y(y)\|_2\le R`$. The open balls of radius $`m/2`$ about these points $`Y(y)`$ are disjoint and lie in the ball of radius $`R+m/2`$ about zero. Comparing volumes gives $`N(R)\le (1+2R/m)^{2k}\le (3R/m)^{2k}`$. Every such nonzero lattice point has $`\|Y(y)\|_2\ge m`$, so applying Tonelli's theorem to $`\|Y(y)\|_2^{-2q}=\int_{\|Y(y)\|_2}^\infty 2qR^{-2q-1}\,dR`$ gives
```math
\sum_{\substack{y\ne 0\\ cy\in L_{\mathrm{base}}}}\|Y(y)\|_2^{-2q}
=\int_m^\infty 2qN(R)R^{-2q-1}\,dR
\le \frac{q}{q-k}\,3^{2k}m^{-2q},
```
where $`L_{\mathrm{base}}`$ denotes the base lattice of $`L`$. Since $`k\le q-1`$ and $`q\le 2^{q-1}`$, the numerical factor is at most $`18^{q-1}\le 5^{2q}`$. Thus the series converges with sum at most $`(5/m)^{2q}`$.

Let $`\sigma`$ be the [archimedean action on the Hom coordinates](../definitions/grh_pair_hom_inf.md) of $`(u,u')`$. The scalar relating $`v'`$ to the untwisted real Weil vector $`\omega_\infty(\sigma)v`$ is $`\prod_w(\det u'_w)^{\gamma_w}(\det u_w)^{-\gamma'_w}`$. Each determinant has modulus one by preservation of its nonsingular Hermitian form. Thus the scalar drops out of the absolute value. To bound each surviving nonzero coefficient directly, fix a surviving nonzero term and put $`Y=Y(y)`$, so $`\|Y\|_2\ge m>0`$. Write $`\mu`$ for normalized Lebesgue measure on the $`k`$ complex coordinates and, for each $`a\in\mathbb C^k`$, set $`b=Y+\sigma a`$. The additive group $`\mathbb C^k`$ is second-countable and carries its Borel $`\sigma`$-algebra and normalized Lebesgue measure $`\mu`$. Applying [vacuum-model completeness, part 1](grh_weil_model_complete_schwartz_bruhat.md) to the Gaussian vacuum on this group gives completeness of the Fock model in its $`L^1(\mu)`$ norm. The [Weil integral](../definitions/grh_real_weil.md) uses the representation $`a\mapsto\varrho_\infty(\sigma a)`$, which satisfies the Heisenberg law because $`\sigma`$ preserves the sign form and hence its bicharacter $`\beta`$. On the second-countable Borel group $`\mathbb C^k`$ with this bicharacter and normalized Lebesgue measure $`\mu`$, [part 1 of the vacuum-model completeness lemma](grh_weil_model_complete_schwartz_bruhat.md) gives completeness of the Gaussian model in its $`L^1(\mu)`$ norm. Since the target $`\mathbb C`$ is also complete, we may [pass the continuous linear functional](grh_map_integrated_eq_integral.md) $`w\mapsto\langle v,\varrho_\infty(Y)w\rangle`$ through the integrated action on the Gaussian vacuum $`\varphi^\circ_\infty`$. The two Heisenberg translations compose to $`\varrho_\infty(b)`$ times a phase of modulus one. Since $`\varrho_\infty(b)\varphi^\circ_\infty(x)=\beta(b,x)\varphi^\circ_\infty(x-b)`$ has conjugate $`\beta(x,b)\varphi^\circ_\infty(b-x)`$, the reproducing identity in the Fock space gives $`\langle\varrho_\infty(b)\varphi^\circ_\infty,v\rangle=v(b)`$, so [conjugate symmetry](grh_conj_model_inner.md) gives $`\langle v,\varrho_\infty(b)\varphi^\circ_\infty\rangle=\overline{v(b)}`$. Thus the modulus of the coefficient is at most
```math
|\det D|\int |v(a)v(b)|\,d\mu(a),
```
where $`D`$ is the negative-sign principal block of $`\sigma`$. Since $`\sigma`$ preserves the diagonal sign form, $`|\det\sigma|=1`$. Hence $`a\mapsto b=Y+\sigma a`$ preserves $`\mu`$, and the largest singular value $`\|\sigma\|`$ is at least one because $`k\ge1`$. The compression $`D`$ has size $`k_-\le k`$ and singular values at most $`\|\sigma\|`$, so $`|\det D|\le\|\sigma\|^{k_-}\le\|\sigma\|^k`$ (including the empty block case $`\det D=1`$).

Set $`A=d+k>0`$ and $`r=\sqrt{1+q/A}`$. By the [pointwise formula for the polynomial vector](grh_poly_vector_apply.md) and degree-$`d`$ homogeneity of $`Q`$ under real scaling,
```math
|v(x)|=r^d\exp\!\left(-\frac{q\|x\|_2^2}{2(A+q)}\right)|v(x/r)|.
```
Put $`t=(\|a\|_2^2+\|b\|_2^2)/(2(A+q))`$. From $`Y=b-\sigma a`$ and $`\|\sigma\|\ge1`$ we get $`\|Y\|_2\le\|b\|_2+\|\sigma\|\|a\|_2\le\|\sigma\|(\|a\|_2+\|b\|_2)`$, hence $`\|Y\|_2^2\le 2\|\sigma\|^2(\|a\|_2^2+\|b\|_2^2)=4(A+q)\|\sigma\|^2 t`$. Applying the scaling identity at $`a,b`$, then using $`t e^{-t}\le e^{-1}`$ and $`2xy\le x^2+y^2`$, gives
```math
\|Y\|_2^{2q}|v(a)v(b)|
\le [4(A+q)\|\sigma\|^2]^q e^{-q}r^{2d}
\frac{|v(a/r)|^2+|v(b/r)|^2}{2}.
```
Since $`v`$ is a polynomial times the Gaussian, $`v\in L^2(\mu)`$ with $`\langle v,v\rangle=\int|v(x)|^2\,d\mu(x)=\|\langle v,v\rangle\|\ge0`$, and both squared terms on the right are integrable with integral $`r^{2k}\langle v,v\rangle`$ by the measure-preserving change $`a\mapsto b`$ and dilation in real dimension $`2k`$. Since $`r^{2(d+k)}=(1+q/A)^A\le e^q`$, integrating, multiplying by $`|\det D|\le\|\sigma\|^k`$, and dividing by $`\|Y\|_2^{2q}`$ bounds each surviving nonzero term in absolute value by
```math
\|\sigma\|^{k+2q}\,\|\langle v,v\rangle\|\,[4(d+k+q)]^q\,\|Y(y)\|_2^{-2q}.
```
The action is block diagonal in $`w`$, and the norm of $`Z\mapsto u'_w Z u_w^{-1}`$ is at most $`\|u'_w\|\|u_w\|`$, since $`\|u_w^{-1}\|=\|u_w\|`$ for the diagonal sign form. Hence $`\|\sigma\|\le M(u')M(u)`$. Both maximum norms are [at least one](grh_one_le_max_op_norm.md) because the two index sets are nonempty. Summing the bound and using $`k< q`$ gives the stated exponent $`3q`$ and the factor $`[4(d+k+q)]^q(5/m)^{2q}\le[100(d+2q)/m^2]^q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/SparseThetaSum.lean#L133-L171)

```lean
lemma norm_modKernel_sub_realInner_le [WeilData E] {a b γ γ' ψ ψ' 𝔪 g} (ha : a.HasWeight γ ψ) (hb :
  b.HasWeight γ' ψ') {c : E} (c0 : c ≠ 0) (hc : ∀ z, 𝔪.reduction z = 0 → ↑c * (α.1 * ↑z) ∈ Ô E) h m
  q (m0 : 0 < m) (hm : ∀ w, m * ‖Φ w c‖ ≤ √(2 * .pi * (Φ w j).im) * ((S.move g).hom (T.move
  h)).firstMinimum) (hq : Fintype.card (InfinitePlace E × n' × n) < q) Q {v} (hv : v = polyVector _
  Q) (d : ℕ) (hQ : ∀ (c : ℝ) x, Q.eval (c • x) = c ^ d * Q.eval x) : ∃ Ψ, ∀ u u', ‖modKernel S T a b
  𝔪 Ψ Q (g * (u, 1)) (h * (u', 1)) - realInner v (realPairWeil γ γ' (u, u') v)‖ ≤ maxOpNorm u' ^
  (3 * q) * (100 * (d + 2 * q) / m ^ 2) ^ q * ‖realInner v v‖ * maxOpNorm u ^ (3 * q) := by
  use 𝔼 t, conj (modKernel S T a b 𝔪 (traceChar t) Q g h) • traceChar t, fun u u' ↦ ?_
  let L := (S.hom T).move (G.onHom (g, h))
  rw [show hom .. = L by simp [L, move, hom, Units.ext_iff, mul_kronecker_mul, G.onHom]] at hm
  have A (y : {y | c • y ∈ L.baseLattice ∧ y ≠ 0}) : m ≤ ‖WithLp.toLp 2
    (realCoord (L.vecAtPoint y))‖ := by grw [← mul_le_mul_iff_right₀ L.firstMinimum_pos,
    ← norm_smul_of_nonneg, firstMinimum_le y.2.1, mul_comm, ← norm_smul_of_nonneg] <;> simp [*,
    abs_of_nonneg, archCoords, val_scaleIdele_fst, ← mul_assoc, ← mul_rotate √_, y.2.2]; grw [hm]
  have ⟨p, r⟩ := tsum_inv_pow_le_of_separated (n := 2 * q) m0 (fun y z h ↦ by simpa [sub_div]
    using (A ⟨y - z, by grind [smul_sub, sub_mem]⟩)) A (by simp_all; omega)
  have h4 :=
    (hasSum_sum (s := ⊤) fun t _ ↦ let φ := ω _ (G.onHom (g, h)) ∘ modDatum S T 𝔪 (traceChar t)
    hasSum_dataInner _ (φ (realPairWeil γ γ' (u, u') v)) (φ v)).mul_left
    (Fintype.card (Matrix n n' 𝔪.ResRing) : ℂ)⁻¹
  simp [dataInner_omega_left, ω_ϱ, rep_apply_apply, dataInner_traceChar, finCoord, ← Finset.sum_mul,
    sum_addChar_trace_mul, Modulus.isPrimitive_primAddChar, ← ext_iff] at h4
  refine ((((hasSum_subtype_iff_of_support_subset ?_).2 (hasSum_ite_sub_hasSum h4
    0)).norm_le_of_bounded (p.hasSum.mul_left _) fun y ↦ .trans ?_ (norm_realInner_realHeisOp_le
    (pairHomInf (u, u')) hv hQ le_rfl (by simp) (m0.trans_le (A y)))).trans' ?_).trans ?_
  simp_intro y h
  simpa [L, baseLattice] using
    (hc _ <| (𝔪.reduction_idem_mul ⟨_, h.2.1 _ _⟩).symm.trans <| h.2.2.1.2 · ·)
  simp; split_ifs <;> simp [L, realPairWeil]
  rw [← modKernelBilin_apply]; simp [modKernel, pairTheta, ← mk_mul_mk, mul_comm (conj _),
    modDatum, *, pairWeil_integrated,
    Finset.expect, NNRat.smul_def, ← ZeroMemClass.zero_def, realCoord.eq_unfold, ← Pi.zero_def]
  simp [pairWeil, mul_mul_mul_comm _ _ (_ * _), ← coe_inv_eq_conj, mul_mul_mul_comm _ _⁻¹]
  nth_grw 1 [Complex.re_le_norm, r, hq, hq, pow_mul, mul_assoc,
    ← mul_pow, show ‖(pairHomInf _).1.1‖ ≤ maxOpNorm u * _ from
    (NonUnitalStarAlgHom.norm_apply_le ({ blockMatrix with .. } : _ →⋆ₙₐ[ℂ] Matrix (InfinitePlace E
    × n' × n) _ _) _).trans ((pi_norm_le_iff_of_nonempty _).2 fun w ↦ (norm_pairHom_le ..).trans (by
    gcongr <;> apply norm_le_pi_norm _ w))] <;> simp [U.one_le_norm, submatrix_smul, star]
  linear_combination
```
