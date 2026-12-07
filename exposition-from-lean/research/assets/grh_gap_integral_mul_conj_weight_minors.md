---
type: lemma
title: "Reproducing formula for holomorphic functions of a K-dominant weight"
status: draft
source:
  kind: note
depends_on: [grh_gap_circle_mean_weight_minors, grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_hc_param_2, grh_is_hol_of_weight, grh_weight_minors, grh_haar_k, grh_k_type_norm_sq]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsHolOfWeight.integral_mul_conj_weightMinors"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "191-197"
---

## Statement

Let $`n`$ be a finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, and $`o\colon n\to\mathbb Z`$ injective. Let $`w`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that is $`K`$-dominant [↗](../definitions/grh_is_k_dominant.md) for $`o`$ relative to $`\varepsilon`$. Let $`F`$ be a continuous complex-valued function on the maps from a one-point set to the indefinite unitary group $`U(J_\varepsilon)`$ (that is, on $`U(J_\varepsilon)`$ itself) which is [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`w`$ for $`\varepsilon`$, $`o`$ and $`\varepsilon'=\varepsilon`$. Then

```math
\int_{K_\varepsilon}F(k)\,\overline{m_w(k)}\,dk_\varepsilon=\lVert m_w\rVert^2_{L^2(K_\varepsilon)}\,F(1),
```

where $`m_w`$ is the [weight-minor function](../definitions/grh_weight_minors.md), $`dk_\varepsilon`$ is the [normalized Haar measure](../definitions/grh_haar_k.md) on the compact subgroup $`K_\varepsilon`$, and $`\lVert m_w\rVert^2_{L^2(K_\varepsilon)}`$ is the [squared](../definitions/grh_k_type_norm_sq.md) $`K`$-type norm.

## Proof

For $`\theta\in\mathbb R/\mathbb Z`$ put $`s=e^{2\pi\mathrm i\theta}`$ and $`T_\theta(k)=\mathrm{diag}(s^{o})\,k`$. The diagonal torus element $`\mathrm{diag}(s^{o})`$ is unitary and lies in $`U(J_\varepsilon)`$, hence in $`K_\varepsilon`$, so $`T_\theta`$ preserves the Haar probability measure of $`K_\varepsilon`$, and $`(\theta,k)\mapsto T_\theta(k)`$ is continuous. The function $`f(k)=F(k)\,\overline{m_w(k)}`$ is continuous on the compact group $`K_\varepsilon`$, since $`\det k\ne0`$ there, so it is integrable.

For $`z\in\mathbb T^n`$ and any matrix $`x`$, multiplying $`x`$ on the left by $`\mathrm{diag}(z)`$ multiplies its rows by the $`z_i`$, so $`\det((\mathrm{diag}(z)x)_{S,S})=\bigl(\prod_{i\in S}z_i\bigr)\det(x_{S,S})`$ for every $`S\subseteq n`$. Suppose $`\det x\ne0`$ and write $`D=\mathrm{diag}(z)`$. Set $`B=\sum_i |w_i|`$ and $`S_t=\{i:t\le w_i\}`$. Since $`-B\le w_i\le B`$ for every $`i`$ and $`\det(Dx)=(\prod_i z_i)\det x\ne0`$, the [finite product formula for weighted principal minors](grh_weight_minors_eq_det_zpow_mul_prod.md) gives, for both $`y=x`$ and $`y=Dx`$,

```math
m_w(y)=(\det y)^{-B}\prod_{-B< t\le B}\det(y_{S_t,S_t}).
```

In the formula for $`Dx`$, factor the row scalars out of each determinant. The determinant power contributes $`z_i^{-B}`$, and the threshold minors contribute one factor $`z_i`$ for each integer $`-B< t\le w_i`$. The total exponent is $`-B+(w_i+B)=w_i`$. The remaining factors multiply to $`m_w(x)`$, even if a threshold minor vanishes. Hence

```math
m_w(\mathrm{diag}(z)\,x)=\Bigl(\prod_{i\in n}z_i^{w_i}\Bigr)m_w(x).
```

With $`z_i=s^{o_i}`$ and $`|s|=1`$ this gives $`\overline{m_w(T_\theta k)}=\bigl(\prod_i(s^{o_i})^{w_i}\bigr)^{-1}\overline{m_w(k)}`$. Every $`k\in K_\varepsilon`$ commutes with $`J_\varepsilon`$, so it lies in the block-diagonal algebra $`\mathfrak k_{\varepsilon,\mathbb C}`$. Applying [the circle mean of a holomorphic function of weight](grh_gap_circle_mean_weight_minors.md) $`w`$ with a one-point index set, $`\varepsilon'=\varepsilon`$, the family $`g=k`$ and the constant function $`q=1`$, we get for every $`k\in K_\varepsilon`$

```math
\int_{\mathbb R/\mathbb Z}f(T_\theta k)\,d\theta=\overline{m_w(k)}\int_{\mathbb R/\mathbb Z}F(\mathrm{diag}(s^{o})k)\Bigl(\prod_{i}(s^{o_i})^{w_i}\Bigr)^{-1}d\theta=|m_w(k)|^2F(1).
```

By integration through circle means, applied on $`K_\varepsilon`$ with its finite Haar measure,

```math
\int_{K_\varepsilon}F(k)\,\overline{m_w(k)}\,dk_\varepsilon=F(1)\int_{K_\varepsilon}|m_w(k)|^2\,dk_\varepsilon=\lVert m_w\rVert^2_{L^2(K_\varepsilon)}\,F(1).
```

## Formalization

```lean
lemma IsHolOfWeight.integral_mul_conj_weightMinors {w : HCParam ε} (hw : IsKDominant ε o w) (hF :
  IsHolOfWeight ε o (fun () ↦ w) F ε) (c : Continuous F := by simp; fun_prop (disch := simp_all)) :
  ∫ k, F (fun _ ↦ k) * conj (weightMinors w k.1) ∂haarK ε = w.kTypeNormSq * F 1 :=
```
