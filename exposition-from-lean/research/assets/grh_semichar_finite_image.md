---
type: lemma
title: "Product formula for the finite semicharacter and the archimedean canonical multiplier"
status: draft
source:
  kind: note
depends_on: [grh_vec_at_point_eq_adelic_sum, grh_beta_vec_at_point_eq_one]
uses_definitions: [grh_semichar, grh_canonical_multiplier, grh_real_image, grh_std_lattice_psi0, grh_orthogonal_sum, grh_std_space_2, grh_trace_one_adele, grh_weil_data, grh_real_coord, grh_scale_idele, grh_adelic_sum, grh_real_heis, grh_fin_heis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "semichar_finiteImage"
  module: "Lib.Weil.Construction.FockThetaFunctions"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FockThetaFunctions.lean"
  lines: "55-59"
  statement_hash: "bf69e5689dd0"
  proof_hash: "65803705131b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`j`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ for the corresponding element and finite idele, and put $`c_0=(1-j^{-1})/2`$. Let $`n`$ be a finite index set and fix $`\gamma\in E^n`$. Write $`J=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places, and $`X=\mathbb C^J`$. Let $`b:X\to X`$ be a continuous complex-linear map satisfying $`(bu)_{w,i}=\overline{\Phi_w(c_0)}u_{w,i}`$ for every $`u\in X`$ and $`(w,i)\in J`$. Let $`B:X\to L_{\mathbb C}(X,\mathbb C)`$ be continuous and real-linear, where $`L_{\mathbb C}`$ denotes the space of continuous complex-linear maps, and suppose $`B(l,z)=\sum_{p\in J}\overline{l_p}z_p`$ for every $`l,z\in X`$.

Define $`r\in X`$ and $`f\in\mathbb A_{E,f}^n`$ by $`r_{w,i}=\sqrt{2\pi\mathrm{Im}\Phi_w(j)}\,\Phi_w(\gamma_i)`$ and $`f_i=\alpha^{-1}\iota_f(\gamma_i)`$, where $`\iota_f:E\to\mathbb A_{E,f}`$ is the diagonal embedding; these are the [archimedean image](../definitions/grh_real_image.md) $`r=c_\infty(\gamma)`$ and the finite adelic image $`f=c_f(\gamma)`$. With $`\psi_f`$ the standard finite adelic additive character, the [semicharacter](../definitions/grh_semichar.md) is

```math
\mathrm{sc}(v)=\psi_f\!\left(\tfrac12\iota_f(c_0j)\alpha\overline\alpha\sum_{i\in n}\overline{v_i}v_i\right),\qquad v\in\mathbb A_{E,f}^n,
```

where conjugation on the finite adeles is induced by CM conjugation. Let $`E_B(u,v)=\mathrm{Im}(B(u,v)-B(v,u))/(2\pi)`$ be the Riemann form and $`m_{B,b}(u)=\exp(\pi\mathrm i E_B(bu,u))`$ the [canonical multiplier](../definitions/grh_canonical_multiplier.md). Then

```math
\mathrm{sc}(f)=m_{B,b}(-r)^{-1}.
```

## Proof

The definitions of the [archimedean image](../definitions/grh_real_image.md) and of the [archimedean Fock coordinates](../definitions/grh_real_coord.md), together with the components of the diagonal embedding and of the [scaling idele](../definitions/grh_scale_idele.md) $`\xi_{\mathcal W}`$, give the stated formula for $`r`$. Indeed, at each infinite place the denominator in the Fock coordinates is the reciprocal of $`\sqrt{2\pi\mathrm{Im}\Phi_w(j)}`$. This square root is positive because the Weil data give $`\mathrm{Im}\Phi_w(j)>0`$. The definition of $`c_f`$ gives $`f`$ by applying $`\iota_f`$ and multiplying by $`\alpha^{-1}`$ in each coordinate.

Set $`\delta=c_0\gamma`$ and write $`r_\delta,f_\delta`$ for its images under the same two coordinate maps. Since $`\Phi_w`$ and $`\iota_f`$ are ring homomorphisms, their coordinates are $`(r_\delta)_{w,i}=\Phi_w(c_0)r_{w,i}`$ and $`(f_\delta)_i=\iota_f(c_0)f_i`$. Apply the [triviality of the adelic Heisenberg bicharacter on rational vectors at a point](grh_beta_vec_at_point_eq_one.md) to $`\delta,\gamma`$ in the [standard space](../definitions/grh_std_space_2.md) $`I_n`$, whose signs and adelic point are all the identity. The [reconstruction of the adelic vector at a standard point](grh_vec_at_point_eq_adelic_sum.md) identifies the two vectors at this point with the images of $`(r_\delta,f_\delta)`$ and $`(r,f)`$ under the isomorphism of the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) $`\Sigma_{\mathbf 1}`$. The bicharacter identity required of an [orthogonal sum](../definitions/grh_orthogonal_sum.md) therefore gives

```math
1=\beta_\infty(r_\delta,r)\,\beta_f(f_\delta,f),
```

where $`\beta_\infty`$ is the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{\mathbf 1}`$ with all signs $`+1`$ and $`\beta_f`$ is the bicharacter of the [finite Heisenberg datum](../definitions/grh_fin_heis.md) $`\mathsf H_f`$.

For finite adelic vectors $`a,d`$, the definition of $`\mathsf H_f`$ gives $`\beta_f(a,d)=\psi_0(\tfrac12\sum_i\overline{d_i}a_i)`$, where $`\psi_0(t)=\psi_f(\iota_f(j)\alpha\overline\alpha\,t)`$ is the [additive character attached to the Weil data](../definitions/grh_std_lattice_psi0.md). Thus

```math
\beta_f(f_\delta,f)=\psi_0\!\left(\tfrac12\iota_f(c_0)\sum_{i\in n}\overline{f_i}f_i\right)=\mathrm{sc}(f).
```

For the infinite factor, put $`S=\sum_{(w,i)\in J}\Phi_w(c_0)|r_{w,i}|^2`$. The two dot products in the formula for $`\beta_\infty`$ are $`\sum_p\overline{r_p}(r_\delta)_p=S`$ and $`\sum_p\overline{(r_\delta)_p}r_p=\overline S`$. Hence $`\beta_\infty(r_\delta,r)=\exp((S-\overline S)/2)`$. The coordinate formula for $`b`$ gives $`(b(-r))_{w,i}=-\overline{\Phi_w(c_0)}r_{w,i}`$. Substituting into the formula for $`B`$ yields $`B(b(-r),-r)=S`$ and $`B(-r,b(-r))=\overline S`$. Since $`S-\overline S`$ is purely imaginary, the exponent in the canonical multiplier is

```math
\pi\mathrm i E_B(b(-r),-r)=\frac{\mathrm i}{2}\mathrm{Im}(S-\overline S)=\frac{S-\overline S}{2}.
```

Consequently $`\beta_\infty(r_\delta,r)=m_{B,b}(-r)`$. This complex exponential is nonzero. Multiplying the product identity by its inverse proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FockThetaFunctions.lean#L55-L59)

```lean
/-- Product formula: if b multiplies the coordinates at τ by the conjugate of τ(c₀), then for γ
in E^n the finite factor `stdLattice.semichar` at α⁻¹γ is the inverse of the canonical multiplier of
b at −r, r = `realImage` γ. -/
lemma semichar_finiteImage : semichar (finiteImage γ) =
  (canonicalMultiplier B b (-realImage γ))⁻¹ := by refine eq_inv_of_mul_eq_one_right (.trans
  congr(exp ($(?_)) * psi₀ E $(?_)) (by simpa only [vecAtPoint_eq_adelicSum,
  OrthogonalSum.beta_equiv] using! (beta_vecAtPoint_eq_one (stdSpace ..) ((traceOne : E) • γ)
  γ))) <;> simp [*, stdLattice.traceOneAdele, ↓riemannForm_def, ↓im_eq_sub_conj, -sub_im] <;> grind
```
