---
type: definition
title: "The module of ℓ-adically integral algebraic modular forms"
status: draft
depends_on: [grh_space_forms, grh_weyl_index, grh_emb_fin, grh_weight_rep, grh_ell_adic_integers]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BaseLevel.ellIntegralForms"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "156-158"
  statement_hash: "ca068b85647f"
  proof_hash: "afc20d11d759"
uses_definitions: []
---

## Statement

Let $`\ell`$ be a prime and fix a ring isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Write $`\mathcal O_{\overline{\mathbb Q}_\ell}`$ for the valuation ring of $`\overline{\mathbb Q}_\ell`$. Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`V=(J,x)`$ be a definite Hermitian space with an adelic point, so $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the Gram matrix $`x^*Jx`$ is the identity at every infinite and finite place. Let $`\kappa=(\kappa_1,\kappa_2)`$ be a weight, with $`\kappa_1(w,k)\in\mathbb N`$ for every infinite place $`w`$ and height $`k\in\mathbb N`$, and $`\kappa_2(w)\in\mathbb Z`$ the determinant exponent at $`w`$.

Write $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=1\}`$ and $`I=I_{n,\kappa_1}`$, the [index set of families of chosen standard fillings](grh_weyl_index.md), one at each infinite place. The ambient space $`\mathcal A_\kappa(V)`$ of [algebraic modular forms](grh_space_forms.md) consists of functions $`f\colon G_f\to\mathbb C^I`$ with open right-translation stabilizer and satisfying $`f((x^{-1}\gamma x)_fg)=\rho^V_{\kappa_1,\kappa_2}(\gamma)f(g)`$ for all $`\gamma\in U(J)(E)`$ and $`g\in G_f`$. Here $`(x^{-1}\gamma x)_f`$ is the [finite component](grh_emb_fin.md) of $`x^{-1}\gamma x`$, and $`\rho^V_{\kappa_1,\kappa_2}`$ is the [weight representation](grh_weight_rep.md) of $`V`$. Regard this space as an $`\mathcal O_{\overline{\mathbb Q}_\ell}`$-module by pointwise scalar multiplication through the restriction of $`\iota_\ell^{-1}`$ to $`\mathcal O_{\overline{\mathbb Q}_\ell}`$.

Let $`K_\ell\subseteq G_f`$ be the subgroup of elements $`g`$ whose component $`g_w`$ lies in $`\mathrm{GL}_n(\mathcal O_{E_w})`$ at every finite place $`w`$ above $`\ell`$, where $`\mathcal O_{E_w}`$ is the local integer ring. We write $`\mathrm{Forms}(V,\kappa)`$ for the $`\mathcal O_{\overline{\mathbb Q}_\ell}`$-submodule of integral forms

```math
\mathrm{Forms}(V,\kappa)
=\bigl\{f\in\mathcal A_\kappa(V)\mid
   \forall g\in K_\ell,\ \forall i\in I,\ \iota_\ell(f(g)(i))\in\mathcal O_{\overline{\mathbb Q}_\ell}\bigr\}.
```

The zero form belongs to this submodule. Addition and scalar multiplication are inherited from the ambient space. After applying $`\iota_\ell`$ to a coordinate, addition becomes addition in the valuation ring and multiplication by $`c\in\mathcal O_{\overline{\mathbb Q}_\ell}`$ becomes multiplication by $`c`$ in that ring.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L156-L158)

```lean
/-- Integral forms: the O-module of forms whose values at all points integral above ℓ have
coordinates that ι sends to ℓ-adic integers. -/
def ellIntegralForms : Submodule EllAdicIntegers (V.forms κ) := by
  use! {f | ∀ g ∈ integralAbove n ℓ, ∀ i, ιℓ (f.1 g i) ∈ valuation.integer} <;> simp_all [add_mem,
    Algebra.smul_def, iota_ell_algebraMap]; exact fun c _ _ h _ m _ ↦ mul_mem c.2 (by tauto)
```
