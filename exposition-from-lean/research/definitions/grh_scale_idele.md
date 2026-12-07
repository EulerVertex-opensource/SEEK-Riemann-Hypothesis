---
type: definition
title: "Scaling idele attached to Weil data"
status: draft
depends_on: [grh_a, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeilData.scaleIdele"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "49-50"
  statement_hash: "5be2da4e90ac"
  proof_hash: "ae15a6620b71"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Fix a [Weil datum](grh_weil_data.md) $`\mathcal W`$ on $`E`$, and let $`\jmath\in E`$ and $`\alpha\in\mathbb A_{E,f}^\times`$ be its distinguished element and finite idele. By definition of the Weil datum, $`\mathrm{Im}(\Phi_w(\jmath))>0`$ at every infinite place $`w`$.

We write $`\xi_{\mathcal W}`$ for the scaling idele, the unit of the [ring](grh_a.md) $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ whose underlying adele is

```math
\left(\left(\frac{1}{\sqrt{2\pi\mathrm{Im}(\Phi_w(\jmath))}}\right)_{w\mid\infty},\ \alpha\right).
```

The square root is the positive real square root, viewed in $`\mathbb C`$ before taking the reciprocal. Its argument is positive, so each infinite component is nonzero. The inverse adele has infinite component $`\sqrt{2\pi\mathrm{Im}(\Phi_w(\jmath))}`$ at $`w`$ and finite component $`\alpha^{-1}`$. Both products of the adele and its inverse are the identity under componentwise multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L49-L50)

```lean
/-- The idele whose component at each infinite place τ is (2π Im τȷ)^(-1/2) and whose finite
part is α. -/
@[simps! -isSimp val_fst val_snd] noncomputable def scaleIdele : (𝔸 E)ˣ := MulEquiv.prodUnits.symm
    (MulEquiv.piUnits.symm fun w ↦ .mk0 ↑(√(2 * .pi * _))⁻¹ (mod_cast by positivity [im_pos w]), α)
```
