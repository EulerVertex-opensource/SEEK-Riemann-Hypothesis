---
type: lemma
title: "Reproducing formula for products of holomorphic minors"
status: draft
source:
  kind: note
depends_on: [grh_is_haar_measure_haar_u, grh_integral_eq_of_circle_mean, grh_circle_mean_hol_minors_pi, grh_compact_dual_haar_measure, grh_weight_minors_eq_det_zpow_mul_prod, grh_principal_minor_mul, lib_bochner_integral_basic]
uses_definitions: [grh_is_pos_first_order, grh_is_k_dominant, grh_is_hol_of_weight, grh_hol_minors_pi, grh_diag_torus, grh_haar_u, grh_formalization_conventions, grh_u_sign, grh_weight_minors]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsHolOfWeight.integral_mul_conj_holMinorsPi"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicMinor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean"
  lines: "58-63"
---

## Statement

Let $`n`$ and $`\Phi`$ be finite index types, $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment, $`o : n \to \mathbb{Z}`$ an [injective labeling putting indices of sign](../definitions/grh_is_pos_first_order.md) $`+1`$ first, and $`u : \Phi \to (n \to \mathbb{Z})`$ a family of $`K`$-dominant [weights](../definitions/grh_is_k_dominant.md). Let $`F : U(\mathrm{diag}(\varepsilon))^\Phi \to \mathbb{C}`$ be [holomorphic of weight](../definitions/grh_is_hol_of_weight.md) $`u`$, and let $`m`$ be the [product of holomorphic minor quotients](../definitions/grh_hol_minors_pi.md) for $`\varepsilon`$ and $`u`$. Write $`dh`$ for the product of the designated [compact-dual Haar measures](../definitions/grh_haar_u.md) on the factors $`U(\mathrm{diag}(\varepsilon))`$ [↗](../definitions/grh_u_sign.md). If $`h \mapsto F(h)\,\overline{m(h)}`$ is integrable with respect to $`dh`$, then
```math
\int F(h)\,\overline{m(h)}\, dh = \left(\int |m(h)|^2\, dh\right) F(1).
```

By [item 16 of the formalization conventions](../definitions/grh_formalization_conventions.md), Lean assigns the Bochner integral $`\int |m(h)|^2\,dh`$ the value $`0`$ when $`|m|^2`$ is nonintegrable. For a single factor $`U(1,1)`$, take $`u=0`$ and $`F=0`$. Then $`m=1`$ and $`F\overline m=0`$ is integrable. The Haar volume of $`U(1,1)`$ is infinite, so $`|m|^2=1`$ is nonintegrable in this example.

## Proof

Put $`J=\mathrm{diag}(\varepsilon)`$. Its diagonal entries are signs, so $`J`$ is a Hermitian involution. By [part 6 of the Cayley-chart facts for the compact-dual Haar measure](grh_compact_dual_haar_measure.md), each factor measure is $`\sigma`$-finite. Since $`\Phi`$ is finite, their product $`dh`$ is $`\sigma`$-finite and hence s-finite. For $`\theta\in\mathbb R/\mathbb Z`$, let $`t(\theta)\in U(J)^\Phi`$ have the same [diagonal torus element](../definitions/grh_diag_torus.md) $`\mathrm{diag}((e^{2\pi i\theta o_j})_{j\in n})`$ in every factor. Left multiplication by $`t(\theta)`$ preserves $`dh`$ by [left invariance of each factor measure](../assets/grh_is_haar_measure_haar_u.md). Each $`o_j`$ is an integer, so $`\theta\mapsto e^{2\pi i\theta o_j}`$ is a continuous character of $`\mathbb R/\mathbb Z`$. Matrix multiplication is continuous, so $`(\theta,h)\mapsto t(\theta)h`$ is continuous and jointly measurable for the product Borel $`\sigma`$-algebra, since the spaces are second countable. The assumed integrability of $`F\overline m`$ now allows us to apply the [circle-averaging formula](../assets/grh_integral_eq_of_circle_mean.md) to obtain the integral over $`h`$ of the circle mean of $`F(t(\theta)h)\,\overline{m(t(\theta)h)}`$. This circle mean uses normalized Haar measure on $`\mathbb R/\mathbb Z`$.

Fix $`\tau`$ and write $`H=h_\tau`$ and $`D=\mathrm{diag}(d_i)`$ with $`d_i=e^{2\pi i\theta o_i}`$. For an integer weight $`w`$, write $`W(w,H)`$ for its [determinant-normalized product of minors](../definitions/grh_weight_minors.md). Choose integers $`a,b`$ with $`a\le w_i\le b`$ for all $`i`$. Both $`H`$ and $`DH`$ are invertible, so the [finite product formula](grh_weight_minors_eq_det_zpow_mul_prod.md) expresses $`W(w,H)`$ and $`W(w,DH)`$ as the respective determinants to the power $`a`$ times the principal minors on $`S_t=\{i:w_i\ge t\}`$ for $`a< t\le b`$. The determinant term gains $`(\prod_i d_i)^a`$. Each minor gains $`\prod_{i\in S_t}d_i`$ by [multiplicativity of the principal minor](grh_principal_minor_mul.md), since $`D_{ij}=0`$ for $`i\in S_t`$ and $`j\notin S_t`$. Thus $`d_i`$ occurs with total exponent $`a+\#\{t\in\mathbb Z:a< t\le w_i\}=w_i`$, giving
```math
W(w,DH)=\left(\prod_i d_i^{w_i}\right)W(w,H).
```
In the local quotient defining $`m`$, the numerator has weight $`u_\tau+c_\tau`$ and the denominator has weight $`c_\tau`$, where $`c_{\tau,i}=2\sum_j|u_{\tau,j}|`$ on the positive-sign indices and is zero elsewhere. The common factor $`\prod_i d_i^{c_{\tau,i}}`$ is nonzero and cancels, leaving $`\prod_i d_i^{u_{\tau,i}}`$. Multiplying over $`\tau`$ gives $`m(t(\theta)h) = \bigl(\prod_{\tau, i} e^{2\pi i \theta o_i u_{\tau,i}}\bigr) m(h)`$. For any complex scalar $`a`$ and complex-valued function $`f`$, the identity $`\int af\,d\mu=a\int f\,d\mu`$ holds when $`a=0`$ because both sides vanish. When $`a\ne0`$, multiplication by $`a`$ and by $`a^{-1}`$ are bounded, so $`af`$ is integrable exactly when $`f`$ is. In the integrable case the identity follows from [complex linearity of the Bochner integral, part 2](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md). In the nonintegrable case both integrals vanish by [item 16 of the total-function conventions](../definitions/grh_formalization_conventions.md).

Taking conjugates in the transformation formula for $`m`$ weights $`F(t(\theta)h)`$ by $`\prod_{\tau, i} e^{-2\pi i \theta o_i u_{\tau,i}}`$. For fixed $`h`$, scalar homogeneity takes the remaining factor $`\overline{m(h)}`$ outside the circle integral. By the [circle mean formula for holomorphic quotients of principal minors](../assets/grh_circle_mean_hol_minors_pi.md), the weighted mean of $`F(t(\theta)h)`$ equals $`m(h)F(1)`$. Thus the full circle mean is
```math
\int_{\mathbb{R}/\mathbb{Z}} F(t(\theta)h)\,\overline{m(t(\theta)h)}\,d\theta
= \overline{m(h)}\,m(h)F(1) = |m(h)|^2F(1).
```
Integrating this identity in the averaging formula and applying the same homogeneity with $`a=F(1)`$ gives the result, since the real integral of $`|m|^2`$ agrees with its integral in $`\mathbb C`$. The inclusion $`\mathbb R\hookrightarrow\mathbb C`$ is isometric with real part as a bounded left inverse, so it preserves and reflects integrability and commutes with integration in the integrable case. In the nonintegrable case both integrals vanish by item 16.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicMinor.lean#L58-L63)

```lean
lemma IsHolOfWeight.integral_mul_conj_holMinorsPi (hi : Integrable fun h ↦ F h * conj (holMinorsPi ε
  u h)) : ∫ h, F h * conj (holMinorsPi ε u h) = (∫ h, ‖holMinorsPi ε u h‖ ^ 2) * F 1 := by
  rw [← integral_complex_ofReal, ← integral_mul_const, integral_eq_of_circle_mean
    (map_mul_left_eq_self _ fun _ ↦ diagTorus ε fun i ↦ ·.toCircle ^ o i) hi]
  simp [← conj_mul', mul_assoc, ← hF.circle_mean_holMinorsPi, *, ← integral_const_mul, -holMinorsPi]
  congr! 2; simp (disch := simp) [← coe_inv_eq_conj, -pow_ite, mul_div_mul_comm]
```
