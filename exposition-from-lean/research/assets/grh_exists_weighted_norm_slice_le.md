---
type: lemma
title: "Uniform weighted moment bound for mixed Fock slices"
status: draft
source:
  kind: note
depends_on: [lib_complex_gaussian_integral_accretive, grh_weighted_norm_integral_le, grh_lintegral_weighted_norm_smul_le, grh_weighted_norm_smul, grh_weighted_norm_real_heis_op_le, grh_is_rapid_datum_vac_vector, grh_map_eq_integral, grh_weil_model_complete_schwartz_bruhat, grh_is_vacuum_continuous]
uses_definitions: [grh_mixed_model, grh_weighted_norm, grh_real_heis, grh_real_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "MixedModel.exists_weightedNorm_slice_le"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "143-156"
  statement_hash: "8c1cfca767a0"
  proof_hash: "12ecb58dee78"
---

## Statement

Let $`\iota,\iota'`$ and $`p`$ be finite index sets, let $`\varepsilon'\colon\iota'\to\{\pm1\}`$ and $`\varepsilon\colon\iota\to\{\pm1\}`$ be sign functions, and let $`h\in\mathrm{Mix}_p(\varepsilon',\varepsilon)`$ be a [mixed Schrödinger–Fock model](../definitions/grh_mixed_model.md). Write $`S_a=S_h(a)`$ for its slice at $`a\in\mathbb C^p`$, a continuous complex-linear map from $`\mathcal F_{\varepsilon'}`$ to $`\mathcal F_{\varepsilon}`$.

For a finite index set $`J`$, use the sup norm on $`\mathbb C^J`$, with norm zero on the zero-dimensional space, and let $`\mu_J=\pi^{-|J|}\,\mathrm{Leb}_{\mathbb C^J}`$. The Fock space $`\mathcal F_\eta`$ for signs $`\eta`$ on $`J`$ consists of the $`\mu_J`$-integrable functions $`f\colon\mathbb C^J\to\mathbb C`$ satisfying the pointwise identity
```math
f(x)=\int_{\mathbb C^J} f(y)\,\beta_\eta(y,x)\,e^{-\|x-y\|_2^2/2}\,d\mu_J(y)\qquad(x\in\mathbb C^J),
```
where $`\beta_\eta(y,x)=\exp((x^*J_\eta y-y^*J_\eta x)/2)`$ and $`J_\eta=\mathrm{diag}(\eta)`$. It carries the $`L^1(\mu_J)`$ norm. For $`k\in\mathbb N`$ and $`f\in\mathcal F_\eta`$, let
```math
\|f\|_{(k)}=\int_{\mathbb C^J}(1+\|y\|_\infty)^k |f(y)|\,d\mu_J(y)\in[0,\infty]
```
be the [weighted norm](../definitions/grh_weighted_norm.md), using the nonnegative integral.

For every $`N,M\in\mathbb N`$, there exists $`C\in[0,\infty)`$ such that for all $`a\in\mathbb C^p`$ and all $`v\in\mathcal F_{\varepsilon'}`$,
```math
(1+\|a\|_\infty)^M\|S_av\|_{(N)}
\le C\|v\|_{(N+M)}.
```
The inequality uses extended nonnegative arithmetic, with $`0\cdot\infty=0`$. It applies to every Fock vector, including those with infinite weighted norms.

## Proof

Write $`\varphi^\circ_{\varepsilon'}`$ and $`\varphi^\circ_\varepsilon`$ for the vacuum vectors in the source and target Fock spaces and $`\varrho_{\varepsilon'}`$ and $`\varrho_\varepsilon`$ for their respective Heisenberg operators. By the decomposition property required of a mixed model, choose matrices $`A,B\colon\mathbb C^{\iota'}\to\mathbb C^p`$ and $`W\colon\mathbb C^{\iota'}\to\mathbb C^\iota`$ such that $`y=L(Ay)+I(Wy)+K(By)`$ for every $`y\in\mathbb C^{\iota'}`$, where $`L,I,K`$ are the matrices of $`h`$. By the Heisenberg equivariance and vacuum properties required of a mixed model, for $`u=a+Ay`$ we have
```math
S_a\varrho_{\varepsilon'}(y)\varphi^\circ_{\varepsilon'}=\beta_{\mathbf 1}(a+u,By)\,e^{-\|u\|_2^2}\,\varrho_\varepsilon(Wy)\varphi^\circ_\varepsilon,
```
where $`\mathbf 1`$ is the all-positive sign function on $`p`$. Here $`u^*u=\|u\|_2^2`$ because the conjugated self-dot product equals the squared Euclidean norm. The factor $`\beta_{\mathbf 1}(a+u,By)`$ has modulus one, as every Heisenberg bicharacter does.

Fix $`N,M\in\mathbb N`$. For each $`a`$, set $`d_a=(1+\|a\|_\infty)^M`$ and let $`T_a=d_a S_a`$, a continuous complex-linear map. Define $`F_a(y)=T_a\varrho_{\varepsilon'}(y)\varphi^\circ_{\varepsilon'}`$. The [absolute homogeneity of the weighted norm](grh_weighted_norm_smul.md) and the [weighted norm bound for Heisenberg translations](grh_weighted_norm_real_heis_op_le.md) give
```math
\|F_a(y)\|_{(N)}
\le d_a e^{-\|u\|_2^2}(1+\|Wy\|_\infty)^N\|\varphi^\circ_\varepsilon\|_{(N)}.
```
Since $`a=u-Ay`$, the triangle inequality gives $`\|a\|_\infty\le\|u\|_\infty+\|Ay\|_\infty`$, hence $`1+\|a\|_\infty\le 1+\|u\|_\infty+\|Ay\|_\infty\le(1+\|u\|_\infty)(1+\|Ay\|_\infty)`$. Put $`r=\|u\|_\infty\ge0`$. Since $`1+r\le e^r`$, raising to the $`M`$-th power yields $`(1+r)^M\le e^{Mr}`$, including when $`M=0`$. Moreover $`r^2\le\|u\|_2^2=\sum_{j\in p}|u_j|^2`$ (with both sides zero when $`p`$ is empty), so $`e^{-\|u\|_2^2}\le e^{-\|u\|_2^2/2}\le e^{-r^2/2}`$. Completing the square gives $`Mr-r^2/2=M^2/2-(r-M)^2/2\le M^2/2\le M^2`$, so $`(1+r)^M e^{-\|u\|_2^2}\le e^{Mr-r^2/2}\le e^{M^2}`$. Combining this with the triangle bound yields
```math
d_a e^{-\|u\|_2^2}
\le (1+r)^M e^{-\|u\|_2^2}(1+\|Ay\|_\infty)^M
\le e^{M^2}(1+\|Ay\|_\infty)^M.
```
For $`Q=A,W`$, let $`\|Q\|`$ be the matrix operator norm with respect to the sup norms; then $`\|Qy\|_\infty\le\|Q\|\,\|y\|_\infty`$, and since $`\|Q\|,\|y\|_\infty\ge0`$ this gives $`1+\|Qy\|_\infty\le 1+\|Q\|\,\|y\|_\infty\le(1+\|Q\|)(1+\|y\|_\infty)`$. Raising the bounds for $`A`$ and $`W`$ to the powers $`M`$ and $`N`$ respectively and substituting into the earlier estimates for $`\|F_a(y)\|_{(N)}`$ and $`d_a e^{-\|u\|_2^2}`$ yields
```math
\|F_a(y)\|_{(N)}\le C(1+\|y\|_\infty)^{N+M},
\qquad C=e^{M^2}(1+\|A\|)^M(1+\|W\|)^N\|\varphi^\circ_\varepsilon\|_{(N)}.
```
This $`C`$ depends only on the chosen decomposition and the weight orders. It is finite because the matrix norms are finite and the [finiteness of all weighted norms of the Fock vacuum](grh_is_rapid_datum_vac_vector.md) gives $`\|\varphi^\circ_\varepsilon\|_{(N)}<\infty`$.

For any $`v\in\mathcal F_{\varepsilon'}`$, apply the [integral formula for bounded linear maps on the vacuum reproducing space](grh_map_eq_integral.md) to $`T_a`$. The Gaussian $`\varphi^\circ_\infty`$ is a vacuum for the source datum, and the target Fock space $`\mathcal F_\varepsilon`$ is complete by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md). We obtain the Fock-space integral identity
```math
T_av=\int_{\mathbb C^{\iota'}} v(y)F_a(y)\,d\mu_{\iota'}(y).
```
For fixed $`y`$, the kernel $`\beta_{\varepsilon'}(y,x)e^{-\|x-y\|_2^2/2}`$ is continuous in $`x`$ and has modulus at most one. The integrable function $`y\mapsto |v(y)|`$ therefore dominates the integrand for every $`x`$. Dominated convergence in the pointwise reproducing identity gives continuity of $`v`$, as in [continuity of functions in the vacuum model](grh_is_vacuum_continuous.md). The normalized Lebesgue measure $`\mu_{\iota'}`$ is $`\sigma`$-finite, hence s-finite. Applying the [weighted moment bound for a Fock-space Bochner integral](grh_weighted_norm_integral_le.md) to this integral and the [weighted-norm bound for a Fock-space-valued function scaled by a Fock vector](grh_lintegral_weighted_norm_smul_le.md) with the pointwise bound above gives
```math
\|T_av\|_{(N)}
\le \int_{\mathbb C^{\iota'}}\|v(y)F_a(y)\|_{(N)}\,d\mu_{\iota'}(y)
\le C\|v\|_{(N+M)}.
```
Finally, absolute homogeneity gives $`\|T_av\|_{(N)}=d_a\|S_av\|_{(N)}`$ because $`d_a`$ is positive. The same finite $`C`$ works for all $`a`$ and $`v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L143-L156)

```lean
/-- Rapid decay in a mixed model: for all N, M there is a finite C with (1 + ‖a‖)^M mom_N(v[a])
≤ C mom_{N+M}(v) for all a and v. -/
lemma MixedModel.exists_weightedNorm_slice_le (h : MixedModel ε' ε p) N M : ∃ C ≠ ⊤, ∀ a v,
  (1 + ‖a‖ₑ) ^ M * weightedNorm N (h.slice a v) ≤ C * weightedNorm (N + M) v :=
  h.exists_decomp.rec fun _ ⟨_, _, e⟩ ↦ ⟨_, .symm ⟨fun a v ↦ by
    have g b := ofReal_le_ofReal (pow_mul_realVac_le M (by
      grw [norm_le_add_norm_add a b]; ring; bound : 1 + ‖a‖ ≤ _ * (1 + ‖b‖)))
    grw [mul_le_iff_le_inv, ← mul_assoc, isVacuum_realVac.map_eq_integral, weightedNorm_integral_le,
      lintegral_weightedNorm_smul_le]
    intro y
    rw [mul_assoc, ← mul_le_iff_le_inv, ← e y, slice_realHeisOp, e]
    all_goals simp (disch := bound) [ofReal_add, realVac, neg_div, weightedNorm_smul, slice_vac,
      ↓star_dot_self_eq_norm_sq, sq, ← @ofReal_norm ℂ, ← mul_assoc] at *
    grw [← half_le_self (mul_self_nonneg _), g, one_add_enorm_mulVec_le, mul_pow, ← mul_assoc,
      weightedNorm_realHeisOp_le, mul_left_comm, mul_right_comm, one_add_enorm_mulVec_le, mul_pow,
      mul_mul_mul_comm, pow_add], by simp [isRapidDatum_vacVector N, mul_eq_top]⟩⟩
```
