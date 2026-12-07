---
type: definition
title: "The flip idele associated to an integral unit and a sign"
status: draft
depends_on: [grh_a, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flipIdele"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "18-19"
  statement_hash: "24408b0e21a5"
  proof_hash: "065426a7a964"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`\alpha\in\mathbb A_{E,f}^{\times}`$ for the finite idele in the Weil datum and $`\overline\alpha`$ for its image under the involution of the finite adele ring induced by CM conjugation. Let $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ be the subring of finite adeles integral at every finite place; its units are viewed in $`\mathbb A_{E,f}^{\times}`$.

For $`c\in\widehat{\mathcal O}_E^{\times}`$ and $`t\in\mathbb Z^{\times}=\{1,-1\}`$, we write $`\mathfrak f_{c,t}`$ for the flip idele, defined by its two components under the canonical identification of units in the product adele ring $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ with pairs of units:

```math
\mathfrak f_{c,t}=\bigl((t\cdot 1_{\mathbb C})_{w\mid\infty},\;c\,\alpha\,(\overline\alpha)^{-1}\bigr).
```

The infinite component is the same complex sign at every infinite place. The finite component is a product in $`\mathbb A_{E,f}^{\times}`$, with inversion taken in that group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L18-L19)

```lean
/-- For a sign t and a unit c of Ô, the idele with component t at every infinite place and
finite part cα/ᾱ. -/
@[simps! -isSimp val] noncomputable def flipIdele (c : (Ô E)ˣ) (t : ℤˣ) :
    (𝔸 E)ˣ := MulEquiv.prodUnits.symm (t.map (castRingHom _).1, c.map (Ô E).subtype * α * star α⁻¹)
```
