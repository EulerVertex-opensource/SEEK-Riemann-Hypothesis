---
type: definition
title: "Linear equivalence between fixed algebraic forms and fixed forms of Harish–Chandra type"
status: draft
depends_on: [grh_type_kernel, grh_to_alg_form, grh_is_hc_param_2, grh_ds_kernel, grh_formal_degree, grh_ds_coeff, grh_alg_form, grh_std_space_2, grh_weight_rep, grh_weyl_index, grh_space_form, grh_highest_vector, grh_conj_weyl_rep, grh_gram_form, grh_level_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.algFormEquiv"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "99-100"
  statement_hash: "96cc219cd386"
  proof_hash: "56db29dc9140"
uses_definitions: [grh_form_rep]
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set of cardinality $`N`$. Write $`V_E^\infty`$ for the set of infinite places of $`E`$. Take functions $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$, $`e:V_E^\infty\to\mathbb Z`$, $`l:V_E^\infty\to(n\to\mathbb Z)`$, and $`s:n\to\mathbb Z^\times`$. Let $`V=(J,x)`$ be a standard space of signs $`s`$. Its data are a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles, where $`J_{\mathbb A}`$ denotes the entrywise adelic image of $`J`$. Standardness means $`s(i)=1`$ for every $`i\in n`$ and $`x=1`$.

Assume that $`l`$ is [twice the Harish–Chandra parameter](grh_is_hc_param_2.md) of $`(\kappa,e)`$. This means that for each $`w\in V_E^\infty`$, $`l_w`$ is injective and for every $`i\in n`$ there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
l_w(i)=2\left(e(w)+\sum_{p< j< N}\kappa(w,j)\right)+N-1-2p,
```

with the arithmetic on the right taken in $`\mathbb Z`$.

Let $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$ and let $`G_\infty`$ be the product over $`V_E^\infty`$ of the complex unitary groups for $`\mathrm{diag}(s)`$. Put $`G=G_\infty\times G_f`$. On $`G_\infty`$ define the type function, the [product kernel](grh_type_kernel.md) $`e_{l,s}`$ (a function on $`G_\infty`$, not to be confused with the integer weight $`e`$),

```math
e_{l,s}(u)=\prod_{w\in V_E^\infty}e_{l_w}(u_w),
\qquad
e_{l_w}(u_w)=\deg_{l_w}\,\overline{\psi_{l_w}(u_w)},
```

where $`e_{l_w}`$ is the [discrete-series kernel](grh_ds_kernel.md), $`\deg_{l_w}`$ the [formal degree](grh_formal_degree.md), and $`\psi_{l_w}`$ the [normalized Flensted–Jensen coefficient](grh_ds_coeff.md) attached to $`l_w`$.

For any subgroup $`K\le G_f`$, we write $`\phi\longmapsto F_\phi`$ for the complex-linear equivalence from the $`K`$-fixed subspace of $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ to the $`K`$-fixed subspace of $`\mathcal A(V,e_{l,s})`$. Here an [algebraic form](grh_alg_form.md) $`\phi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ is a function $`\phi:G_f\to\mathbb C^{I_{n,\kappa}}`$ with open right stabilizer and $`\phi(\gamma_f g)=\rho^{I_n}_{\kappa,e}(\gamma)\phi(g)`$ for every rational unitary element $`\gamma`$ of the [standard space](grh_std_space_2.md) $`I_n`$, where $`\rho^{I_n}_{\kappa,e}`$ is the [weight representation](grh_weight_rep.md). The coordinate index $`I_{n,\kappa}`$ [consists of families of chosen standard fillings](grh_weyl_index.md), one at each infinite place. The space $`\mathcal A(V,e_{l,s})`$ of [automorphic forms of type](grh_space_form.md) $`e_{l,s}`$ consists of complex-valued functions $`F`$ on $`G`$ such that $`F`$ is automorphic for $`V`$, bounded in norm, and satisfying $`R_\infty(e_{l,s})F=F`$ if $`e_{l,s}`$ is integrable, where $`R_\infty`$ is the right convolution over $`G_\infty`$. The fixed conditions are $`\phi(gk)=\phi(g)`$ and $`F(u,gk)=F(u,g)`$, respectively, for all arguments and all $`k\in K`$. Both are level spaces for the trivial character.

Write $`T\colon F\mapsto\phi_F`$ for the [ambient equivalence](grh_to_alg_form.md) from forms of type $`e_{l,s}`$ to algebraic forms. The forward map is the restriction of $`T^{-1}`$, and the inverse map is the restriction of $`T`$. Explicitly, put $`v^+=v^+_{\kappa,l}`$, the [highest weight coordinate vector](grh_highest_vector.md), let $`\rho=\overline\rho_{\kappa,e}`$ be the [complex-conjugate Weyl representation](grh_conj_weyl_rep.md) on $`G_\infty`$, and write $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$ for the [Gram form](grh_gram_form.md), conjugate-linear in its first argument and linear in its second. The forward and inverse formulas are

```math
(T^{-1}\phi)(u,g)=\bigl\langle v^+,\rho(u^{-1})\phi(g)\bigr\rangle_{G_{n,\kappa}},
```

```math
(TF)(g)=\int_{G_\infty}\bigl(|I_{n,\kappa}|\,F(u,g)\bigr)\,\rho(u)v^+\,du,
```

where the integral uses the measure on $`G_\infty`$ in the definition of $`F\mapsto\phi_F`$. The forward formula gives a form by [the adelic form of prescribed type attached to an algebraic form](../assets/grh_is_form_of_alg_form.md). By [the intertwining of finite adelic right translation](../assets/grh_to_alg_form_form_rep.md), $`T`$ intertwines the finite right translations $`R_{V,e_{l,s}}`$ on forms and $`R_{\kappa,e}`$ on algebraic forms. For each $`k\in K`$, the translate of $`F`$ by $`k`$ equals $`F`$ exactly when the translate of $`TF`$ by $`k`$ equals $`TF`$, by intertwining and injectivity. Thus the ambient maps restrict to the indicated subspaces. They retain complex linearity, and their composites are the identity on these subspaces because the ambient maps are inverse.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L99-L100)

```lean
/-- For V standard, l twice the Harish-Chandra parameter of (κ, e) and K a subgroup of G_f, the
isomorphism φ ↦ F_φ from K-fixed algebraic forms to K-fixed forms of type e_l. -/
noncomputable def algFormEquiv K : levelSpace (algFormRep κ e) K ≃ₗ[ℂ] levelSpace (V.formRep
  (typeKernel l s)) K := (V.toAlgForm h).symm.ofSubmodules _ _ (by ext; simp [↓← toAlgForm_formRep])
```
