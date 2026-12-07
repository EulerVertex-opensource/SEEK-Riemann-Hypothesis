---
type: definition
title: "Adelic splitting character twisted by the inverse square root of the idelic norm"
status: draft
depends_on: [grh_a, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chiAdelic"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "71-72"
  statement_hash: "8a9b03a556b1"
  proof_hash: "1142dd4079dc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`\upsilon`$ be the splitting character supplied by this Weil datum. It is a continuous multiplicative character of the ideles with values in the unit circle, trivial on principal ideles. We regard its values as complex numbers.

Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. For an idele $`x\in\mathbb A_E^\times`$, with infinite components $`x_{\infty,w}`$ and finite components $`x_{f,w}`$, the idele norm is

```math
\lvert x\rvert_{\mathbb A}=\left(\prod_{w\mid\infty}|x_{\infty,w}|^2\right)\left(\prod_{w\nmid\infty}\|x_{f,w}\|_w\right).
```

Here $`\|\cdot\|_w`$ is the local norm used at the finite place $`w`$. Only finitely many factors in the finite-place product differ from $`1`$, and an empty product is $`1`$.

We write $`\chi_{\mathbb A}`$ for the monoid homomorphism from $`\mathbb A_E^\times`$ to the multiplicative monoid of $`\mathbb C`$ with underlying function

```math
\chi_{\mathbb A}(x)=\upsilon(x)\left(\sqrt{\lvert x\rvert_{\mathbb A}}\right)^{-1},
```

where the square root is taken in $`\mathbb R`$, embedded in $`\mathbb C`$, and then inverted in $`\mathbb C`$. The idelic norm is positive on ideles. As a monoid homomorphism it satisfies $`\chi_{\mathbb A}(1)=1`$ and $`\chi_{\mathbb A}(xy)=\chi_{\mathbb A}(x)\chi_{\mathbb A}(y)`$ for all ideles $`x,y`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L71-L72)

```lean
/-- The homomorphism x ↦ υ(x)|x|^(−1/2) from the ideles of E to ℂ, with υ the splitting
character and |x| the idele norm. -/
@[local simp] def chiAdelic : (𝔸 E)ˣ →* ℂ :=
  ⟨⟨fun x ↦ υ.1 x * (↑√(ideleAbs x))⁻¹, by simp⟩, by simp [field]⟩
```
