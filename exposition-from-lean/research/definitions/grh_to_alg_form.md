---
type: definition
title: "Complex linear equivalence between forms of Harish–Chandra type and smooth algebraic forms"
status: draft
depends_on: [grh_space_2, grh_space_is_std, grh_is_hc_param_2, grh_space_form, grh_type_kernel, grh_alg_form, grh_of_alg_form, grh_weyl_index, grh_conj_weyl_rep, grh_highest_vector, grh_weight_rep, grh_ds_coeff, grh_gram_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.toAlgForm"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "71-85"
  statement_hash: "78b0afff4408"
  proof_hash: "af00cde5d616"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and write $`V_E^\infty`$ for its set of infinite places. Let $`n`$ be a finite index set of cardinality $`N`$. Fix $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, $`e:V_E^\infty\to\mathbb Z`$, $`\ell:V_E^\infty\to(n\to\mathbb Z)`$, and $`s:n\to\mathbb Z^\times`$. Let $`V=(J,a)`$ be a [space](grh_space_2.md) of signs $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`a\in\mathrm{GL}_n(\mathbb A_E)`$, and $`a^*J_{\mathbb A_E}a`$ has archimedean components $`\mathrm{diag}(s)`$ and finite component $`I`$. Assume $`V`$ is [standard](grh_space_is_std.md), meaning $`s(i)=1`$ for every $`i\in n`$ and $`a=I`$. Assume that $`\ell`$ is [twice the Harish–Chandra parameter](grh_is_hc_param_2.md) of $`(\kappa,e)`$. This means that for every $`w\in V_E^\infty`$, the map $`\ell_w:n\to\mathbb Z`$ is injective and, for every $`i\in n`$, there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
\ell_w(i)=2\left(e_w+\sum_{p< h< N}\kappa_w(h)\right)+N-1-2p,
```

where the sum is over natural numbers $`h`$ and the arithmetic on the right is in $`\mathbb Z`$.

Put $`G_\infty=\prod_{w\in V_E^\infty}U(\mathrm{diag}(s))(\mathbb C)`$ and $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I\}`$, and set $`G=G_\infty\times G_f`$. The [type kernel](grh_type_kernel.md) $`e_{\ell,s}`$ (a function on $`G_\infty`$, not to be confused with the integer weight $`e`$) is

```math
e_{\ell,s}(x)=\prod_{w\in V_E^\infty}d_w\,\overline{\psi_{\ell_w}(x_w)},
\qquad
 d_w=\left(\int_{U(\mathrm{diag}(s))(\mathbb C)}|\psi_{\ell_w}(t)|^2\,d\mu_w(t)\right)^{-1},
```

where $`\psi_{\ell_w}`$ is the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md) for $`\ell_w`$ and signs $`s`$, restricted to the indicated unitary group. Here $`\mu_w`$ is the measure with which that group is equipped, and the real reciprocal at zero is zero. Write $`\mu_\infty`$ for the measure with which $`G_\infty`$ is equipped. The domain $`\mathcal A(V,e_{\ell,s})`$ of [automorphic forms of type](grh_space_form.md) $`e_{\ell,s}`$ consists of continuous, bounded functions $`F:G\to\mathbb C`$ that are invariant on the left under the rational subgroup $`\Gamma_V`$ and invariant on the right under $`\{1\}\times K`$ for some open subgroup $`K\le G_f`$. They also satisfy $`R_\infty(e_{\ell,s})F=F`$ whenever $`e_{\ell,s}`$ is integrable, where

```math
(R_\infty(e_{\ell,s})F)(u,g)=\int_{G_\infty}e_{\ell,s}(x)F(ux,g)\,d\mu_\infty(x).
```

Let $`I_{n,\kappa}`$ be the finite index set of [families of chosen standard tableaux](grh_weyl_index.md) and let $`W=\mathbb C^{I_{n,\kappa}}`$. Write $`\rho=\overline\rho_{\kappa,e}`$ for the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md), the action of $`G_\infty`$ on $`W`$ given by the Weyl representation on the entrywise complex conjugates of its matrix arguments. The codomain $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ is the space of [algebraic forms](grh_alg_form.md), the functions $`\phi:G_f\to W`$ with open right stabilizer $`\mathrm{Stab}_R(\phi)=\{b\in G_f:\phi(gb)=\phi(g)\text{ for all }g\in G_f\}`$ and with

```math
\phi(\gamma_f g)=\rho(\gamma_\infty)\phi(g)
\quad\text{for all }\gamma\in U(I)(E),\ g\in G_f.
```

Here $`(\gamma_\infty,\gamma_f)`$ are the adelic components of the rational embedding for the standard space. Let $`v=v^+_{\kappa,\ell}\in W`$ be the [highest weight coordinate vector](grh_highest_vector.md). Its coordinates are the basis minor products evaluated at the array whose row $`(w,i)`$ has a $`1`$ in column $`\#\{j\in n:\ell_w(j)>\ell_w(i)\}`$ and zeros elsewhere. Let $`\langle\xi,\eta\rangle_{G_{n,\kappa}}=\xi^*G_{n,\kappa}\eta`$ be the [Gram form](grh_gram_form.md), where $`G_{n,\kappa}`$ is the integer Gram matrix of the Weyl lattice viewed over $`\mathbb C`$.

We write $`F\mapsto\phi_F`$ for the complex linear equivalence $`T:\mathcal A(V,e_{\ell,s})\simeq_{\mathbb C}\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$, $`TF=\phi_F`$, whose forward and inverse maps are

```math
(TF)(g)=\int_{G_\infty}\bigl(|I_{n,\kappa}|\,F(x,g)\bigr)\,\rho(x)v\,d\mu_\infty(x),
\qquad
(T^{-1}\phi)(u,g)=\langle v,\rho(u^{-1})\phi(g)\rangle_{G_{n,\kappa}}.
```

The factor $`|I_{n,\kappa}|`$ in the first integral is viewed as a complex scalar. The integrals are Bochner integrals, which are zero for nonintegrable integrands. The construction takes the [highest-vector coefficient map](grh_of_alg_form.md) $`\phi\mapsto F_\phi`$, whose values lie in $`\mathcal A(V,e_{\ell,s})`$ by [the adelic form of prescribed type attached to an algebraic form](../assets/grh_is_form_of_alg_form.md), regards this bijective complex linear map onto $`\mathcal A(V,e_{\ell,s})`$ as a linear equivalence, and takes its inverse. The maps preserve pointwise addition and complex scalar multiplication and satisfy $`T^{-1}(TF)=F`$ and $`T(T^{-1}\phi)=\phi`$ on their respective spaces.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L71-L85)

```lean
/-- For V standard and l twice the Harish-Chandra parameter of (κ, e), the linear isomorphism F
↦ φ_F from forms of type e_l to smooth algebraic forms of weight (κ, e). -/
noncomputable def toAlgForm (V : Space E n s) [i : V.IsStd] (h : IsHCParam κ e l) :
  V.Form (typeKernel l s) ≃ₗ[ℂ] AlgForm n κ e := .symm (.ofBijective ((ofAlgForm ..).codRestrict _
  (isForm_ofAlgForm h)) (by exact i.std_induction ⟨(injective_iff_map_eq_zero _).2 fun φ z ↦ by
  ext; exact highestVector_cyclic (h · |>.1) e (.proj _) _ (.inl (inv_inv · ▸ congr($z.1 (_, _)))),
  fun ⟨y, ⟨c, r, K, k⟩, _, f⟩ ↦
  ⟨⟨fun g ↦ ∫ x, (Fintype.card (WeylIndex n κ) * y (x, g)) • conjWeylRep κ e x (highestVector κ l),
  isOpen_mono (H₁ := K.1) (H₂ := rightStab _) (fun a b g ↦ by simp [← k a b ⟨_, g⟩]) K.2,
  fun γ g ↦ ((MeasureTheory.integral_mul_left_eq_self
  ..).symm.trans (by simp [← r _ ⟨γ, rfl⟩ (_, g)]; rfl)).trans ((weightRep κ e _
  γ).toContinuousLinearMap.integral_comp_comm integrable_of_compactSpace)⟩, Subtype.ext (.trans
  (funext fun ⟨x, g⟩ ↦ ((MeasureTheory.integral_mul_left_eq_self _ x).trans ((gramForm (n :=
  n) _ ∘ₗ conjWeylRep κ e _).toContinuousLinearMap.integral_comp_comm
  integrable_of_compactSpace)).symm.trans (by
    simp [h.prod_formalDegree, h.gramForm_conjWeylRep_eq_dsCoeff, ← Complex.ofReal_prod]; ac_rfl))
  (f integrable_of_compactSpace))⟩⟩))
```
