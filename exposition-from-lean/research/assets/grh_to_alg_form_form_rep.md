---
type: lemma
title: "The isomorphism to algebraic forms intertwines finite adelic right translation"
status: draft
source:
  kind: note
depends_on: [grh_alg_form_coeff_alg_form_rep, grh_of_alg_form_to_alg_form]
uses_definitions: [grh_to_alg_form, grh_is_hc_param_2, grh_hc_parameter, grh_type_kernel, grh_ds_kernel, grh_alg_form, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.toAlgForm_formRep"
  module: "Lib.Adelic.CuspForms.AlgebraicForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/AlgebraicForms.lean"
  lines: "91-93"
  statement_hash: "86f698fdf10e"
  proof_hash: "a9aad4a53165"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\Phi`$ be its set of infinite places, and let $`n`$ be a finite index set. Fix $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$, $`e:\Phi\to\mathbb Z`$, $`\ell:\Phi\to(n\to\mathbb Z)`$, and $`s:n\to\mathbb Z^\times`$. Let $`V`$ be a standard space for $`(E,n,s)`$, meaning that all signs $`s_i`$ are $`1`$ and the adelic point of $`V`$ is the identity. Assume that $`\ell`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$, meaning that for every $`w\in\Phi`$, the map $`\ell_w`$ is injective and for every $`i\in n`$ there is a natural number $`p<|n|`$ with $`\ell_w(i)=l_{\kappa,e}(w,p)`$, the [integer Harish–Chandra parameter](../definitions/grh_hc_parameter.md) in rank $`|n|`$.

Write $`G_f=U(1)(\mathbb A_{E,f})`$, the finite adelic unitary group for the identity matrix, and $`G=G_\infty\times G_f`$. Let $`e_{\ell,s}`$ be the [type kernel](../definitions/grh_type_kernel.md) on $`G_\infty`$, given by $`e_{\ell,s}(x)=\prod_{w\in\Phi}e_{\ell_w/2}(x_w)`$, with $`e_{\ell_w/2}`$ the [discrete-series kernel](../definitions/grh_ds_kernel.md). Let $`y\mapsto\phi_y`$ be the [complex-linear isomorphism](../definitions/grh_to_alg_form.md) from $`\mathcal A(V,e_{\ell,s})`$ to the space $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ of smooth [algebraic forms](../definitions/grh_alg_form.md) of weight $`(\kappa,e)`$ on the standard definite space. Write $`R_{V,e_{\ell,s}}(a)`$ and $`R_{\kappa,e}(a)`$ for the right translation on forms and the right translation on algebraic forms, given on underlying functions by $`F(g)\mapsto F(g(1,a))`$ and $`\phi(b)\mapsto\phi(ba)`$, respectively. For every $`a\in G_f`$ and every $`y\in\mathcal A(V,e_{\ell,s})`$,
```math
\phi_{R_{V,e_{\ell,s}}(a)y}=R_{\kappa,e}(a)\phi_y.
```

## Proof

It suffices to check the identity for the inverse map $`\phi\mapsto F_\phi`$. Since $`F_\phi(g)=\langle v^+_{\kappa,\ell},\overline\rho_{\kappa,e}(g_\infty^{-1})\phi(g_f)\rangle_{G_{n,\kappa}}`$ depends on $`g_f`$ only through $`\phi(g_f)`$, the coefficient of $`\phi(\cdot\,a)`$ is $`g\mapsto F_\phi(g(1,a))`$, which is the statement.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/AlgebraicForms.lean#L91-L93)

```lean
/-- The isomorphism `Space.toAlgForm` from forms of type e_l to smooth algebraic forms of weight
(κ, e) commutes with right translation by G_f. -/
@[local simp] lemma toAlgForm_formRep a y : V.toAlgForm h (V.formRep _ a y) =
  algFormRep κ e a (V.toAlgForm h y) := (V.toAlgForm h).eq_symm_apply.1 (Subtype.ext
  ((funext (algFormCoeff_algFormRep _ _)).trans congr($(ofAlgForm_toAlgForm h y) ∘ _)).symm)
```
