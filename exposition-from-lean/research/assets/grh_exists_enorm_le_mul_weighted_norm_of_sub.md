---
type: lemma
title: "Weighted Fock-space bound from small Heisenberg differences"
status: draft
source:
  kind: note
depends_on: [grh_norm_le_weighted_norm, grh_weighted_norm_real_heis_op_le, grh_is_rapid_datum_vac_vector, grh_weighted_norm_zero, grh_is_vacuum_continuous]
uses_definitions: [grh_fock_space, grh_real_heis_op, grh_weighted_norm, grh_real_heis, grh_heisenberg_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_enorm_le_mul_weightedNorm_of_sub"
  module: "Lib.Weil.Fock.FockHarmonicCoeff"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockHarmonicCoeff.lean"
  lines: "19-39"
  statement_hash: "4bf78788b68b"
  proof_hash: "aed18aea0088"
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$, and put $`X=\mathbb C^\iota`$ with the supremum norm, which is zero on the zero-dimensional space. Let $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ be the diagonal matrix of signs, let $`\mu_\iota`$ be Lebesgue measure on $`X`$ scaled by $`\pi^{-|\iota|}`$, and set

```math
\varphi^\circ_\infty(x)=\exp(-x^*x/2),\qquad \beta(x,y)=\exp\!\left(\frac{y^*J_\varepsilon x-x^*J_\varepsilon y}{2}\right),
```

the Gaussian vacuum and the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$. The [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu_\iota`$-integrable complex-valued functions $`v`$ on $`X`$ satisfying

```math
v(x)=\int_X v(y)\beta(y,x)\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)\qquad(x\in X),
```

and carries the $`L^1(\mu_\iota)`$ norm. Write $`(\varrho_\varepsilon(y)v)(x)=\beta(y,x)v(x-y)`$ for the [Heisenberg translation operators](../definitions/grh_real_heis_op.md) and, for $`k\in\mathbb N`$, let

```math
\|v\|_{(k)}=\int_X(1+\|x\|)^k|v(x)|\,d\mu_\iota(x)\in[0,\infty]
```

be the [weighted norm](../definitions/grh_weighted_norm.md).

For each $`N\in\mathbb N`$ there exists a finite real constant $`C\ge0`$ with the following property. For every $`t\in\mathbb R`$, every continuous complex-linear functional $`\ell\colon\mathcal F_\varepsilon\to\mathbb C`$, and every $`v\in\mathcal F_\varepsilon`$, assume $`t\ge0`$ and that if $`t<1`$, then for every $`w\in\mathcal F_\varepsilon`$ and every $`B\in\mathbb R`$,

```math
\bigl[\forall y\in X,\ \|y\|\le t\ \Longrightarrow\ |\ell(w)-\ell(\varrho_\varepsilon(y)w)|\le B\bigr]
\ \Longrightarrow\ |\ell(w)|\le B.
```

Then, in $`[0,\infty]`$,

```math
|\ell(v)|\le \bigl(C\,\|\ell\|\,t^N\bigr)\|v\|_{(N)},
```

where $`\|\ell\|`$ is the operator norm, $`t^0=1`$ also at $`t=0`$, and the extended nonnegative product uses $`0\cdot\infty=0`$.

## Proof

Fix $`N`$ and write $`D(x)=1+\|x\|`$. Let $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$ be the vacuum vector, with underlying function $`\varphi^\circ_\infty`$. The [finiteness of all weighted norms of the Fock vacuum](grh_is_rapid_datum_vac_vector.md) gives $`\|\varphi^\circ_\varepsilon\|_{(2N)}<\infty`$. For $`y,a\in X`$, with $`\mathbf 1`$ the vector whose coordinates are all $`1`$, define

```math
u(y,a)=\varphi^\circ_\varepsilon-\beta(a,\mathbf 1)^2\varrho_\varepsilon(y)\varphi^\circ_\varepsilon.
```

The map $`(y,a)\mapsto u(y,a)`$ is continuous in the Fock-space norm by continuity of $`\beta`$ and the strong continuity of the Heisenberg representation. Since $`\varrho_\varepsilon(0)\varphi^\circ_\varepsilon=\varphi^\circ_\varepsilon`$ and $`\beta(0,\mathbf 1)=1`$, we have $`u(0,0)=0`$. Thus the real-valued function $`(y,a)\mapsto\|u(y,a)\|(1+D(y)^{2N})\|\varphi^\circ_\varepsilon\|_{(2N)}`$ is continuous and vanishes at $`(0,0)`$. Choose an integer $`n\ge1`$ such that this function is at most $`1/4`$ whenever $`\max(\|y\|,\|a\|)\le 1/n`$. This is possible because the closed balls of radii $`1/n`$ form a neighbourhood basis at zero.

For such a pair $`(y,a)`$, write $`u=u(y,a)`$. The triangle inequality, $`|\beta(a,\mathbf 1)|=1`$, and the [weighted norm bound for Heisenberg translations](grh_weighted_norm_real_heis_op_le.md) give

```math
\|u\|_{(2N)}\le \|\varphi^\circ_\varepsilon\|_{(2N)}+\|\varrho_\varepsilon(y)\varphi^\circ_\varepsilon\|_{(2N)}
\le (1+D(y)^{2N})\|\varphi^\circ_\varepsilon\|_{(2N)}.
```

Apply the Cauchy–Schwarz inequality for lower integrals with the two factors $`|u(x)|`$ and $`D(x)^{2N}|u(x)|`$. They are measurable because Fock-space vectors are continuous as functions on $`X`$ by the [continuity of functions in the vacuum model](grh_is_vacuum_continuous.md). The first factor integrates to $`\|u\|`$ and the second to $`\|u\|_{(2N)}`$. Consequently,

```math
\|u\|_{(N)}^2\le\|u\|\,\|u\|_{(2N)}\le\tfrac14,
\qquad \|u\|_{(N)}\le\tfrac12.
```

Set $`C=\|\varphi^\circ_\varepsilon\|n^N`$ and fix $`t,\ell,v`$ satisfying the hypotheses. Define the nonnegative real-valued function

```math
F(z)=\frac{|\ell(\varrho_\varepsilon(z)\varphi^\circ_\varepsilon)|}{D(z)^N}\qquad(z\in X).
```

The operators $`\varrho_\varepsilon(z)`$ preserve the Fock-space norm. The operator norm inequality and $`D(z)\ge1`$ therefore give $`F(z)\le\|\ell\|\|\varphi^\circ_\varepsilon\|`$ for all $`z`$. Put $`S=C\|\ell\|t^N`$. If $`t\ge 1/(nD(z))`$, then $`(ntD(z))^N\ge1`$, and the same bound on the numerator gives $`F(z)\le S`$.

To treat the other case, suppose $`M\ge0`$ is any uniform bound for $`F`$ and $`t<1/(nD(z))`$. In particular $`t<1`$. For every $`y`$ with $`\|y\|\le t`$, let $`a=y\overline z`$, with multiplication and conjugation taken coordinatewise. Then $`\|y\|\le1/n`$ and $`\|a\|\le\|y\|\|z\|\le1/n`$. The formula for $`\beta`$ gives $`\beta(a,\mathbf 1)=\beta(y,z)`$ since $`\mathbf 1^*J_\varepsilon a=z^*J_\varepsilon y`$ and $`a^*J_\varepsilon\mathbf 1=y^*J_\varepsilon z`$. Also $`\beta(z,y)=\beta(y,z)^{-1}`$. The multiplication law of the Heisenberg representation therefore gives $`\varrho_\varepsilon(y)\varrho_\varepsilon(z)=\beta(y,z)^2\varrho_\varepsilon(z)\varrho_\varepsilon(y)`$. By linearity,

```math
\varrho_\varepsilon(z)\varphi^\circ_\varepsilon-\varrho_\varepsilon(y)\varrho_\varepsilon(z)\varphi^\circ_\varepsilon=\varrho_\varepsilon(z)u(y,a).
```

The bound $`F\le M`$ is the hypothesis of the [weighted norm bound for a Fock-space functional](grh_norm_le_weighted_norm.md). Applying that lemma to $`\varrho_\varepsilon(z)u(y,a)`$, and using the weighted norm bound for Heisenberg translations and the bound on $`\|u(y,a)\|_{(N)}`$, gives

```math
|\ell(\varrho_\varepsilon(z)u(y,a))|\le M \|\varrho_\varepsilon(z)u(y,a)\|_{(N)}
\le M D(z)^N \|u(y,a)\|_{(N)}\le \tfrac12 M D(z)^N.
```

All the quantities in this estimate are finite. The assumed difference implication for $`t<1`$, applied with $`w=\varrho_\varepsilon(z)\varphi^\circ_\varepsilon`$ and $`B=M D(z)^N/2`$, yields $`|\ell(\varrho_\varepsilon(z)\varphi^\circ_\varepsilon)|\le B`$. Hence $`F(z)\le M/2`$.

Take $`M=\sup_{z\in X}F(z)`$, which exists as a finite nonnegative real because $`X`$ contains zero and $`F`$ is uniformly bounded. The two cases give $`M\le\max(S,M/2)`$. If $`M>S`$, then $`M>0`$ and both entries in this maximum are strictly less than $`M`$, a contradiction. Thus $`F\le S`$ everywhere. A final application of the [weighted norm bound for a Fock-space functional](./grh_norm_le_weighted_norm.md) to the original vector $`v`$ proves the asserted extended nonnegative inequality, including when $`\|v\|_{(N)}=\infty`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockHarmonicCoeff.lean#L19-L39)

```lean
/-- For each N some C gives ‖ℓ v‖ₑ ≤ C‖ℓ‖tᴺ·weightedNorm N v for all v in 𝓕, t ≥ 0 and bounded
functionals ℓ such that, if t < 1, |ℓw| ≤ sup over ‖y‖ ≤ t of |ℓw − ℓ(ϱ(y)w)| for every w. -/
lemma exists_enorm_le_mul_weightedNorm_of_sub N : ∃ C : NNReal, ∀ t (ℓ : @fockSpace ι _ ε →L[ℂ] ℂ)
  {v}, 0 ≤ t → (t < 1 → ∀ v B, (∀ y, ‖y‖ ≤ t → ‖ℓ v - ℓ (realHeisOp y v)‖ ≤ B) → ‖ℓ v‖ ≤
  B) → ‖ℓ v‖ₑ ≤ .ofReal (C * ‖ℓ‖ * t ^ N) * weightedNorm N v := by
  let u | (y, w) => (vacVector : fockSpace ε) + -(realHeis ε).β w 1 ^ 2 • realHeisOp y vacVector
  have ⟨n, _, H⟩ := Metric.nhds_basis_closedBall_inv_nat_pos.mem_iff.1 ((by fun_prop : ContinuousAt
    (fun p ↦ ENNReal.ofNNReal (‖u p‖₊ * ((1 + (1 + ‖p.1‖₊) ^ (2 * N)) * (weightedNorm (2 * N)
    (vacVector : fockSpace ε)).toNNReal))) 0).eventually_lt_const (u := 2⁻¹ ^ 2) (by simp [u, sq]))
  refine ⟨‖(vacVector : fockSpace ε)‖₊ * n ^ N, fun t ℓ _ _ hL ↦ norm_le_weightedNorm N
    (le_of_halving (by grw [ℓ.le_opNorm, Heisenberg.Rep.norm_map _ ·]; bound) (by bound) fun M hM h
    z ↦ (lt_or_ge t (n * (1 + ‖z‖))⁻¹).imp (fun l ↦ (div_le_iff₀ (by positivity)).2 (hL
    (l.trans_le (by bound)) _ _ fun y hy ↦ ?_)) (by grw [ℓ.le_opNorm, ← ·]; simp [field, mul_pow]))⟩
  convert ENNReal.toReal_mono (by finiteness) (le_mul_of_le_mul_left (norm_le_weightedNorm N h)
    (le_mul_of_le_mul_left (weightedNorm_realHeisOp_le N (u (y, y * Star.star z)) z)
    (lt_of_pow_lt_pow_left' 2
    ((@H (y, y * Star.star z) (by simp; grw [norm_mul_le, hy, l]; simp [field])).trans_le' _)).le))
  simp [u, realHeis, ← exp_add, dotProduct, signMatrix, smul_smul, sq]; ac_nf; ring
  repeat simp [ENNReal.toReal_add, field, hM, isRapidDatum_vacVector _, ← enorm_eq_nnnorm, add_mul]
  grw [← weightedNorm_realHeisOp_le,
    ← weightedNorm_zero]; erw [← MeasureTheory.lintegral_add_left]; apply sq_lintegral_le
  any_goals fun_prop
  intro; simp [u, -neg_smul, sq]; nth_grw 1 [enorm_add_le]; simp [← ofReal_norm]; ring; rfl
```
