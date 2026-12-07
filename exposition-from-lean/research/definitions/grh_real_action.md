---
type: definition
title: "Gaussian multiplier action of the unitary group of a signed Hermitian form"
status: draft
depends_on: [grh_real_heis, grh_real_measure, grh_real_multiplier, grh_real_coord_sum]
uses_definitions: [grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realAction"
  module: "Lib.Weil.Fock.FockAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockAction.lean"
  lines: "29-51"
  statement_hash: "47e53370ca87"
  proof_hash: "ae2cdf730121"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$ be any sign assignment. Put $`W=\mathbb C^\iota`$ and let $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)_{i\in\iota}`$ be the diagonal matrix of signs. The indefinite unitary group $`U(J_\varepsilon)=\{g\in\mathrm{GL}_{\iota}(\mathbb C)\mid g^*J_\varepsilon g=J_\varepsilon\}`$ acts on $`W`$ by matrix multiplication $`x\mapsto gx`$, where $`g^*`$ denotes conjugate transpose. With the usual topology and Borel structure on $`W`$, the [normalized measure](grh_real_measure.md) $`\mu_\iota`$, the Gaussian vacuum $`\varphi^\circ_\infty`$, and the bicharacter $`\beta`$ of the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ are

```math
\mu_\iota=\pi^{-\lvert\iota\rvert}\,\mathrm{vol}_W,\qquad \varphi^\circ_\infty(x)=\exp(-x^*x/2),\qquad \beta(x,y)=\exp\!\left(\frac{y^*J_\varepsilon x-x^*J_\varepsilon y}{2}\right),
```

where $`\mathrm{vol}_W`$ is Lebesgue measure on $`W`$ in its real and imaginary coordinates.

We write $`\mathcal A^\infty_\varepsilon`$ for the multiplier action of $`U(J_\varepsilon)`$ on $`W`$ consisting of the following data and properties.

1. For every $`g\in U(J_\varepsilon)`$ and every $`x,y\in W`$, one has $`\beta(gx,gy)=\beta(x,y)`$.
2. For every $`g\in U(J_\varepsilon)`$, the map $`x\mapsto gx`$ is measurable and pushes $`\mu_\iota`$ forward to $`\mu_\iota`$.
3. The multiplier is the [real multiplier](grh_real_multiplier.md) $`\Delta_\infty\colon U(J_\varepsilon)\to\mathbb C`$, $`\Delta_\infty(g)=\overline{\det d(g)}`$, where $`d(g)`$ is the principal block of $`g`$ with both rows and columns indexed by $`\{i\in\iota\mid\varepsilon_i=-1\}`$. The determinant of an empty block is $`1`$.
4. The multiplier $`\Delta_\infty`$ is continuous in the usual matrix topology on $`U(J_\varepsilon)`$.
5. At the identity matrix $`I`$, one has $`\Delta_\infty(I)=1`$.
6. For every $`g\in U(J_\varepsilon)`$, one has $`\Delta_\infty(g^{-1})=\overline{\Delta_\infty(g)}`$.
7. The cocycle is the constant function $`c(g,h)=1`$. For every $`g,h\in U(J_\varepsilon)`$,

```math
\Delta_\infty(g)\Delta_\infty(h)\Delta_\infty\bigl((gh)^{-1}\bigr)
\int_W\!\left(\int_W \varphi^\circ_\infty(hx)\,\varphi^\circ_\infty((gh)y)\,\beta(x,y)\,\varphi^\circ_\infty(x+y)\,d\mu_\iota(y)\right)d\mu_\iota(x)=1.
```

The integrals are complex-valued Bochner integrals, with the convention that the integral of a nonintegrable function is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockAction.lean#L29-L51)

```lean
/-- The linear action of U(ε) on ℂ^ι, preserving β and the measure, with multiplier Δ(g) =
conj(det d), d the negative–negative block of g, and trivial cocycle for the Gaussian. -/
noncomputable def realAction ε : (realHeis ε).MultiplierAction (realMeasure ι) realVac (USign ε) :=
  ⟨by simp [↓form_mulVec_mulVec], (⟨by fun_prop, by simp [map_mulVec_haar ·.1.det_ne_zero]⟩),
  realMultiplier, by fun_prop [realMultiplier], by simp, by simp [↓principalMinor_coe_inv],
  fun g h ↦ by
  set k := g * h; let T x := posProj ε + (1 - posProj ε) * x; let J := h.1.1.fromBlocks 0 0 k.1.1
  have := (integral_gauss (A :=
    ofReal 2⁻¹ • (Jᴴ * J + fromBlocks 1 (1 + signMatrix ε) (1 - signMatrix ε) 1)) ?P 0).symm
  rw [(realCoordSum (e := .refl _) (ε ⊕ᵥ ε).comp_id).integral_eq_integral_prod,
    ← mul_eq_one_iff_inv_eq₀ (IsAccretive.det_ne_zero
    ?P), MeasureTheory.integral_prod _ (.of_integral_ne_zero (by aesop))] at *
  convert! this using 6
  rw [show _ • _ = ((T h).fromBlocks (1 - posProj ε) 0 (T ↑k⁻¹ * k.1.1))ᴴ * (posProj ε).fromBlocks
    (posProj ε - 1) 1 1 * fromBlocks 1 1 (-T h) (-T h + T ↑g⁻¹ * k.1.1) by
    linear_combination (norm := (
      simp +zetaDelta [mul_sub, mul_add, add_mul, signMatrix_eq_posProj_sub, sub_mul,
        ← mul_assoc (posProj _) (posProj _)]; split_ands <;> module))
      congr(ofReal 2⁻¹ • fromBlocks $(h.2) 0 0 (-$(k.2)))]
  all_goals simp [J, T, ↓det_mul, -conjTranspose_add, ← principalMinor_coe_inv, field, realCoordSum,
    ← principalMinor_sign_eq_det, IsAccretive, conj_mul', ← exp_add, fromBlocks_mulVec,
    star_mulVec_dotProduct, Function.star_sumElim]
  ring
  convert (PosDef.conjTranspose_mul_self J ?_).add_posSemidef (.submatrix .one (id ⊕ᵥ id)) <;>
    simp [J, ← ext_iff, mulVec_injective_iff_isUnit]; grind⟩
```
