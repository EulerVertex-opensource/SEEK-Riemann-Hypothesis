---
type: lemma
title: "The chosen positive definite G_f-invariant form on weight-κ forms is invariant under the local GL_N(E_w) action"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_unitary_form_translation]
uses_definitions: [grh_space_2, grh_std_form_2, grh_emb_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isUnitary_localFormRep"
  module: "Lib.GaloisRep.LocalGlobal.LocalTranslates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/LocalTranslates.lean"
  lines: "85-86"
  statement_hash: "70de0ce77038"
  proof_hash: "8ad3c985afc9"
---

## Statement

Let $`E`$ be a number field with a CM structure and a CM type, and let $`n`$ be a finite index set, $`N=|n|`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signature $`1`$: a matrix $`J`$ over $`E`$, an adelic point $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the relation $`x^{\mathrm H}Jx=J_{1,\mathbb A}`$, the [standard adelic sign form](../definitions/grh_std_form_2.md) (this relation says the form is $`\mathrm{diag}(1)`$ at infinite places and $`1`$ at finite places). Let $`\kappa=(\kappa_1,\kappa_2)`$ be a weight and $`w`$ a finite place of $`E`$ with $`\bar w\ne w`$. The point $`x`$ defines the [finite adelic component](../definitions/grh_emb_fin.md) $`\gamma\mapsto(x^{-1}\gamma x)_f`$ from $`U(J)(E)`$ to $`G_f`$. Let $`\rho^V_{\kappa_1,\kappa_2}`$ be the [weight representation](../definitions/grh_weight_rep.md) of $`U(J)(E)`$ attached to $`V`$. The [space](../definitions/grh_space_forms.md) $`W=\mathcal A_\kappa(V)`$ consists of functions $`f`$ on $`G_f`$ with values in the coordinate space of this representation and with open right stabiliser, satisfying $`f((x^{-1}\gamma x)_f\,g)=\rho^V_{\kappa_1,\kappa_2}(\gamma)f(g)`$ for all $`\gamma\in U(J)(E)`$ and $`g\in G_f`$. Let $`R_{V,\kappa}`$ be the right-translation representation of $`G_f`$ on $`W`$. By unitarity of right translation on algebraic modular forms there exists a sesquilinear form $`B`$ on $`W`$ (conjugate-linear in the first variable, linear in the second) such that $`B(x,x)>0`$ for all $`x\ne0`$ and $`B(gx,gy)=B(x,y)`$ for all $`g\in G_f`$. Let $`B_0`$ be a form chosen by this existence statement. Let $`\pi_w`$ be the local representation of $`\mathrm{GL}_N(E_w)`$ on $`W`$ given by $`R_{V,\kappa}`$ composed with the split-place embedding $`\iota_w\colon\mathrm{GL}_N(E_w)\to G_f`$. Then $`B_0`$ is a $`\pi_w`$-invariant inner product: $`B_0(x,x)>0`$ for every nonzero $`x\in W`$, and $`B_0(\pi_w(a)x,\pi_w(a)y)=B_0(x,y)`$ for all $`a\in\mathrm{GL}_N(E_w)`$ and $`x,y\in W`$.

## Proof

Since $`\pi_w(a)=R_{V,\kappa}(\iota_w(a))`$, the positivity and $`G_f`$-invariance of $`B_0`$ give its positivity and $`\pi_w`$-invariance.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/LocalTranslates.lean#L85-L86)

```lean
lemma isUnitary_localFormRep : IsUnitary (localFormRep V κ hw).ρ (V.exists_isUnitary_formTranslation
  κ).choose := (V.exists_isUnitary_formTranslation κ).choose_spec.imp id (by tauto)
```
