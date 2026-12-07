---
type: lemma
title: "Preservation of the adelic bicharacter under a standard change of coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_adelic_heis, grh_adelic_sum, grh_orthogonal_sum, grh_fin_heis, grh_weil_data, grh_std, grh_std_add_char, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.beta_phi"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "46-48"
  statement_hash: "b738519079b4"
  proof_hash: "c5ab45a91021"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for the set of infinite places, $`\mathbb A_{E,f}`$ for the ring of finite adeles, and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$. Let $`I`$ be a finite index set with signs $`s:I\to\mathbb Z^\times`$, and let $`I_1`$ be a finite index set with signs $`s_1:I_1\to\mathbb Z^\times`$. Let $`\sigma:\mathbb C\to\mathbb C`$ be a unital ring homomorphism and let $`D\in\mathrm{Std}_\sigma(s_1,s)`$ be an [adelic coordinate change](../definitions/grh_std.md) with adelic coordinate map $`\phi:\mathbb A_E^I\to\mathbb A_E^{I_1}`$. For $`t=s`$ or $`s_1`$, write $`\beta_t`$ for the complex-valued bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,t}`$. Thus $`\beta_t(x,y)=\psi_E(\iota(j/2)\,(y^*J_{t,\mathbb A} x))`$, where $`\psi_E`$ is the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$, $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) of $`E`$ into $`\mathbb A_E`$, $`j`$ is from the Weil datum, $`y^*`$ is the conjugate transpose, and $`J_{t,\mathbb A}`$ is the [standard form](../definitions/grh_std_form_2.md), diagonal with entries $`t_i`$ at each infinite place and the identity at the finite places. Then for every $`x,y\in\mathbb A_E^I`$,
```math
\sigma\bigl(\beta_{s_1}(\phi(x),\phi(y))\bigr)=\beta_s(x,y).
```

## Proof

Write $`x=\Sigma_s(a,b)`$ and $`y=\Sigma_s(c,d)`$ in the [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md). Since $`\Sigma_t`$ is an orthogonal sum, $`\beta_t`$ factors as the archimedean bicharacter at $`(a,c)`$ times the bicharacter of $`\mathsf H_f`$ at $`(b,d)`$, and $`\phi`$ acts as $`\phi_\infty\times\phi_f`$ in these coordinates. The defining conditions of $`\mathrm{Std}_\sigma(s_1,s)`$ say that $`\sigma`$ carries each factor for $`s_1`$ at the transformed arguments to the corresponding factor for $`s`$, and $`\sigma`$ is multiplicative.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L46-L48)

```lean
/-- A change of adelic coordinates φ as in `Std` keeps the bicharacter up to σ: σ(β₁(φx,
φy)) = β(x,y) for all x, y. -/
lemma Std.beta_phi : ∀ x y, σ ((adelicHeis E s₁).β (D.φ x) (D.φ y)) = (adelicHeis E s).β x y := by
  simp [reindex_equiv (adelicSum E s).equiv, OrthogonalSum.beta_equiv, finHeis, apply_adelicSum,
    beta_realEquiv, psi₀_finEquiv]
```
