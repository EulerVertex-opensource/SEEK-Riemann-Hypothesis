---
type: definition
title: "Archimedean scaling map into adelic vectors"
status: draft
depends_on: [grh_a, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realVec"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "28-29"
  statement_hash: "101dff68dc48"
  proof_hash: "6004dfa6aa99"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$, and write $`j\in E`$ for its distinguished element, which satisfies $`\mathrm{Im}(\Phi_w(j))>0`$ at every infinite place. Let $`I`$ be any index set, let $`V_E^\infty`$ be the set of infinite places, and write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$.

We write $`\lambda_\infty:\mathbb C^{V_E^\infty\times I}\to\mathbb A_E^I`$ for the archimedean scaling map, the additive homomorphism sending a family $`y`$ to the vector given, for every $`i\in I`$, by

```math
\lambda_\infty(y)(i)=\left(\left(\frac{y(w,i)}{\sqrt{2\pi\,\mathrm{Im}(\Phi_w(j))}}\right)_{w\in V_E^\infty},\;0_{\mathbb A_{E,f}}\right).
```

The square root is the positive real square root, viewed in $`\mathbb C`$ for the division. Addition is pointwise on both sides. The map preserves addition by distributivity in each complex coordinate, and it sends the zero family to the zero adelic vector.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L28-L29)

```lean
/-- The additive map from ℂ^{places × n} to 𝔸^n that multiplies the coordinates at τ by (2π Im
τȷ)^(−1/2) and puts zero at the finite places. -/
def realVec : (InfinitePlace E × n → ℂ) →+ n → 𝔸 E :=
  .mk' (fun y i ↦ ((scaleIdele E).1.1 * (y ⟨·, i⟩), 0)) (by simp [mul_add, funext_iff])
```
