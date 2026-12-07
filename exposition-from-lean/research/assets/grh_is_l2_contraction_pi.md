---
type: lemma
title: "Finite products of integral-kernel $L^2$ contractions"
status: draft
source:
  kind: note
depends_on: [grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_is_l2_contraction, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsL2Contraction.pi"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "49-67"
  statement_hash: "d105cf7b35c6"
  proof_hash: "99b207114a41"
---

## Statement

Let $`X`$ and $`Y`$ be measurable spaces, let $`\iota`$ be a finite set, and let $`I_v`$ be a finite set for each $`v\in\iota`$. For each $`v`$, let $`m_v`$ be a $`\sigma`$-finite measure on $`X`$, and let $`\mu_v`$ and $`n_v`$ be $`\sigma`$-finite measures on $`Y`$. Let $`k_{v,i}:X\times Y\to\mathbb C`$ be jointly measurable for every $`v\in\iota`$ and $`i\in I_v`$, with $`k_{v,i}(x,\cdot)`$ integrable with respect to $`\mu_v`$ for every $`x\in X`$.

For a finite family of kernels $`k=(k_i)_{i\in I}`$, recall that $`k`$ is an $`L^2`$-contraction [↗](../definitions/grh_is_l2_contraction.md) from $`L^2(n)`$ to $`L^2(m;\ell^2(I))`$ (with respect to $`\mu`$) if for every function $`\varphi:Y\to\mathbb C`$ and every $`C\in\mathbb R`$, if $`\varphi`$ is measurable and $`|\varphi(y)|\le C`$ for every $`y\in Y`$, then

```math
\int_X\sum_{i\in I}\left|\int_Y\varphi(y)k_i(x,y)\,d\mu(y)\right|^2\,dm(x)
\le \int_Y|\varphi(y)|^2\,dn(y).
```

The outer integrals are lower Lebesgue integrals in $`[0,\infty]`$. The inner integral is the complex Bochner integral with the convention in item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Assume that $`k_v`$ is an $`L^2`$-contraction from $`L^2(n_v)`$ to $`L^2(m_v;\ell^2(I_v))`$ (with respect to $`\mu_v`$) for every $`v\in\iota`$. Then, on $`X^\iota`$ and $`Y^\iota`$, the family $`K`$ indexed by $`\prod_{v\in\iota} I_v`$ is an $`L^2`$-contraction from $`L^2(\bigotimes_v n_v)`$ to $`L^2(\bigotimes_v m_v;\ell^2(\prod_v I_v))`$ (with respect to $`\bigotimes_v\mu_v`$), where

```math
K_i(x,y)=\prod_{v\in\iota}k_{v,i_v}(x_v,y_v).
```

An empty Cartesian product is a singleton, its product measure has mass one, and an empty scalar product is one.

## Proof

Induct on $`|\iota|`$; the empty case is trivial, as both sides equal the squared value of the test function at the single point. For the step, split off one coordinate $`v_0`$ and write $`K_{(j,r)}=k_{v_0,j}\otimes K^R_r`$, where $`K^R_r`$ is the product kernel on the remaining coordinates $`R=\iota\setminus\{v_0\}`$, indexed by $`r\in\prod_{v\in R} I_v`$. Let $`\varphi`$ be measurable and choose $`C\ge 0`$ with $`|\varphi|\le C`$. For each $`v`$, $`a\in I_v`$ and $`x_v\in X`$, set
```math
A_{v,a}(x_v)=\int_Y |k_{v,a}(x_v,y_v)|\,d\mu_v(y_v).
```
Each $`A_{v,a}(x_v)`$ is finite by the section integrability hypothesis. For fixed $`x`$ and $`i`$, the product integrand is measurable, and Tonelli's theorem applied to the product of the local absolute values gives
```math
\int_{Y^\iota}|\varphi(y)K_i(x,y)|\,d(\bigotimes_v\mu_v)(y)
\le C\prod_{v\in\iota} A_{v,i_v}(x_v)<\infty.
```
Fubini's theorem therefore allows integration in $`y_0`$ first. The remaining operator has kernel $`K^R_r`$ and test function $`y'\mapsto F_j(x_0,y')`$, where $`x_0=x_{v_0}`$ and
```math
F_j(x_0,y')=\int_Y\varphi(y_0,y')k_{v_0,j}(x_0,y_0)\,d\mu_{v_0}(y_0).
```
The integrand is jointly measurable in $`(x_0,y',y_0)`$ by measurability of $`\varphi`$ and $`k_{v_0,j}`$. Since $`\mu_{v_0}`$ is $`\sigma`$-finite and hence s-finite, [measurability of parameter integrals, part 1](grh_big_cell_measurable_and_conv_sfinite.md) gives joint measurability of $`F_j`$ in $`(x_0,y')`$. The integrand has modulus at most $`C|k_{v_0,j}(x_0,y_0)|`$, so each section is absolutely integrable and $`|F_j(x_0,y')|\le C A_{v_0,j}(x_0)`$ uniformly in $`y'`$.

For each fixed $`x_0`$ and $`j`$, the induction hypothesis thus bounds the remaining operator's squared norm by the integral of $`|F_j(x_0,y')|^2`$ against the remaining product of the $`n_v`$. Sum over $`j`$ and integrate in $`x_0`$ against $`m_{v_0}`$. To identify the left-hand side, fix $`i=(j,r)`$. The map $`(x,y)\mapsto\varphi(y)K_i(x,y)`$ is jointly measurable since its factors are pullbacks of $`\varphi`$ and the local kernels along coordinate projections. The finite product $`\bigotimes_v\mu_v`$ is $`\sigma`$-finite and hence s-finite, so [measurability of parameter integrals, part 1](grh_big_cell_measurable_and_conv_sfinite.md) makes the complex output $`T_i(x)=\int_{Y^\iota}\varphi(y)K_i(x,y)\,d(\bigotimes_v\mu_v)(y)`$ measurable in $`x`$. Thus $`\sum_i |T_i(x)|^2`$ is nonnegative and measurable. Tonelli's theorem identifies its lower integral against $`\bigotimes_v m_v`$ with the iterated left-hand side, integrating first over the remaining coordinates and then over $`x_0`$. Joint measurability and nonnegativity of the squared moduli allow Tonelli's theorem to put the $`y'`$-integral outside. For each $`y'`$, the local contraction bound for $`k_{v_0}`$ applies to the measurable section $`y_0\mapsto\varphi(y_0,y')`$, bounded by $`C`$. Integrating that bound in $`y'`$ gives the required integral of $`|\varphi|^2`$ against $`\bigotimes_v n_v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L49-L67)

```lean
/-- L² bounds of integral operators multiply: if finitely many measurable kernels k_v,
integrable in y, satisfy `IsL2Contraction` for σ-finite measures, so do the product kernels ∏_v
k_v(x_v, y_v) for the product measures. -/
lemma IsL2Contraction.pi {ι : Type} [Fintype ι] {I : ι → _} [∀ v, Fintype (I v)] {m μ n} [∀ v,
  SigmaFinite (m v)] [∀ v, SigmaFinite (μ v)] [∀ v, SigmaFinite (n v)] {k : ∀ _ _, X → Y → _} (hk :
  ∀ v i, Measurable ↿(k v i)) (hi : ∀ v i x, Integrable (k v i x) (μ v)) (h : ∀ v,
  IsL2Contraction (m v) (μ v) (n v) (k v)) :
  IsL2Contraction (.pi m) (.pi μ) (.pi n) fun (i : ∀ v, I v) x y ↦ ∏ v, k v (i v) (x v) (y v) := by
  have ⟨e⟩ := Finite.of_fintype ι
  induction' ‹ℕ› with _ ih generalizing ι <;> repeat intro
  have := e.isEmpty; simp [pi_of_empty _, prod_empty]
  simp_rw [← pi_map_piCongrLeft e.symm, ← (measurePreserving_piFinSuccAbove _ 0).symm.2,
    lintegral_map_equiv, integral_map_equiv]
  refine' (fun φ C _ hC ↦ _ : IsL2Contraction ..) _ ‹_› ..
  simp (disch := exact (((hi ..).mul_prod (.fintype_prod (by tauto))).bdd_mul (by fun_prop)
    (.of_forall hC))) [← ((consEquiv _).trans (e.symm.piCongrLeft I)).sum_comp, ← e.symm.prod_comp,
    integral_prod_symm, prod_univ_succ, sum_prod_type, MeasurableEquiv.piCongrLeft]
  grw [lintegral_prod_le, lintegral_prod_symm, ← h _ _ C, (lintegral_finsetSum ..).le,
    lintegral_lintegral_swap (Measurable.aemeasurable _), ← (lintegral_finsetSum ..).ge,
    ← ih _ _ (by tauto) 1 _ _ _ fun _ ↦ norm_integral_le_of_norm_le
    ((hi ..).norm.const_mul _) (.of_forall (by grw [norm_mul, hC ⟨·, _⟩]))]
  repeat first | fun_prop | grind [integral_mul_const]
```
