---
type: definition
title: "Orthogonal sum decomposition of the adelic Heisenberg datum"
status: draft
depends_on: [grh_adelic_heis, grh_real_heis, grh_real_signs, grh_fin_heis, grh_vacuum_fn, grh_std_add_char, grh_std_form_2, grh_trace_one_adele, lib_standard_additive_character_adeles, grh_weil_data, grh_orthogonal_sum, grh_scale_idele, grh_fin_vac, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "adelicSum"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "254-263"
  statement_hash: "8478136b95b1"
  proof_hash: "59c2a0db2541"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. These data require a primitive $`5040`$th root of unity in $`E`$, an element $`j\in E`$ with $`\bar j=-j`$ and $`t_w:=\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and a finite idele $`\alpha`$. At each finite place the valuation of $`j\alpha\bar\alpha`$ is $`\exp(m)`$ in the multiplicative value group, where $`m`$ is the multiplicity of that place's prime in the different of $`E/\mathbb Q`$. The element $`c_0=(1-j^{-1})/2`$ is an algebraic integer. The data also include a continuous unitary Hecke character $`\upsilon`$, trivial on $`E^\times`$, satisfying $`\upsilon(\bar x)=\upsilon(x)^{-1}`$ and $`\upsilon(x)=\prod_w x_w/|x_w|`$ when the finite part of $`x`$ is a unit of the integral finite adele ring. Its value on the chosen local uniformizer idele is $`-1`$ at each finite place fixed by conjugation.

Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$. Write $`V_E^\infty`$ for the set of infinite places, $`I=V_E^\infty\times n`$, $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$, and $`\widehat{\mathcal O}_E\subset \mathbb A_{E,f}`$ for the adeles integral at every finite place. Put $`\mathbb A_E=\mathbb C^{V_E^\infty}\times \mathbb A_{E,f}`$. Write $`X_{i,w}`$ and $`X_{i,f}`$ for the infinite and finite components of $`X_i\in \mathbb A_E`$. A bar denotes complex conjugation on complex coordinates and the CM involution on $`E`$ and its finite adeles. Elements of $`E`$ are embedded in the adeles by the chosen embeddings at infinity and the diagonal embedding at finite places.

We write $`\Sigma_s`$ for the following [orthogonal sum decomposition](grh_orthogonal_sum.md) of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with the [adelic vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ into the [real Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_{s_\infty}`$, for the [sign function](grh_real_signs.md) $`s_\infty(w,i)=s_i`$ on $`I`$, and the [finite Heisenberg datum](grh_fin_heis.md) $`\mathsf H_f`$. Its underlying map is the continuous additive isomorphism with continuous inverse $`T\colon\mathbb C^I\times \mathbb A_{E,f}^n\to \mathbb A_E^n`$ given by coordinatewise multiplication by the [scale idele](grh_scale_idele.md) $`\xi_{\mathcal W}`$, which has infinite components $`\xi_w=(2\pi t_w)^{-1/2}`$ and finite component $`\alpha`$. Explicitly, its forward and inverse maps are

```math
T(y,z)_i=\bigl((\xi_w y_{w,i})_{w\in V_E^\infty},\,\alpha z_i\bigr),\qquad
T^{-1}(X)=\bigl((\xi_w^{-1}X_{i,w})_{(w,i)\in I},\,(\alpha^{-1}X_{i,f})_{i\in n}\bigr).
```

Let $`\psi_f(a)=\exp(2\pi\mathrm i\mathrm{Tr}_{E/\mathbb Q}(b))`$ be the [standard character of the finite adeles](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), where $`b\in E`$ is any element with $`a-b\in\widehat{\mathcal O}_E`$. Define the [standard adelic character](grh_std_add_char.md) by $`\psi_E((a_w)_w,a_f)=\exp(-2\pi\mathrm i\sum_{w\in V_E^\infty}2\mathrm{Re}a_w)\psi_f(a_f)`$. For each $`i\in n`$, put $`d_i=((s_i)_{w\in V_E^\infty},1)\in \mathbb A_E`$, the $`i`$-th diagonal entry of the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$. The adelic, real, and finite bicharacters used in the definition are

```math
\begin{aligned}
\beta_A(X,X')&=\psi_E\!\left(\frac j2\sum_{i\in n}\overline{X'_i}\,d_i X_i\right),\\
\beta_{\mathbb R}(y,y')&=\exp\!\left(\frac12\sum_{(w,i)\in I}s_i\bigl(\overline{y'_{w,i}}y_{w,i}-\overline{y_{w,i}}y'_{w,i}\bigr)\right),\\
\beta_f(z,z')&=\psi_f\!\left(\frac{j\alpha\bar\alpha}{2}\sum_{i\in n}\overline{z'_i}z_i\right).
\end{aligned}
```

It is required that for every $`(y,z),(y',z')\in\mathbb C^I\times \mathbb A_{E,f}^n`$,

```math
\beta_A\bigl(T(y,z),T(y',z')\bigr)=\beta_{\mathbb R}(y,y')\,\beta_f(z,z').
```

The real factor uses the real vacuum $`\varphi^\circ_\infty(y)=\exp(-\tfrac12\sum_{(w,i)\in I}|y_{w,i}|^2)`$ and Lebesgue measure on $`\mathbb C^I`$ scaled by $`\pi^{-|I|}`$. The finite factor uses Haar measure giving $`\widehat{\mathcal O}_E^n`$ mass one and the [finite vacuum](grh_fin_vac.md)

```math
\varphi^\circ_f(z)=\begin{cases}
\psi_f\!\left(\dfrac{c_0j\alpha\bar\alpha}{2}\sum_{i\in n}\overline{z_i}z_i\right),&z\in\widehat{\mathcal O}_E^n,\\
0,&\text{otherwise}.
\end{cases}
```

These two functions are [vacua](grh_heisenberg_is_vacuum.md) for their respective bicharacters and measures. The adelic vacuum function is

```math
\varphi^\circ_{\mathbb A}(X)=\exp\!\left(-\pi\sum_{i\in n}\sum_{w\in V_E^\infty}t_w|X_{i,w}|^2\right)
\begin{cases}
\psi_f\!\left(\dfrac{c_0j}{2}\sum_{i\in n}\overline{X_{i,f}}X_{i,f}\right),&\alpha^{-1}X_{i,f}\in\widehat{\mathcal O}_E\text{ for every }i\in n,\\
0,&\text{otherwise}.
\end{cases}
```

It is required that for every $`(y,z)\in\mathbb C^I\times \mathbb A_{E,f}^n`$,

```math
\varphi^\circ_{\mathbb A}\bigl(T(y,z)\bigr)=\varphi^\circ_\infty(y)\,\varphi^\circ_f(z).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L254-L263)

```lean
/-- The isomorphism (y,z) ↦ κ·(y,z) from complex coordinates times finite adelic vectors onto
𝔸^n, under which β is the product of the real and finite bicharacters. -/
def adelicSum :
  (adelicHeis E s).OrthogonalSum (realHeis (realSigns E s)) (stdLattice.finHeis E n) vacuumFn where
  equiv.toAddEquiv := by use! fun y i ↦ scaleIdele E * ((y.1 ⟨·, i⟩), y.2 i), fun x ↦
    (fun p ↦ ((scaleIdele E)⁻¹ * x p.2).1 p.1,
    ((scaleIdele E)⁻¹ * x · |>.2)) <;> simp_intro _ [funext_iff, ← mul_add, -fst_mul, -snd_mul]
  beta_equiv := by simp [adelicHeis, realHeis, stdLattice.finHeis, stdAddChar, fourierChar, stdForm,
    signMatrix, ← sum_sub_distrib, map_ofNat, ← sum_neg_distrib, re_eq_add_conj, sum_mul]; grind
    [conj_scaleIdele_mul, im_eq_sub_conj, I_sq, =_ map_star_complex, star_j, starRingEnd_apply]
  vac_equiv := by simp [vacuumFn, finVac, realVac, neg_div, mul_pow, ← conj_mul', mem_stdLattice,
        ↓sum_prod_type_right]; grind [conj_scaleIdele_mul, stdLattice.traceOneAdele]
```
