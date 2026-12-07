---
type: lemma
title: "Taylor series of the theta function along a complex line"
status: draft
source:
  kind: note
depends_on: [grh_space_norm_apply_le, grh_entire_theta_eq_integral, grh_theta_integrated, grh_hol_coord_eq, grh_jet_jet_series_eq_theta, grh_proj_real_of_mem_finite_part]
uses_definitions: [lib_fischer_pairing, grh_cm_type_2, grh_weil_data, grh_space_2, grh_space_finite_part, grh_entire_theta, grh_jet_series, grh_linear_series, grh_real_measure, grh_real_vec_2, grh_integrated, grh_poly_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.taylor_line_eq_subst_jetSeries"
  module: "New.Curve.FrameSections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/FrameSections.lean"
  lines: "22-38"
  statement_hash: "0e6be9aec1d6"
  proof_hash: "0ecabd4d36a8"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and put $`\Lambda=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and all signs equal to $`1`$. Suppose $`f\in\mathcal S(V)`$ belongs to the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$ of $`V`$, the complex span of the finite Heisenberg translates of the vacuum. Then for every $`a\in\mathbb C`$ and $`b\in\mathbb C^\Lambda`$, the following identity holds in $`\mathbb C[[u]]`$.

```math
\mathrm{Tay}_0\bigl(t\mapsto\theta^{\mathrm{ent}}_f(a t b)\bigr)(u)
= (T_{V,a} f)\big|_{z_p=b_pu\ (p\in\Lambda)}.
```

Here $`\theta^{\mathrm{ent}}_f(y)=f(\lambda_\infty(y))/\varphi^\circ_\infty(y)`$ is the [entire theta function](../definitions/grh_entire_theta.md), where $`\lambda_\infty`$ is the [archimedean scaling map](../definitions/grh_real_vec_2.md) into adelic vectors with finite component zero and $`\varphi^\circ_\infty(y)=\exp(-\tfrac12\sum_{p\in\Lambda}|y_p|^2)`$ is the Gaussian vacuum. The formal Taylor series $`\mathrm{Tay}_0`$ takes the $`k`$th coefficient to be the $`k`$th iterated complex derivative at zero divided by $`k!`$. The series $`T_{V,a} f`$ is the [scaled theta jet series](../definitions/grh_jet_series.md). Its $`z^\alpha`$ coefficient is $`a^{|\alpha|}/\alpha!`$ times $`\theta_V(I_V(v_{z^\alpha})f)`$, where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md), $`\alpha!=\prod_{p\in\Lambda}\alpha_p!`$, and, for a polynomial $`P`$, the image $`v_P`$ of $`P`$ under the [polynomial vector map](../definitions/grh_poly_vector.md) with all signs $`1`$ is the Fock vector $`w\mapsto P(\overline w)\varphi^\circ_\infty(w)`$.

## Proof

Fix $`a`$ and $`b`$ and put $`g(t)=\theta^{\mathrm{ent}}_f(a t b)`$. Write $`\mu_\Lambda`$ for the [normalized Lebesgue measure](../definitions/grh_real_measure.md) on $`\mathbb C^\Lambda`$, that is, Lebesgue measure divided by $`\pi^{|\Lambda|}`$. Set $`L(w)=a\sum_{p\in\Lambda}b_p\overline{w_p}`$ and $`B(w)=\varphi^\circ_\infty(w)f(\lambda_\infty(w))`$. By [the fact that the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md), the real vacuum projection fixes $`f`$. With all signs equal to $`1`$, [the Gaussian integral formula for the entire theta function](grh_entire_theta_eq_integral.md) therefore gives

```math
g(t)=\int_{\mathbb C^\Lambda} e^{tL(w)}B(w)\,d\mu_\Lambda(w).
```

The map $`L`$ is continuous and conjugate-linear, so $`|L(w)|\le C\|w\|`$ for some real $`C\ge 0`$. The [pointwise bound by the norm of the theta functional](grh_space_norm_apply_le.md) gives $`|f(\lambda_\infty(w))|\le K`$, where $`K=\|\theta_V\|\|f\|`$. The integrands are measurable by continuity of evaluation, $`\lambda_\infty`$, and the Gaussian. For any $`R>0`$ and $`|t|\le R`$, the sum of the absolute values of any initial segment of the exponential expansion multiplied by $`B(w)`$ is bounded by

```math
K e^{RC\|w\|}|\varphi^\circ_\infty(w)|.
```

This bound is integrable by the integrability of the Gaussian vacuum with an exponential weight. For every $`k\ge 0`$, it also gives integrability of $`L(w)^k B(w)`$ by bounding its absolute value times $`R^k/k!`$. The pointwise exponential expansion and dominated convergence now give

```math
g(t)=\sum_{k=0}^{\infty} c_k t^k,
\qquad c_k=\frac{1}{k!}\int_{\mathbb C^\Lambda}L(w)^k B(w)\,d\mu_\Lambda(w).
```

Indeed, for each $`R>0`$, the partial sums of $`\sum_k |c_k|R^k`$ are bounded by the integral of the same majorant, by the triangle inequality for integrals. Thus the power series converges absolutely on every disk, and the power series differentiation formula at zero gives $`g^{(k)}(0)=k!c_k`$. In particular, $`[u^k]\mathrm{Tay}_0(g)=c_k`$.

Write $`F=T_{V,a} f`$ and $`H(u)=F((b_pu)_{p\in\Lambda})`$. The substituted series all have zero constant term, so the formal substitution is defined. For each $`k\ge 0`$, the [factorial-weighted pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md) of the one-variable polynomial $`X^k`$ with $`H`$ is $`X^k(\partial)H\rvert_0=k![u^k]H`$. Apply the chain rule for jets under linear substitution with the one-column matrix whose entry in row $`p`$ is $`b_p`$. Its polynomial substitution sends $`X`$ to $`\sum_{p\in\Lambda}b_pX_p`$. Consequently,

```math
k![u^k]H=\Bigl(\sum_{p\in\Lambda}b_pX_p\Bigr)^k(\partial)F\Big\rvert_0.
```

By [the pairing formula for the jet series](grh_jet_jet_series_eq_theta.md), this last pairing is $`\theta_V(I_V(v_{P_k})f)`$, where $`P_k=(\sum_{p\in\Lambda}a b_pX_p)^k`$ because the jet-series pairing scales each polynomial variable by $`a`$. The signs at every pair in $`\Lambda`$ are $`1`$, so [the coordinate formula for the holomorphic coordinate map](grh_hol_coord_eq.md) evaluates the polynomial at $`\overline w`$. The resulting Fock vector has value $`P_k(\overline w)\varphi^\circ_\infty(w)=L(w)^k\varphi^\circ_\infty(w)`$. Using [the theta evaluation of the integrated archimedean Heisenberg action](grh_theta_integrated.md) gives

```math
k![u^k]H=\int_{\mathbb C^\Lambda} L(w)^k B(w)\,d\mu_\Lambda(w)=k!c_k.
```

Since $`k!`$ is nonzero in $`\mathbb C`$, the two series have equal coefficients for every $`k`$, including $`k=0`$ where the zeroth power is $`1`$. This proves the formal series identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/FrameSections.lean#L22-L38)

```lean
/-- For V with all signs 1 and f in the finite part, the Taylor series at 0 of u ↦ Θ_f(u·a·v) is
obtained from T_a f by substituting v_i·u for each variable z_i. -/
lemma Space.taylor_line_eq_subst_jetSeries {E n} [Field E] [CMType E] [WeilData E] [Fintype n] {V :
  Space E n 1} {f} (hf : f ∈ V.finitePart) a v : taylorAtZero (entireTheta f <| a • · • v) =
  (V.jetSeries a f).subst (linearSeries fun _ ↦ v ·) := by
  ext k
  let L := a • ∑ p, innerSLFlip ℂ (v p) ∘SL .proj p
  rcases (hasFPowerSeriesAt_iff (p := .ofScalars ℂ _) (z₀ := 0).2
    (.of_forall fun t ↦ by simpa [mul_pow, mul_assoc, div_eq_inv_mul, mul_left_comm] using
    hasSum_integral_of_dominated_convergence (μ := realMeasure _) _ (by fun_prop [realVac]) (fun _ ↦
    .of_forall (by simp; grw [L.le_opNorm ·, norm_apply_le])) (by simp [Summable.mul_right,
    expSeries_div_summable]) (by simpa [tsum_mul_right, exp_eq_tsum_div, Real.exp_eq_exp_ℝ,
    mul_assoc] using (integrable_exp_mul_realVac (_ * _)).mul_const _) (.of_forall fun w ↦
    .mul_right
    (realVac w * f (realVec w)) (expSeries_div_hasSum_exp (t * L w))))).choose_spec.factorial_smul 1
    k, (jet_subst_linearSeries (.replicateCol _ v) (.X () ^ k) (V.jetSeries a f)).symm
  simp_all [entireTheta_eq_integral, L, mul_sum, linSubst, MvPolynomial.X_pow_eq_monomial, ↓map_pow,
    mul_assoc, ↓theta_integrated,
    holCoord_eq, iteratedDeriv, mul_left_comm, exp_eq_exp_ℂ, linearSeries]
```
