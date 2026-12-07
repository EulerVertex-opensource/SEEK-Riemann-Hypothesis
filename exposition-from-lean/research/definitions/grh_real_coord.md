---
type: definition
title: "Archimedean Fock coordinates of an adelic vector"
status: draft
depends_on: [grh_scale_idele, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realCoord"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "33-33"
  statement_hash: "23fc14edea70"
  proof_hash: "7687d8e369c0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. For each infinite place $`\tau`$, let $`\Phi_\tau\colon E\to\mathbb C`$ be the chosen embedding inducing $`\tau`$, and let $`j\in E`$ be the element of the Weil datum. Let $`I`$ be any index set and $`y\colon I\to\mathbb A_E`$, where $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, $`V_E^\infty`$ is the set of infinite places of $`E`$, and $`\mathbb A_{E,f}`$ is the ring of finite adeles. Write $`y_{i,\tau}`$ for the $`\tau`$-component of the archimedean part of $`y(i)`$.

We write $`c_\infty(y)\colon V_E^\infty\times I\to\mathbb C`$ for the archimedean Fock coordinates of $`y`$, defined by
```math
c_\infty(y)(\tau,i)
=\frac{y_{i,\tau}}{\bigl(\sqrt{2\pi\,\mathrm{Im}(\Phi_\tau(j))}\bigr)^{-1}}
=\sqrt{2\pi\,\mathrm{Im}(\Phi_\tau(j))}\,y_{i,\tau}.
```
Here the square root is the nonnegative real square root, viewed in $`\mathbb C`$. The denominator is the $`\tau`$-component of the archimedean part of the [scaling idele](grh_scale_idele.md) $`\xi_{\mathcal W}`$ and is nonzero because the Weil datum gives $`\mathrm{Im}(\Phi_\tau(j))>0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L33-L33)

```lean
/-- The archimedean part of an adelic vector y in Fock coordinates: the complex numbers (2π Im
τ(ȷ))^{1/2}·y_{i,τ}, indexed by infinite places τ and coordinates i. -/
def realCoord (p : _ × _) := (y p.2).1 p.1 / (scaleIdele E).1.1 p.1
```
