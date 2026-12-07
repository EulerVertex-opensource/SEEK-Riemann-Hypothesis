---
type: lemma
title: "Polynomial approximation in every weighted Fock norm"
status: draft
source:
  kind: note
depends_on: [lib_complex_gaussian_integral_accretive, grh_map_eq_integral, grh_weighted_norm_integral_le, grh_weighted_norm_eq, grh_conj_model_inner, grh_value_at_apply, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_is_rapid_datum, grh_weighted_norm, grh_poly_vector, grh_real_heis, grh_real_measure, grh_hol_coord, grh_real_inner, grh_is_vacuum_heis_op, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_tendsto_weightedNorm"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "89-113"
  statement_hash: "47ad7cc8128d"
  proof_hash: "a4692ba9fea2"
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{\pm1\}`$, and let $`g\in\mathcal F_\varepsilon`$, the corresponding mixed [Fock space](../definitions/grh_fock_space.md). Write $`\mu_\iota=\pi^{-|\iota|}\mathrm{vol}`$ on $`\mathbb C^\iota`$, and use the supremum norm $`\|\cdot\|_\infty`$, with value zero on the empty coordinate space. For $`N\in\mathbb N`$, let

```math
\|u\|_{(N)}=\int_{\mathbb C^\iota}(1+\|x\|_\infty)^N|u(x)|\,d\mu_\iota(x)\in[0,\infty]
```

be the [weighted norm](../definitions/grh_weighted_norm.md). For a complex polynomial $`P`$ in the variables indexed by $`\iota`$, write $`v_P(x)=P(\zeta_\varepsilon(x))\exp(-\tfrac12\sum_i|x_i|^2)`$ for its [polynomial vector](../definitions/grh_poly_vector.md), where $`\zeta_\varepsilon(x)_i=\overline{x_i}`$ if $`\varepsilon_i=1`$ and $`\zeta_\varepsilon(x)_i=x_i`$ if $`\varepsilon_i=-1`$. Assume $`\|g\|_{(N)}<\infty`$ for every $`N\in\mathbb N`$, that is, $`g`$ is [rapid](../definitions/grh_is_rapid_datum.md). Then there exists a sequence $`(P_n)_{n\in\mathbb N}`$ of such polynomials for which, for every $`N\in\mathbb N`$,

```math
\|g-v_{P_n}\|_{(N)}\longrightarrow 0\qquad(n\to\infty)
```

in the extended nonnegative reals.

## Proof

Write $`W=\mathbb C^\iota`$ and let $`\varphi^\circ_\infty(x)=\exp(-\tfrac12\sum_i|x_i|^2)`$ be the Gaussian vacuum. Let $`K_y=\varrho_\varepsilon(y)\varphi^\circ_\varepsilon`$ be the Heisenberg translate of the vacuum vector by $`y`$, so $`K_y(w)=\beta(y,w)\varphi^\circ_\infty(w-y)`$. Define

```math
A(y,w)=\sum_{i\in\iota}\overline{\zeta_\varepsilon(y)_i}\,\zeta_\varepsilon(w)_i,\qquad S_n(z)=\sum_{k=0}^{n-1}\frac{z^k}{k!}.
```

The Gaussian vacuum identity for the signed Heisenberg pairing gives $`K_y(w)=\varphi^\circ_\infty(y)\varphi^\circ_\infty(w)\exp(A(y,w))`$. Use the [Fock pairing](../definitions/grh_real_inner.md) $`\langle f,h\rangle_{\mathcal F}=\int_W\overline{f(x)}h(x)\,d\mu_\iota(x)`$, conjugate-linear in its first argument. The point evaluation by Heisenberg translates of the vacuum gives $`\langle K_y,f\rangle_{\mathcal F}=f(y)`$ and [conjugate symmetry](grh_conj_model_inner.md) gives $`\langle f,K_y\rangle_{\mathcal F}=\overline{f(y)}`$.

For each $`k\ge0`$ and $`p\colon\{0,\ldots,k-1\}\to\iota`$, put $`M_p=\prod_{j=0}^{k-1}X_{p(j)}`$ and $`q_p=v_{M_p}`$. The product for $`k=0`$ is $`1`$. For $`f\in\mathcal F_\varepsilon`$ define

```math
T_nf=\sum_{k=0}^{n-1}\frac1{k!}\sum_p\langle q_p,f\rangle_{\mathcal F}\, q_p,\qquad
P_n=\sum_{k=0}^{n-1}\frac1{k!}\sum_p\langle q_p,g\rangle_{\mathcal F}\, M_p.
```

The pairing is continuous in the second argument for the model's $`L^1`$ norm, so each finite sum defines a continuous linear operator $`T_n`$. Linearity of $`P\mapsto v_P`$ gives $`T_ng=v_{P_n}`$. For fixed $`k`$, the evaluation identity yields

```math
\sum_p\langle q_p,K_y\rangle_{\mathcal F}\, q_p(w)
=\varphi^\circ_\infty(y)\varphi^\circ_\infty(w)\sum_p\prod_{j=0}^{k-1}\overline{\zeta_\varepsilon(y)_{p(j)}}\,\zeta_\varepsilon(w)_{p(j)}
=\varphi^\circ_\infty(y)\varphi^\circ_\infty(w)A(y,w)^k.
```

The last equality is the expansion of the $`k`$-th power of a finite sum over ordered choices of indices. It includes $`k=0`$, for which there is one empty choice. Thus $`(T_nK_y)(w)=\varphi^\circ_\infty(y)\varphi^\circ_\infty(w)S_n(A(y,w))`$.

Because $`W=\mathbb C^\iota`$ (with $`\iota`$ finite) is a second-countable topological abelian group with its Borel $`\sigma`$-algebra, $`\mu_\iota`$ is an additive Haar measure on $`W`$, and $`\varphi^\circ_\infty`$ is a vacuum for the Heisenberg datum on $`W`$, the vacuum model $`\mathcal F_\varepsilon`$ is complete for its $`L^1(\mu_\iota)`$ norm by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md). Applying the [integral formula for bounded linear maps on the vacuum reproducing space](grh_map_eq_integral.md) to the bounded complex-linear operator $`I-T_n\colon\mathcal F_\varepsilon\to\mathcal F_\varepsilon`$ therefore gives $`(I-T_n)g=\int_W g(y)(I-T_n)K_y\,d\mu_\iota(y)`$ as a Bochner integral. The integrand is strongly measurable by continuity of the translated vacuum and of $`g`$. Its norm is bounded by $`\|I-T_n\|\,|g(y)|\,\|\varphi^\circ_\infty\|_{L^1}`$ because the Heisenberg action is isometric in $`L^1`$, so it is Bochner integrable. Now the [weighted moment bound for a Fock-space Bochner integral](grh_weighted_norm_integral_le.md) and Tonelli's theorem give, for each fixed $`N`$,

```math
\|g-v_{P_n}\|_{(N)}\le\int_{W\times W}h_{n,N}(y,w)\,d(\mu_\iota\otimes\mu_\iota)(y,w),
```

where

```math
h_{n,N}(y,w)=|g(y)|(1+\|w\|_\infty)^N \varphi^\circ_\infty(y)\varphi^\circ_\infty(w)\big|\exp(A(y,w))-S_n(A(y,w))\big|.
```

These functions are continuous and nonnegative. The exponential series converges at every complex argument, so $`h_{n,N}(y,w)\to0`$ at each pair $`(y,w)`$.

For domination, the exponential series and the triangle inequality give $`|\exp(z)-S_n(z)|\le 2\exp(|z|)`$. Since $`|\zeta_\varepsilon(x)_i|=|x_i|`$, we have $`|A(y,w)|\le\sum_i|y_i||w_i|`$. Combining the latter exponent with the two Gaussian factors gives

```math
\varphi^\circ_\infty(y)\varphi^\circ_\infty(w)\exp(|A(y,w)|)\le \exp\!\left(-\tfrac12\sum_i(|y_i|-|w_i|)^2\right)=\varphi^\circ_\infty(u),
```

where $`u_i=|y_i|-|w_i|`$, viewed as a complex coordinate. Choose an integer $`m>2|\iota|`$ and set $`L=N+m`$. The coordinatewise inequality $`|w_i|\le |y_i|+|u_i|`$ implies $`1+\|w\|_\infty\le 1+\|y\|_\infty+\|u\|_\infty\le (1+\|y\|_\infty)(1+\|u\|_\infty)`$. Set $`t=\|u\|_\infty`$. Then $`t^2\le\sum_i|u_i|^2`$, since the largest squared coordinate is at most their sum when $`\iota`$ is nonempty, and both sides are zero when $`\iota`$ is empty. Using $`1+t\le e^t`$ and completing the square gives

```math
(1+t)^L\varphi^\circ_\infty(u)
\le \exp(Lt-t^2/2)
=\exp\!\bigl(L^2/2-(t-L)^2/2\bigr)
\le \exp(L^2).
```

Raising the preceding bound on $`1+\|w\|_\infty`$ to the power $`L`$ and applying this estimate gives

```math
(1+\|w\|_\infty)^L \varphi^\circ_\infty(u)\le \exp(L^2)(1+\|y\|_\infty)^L.
```

Consequently every $`h_{n,N}`$ is bounded by the product

```math
2\exp(L^2)\,|g(y)|(1+\|y\|_\infty)^L\,(1+\|w\|_\infty)^{-m}.
```

The $`y`$ factor is integrable by the hypothesis at $`L`$. For $`d=|\iota|>0`$, the $`w`$ factor has finite integral on the unit ball, and on the shell $`2^j\le\|w\|_\infty<2^{j+1}`$ its integral is bounded by a constant times $`2^{(2d-m)j}`$. This follows from scaling of volume in real dimension $`2d`$ and the bound $`2^{-mj}`$ on the shell. The shell bounds sum to a finite number because $`m>2d`$. If $`d=0`$, the normalized volume is the unit mass on the single point and the $`w`$ integral is $`1`$. Tonelli's theorem now gives integrability of the product majorant.

Dominated convergence makes the upper bound for $`\|g-v_{P_n}\|_{(N)}`$ tend to zero. Since the weighted norm is nonnegative, it too tends to zero in $`[0,\infty]`$. The polynomials were chosen before fixing $`N`$, so this one sequence works for every weight.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L89-L113)

```lean
/-- If all weighted norms of v in 𝓕 are finite, there is one sequence of polynomials P_n such
that mom_N(v − v_{P_n}) tends to 0 for every N. -/
lemma exists_tendsto_weightedNorm (hv : IsRapidDatum v) : ∃ P :
    ℕ → _, ∀ N, Tendsto (fun n ↦ weightedNorm N (v - polyVector ε (P n))) atTop (nhds 0) := by
  obtain ⟨⟩ := isVacuum_realVac
  refine ⟨_, fun N ↦ tendsto_nhds_bot_mono' (tendsto_lintegral_norm_of_dominated_convergence ?_
    (((integrable_toReal_of_lintegral_ne_top ?_ (hv ((realMeasure ι).integrablePower +
    N))).const_mul _).mul_prod (realMeasure ι).integrable_pow_neg_integrablePower).2 (fun _ ↦
    .of_forall fun (y, w) ↦ by
    grw [norm_smul_of_nonneg, norm_mul, norm_sum_le]; simp [toReal_add]
    grw [sum_le_exp_of_nonneg, dotProduct, norm_sum_le, ← pow_mul_realVac_le (s := 1 + ‖w‖)
      (u := fun i ↦ ‖y i‖ - ‖w i‖) _ (by
      have := norm_le_insert (‖y ·‖) (‖w ·‖); simp_all [Pi.norm_def]; nlinarith)]
    simp [realVac, field, pow_add, star_dot_self_eq_sum, sub_sq, mul_assoc,
      -Complex.ofReal_sum]; repeat bound) (.of_forall fun p ↦ ((NormedSpace.expSeries_div_hasSum_exp
    (star (holCoord ε p.1) ⬝ᵥ holCoord ε p.2)).tendsto_sum_nat.const_mul
    (-v p.1 * realVac p.2 * realVac p.1)).const_smul ((1 + ‖p.2‖) ^ N))) fun n ↦ by
    trans weightedNorm N ((1 - ∑ k ∈ Finset.range n, ∑ p : Fin k →
      ι, let q := polyVector ε (∏ j, .X (p j))
      (k.factorial⁻¹ : ℂ) • (realInner q).smulRight q) v); simp; simp_rw [← map_smul,
      ← map_sum]; rfl
    simp_rw [← smul_sub, norm_smul]
    grw [map_eq_integral, weightedNorm_integral_le, lintegral_prod, (weightedNorm_eq ..).le,
      ← le_norm_self]; congr!
    simp [← conj_modelInner (heisOp _ _), ← valueAt_apply]
    simp_all [dotProduct, Fintype.sum_pow, mul_sub, Finset.mul_sum, div_eq_inv_mul,
      beta_mul_realVac, Complex.exp_eq_exp_ℂ]; ring; fun_prop⟩ <;> fun_prop
```
