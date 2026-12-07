---
type: lemma
title: "Determinant twists of the row and column Weil actions form an oscillator pair"
status: draft
source:
  kind: note
depends_on: [grh_is_derived_action_det_twist, grh_is_unitary_rep_det_twist, grh_swap_osc_rows_e, grh_gap_real_inner_det_twist_pos]
uses_definitions: [grh_oscillator_pair, grh_det_twist, grh_weil_deriv, grh_fock_space, grh_real_weil, grh_fock_dual_pair_std, grh_real_inner, grh_poly_vector, grh_osc_rows, grh_is_unitary_rep_2, grh_raise_op, grh_lower_op, grh_exp_u_2, grh_oscillator_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "oscillatorPair_detTwist"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "141-149"
  statement_hash: "7c84fc2af848"
  proof_hash: "6963d9be02c2"
---

## Statement

Let $`R`$ and $`C`$ be finite index sets, possibly empty, let $`\varepsilon:R\to\{\pm1\}`$ and $`\varepsilon':C\to\{\pm1\}`$ be sign functions, and let $`\gamma,\gamma'\in\mathbb Z`$. For a sign function $`s`$, let $`J_s=\mathrm{diag}(s)`$ and let $`U(s)`$ be the group of invertible complex matrices $`z`$ satisfying $`z^*J_sz=J_s`$. Put $`I=R\times C`$ and $`\eta_{rc}=\varepsilon_r\varepsilon'_c`$. Write $`\mathcal F_\eta`$ for the $`L^1`$ [Fock model](../definitions/grh_fock_space.md) and $`\omega^\infty_\eta`$ for its [Weil representation](../definitions/grh_real_weil.md). With $`I_R`$ and $`I_C`$ denoting the identity matrices, set

```math
\pi_R(h)=(\det h)^\gamma\,\omega^\infty_\eta(h\otimes I_C),\qquad
\pi_C(g)=(\det g)^{\gamma'}\,\omega^\infty_\eta\bigl(I_R\otimes(g^{-1})^{\mathsf T}\bigr)
```

for $`h\in U(\varepsilon)`$ and $`g\in U(\varepsilon')`$. Then $`(\pi_R,\pi_C)`$ is an [oscillator pair](../definitions/grh_oscillator_pair.md) for the [standard Fock dual pair](../definitions/grh_fock_dual_pair_std.md) $`T=T^{\mathrm{std}}_{\gamma,\gamma'}`$, whose sign is $`1`$, whose row and column constants are $`\gamma`$ and $`\gamma'+|R|`$, and whose variable indexing is the identity on $`I`$.

Explicitly, $`\pi_R(h)`$ and $`\pi_C(g)`$ commute for every $`h,g`$. Each action $`\pi`$ is strongly continuous and preserves the bounded positive-definite Hermitian [form](../definitions/grh_real_inner.md) $`\langle\cdot,\cdot\rangle_{\mathcal F}`$. For each action there is a real constant $`K`$ such that $`\|\pi(z)\|\le K\|z\|^{|I|}`$ for every $`z`$ in its group, where the operator norm on the left is taken for the $`L^1`$ Fock norm and the matrix norm on the right is the Euclidean operator norm.

Write $`v_P`$ for the [Fock vector](../definitions/grh_poly_vector.md) of a complex polynomial $`P`$ in the variables indexed by $`I`$, for the signs $`\eta`$. On the row side use $`s=\varepsilon`$ and the [row oscillator action](../definitions/grh_osc_rows.md) $`\rho=\rho_T`$, and on the column side use $`s=\varepsilon'`$ and $`\rho=\rho_{T^{\mathrm{swap}}}`$. For each side, every complex matrix $`Y`$ indexed by the domain of $`s`$ and satisfying $`Y^*J_s+J_sY=0`$, and every polynomial $`P`$, one has

```math
\left.\frac{d}{dt}\right|_{t=0}\pi(e^{tY})v_P=v_{\rho(Y)P},
```

where $`t\in\mathbb R`$ and the derivative is taken in the $`L^1`$ norm. Finally, for each side, every nonzero polynomial $`P`$ harmonic for that side and every positive-definite $`z`$ in the corresponding group satisfy $`\langle v_P,\pi(z)v_P\rangle_{\mathcal F}\in\mathbb R_{>0}`$. Row harmonicity means $`\partial_{ac}\partial_{bc}P=0`$ for all $`a,b\in R`$ and $`c\in C`$ with $`\varepsilon_a\ne\varepsilon_b`$. Column harmonicity means $`\partial_{ra}\partial_{rb}P=0`$ for all $`a,b\in C`$ and $`r\in R`$ with $`\varepsilon'_a\ne\varepsilon'_b`$.

## Proof

The Kronecker homomorphism $`\rho^{\mathbb C}_{\mathrm{Hom}}`$ sends $`(g,h)`$ to $`h\otimes(g^{-1})^{\mathsf T}`$ in $`U(\eta)`$, acting on $`R\times C`$ matrices by $`x\mapsto hxg^{-1}`$. Its restrictions to $`(1,h)`$ and $`(g,1)`$ are $`f_R(h)=h\otimes I_C`$ and $`f_C(g)=I_R\otimes(g^{-1})^{\mathsf T}`$. By definition, their [determinant twists](../definitions/grh_det_twist.md) are precisely $`\pi_R`$ and $`\pi_C`$. The elements $`(1,h)`$ and $`(g,1)`$ commute in the product group, hence their images commute under $`\rho^{\mathbb C}_{\mathrm{Hom}}`$ and under the Weil homomorphism. Scalar multiplication by the determinant powers preserves commutation.

The matrix entries of $`f_R`$ are continuous. The identity $`g^{-1}=J_{\varepsilon'}g^*J_{\varepsilon'}`$, which follows from $`g^*J_{\varepsilon'}g=J_{\varepsilon'}`$ and $`J_{\varepsilon'}^2=I_C`$, gives the same conclusion for $`f_C`$. By continuity of maps into the unitary group via their matrix entries, both maps are continuous into $`U(\eta)`$. Applying the norm bound for $`\rho^{\mathbb C}_{\mathrm{Hom}}`$ to $`(1,h)`$ and $`(g,1)`$ gives

```math
\|f_R(h)\|\le \|I_C\|\,\|h\|,\qquad
\|f_C(g)\|\le \|I_R\|\,\|g\|.
```

Thus [the unitarity criterion for determinant twists](grh_is_unitary_rep_det_twist.md) applies to each twist with target index set $`I`$. It shows that each twist is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ with growth exponent $`|I|`$, including strong continuity, invariance of $`\langle\cdot,\cdot\rangle_{\mathcal F}`$, its Hermitian symmetry and positive definiteness, and the asserted growth bound with exponent $`|I|`$.

For the derivatives, let $`R_i`$ and $`L_i`$ denote the [raising operator](../definitions/grh_raise_op.md) and the [lowering operator](../definitions/grh_lower_op.md) for the original Fock signs $`\eta`$. For $`\eta_i=1`$ these are multiplication by the $`i`$th variable and differentiation in that variable, respectively. For $`\eta_i=-1`$ they are minus differentiation and multiplication by the variable, respectively. Products of operators denote composition, and the [Weil derivative](../definitions/grh_weil_deriv.md) is the complex-linear map

```math
d\omega_\eta(M)=\sum_{i,j\in I}M_{ij}R_iL_j.
```

For a twist of exponent $`k`$ along $`f`$, [the derived action of the determinant-twisted Weil representation](grh_is_derived_action_det_twist.md) gives the desired derivative if a complex-linear matrix map $`F`$ and a sign $`c`$ satisfy $`f(e^Y)=cF(e^{cY})`$ on the underlying matrices for every $`Y`$ in the source Lie algebra, and if $`\rho(X)=d\omega_\eta(F(X))+k\mathrm{tr}(X)\mathrm{Id}`$ for every complex matrix $`X`$ of the source size. Here the underlying matrix of the [group exponential](../definitions/grh_exp_u_2.md) $`\exp Y\in U(J_s)`$ is the matrix exponential $`e^Y`$.

For the rows, take $`F_R(X)=X\otimes I_C`$ and $`c=1`$. Then $`f_R(e^Y)=F_R(e^Y)`$. For a row matrix unit $`E_{ab}`$, the entry of $`F_R(E_{ab})`$ at $`((r,i),(s,j))`$ is $`\delta_{ra}\delta_{sb}\delta_{ij}`$. Consequently,

```math
d\omega_\eta(F_R(E_{ab}))+\gamma\mathrm{tr}(E_{ab})\mathrm{Id}
=\sum_{j\in C} R_{(a,j)}L_{(b,j)}+\gamma\delta_{ab}\mathrm{Id}.
```

This is $`\rho_T(E_{ab})`$, since the sign coefficient in the definition of $`\rho_T`$ equals $`1`$ for every $`a,b`$ when the sign $`\sigma`$ of $`T`$ is $`1`$. The matrix units span the matrix space, so the operator identity extends by linearity.

For the columns, take $`F_C(X)=-I_R\otimes X^{\mathsf T}`$ and $`c=-1`$. Since $`(e^Y)^{-1}=e^{-Y}`$, one has $`f_C(e^Y)=-F_C(e^{-Y})`$. Transposition sends the column matrix unit $`E_{ab}`$ to $`E_{ba}`$, and $`I_R`$ forces equality of the row indices. It follows that

```math
d\omega_\eta(F_C(E_{ab}))+\gamma'\mathrm{tr}(E_{ab})\mathrm{Id}
=-\sum_{r\in R}R_{(r,b)}L_{(r,a)}+\gamma'\delta_{ab}\mathrm{Id}.
```

By [the formula for the swapped row oscillator action on matrix units](grh_swap_osc_rows_e.md), $`\rho_{T^{\mathrm{swap}}}(E_{ab})`$ is

```math
-\sum_{r\in R}L_{(r,a)}R_{(r,b)}+(\gamma'+|R|)\delta_{ab}\mathrm{Id}.
```

The sign coefficient in this formula is $`1`$ because the sign $`\sigma`$ of $`T`$ is $`1`$. By the canonical commutation relations, $`L_{(r,a)}R_{(r,b)}=R_{(r,b)}L_{(r,a)}+\delta_{ab}\mathrm{Id}`$. The negative sum thus contributes $`-|R|\delta_{ab}\mathrm{Id}`$ upon reordering, leaving the constant $`\gamma'\delta_{ab}\mathrm{Id}`$. This proves the column operator identity on matrix units and hence on all column matrices. The span argument applies also to an empty matrix index set, for which the matrix space is zero. Applying [the derived action of the determinant-twisted Weil representation](grh_is_derived_action_det_twist.md) with the two verified choices gives both derivative properties.

For row positivity, let $`P`$ be nonzero and row harmonic, and let $`h\in U(\varepsilon)`$ be positive definite. Since the identity matrix is positive definite and the Kronecker product of positive-definite matrices is positive definite, $`f_R(h)=h\otimes I_C`$ is positive definite. Apply [the positivity criterion for the Fock form under determinant twists](grh_gap_real_inner_det_twist_pos.md) with $`d(r,c)=c`$. Entries between distinct fibers of $`d`$ vanish because the corresponding entries of $`I_C`$ are zero. Within a fixed column $`c`$, the condition $`\eta_{ac}\ne\eta_{bc}`$ is equivalent to $`\varepsilon_a\ne\varepsilon_b`$, since multiplication by $`\varepsilon'_c`$ is invertible. Row harmonicity gives the required mixed partial vanishing. The criterion yields $`\langle v_P,\pi_R(h)v_P\rangle_{\mathcal F}\in\mathbb R_{>0}`$.

For column positivity, let $`P`$ be nonzero and column harmonic, and let $`g\in U(\varepsilon')`$ be positive definite. Its inverse is Hermitian, and for every $`x\ne0`$ the quadratic form of $`g^{-1}`$ at $`x`$ equals that of $`g`$ at $`g^{-1}x\ne0`$, so $`g^{-1}`$ is positive definite. For a Hermitian positive-definite matrix $`M`$, the transpose $`M^{\mathsf T}=\overline M`$ is Hermitian and its quadratic form at $`x\ne0`$ is the complex conjugate of the quadratic form of $`M`$ at $`\bar x`$. The latter is strictly positive and real, so $`M^{\mathsf T}`$ is positive definite. Thus $`(g^{-1})^{\mathsf T}`$ is positive definite, and the Kronecker product gives the same for $`f_C(g)=I_R\otimes(g^{-1})^{\mathsf T}`$. Apply the same positivity criterion with $`d(r,c)=r`$. Entries between distinct row fibers vanish because of $`I_R`$. Within a fixed row $`r`$, $`\eta_{ra}\ne\eta_{rb}`$ is equivalent to $`\varepsilon'_a\ne\varepsilon'_b`$, so column harmonicity gives the required mixed partial vanishing. The criterion yields $`\langle v_P,\pi_C(g)v_P\rangle_{\mathcal F}\in\mathbb R_{>0}`$. The unitarity, derivative, and positivity properties show that $`\pi_R`$ is an [oscillator representation](../definitions/grh_oscillator_rep.md) for $`T`$ and $`\pi_C`$ is one for $`T^{\mathrm{swap}}`$; together with commutation, $`(\pi_R,\pi_C)`$ is an oscillator pair for $`T`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/OscillatorPair.lean#L141-L149)

```lean
/-- On the Fock space of R×C matrices with signs ε_rε′_c, the representations h ↦ (det h)^γ
ω(x ↦ hx) of U(ε) and g ↦ (det g)^γ′ ω(x ↦ xg⁻¹) of U(ε′) form a `OscillatorPair` with σ = 1 and
constants γ, γ′ + |R| (`FockDualPair.std`). -/
lemma oscillatorPair_detTwist {γ'} : OscillatorPair (.std ε ε' γ γ') (detTwist ((pairHom ..).comp
  (.inr ..)) γ) (detTwist ((pairHom ..).comp (.inl ..)) γ') := by use ⟨isUnitaryRep_detTwist
  (norm_pairHom_le ..), isDerivedAction_detTwist (kroneckerBilinear.flip 1) 1 (ext_linearMap _ ?_)
  ?_, fun _ _ _ _ _ ↦ realInner_detTwist_pos (·.2) ?_⟩, ⟨isUnitaryRep_detTwist ((norm_pairHom_le
  ..).trans_eq (by ring)), isDerivedAction_detTwist (-kroneckerBilinear 1 ∘ₗ (transposeLinearEquiv
  ..).1) (-1) (ext_linearMap _ ?_) ?_, fun _ _ _ _ _ ↦ realInner_detTwist_pos (·.1) ?_⟩ <;> simp_all
  [swap_oscRows_E, weilDeriv, LinearMap.ext_ring_iff, commute_iff_eq, mul_comm, ← map_mul, exp_neg,
  PosDef.kronecker, PosDef.one, sum_prod_type, single_apply, ite_and] <;> aesop (add simp [oscRows,
  add_comm, DFunLike.ext_iff, smul_eq_C_mul])
```
