---
type: lemma
title: "Local integrability of a square-root inverse-norm function at a finite place"
status: draft
source:
  kind: note
depends_on: [lib_module_local_field, grh_norm_loc_field_eq_q_zpow]
uses_definitions: [grh_fin_place, grh_loc_field, grh_loc_int_2, grh_formalization_conventions]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "locallyIntegrable_sqrt_inv_norm"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "76-89"
---

## Statement

Let $`E`$ be a number field and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$. The real-valued function $`x \mapsto 1 + \sqrt{\|x\|^{-1} - 1}`$ on the [local completion](../definitions/grh_loc_field.md) $`E_w`$ is locally integrable with respect to the additive Haar measure. By items 1 and 5 of the [total-function conventions](../definitions/grh_formalization_conventions.md), the function equals $`1`$ at $`x=0`$, where the radicand is $`-1`$, and whenever $`\|x\|>1`$, where the radicand is negative.

## Proof

The constant function $`1`$ is locally integrable, so it suffices to prove that $`f(x) = \sqrt{\|x\|^{-1} - 1}`$ is globally integrable on $`E_w`$. On $`E_w\setminus\{0\}`$ the norm is continuous and positive, so its reciprocal is continuous there. Since $`u\mapsto\sqrt{\max\{u,0\}}`$ is continuous on $`\mathbb R`$, $`f`$ is continuous on this open set. On the closed singleton $`\{0\}`$ it has value $`0`$, so $`f`$ is Borel measurable on $`E_w`$. As $`f\ge 0`$, the layer-cake formula gives its nonnegative extended integral

```math
\int_{E_w}^{+} f(x)\,dx = \int_{(0,\infty)}^{+} \mathrm{vol}\!\left(\{x \in E_w : t \le \sqrt{\|x\|^{-1} - 1}\}\right) dt.
```

Choose $`a \in E_w`$ with $`\|a\| > 1`$. For each $`t>0`$, let $`n`$ be the largest nonnegative integer with $`\|a\|^n<1+t^2`$. Such an $`n`$ exists because $`\|a\|^0=1<1+t^2`$ and the powers of $`\|a\|>1`$ grow without bound. Set $`d=a^n\ne 0`$. By multiplicativity of the norm and maximality of $`n`$, $`\|d\|=\|a\|^n<1+t^2\le \|a\|^{n+1}=\|a\|\|d\|`$, so $`\|d\|^{-1}\le \|a\|(1+t^2)^{-1}`$. For such $`t`$, if $`t \le \sqrt{\|x\|^{-1} - 1}`$, then $`1 + t^2 \le \|x\|^{-1}`$. In particular, $`x \ne 0`$, so $`\|d x\| = \|d\|\|x\| \le 1`$ and hence $`x \in d^{-1}\mathcal{O}_{E,w}`$. Let $`q_w`$ be the size of the residue field and $`v_w`$ the additive valuation taking value $`1`$ on a uniformizer. For $`y\in E_w^\times`$, the [local norm formula](grh_norm_loc_field_eq_q_zpow.md) gives $`\|y\|=q_w^{-v_w(y)}`$. The additive Haar measure is normalized by $`\mathrm{vol}(\mathcal{O}_{E,w})=1`$ for the compact open [ring of integers](../definitions/grh_loc_int_2.md). Applying the [Haar modulus formula for a local field](../library/weil_basic_number_theory/assets/lib_module_local_field.md) to this Borel set and the nonzero multiplier $`d^{-1}`$ gives

```math
\mathrm{vol}(d^{-1}\mathcal{O}_{E,w})
= q_w^{-v_w(d^{-1})}\mathrm{vol}(\mathcal{O}_{E,w})
= \|d\|^{-1}
\le \|a\|(1+t^2)^{-1}.
```

Since $`t \mapsto \|a\|(1 + t^2)^{-1}`$ is integrable on $`(0, \infty)`$, the integral is finite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L76-L89)

```lean
lemma locallyIntegrable_sqrt_inv_norm (w : FinPlace E) : LocallyIntegrable fun x : LocField w ↦
  1 + √(‖x‖⁻¹ - 1) := (locallyIntegrable_const 1).add (Integrable.locallyIntegrable ⟨by fun_prop, by
  have ⟨a, h⟩ := NormedField.exists_one_lt_norm (LocField w)
  grw [hasFiniteIntegral_iff_norm, lintegral_eq_lintegral_meas_le _ (.of_forall (by simp)) (by
    fun_prop), setLIntegral_mono' (by simp) fun t k ↦ ?_,
    (integrable_inv_one_add_sq.mul_const ‖a‖).restrict.lintegral_lt_top]
  have ⟨d, z, b, _, c⟩ :=
    rescale_to_shell h (by positivity : 0 < 1 + t ^ 2) (one_ne_zero' (LocField w))
  refine (measure_mono fun x i ↦ mem_inv_smul_set_iff.2 (toNormedField.norm_le_one_iff.1
    ((norm_mul_le d x).trans ?_))).trans ((distribHaarChar_mul _ (Units.mk0 d z)⁻¹ (LocInt
    w)).ge.trans (by simpa [coe_nnreal_eq,
    genIndex_eq_inv_distribHaarChar, ↓genIndex_eq_inv_norm] using ofReal_le_ofReal c))
  simp_all [abs_of_nonneg, Real.le_sqrt']
  grw [b, i, add_sub_cancel, inv_mul_le_one]⟩)
```
