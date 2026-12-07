---
type: definition
title: "Adelic coordinate changes preserving the Gaussian and reversing the finite Hermitian square"
status: draft
depends_on: [grh_a, grh_adelic_sum, grh_real_heis, grh_real_signs, grh_std_lattice_psi0, grh_std_lattice_half, grh_std_lattice_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "24-36"
  statement_hash: "530e8fe594b0"
  proof_hash: "7381988bf80d"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ and $`I_1`$ be finite index sets. Fix a unital ring homomorphism $`\sigma\colon\mathbb C\to\mathbb C`$ and sign functions $`s_1\colon I_1\to\mathbb Z^\times`$ and $`s\colon I\to\mathbb Z^\times`$, where $`\mathbb Z^\times=\{1,-1\}`$. The maps below run from the coordinates for $`s`$ to those for $`s_1`$.

Write $`V_E^\infty`$ for the set of infinite places of $`E`$, $`\mathbb A_{E,f}`$ for its finite adele ring, and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the [ring of adeles with complex infinite components](grh_a.md). For a finite index set $`J`$, put $`R_J=\mathbb C^{V_E^\infty\times J}`$ and $`F_J=\mathbb A_{E,f}^{J}`$. Write $`\widehat{\mathcal O}_E^{J}\subseteq F_J`$ for the [standard lattice](grh_std_lattice_2.md), the additive subgroup of vectors whose coordinates are integral at every finite place. In complex coordinates, $`\overline{a}`$ denotes complex conjugation. On finite adeles it denotes the involution induced by CM conjugation on $`E`$. For $`x,y\in F_J`$, put $`h_J(y,x)=\sum_{i\in J}\overline{y_i}x_i`$.

Let $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the element and finite idele of the fixed Weil datum. Let $`\psi_0(u)=\psi_f(j\alpha\overline\alpha\,u)`$ be the [additive character attached to the Weil data](grh_std_lattice_psi0.md), using the diagonal embedding of $`E`$ into the finite adeles and viewing the values in $`\mathbb C`$. Here $`\psi_f(u)=\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a))`$ for any $`a\in E`$ such that $`u-a\in\widehat{\mathcal O}_E`$. In the formulas below, $`\tfrac12`$ in a finite adelic expression denotes the image of $`2^{-1}\in E`$.

For a sign function $`t\colon J\to\mathbb Z^\times`$, the archimedean bicharacter $`\beta_t`$ of the [Heisenberg datum](grh_real_heis.md) on $`R_J`$ with signs $`t`$ and the Gaussian vacuum function $`\varphi^\circ_\infty`$ on $`R_J`$, for $`x,y\in R_J`$, are

```math
\begin{aligned}
\beta_t(x,y)&=\exp\!\left(\frac12\sum_{(w,i)\in V_E^\infty\times J}t(i)\bigl(\overline{y_{w,i}}x_{w,i}-\overline{x_{w,i}}y_{w,i}\bigr)\right),\\
\varphi^\circ_\infty(x)&=\exp\!\left(-\frac12\sum_{(w,i)\in V_E^\infty\times J}|x_{w,i}|^2\right).
\end{aligned}
```

The [orthogonal-sum coordinates](grh_adelic_sum.md) $`\Sigma_t\colon R_J\times F_J\to\mathbb A_E^J`$ are given by

```math
\Sigma_t(u,v)_i=\kappa\cdot\bigl((u_{w,i})_{w\in V_E^\infty},v_i\bigr),\qquad
\kappa=\bigl(((2\pi\mathrm{Im}\Phi_w(j))^{-1/2})_{w\in V_E^\infty},\alpha\bigr)\in\mathbb A_E^{\times}.
```

We write $`\mathrm{Std}_\sigma(s_1,s)`$ for the set of adelic coordinate changes defined as follows. An element $`D\in\mathrm{Std}_\sigma(s_1,s)`$ consists of three isomorphisms of topological additive groups, the adelic map $`\phi\colon\mathbb A_E^I\to\mathbb A_E^{I_1}`$, the archimedean part $`\phi_\infty\colon R_I\to R_{I_1}`$, and the finite part $`\phi_f\colon F_I\to F_{I_1}`$, and it is required that the following six conditions hold.

1. For every $`(u,v)\in R_I\times F_I`$, the maps satisfy the coordinate identity

   $`\displaystyle \phi(\Sigma_s(u,v))=\Sigma_{s_1}(\phi_\infty u,\phi_f v).`$

2. For every $`x,y\in R_I`$, the archimedean bicharacters satisfy

   $`\displaystyle \sigma\bigl(\beta_{s_1}(\phi_\infty x,\phi_\infty y)\bigr)=\beta_s(x,y).`$

3. For every $`x\in R_I`$, the Gaussian satisfies

   $`\displaystyle \varphi^\circ_\infty(\phi_\infty x)=\varphi^\circ_\infty(x).`$

4. For every $`x,y\in F_I`$, the finite adelic character values satisfy

   $`\displaystyle \sigma\!\left(\psi_0\!\left(\tfrac12 h_{I_1}(\phi_f y,\phi_f x)\right)\right)=\psi_0\!\left(\tfrac12 h_I(y,x)\right).`$

5. For every $`x\in F_I`$, the Hermitian square satisfies the following equality in $`\mathbb A_{E,f}`$:

   $`\displaystyle h_{I_1}(\phi_f x,\phi_f x)=-h_I(x,x).`$

6. For every $`x\in F_I`$, membership in the standard lattice satisfies

   $`\displaystyle \phi_f x\in \widehat{\mathcal O}_E^{I_1}\quad\Longleftrightarrow\quad x\in \widehat{\mathcal O}_E^{I}.`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L24-L36)

```lean
/-- A change of adelic coordinates φ = A × B keeping β up to σ, where the real part A keeps the
Gaussian and the finite part B keeps Ô^n and turns x*x into −x*x. -/
structure Std (σ : ℂ →+* ℂ) s₁ s where
  φ : (n → 𝔸 E) ≃ₜ+ (n₁ → 𝔸 E)
  realEquiv : (_ → ℂ) ≃ₜ+ (_ → ℂ)
  finEquiv : (n → 𝔸f E) ≃ₜ+ (_ → 𝔸f E)
  apply_adelicSum y : φ ((adelicSum E s).equiv y) =
    (adelicSum E s₁).equiv (realEquiv y.1, finEquiv y.2)
  beta_realEquiv x y : σ ((realHeis (realSigns E s₁)).β (realEquiv x) (realEquiv y)) =
    (realHeis (realSigns E s)).β x y
  vac_realEquiv x : realVac (realEquiv x) = realVac x
  psi₀_finEquiv x y : σ (psi₀ E (half * star (finEquiv y) ⬝ᵥ finEquiv x)) =
    psi₀ E (half * star y ⬝ᵥ x)
  dot_finEquiv x : star (finEquiv x) ⬝ᵥ finEquiv x = -star x ⬝ᵥ x
  finEquiv_mem x : finEquiv x ∈ stdLattice .. ↔ x ∈ stdLattice ..
```
