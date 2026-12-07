---
type: definition
title: "Archimedean image in Fock coordinates"
status: draft
depends_on: [grh_real_coord, grh_to_adele_2, grh_weil_data, grh_scale_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realImage"
  module: "Lib.Weil.Construction.FockThetaFunctions"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FockThetaFunctions.lean"
  lines: "19-19"
  statement_hash: "80c8777bfd19"
  proof_hash: "66ddf6674f11"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$, and let $`j\in E`$ be its designated element, which satisfies $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place. Let $`n`$ be any index set and $`\gamma:n\to E`$ any function. Writing $`V_E^\infty`$ for the set of infinite places, we write $`c_\infty(\gamma):V_E^\infty\times n\to\mathbb C`$ for the archimedean image of $`\gamma`$ in Fock coordinates, defined by

```math
c_\infty(\gamma)(w,i)=\sqrt{2\pi\,\mathrm{Im}\Phi_w(j)}\,\Phi_w(\gamma(i)).
```

The square root is the positive real square root, viewed in $`\mathbb C`$ for multiplication. By definition, $`c_\infty(\gamma)`$ is given by the [archimedean Fock coordinates](grh_real_coord.md) of the vector $`(\iota(\gamma(i)))_{i\in n}`$, where $`\iota`$ is the [diagonal embedding](grh_to_adele_2.md): it takes the $`w`$-component of the diagonal adele of $`\gamma(i)`$ and divides it by the $`w`$-component of the [scaling idele](grh_scale_idele.md) $`\xi_{\mathcal W}`$, which is the reciprocal of that square root.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FockThetaFunctions.lean#L19-L19)

```lean
/-- The archimedean image of γ in E^n in Fock's coordinates: the complex vector with entry √(2π
Im τ(ȷ))·τ(γ_i) at (τ, i). -/
noncomputable def realImage p := realCoord (toAdele ∘ γ) p
```
