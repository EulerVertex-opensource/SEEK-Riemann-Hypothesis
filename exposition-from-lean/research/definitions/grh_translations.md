---
type: definition
title: "Finite adelic translation subgroup with a common weight"
status: draft
depends_on: [grh_weighted_translations]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "translations"
  module: "New.Seesaw.LatticeAndTorsionDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LatticeAndTorsionDefs.lean"
  lines: "52-52"
  statement_hash: "8af376cae5c2"
  proof_hash: "fe41472b2500"
uses_definitions: []
---

## Statement

Let $`E`$ be a number field with ring of integers $`\mathcal O_E`$ and ring of finite adeles $`\mathbb A_{E,f}`$. For any index set $`\iota`$, any $`q\in\mathbb N`$, and any $`d\in\mathbb A_{E,f}`$, we write $`\mathcal T^\iota_q(d)`$ for the additive subgroup of $`(\mathbb A_{E,f})^\iota`$ with carrier

```math
\left\{x\in(\mathbb A_{E,f})^\iota :
\forall i\in\iota,\ \forall w\in\Sigma_f,\quad
q\cdot 1_{\mathcal O_E}\notin\mathfrak p_w
\ \Longrightarrow\ v_w\bigl((d x_i)_w\bigr)\le 1
\right\}.
```

Here $`\Sigma_f`$ is the set of finite places of $`E`$, $`\mathfrak p_w`$ is the nonzero prime ideal of $`\mathcal O_E`$ corresponding to $`w`$, $`(d x_i)_w`$ is the $`w`$-component of the adelic product, and $`v_w`$ is the multiplicative valuation at $`w`$. Thus the inequality requires $`d x_i`$ to be integral at each finite place whose prime ideal does not contain the image of $`q`$. The same weight $`d`$ is used at every index, so $`\mathcal T^\iota_q(d)`$ is the [group of weighted translations](grh_weighted_translations.md) $`\mathcal T_q`$ of the constant weight family $`(d)_{i\in\iota}`$. The subgroup contains the zero family and is closed under pointwise addition and pointwise additive inverses. For $`q=0`$ the condition is vacuous and the subgroup is the whole ambient group. For $`q=1`$ the condition applies at every finite place.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LatticeAndTorsionDefs.lean#L52-L52)

```lean
/-- The group of finite adelic vectors x indexed by ι such that d·x is integral at every place
not dividing q. -/
abbrev translations ι q d := weightedTranslations (E := E) q fun _ : ι ↦ d
```
