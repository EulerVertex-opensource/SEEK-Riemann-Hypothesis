---
type: definition
title: "Product form of a divided splitting at a glued point"
status: draft
depends_on: [grh_divided_splitting, grh_divided_lattice, grh_aux_pair_2, grh_form_v, grh_aux_pair_kappa, grh_delta_form, grh_schur_2, grh_mixed_cartan, grh_weyl_index, grh_aux_pair_det_exp, grh_level_places_places, grh_std_space_2, grh_supported_on, grh_weil_data]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "DividedSplitting.productForm"
  module: "New.Rows.GluedFormTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/GluedFormTheta.lean"
  lines: "246-248"
uses_definitions: [grh_conj_weyl_rep, grh_aux_pair_level_group, grh_aux_level_char]
---

## Statement

Let $`E`$ be a CM number field with Weil data, $`O`$ an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$ with embedding $`u_O:r\hookrightarrow n`$, column counts $`k^\pm=k^\pm_O`$ and [mixed weight](grh_aux_pair_kappa.md) $`\kappa_O`$, and let $`V`$ be a [divided splitting](grh_divided_splitting.md) of $`O`$ with blocks $`N,m`$, bijection $`\varepsilon:N\sqcup m\to n`$ and fixed embedding $`f_V:r\hookrightarrow N`$. Let $`L`$ be a [divided lattice](grh_divided_lattice.md) for $`O`$ with point $`\gamma_L`$. Write $`G_f(b)=\{g\in\mathrm{GL}_b(\mathbb A_{E,f}):g^*g=1\}`$, $`K_0(b)=G_f(b)\cap\mathrm{GL}_b(\widehat{\mathcal O}_E)`$, and $`I_{b,\kappa}`$ for the [Weyl index set](grh_weyl_index.md) of shape $`\kappa`$ on $`b`$. For an injection $`v:x\hookrightarrow y`$ let $`\mathrm{Inc}(v)`$ be the $`y\times x`$ matrix whose column $`i`$ is the standard basis vector at $`v(i)`$ (over whatever ring is in use).

*Cartan product at the identity.* Let $`S_+=S_{k^+}(\mathrm{Inc}(\varepsilon\circ\mathrm{inl}))`$ and $`S_-=S_{k^-}(\mathrm{Inc}(\varepsilon\circ\mathrm{inr}))`$ be the complex [Schur matrices](grh_schur_2.md) of the constant families (the same matrix at every infinite place) of these inclusion matrices; $`S_+`$ has rows $`I_{n,k^+}`$ and columns $`I_{N,k^+}`$, and $`S_-`$ has rows $`I_{n,k^-}`$ and columns $`I_{m,k^-}`$. Let $`\Lambda`$ be the integral left inverse, chosen in the [mixed Cartan embedding](grh_mixed_cartan.md) of $`(n,k^+,k^-)`$, viewed as a complex matrix with rows $`I_{n,\kappa_O}`$ and columns $`I_{n,k^+}\times I_{n,k^-}`$. For $`y\in\mathbb C^{I_{N,k^+}}`$ and $`\eta\in\mathbb C^{I_{m,k^-}}`$ put
```math
\Pi(y,\eta)=\Lambda\bigl((S_+y)\otimes(S_-\eta)\bigr)\in\mathbb C^{I_{n,\kappa_O}},\qquad\bigl((S_+y)\otimes(S_-\eta)\bigr)_{(\alpha,\beta)}=(S_+y)_\alpha(S_-\eta)_\beta .
```
($`\Pi`$ is the Cartan product of $`\varepsilon`$ at the identity family; it is bilinear.)

*The point.* Let $`e=\varepsilon\circ\mathrm{inl}\circ f_V:r\hookrightarrow n`$. Fix the element $`k\in K_0(n)`$ chosen in the formalization with the following support and reduction conditions: $`k`$ has identity component at every finite place $`w`$ with $`w,\bar w`$ outside the level places of $`O`$, its reduction $`\bar k_w`$ at each chosen place $`w`$ satisfies $`\bar k_w\mathrm{Inc}(u_O)=\mathrm{Inc}(u_O)`$, and at each twist place $`w`$ it satisfies $`\bar k_w^{\mathsf T}\mathrm{Inc}(e)=\mathrm{Inc}(u_O)`$. For $`h=(h_1,h_2)\in G_f(N)\times G_f(m)`$ let $`\mathrm{diag}_\varepsilon(h_1,h_2)\in G_f(n)`$ be the block diagonal matrix $`\begin{pmatrix}h_1&0\\0&h_2\end{pmatrix}`$ relabelled along $`\varepsilon`$, and put
```math
x_{h,L}=\mathrm{diag}_\varepsilon(h_1,h_2)\,\gamma_L\,k\in G_f(n).
```

*Definition.* For $`h`$ and $`y\in\mathbb C^{I_{N,k^+}}`$, the product form is the complex-linear map
```math
\Pi^{V,L}_{h,y}:\mathbb C^{I_{m,k^-}}\to\mathcal F_V(O),\qquad \Pi^{V,L}_{h,y}(\eta)=\delta_{x_{h,L}}\bigl(\Pi(y,\eta)\bigr),
```
where $`\mathcal F_V(O)`$ is the space of [algebraic forms at auxiliary level](grh_form_v.md) of $`O`$ and $`\delta_x`$ is the [delta form](grh_delta_form.md) at $`x`$ in that space (rational group $`U(I_n)(E)`$ acting via the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) of weight $`(\kappa_O,e_O)`$ evaluated on its components at the infinite places, the [auxiliary level subgroup](grh_aux_pair_level_group.md) $`K=K_O`$ and its character $`\chi_O=\bar\chi_O\circ\mathrm{red}`$, where $`\bar\chi_O`$ is the [auxiliary residue-level character](grh_aux_level_char.md) of $`O`$ and $`\mathrm{red}`$ is reduction at its level places).

## Formalization

```lean
noncomputable def pointForm : (WeylIndex n O.κ → ℂ) →ₗ[ℂ] O.FormV :=
  deltaForm _ _ _ (h * (exists_reduceAt_mul_incl_eq hY e).choose)

noncomputable def cartanProduct (g : Φ → GL n R) :=
  ((vecMulVecBilin ..).compl₁₂ (schur kp (g · |>.1.submatrix
  id (ε ∘ inl))).mulVecLin (schur km fun τ ↦ (g τ)⁻¹.1ᵀ.submatrix id (ε ∘ inr)).mulVecLin).compr₂
  (((mixedCartan ..).2.choose.map (↑)).mulVecLin ∘ₗ .pi fun p ↦ entryLinearMap _ _ p.1 p.2)

noncomputable def DividedSplitting.productForm h (y : WeylIndex N O.colsPlus → ℂ) :=
  pointForm (U.block V.ε h * L.γ) (fun _ ↦ inclMatrix_mulVecLin_injective O.incl _)
  (V.fixedEmb.trans (.trans .inl V.toEmbedding)) ∘ₗ cartanProduct V.ε 1 y
```
