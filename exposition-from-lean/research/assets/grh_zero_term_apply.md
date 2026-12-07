---
type: lemma
title: "Pointwise formula for the zero term of a splitting"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_quot_mean, grh_splitting_zero_term, grh_weil_data, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.Splitting.zeroTerm_apply"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "560-561"
  statement_hash: "9d677b8c2485"
  proof_hash: "6a8b5a82bc9c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring. Let $`n,n_0,p`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s_0:n_0\to\mathbb Z^\times`$ be sign functions, and let $`V`$ and $`V_0`$ be the corresponding framed Hermitian spaces over $`E`$. Let $`D`$ be a splitting of $`V`$ over $`V_0`$ indexed by $`p`$, with isotropic frames $`k,\ell`$ and residual embedding $`i`$. If $`X`$ and $`X_0`$ are the adelic frames of $`V`$ and $`V_0`$, write $`\tilde\iota=X^{-1}i_{\mathbb A}X_0`$ and $`\tilde k=X^{-1}k_{\mathbb A}`$, where the subscript $`\mathbb A`$ denotes entrywise diagonal embedding into $`\mathbb A_E`$.

Let $`Q=\mathbb A_E^p/E^p`$ be the additive quotient by the diagonal image of $`E^p`$, let $`\mu_Q`$ be its Haar probability measure, and write $`\tilde q`$ for the fixed representative of $`q\in Q`$ used in the [Haar mean over chosen coset representatives](../definitions/grh_quot_mean.md). For $`W=V,V_0`$, write $`\widetilde g(z)=\theta^{\mathrm{raw}}_W(\varrho_W(z)g)`$ for the function associated to $`g\in\mathcal S(W)`$ by evaluation of the [raw theta functional](../definitions/grh_raw_theta.md). For every $`f\in\mathcal S(V)`$ and every $`y\in\mathbb A_E^{n_0}`$, the [zero-term map](../definitions/grh_splitting_zero_term.md) $`Z_D:\mathcal S(V)\to\mathcal S(V_0)`$ satisfies

```math
\widetilde{Z_Df}(y)
=\int_Q \widetilde f\bigl(\tilde\iota y+\tilde k\tilde q\bigr)\,d\mu_Q(q).
```

The integral is a Bochner integral, taken to be zero if the integrand is not integrable.

## Proof

By definition, $`Z_D`$ is chosen as a continuous linear map $`\mathcal S(V)\to\mathcal S(V_0)`$ whose theta evaluation $`\widetilde{Z_Df}(y)`$ is the Haar mean over $`Q`$ of $`b\mapsto\widetilde f(\tilde\iota y+\tilde kb)`$, and by the definition of the [Haar mean over chosen coset representatives](../definitions/grh_quot_mean.md) this mean is the displayed integral against $`\mu_Q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L560-L561)

```lean
/-- For a splitting of V and f in 𝒮(V), the value of (ev f)~ at y is the mean of f̃(ιy + kb)
over b in 𝔸^p modulo E^p. -/
lemma zeroTerm_apply y : D.zeroTerm f y =
  quotMean (_root_.ratVectors ..) (f <| D.iAdelic *ᵥ y + D.kAdelic *ᵥ ·) := by grind [zeroTerm]
```
