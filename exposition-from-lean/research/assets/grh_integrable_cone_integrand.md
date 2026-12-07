---
type: lemma
title: "Integrability and rapid decay for the cone integral"
status: draft
source:
  kind: note
depends_on: [grh_exists_weighted_norm_slice_le, grh_is_rapid_datum_integral, grh_weighted_norm_smul, grh_weighted_norm_real_weil_le, grh_is_rapid_datum_vac_vector, grh_gap_mixed_model, grh_tsum_line_term, grh_weil_model_complete_schwartz_bruhat, grh_integrable_of_compact_space]
uses_definitions: [grh_is_rapid_datum, grh_cone_integrand, grh_weighted_norm, grh_line_term_real, grh_real_multiplier, grh_weil_data, grh_space_2, grh_fock_space, grh_real_pair_weil, grh_vac_vector, grh_is_vacuum_heis_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integrable_coneIntegrand"
  module: "Lib.Weil.MixedModel.EquivariantCoefficients"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/EquivariantCoefficients.lean"
  lines: "37-61"
  statement_hash: "e46a644c6f15"
  proof_hash: "a04fc586171e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places. Let $`n,n',r,r'`$ be finite index sets with sign functions $`s,s',t,t'`$ on them, respectively, taking values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`W,W',V,V'`$ be the corresponding [Hermitian spaces with adelic frames](../definitions/grh_space_2.md). Fix splittings $`A`$ of $`W'`$ over $`W`$ and $`X`$ of $`V'`$ over $`V`$, both indexed by the one-element set. Assume both splittings are base-adapted, so their adelic frame columns are orthonormal at every infinite place and their finite entries are integral.

Write $`\mathcal F_E(s,t)`$ for the [Fock space](../definitions/grh_fock_space.md) on $`\mathbb C^{V_E^\infty\times(r\times n)}`$ with signs $`(w,i,j)\mapsto t(i)s(j)`$, and use $`\mathcal F_E(s',t')`$ for the analogous primed space. For a Fock vector $`u`$ on a coordinate set $`J`$, let the [weighted norm](../definitions/grh_weighted_norm.md) $`\|u\|_{(N)}`$ be the extended nonnegative integral of $`(1+\|y\|_\infty)^N|u(y)|`$ on $`\mathbb C^J`$ against Lebesgue measure divided by $`\pi^{|J|}`$. We say that $`u`$ is [rapid](../definitions/grh_is_rapid_datum.md) if $`\|u\|_{(N)}<\infty`$ for every $`N\in\mathbb N`$.

Fix $`\mu:V_E^\infty\to\mathbb Z`$ and $`\beta\in\{\mathrm{false},\mathrm{true}\}`$. Let $`\sigma\in\mathbb R`$ satisfy $`\sigma\ge 1`$ and let $`v\in\mathcal F_E(s',t')`$ be rapid. Let $`K=K_\infty K_0`$ be the maximal compact subgroup for $`t'`$ and $`T=(V_E^\infty\to\mathbb C)^\times=(\mathbb C^\times)^{V_E^\infty}`$. Here $`K`$ consists of the elements of the standard adelic unitary group for $`t'`$ that are ordinary unitary matrices at infinity and stabilize the standard integral lattice at the finite places. Let $`\nu`$ be the product of the Haar measures on $`K`$ and $`T`$. Write $`k_\infty`$ for the archimedean component of $`k\in K`$, $`L^\beta_{A,X,\infty}(a)`$ for the [archimedean line-term operator](../definitions/grh_line_term_real.md), the real mixed-model slice operator, and $`\omega^\infty_{\gamma,0}`$ for the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md) with weights $`\gamma(w)=\lfloor |n'|/2\rfloor-\mu(w)`$ and $`0`$. The division by two here is natural-number division before the cast to an integer. Let $`F:K\times T\to\mathcal F_E(s,t)`$ be the [cone integrand](../definitions/grh_cone_integrand.md) $`F(k,a)=F^{\mathrm{cone}}_{\beta,\sigma}(v;k,a)`$, given by

```math
F(k,a)=\left(\prod_{w\in V_E^\infty}\left(\frac{a_w}{|a_w|}\right)^{2\mu(w)}\right)\left(\prod_{w\in V_E^\infty}|a_w|^2\right)^\sigma L^\beta_{A,X,\infty}(a)\bigl(\omega^\infty_{\gamma,0}(1,k_\infty)v\bigr).
```

Then $`F`$ is integrable with respect to $`\nu`$, its Bochner integral is rapid, and for every $`N\in\mathbb N`$ there exists a real-valued $`\nu`$-integrable function $`\phi`$ on $`K\times T`$ such that $`\|F(p)\|_{(N)}\le |\phi(p)|`$ for every $`p\in K\times T`$, with the right side viewed in $`[0,\infty]`$.

## Proof

Let $`h`$ be the adapted splitting and change of basis selected in [Poisson summation for the two line terms](grh_tsum_line_term.md) for $`A,X,\beta`$, and let $`\mathcal M^{\mathrm{mix}}_h`$ be [its mixed Schrödinger–Fock model](grh_gap_mixed_model.md), with slice $`S_h`$. The definition of $`L^\beta_{A,X,\infty}`$ gives $`L^\beta_{A,X,\infty}(a)u=S_h(a^\sharp)u`$, where $`a^\sharp`$ places $`a_w`$ in the distinguished final coordinate at each $`w`$ and is zero in every other coordinate. Thus, with $`R=\max_{w\in V_E^\infty}|a_w|`$, one has $`\|a^\sharp\|_\infty=R`$.

The map $`(k,a)\mapsto F(k,a)`$ is continuous in the Fock norm. Indeed, the projections to $`k_\infty`$ and to the complex coordinates $`a_w`$ are continuous, and every $`a_w`$ is nonzero. The phase factors and the positive real power in the scalar defining $`F`$ are therefore continuous. To see that $`k\mapsto\omega^\infty_{\gamma,0}(1,k_\infty)v`$ is continuous in the Fock norm, put $`I'=V_E^\infty\times(r'\times n')`$ with sign function $`\varepsilon'(w,i,j)=t'(i)s'(j)`$, normalized Lebesgue measure $`\mu_{I'}`$, Gaussian [vacuum vector](../definitions/grh_vac_vector.md) $`\varphi^\circ_{\varepsilon'}`$, and [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md) $`\varrho_{\varepsilon'}`$ on $`\mathcal F_E(s',t')`$, and let $`Q(k)=\rho_{\mathrm{Hom},\infty}(1,k_\infty)\in U(J_{\varepsilon'})`$ be the block-diagonal matrix acting at each $`w\in V_E^\infty`$ by $`z_w\mapsto k_{\infty,w}z_w`$. By the definition of the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md),

```math
\omega^\infty_{\gamma,0}(1,k_\infty)v
=\left(\prod_{w\in V_E^\infty}\det(k_{\infty,w})^{\gamma(w)}\right)\Delta_\infty\bigl(Q(k)\bigr)\int_{\mathbb C^{I'}} v(y)\,\varrho_{\varepsilon'}(Q(k)y)\varphi^\circ_{\varepsilon'}\,d\mu_{I'}(y),
```

where $`\Delta_\infty(Q(k))`$ is the [real multiplier](../definitions/grh_real_multiplier.md). Consider the integral $`I(u)=\int_{\mathbb C^{I'}} v(y)\,\varrho_{\varepsilon'}(uy)\varphi^\circ_{\varepsilon'}\,d\mu_{I'}(y)`$ for $`u\in U(J_{\varepsilon'})`$. The group $`U(J_{\varepsilon'})`$ is metrizable (hence first countable) as a subspace of finite-dimensional complex matrices. For each fixed $`u`$, the integrand $`y\mapsto v(y)\,\varrho_{\varepsilon'}(uy)\varphi^\circ_{\varepsilon'}`$ is $`\mu_{I'}`$-almost-everywhere strongly measurable, since $`v`$ is $`\mu_{I'}`$-integrable and $`y\mapsto\varrho_{\varepsilon'}(uy)\varphi^\circ_{\varepsilon'}`$ is continuous on the second-countable space $`\mathbb C^{I'}`$ by continuity of matrix multiplication and the joint continuity of $`\varrho_{\varepsilon'}`$. For each fixed $`y\in\mathbb C^{I'}`$, the map $`u\mapsto v(y)\,\varrho_{\varepsilon'}(uy)\varphi^\circ_{\varepsilon'}`$ is norm-continuous in $`u`$ by continuity of $`u\mapsto uy`$ and of the Heisenberg orbit $`z\mapsto\varrho_{\varepsilon'}(z)\varphi^\circ_{\varepsilon'}`$. Because each Heisenberg operator $`\varrho_{\varepsilon'}(uy)`$ preserves the Fock $`L^1(\mu_{I'})`$ norm,

```math
\bigl\|v(y)\,\varrho_{\varepsilon'}(uy)\varphi^\circ_{\varepsilon'}\bigr\|_1
=|v(y)|\,\|\varphi^\circ_{\varepsilon'}\|_1
```

for all $`u\in U(J_{\varepsilon'})`$ and $`y\in\mathbb C^{I'}`$, giving an integrable dominating bound independent of $`u`$ since $`v`$ and $`\varphi^\circ_{\varepsilon'}`$ are $`\mu_{I'}`$-integrable. Since $`\mathcal F_E(s',t')`$ is a Banach space by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), Bochner dominated convergence implies that $`u\mapsto I(u)`$ is norm-continuous on $`U(J_{\varepsilon'})`$. Moreover, $`k\mapsto Q(k)`$ is continuous from $`K`$ to $`U(J_{\varepsilon'})`$ by its block-diagonal Kronecker product formula, so $`k\mapsto I(Q(k))`$ is continuous. The multiplier $`\Delta_\infty(Q(k))`$ is continuous in $`k`$ as the complex conjugate of the determinant of a principal block of $`Q(k)`$, and each $`\det(k_{\infty,w})`$ is continuous and nonzero (as $`k_{\infty,w}`$ is unitary), so the determinant twist $`\prod_{w\in V_E^\infty}\det(k_{\infty,w})^{\gamma(w)}`$ is continuous in $`k`$. Multiplying by these continuous scalars shows that $`k\mapsto\omega^\infty_{\gamma,0}(1,k_\infty)v`$ is norm-continuous. For the slice, the construction of $`\mathcal M^{\mathrm{mix}}_h`$ writes its action on $`u`$ as $`B(\varrho_{\varepsilon'}(Pa^\sharp)u)`$, where $`P`$ is the fixed complex matrix of its first frame and $`B`$ is the fixed continuous linear map chosen in that construction. Since $`a\mapsto a^\sharp`$ is continuous and $`(z,u)\mapsto\varrho_{\varepsilon'}(z)u`$ is jointly continuous by the [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md), composing these maps proves continuity of $`F`$. Both domain factors are second countable: $`K`$ has the subspace topology from the adelic unitary group (whose archimedean factor lies in a finite-dimensional matrix space and whose finite factor lies in matrices over the restricted product of countably many second-countable local fields), and $`T`$ is a finite product of punctured complex planes. Hence the product $`\sigma`$-algebra coincides with the Borel $`\sigma`$-algebra on $`K\times T`$, and the continuous image is separable, so continuity gives $`\nu`$-almost-everywhere strong measurability. Also, $`\nu`$ is $`\sigma`$-finite, hence $`s`$-finite: Haar measure on $`K`$ is finite by compactness, and $`T`$ is a countable union of compact products of closed annuli, each of finite Haar measure.

Fix $`N\in\mathbb N`$, put $`d=|V_E^\infty|`$, set $`\ell=\lceil 2\sigma\rceil+2`$, and take $`M=d\ell`$. By the [uniform weighted moment bound for mixed Fock slices](grh_exists_weighted_norm_slice_le.md), there is a finite constant $`C\ge 0`$, depending on the model and on $`N,M`$, such that for every input vector $`u`$,

```math
\|L^\beta_{A,X,\infty}(a)u\|_{(N)}\le C(1+R)^{-M}\|u\|_{(N+M)}.
```

The division here uses the positive finite factor $`(1+R)^M`$. Let $`Q(k)=\rho_{\mathrm{Hom},\infty}(1,k_\infty)`$ be the block-diagonal matrix acting on the primed pair coordinates, and let $`\Delta_\infty(Q)`$ be its [real multiplier](../definitions/grh_real_multiplier.md), the conjugate determinant of its negative-sign principal block. The scalar determinant twist in the formula for $`\omega^\infty_{\gamma,0}`$ has modulus one, since every determinant in it is the determinant of a unitary matrix and so has modulus one, including when raised to a negative integer power. Applying [the absolute homogeneity of the weighted norm](grh_weighted_norm_smul.md) and [the weighted norm bound for the real Weil representation](grh_weighted_norm_real_weil_le.md) with $`q=N+M`$ gives

```math
\bigl\|\omega^\infty_{\gamma,0}(1,k_\infty)v\bigr\|_{(q)}
\le |\Delta_\infty(Q(k))|(1+\|Q(k)\|)^q \|\varphi^\circ_{\varepsilon'}\|_{(q)}\|v\|_{(q)},
```

where the matrix norm is the one in that bound and $`\varphi^\circ_{\varepsilon'}`$ is the Gaussian [vacuum vector](../definitions/grh_vac_vector.md) in the input Fock space, with $`\varepsilon'`$ its sign function. The vacuum moment is [finite](grh_is_rapid_datum_vac_vector.md) and the other moment is finite by hypothesis. The matrix $`Q(k)`$ depends continuously on $`k`$ by its block-diagonal Kronecker product formula. Its norm and the modulus of the principal-block determinant are continuous. Hence the right side is a finite nonnegative continuous function $`B_N(k)`$ on $`K`$.

Each phase $`a_w/|a_w|`$ has modulus one. The finite component of the archimedean idele in the cone integrand is the identity, so the idele norm $`\lvert\cdot\rvert_{\mathbb A}`$ gives exactly $`\prod_w|a_w|^2`$. Applying the absolute homogeneity of the weighted norm again and using the preceding two estimates gives

```math
\|F(k,a)\|_{(N)}\le C B_N(k)(1+R)^{-M}\prod_{w\in V_E^\infty}|a_w|^{2\sigma}.
```

For every $`x>0`$ one has $`x^{2\sigma}(1+(\log x)^2)\le 2(1+x)^\ell`$. For $`0< x\le 1`$, use $`x^{2\sigma}\le x^2`$ and $`-\log x=\log(1/x)\le 1/x`$ to bound the left side by $`x^2+1\le 2`$. For $`x\ge 1`$, use $`0\le\log x\le x`$ and $`2\sigma\le\lceil 2\sigma\rceil`$ to bound it by $`2x^{\lceil 2\sigma\rceil+2}`$. Applying the inequality to each $`|a_w|`$ gives a factor $`\prod_w(1+|a_w|)^\ell\le(1+R)^{d\ell}=(1+R)^M`$, which cancels the denominator. Consequently the real-valued function

```math
\phi_N(k,a)=2^d C B_N(k)\prod_{w\in V_E^\infty}\frac{1}{1+(\log|a_w|)^2}
```

is nonnegative and majorizes $`\|F(k,a)\|_{(N)}`$ at every point. The factor $`k\mapsto 2^d C B_N(k)`$ on $`K`$ is continuous and nonnegative on a compact group, hence integrable with respect to the finite Haar measure on $`K`$. For the factor on $`T=(\mathbb C^\times)^{V_E^\infty}`$, the map $`(r,u)\mapsto e^r u`$ is a topological group isomorphism from $`\mathbb R\times S^1`$ onto $`\mathbb C^\times`$ that pushes the product of Lebesgue measure on $`\mathbb R`$ and Haar measure on the compact circle $`S^1`$ forward to a Haar measure on $`\mathbb C^\times`$. By uniqueness of Haar measure on locally compact groups, the Haar measure on $`\mathbb C^\times`$ is a positive scalar multiple of this pushforward, and the Haar measure on $`T`$ is a positive scalar multiple of the product of the factor Haar measures on $`\mathbb C^\times`$. Since $`\log|e^r u|=r`$ and $`\int_{\mathbb R}(1+r^2)^{-1}\,dr=\pi<\infty`$, the continuous nonnegative function $`z\mapsto(1+(\log|z|)^2)^{-1}`$ is integrable on $`\mathbb C^\times`$, and by Tonelli's theorem the product $`a\mapsto\prod_{w\in V_E^\infty}(1+(\log|a_w|)^2)^{-1}`$ is integrable on $`T`$. Applying Tonelli's theorem once more to these two nonnegative continuous integrable factors gives integrability of $`\phi_N`$ for $`\nu`$.

For every $`N`$, monotonicity of the extended nonnegative integral now bounds $`\int^- \|F(p)\|_{(N)}\,d\nu(p)`$ by the finite integral of $`|\phi_N|`$. Applying [the criterion for integrability and rapidity under integrated Fock moment bounds](grh_is_rapid_datum_integral.md) to the almost-everywhere strongly measurable $`F`$ and these finite moment integrals proves both Bochner integrability and rapidity of the integral. The functions $`\phi_N`$ supply the required pointwise bounds.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/EquivariantCoefficients.lean#L37-L61)

```lean
/-- For adapted splittings A, X along isotropic lines, σ ≥ 1 and a rapid real datum v, the
integrand F of the cone integral is integrable, its integral is rapid, and for each N the
N-th moments of F are dominated by an integrable function. -/
lemma integrable_coneIntegrand β {σ} (h : 1 ≤ σ) {v} (hv : IsRapidDatum v) :
    let F := coneIntegrand A X μ β σ v; let ν := Measure.haar.prod .haar; Integrable F ν ∧
                IsRapidDatum (integral ν F) ∧ ∀ N, ∃ φ : _ → ℝ, Integrable φ ν ∧ ∀ p,
        weightedNorm N (F p) ≤ ‖φ p‖ₑ := by
  choose _ _ H using @MixedModel.exists_weightedNorm_slice_le
  refine and_rotate.1 ⟨?H, isRapidDatum_integral (Continuous.aestronglyMeasurable ?_)
    (?H · |>.elim fun _ ⟨i, H⟩ ↦ (i.2.trans_le' (lintegral_mono H)).ne)⟩
  refine' fun _ ↦ ⟨_, .symm ⟨fun (_, a) ↦ _,
    .mul_prod (integrable_of_compactSpace _) integrable_prod_inv_one_add_log_sq⟩⟩
  simp [coneIntegrand]
  grw [enorm_toReal, weightedNorm_smul, (?_ : ‖_‖ₑ ≤ _ ^ _ * _), mul_right_comm, lineTermReal, H,
    realPairWeil_apply_apply, weightedNorm_smul, weightedNorm_realWeil_le]
  simp [← toReal_le_toReal, mul_eq_top, toReal_add, ideleAbs]
  grw [abs_of_nonneg, ← finsetProd_rpow, pow_mul, ← Finset.prod_const, le_mul_inv_iff₀,
    ← Finset.prod_mul_distrib]
  gcongr; have := norm_nonneg (a.1 x)
  grw [← sub_add_cancel σ 1, rpow_add_one, mul_assoc, abs_of_pos, lt_one_add ‖_‖, Nat.le_ceil
    (σ - 1), Real.rpow_natCast, ← pow_mul, ← norm_le_pi_norm _ (x, .inr 0), pow_add _ _ 4]
  simp; gcongr
  nlinarith [mul_le_mul_of_nonneg_left (log_le_self this) this, self_sub_one_le_mul_log this]
  any_goals first | positivity | simp [mul_eq_top, *, hv _, isRapidDatum_vacVector _, le_abs,
    toReal_add, pairHomInf, realMultiplier] <;> fun_prop [kroneckerMap]
  obtain := continuous_pi_iff.1 ((@Units.continuous_val (_ → ℂ)).snd' (X := maxCompact E t'))
  unfold coneIntegrand lineTermReal IsAdapted.mixedModel ideleAbs; dsimp; fun_prop
    (disch := simp [h.trans'])
```
