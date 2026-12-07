---
type: definition
title: "Norm-normalized character of the finite ideles"
status: draft
depends_on: [grh_chi_adelic, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chiFin"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "76-76"
  statement_hash: "64c911cf1626"
  proof_hash: "e382efe427ad"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place, and with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`\upsilon`$ for the splitting character supplied by this Weil datum, viewed as complex-valued. Let $`\mathbb A_{E,f}`$ be the ring of finite adeles of $`E`$. For each finite idele $`a\in\mathbb A_{E,f}^{\times}`$, write $`\widetilde a=(1,a)`$ for its extension to a full idele, with component $`1`$ at every infinite place.

We write $`\chi_f\colon\mathbb A_{E,f}^{\times}\to(\mathbb C,\cdot,1)`$ for the monoid homomorphism given by

```math
\chi_f(a)=\upsilon(\widetilde a)\,\bigl(\sqrt{\lvert\widetilde a\rvert_{\mathbb A}}\bigr)^{-1},\qquad
\lvert\widetilde a\rvert_{\mathbb A}=\prod_{w\text{ finite}} |a_w|_w.
```

Thus $`\chi_f(a)=\chi_{\mathbb A}(\widetilde a)`$ for the [normalized adelic splitting character](grh_chi_adelic.md) $`\chi_{\mathbb A}`$. Here $`|a_w|_w`$ is the local norm used in the idele norm $`\lvert\cdot\rvert_{\mathbb A}`$. The product uses the finitely many factors different from $`1`$, and every infinite-place factor in $`\lvert\widetilde a\rvert_{\mathbb A}`$ is $`|1|^2=1`$. The square root is the nonnegative real square root, embedded in $`\mathbb C`$ before taking its inverse. The homomorphism satisfies $`\chi_f(1)=1`$ and $`\chi_f(ab)=\chi_f(a)\chi_f(b)`$ for all finite ideles $`a,b`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L76-L76)

```lean
/-- The character x ↦ υ(x)|x|^(−1/2) of the finite ideles of E, x being extended by 1 at
infinity. -/
def chiFin := chiAdelic (E := E).comp finIdeleIncl
```
