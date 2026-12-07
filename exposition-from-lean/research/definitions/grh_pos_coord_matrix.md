---
type: definition
title: "Equal-sign coordinate matrix at an infinite place"
status: draft
depends_on: [grh_vec_to_mat, grh_real_vec_2, grh_real_signs, grh_hom_signs, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "posCoordMatrix"
  module: "New.Exchange.DeterminantVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/DeterminantVectors.lean"
  lines: "27-28"
  statement_hash: "4aab9c38f740"
  proof_hash: "27c38aa21fb9"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its set of infinite places, $`\Phi_v:E\hookrightarrow\mathbb C`$ for the chosen embedding at $`v\in V_E^\infty`$, and $`j\in E`$ for the element of the Weil data with $`\mathrm{Im}(\Phi_v(j))>0`$ at every $`v\in V_E^\infty`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring.

Let $`N`$ and $`R`$ be finite index sets, let $`s:N\to\mathbb Z^\times`$ and $`t:R\to\mathbb Z^\times`$ be sign functions, and let $`F\in\mathrm{Mat}_{N\times R}(\mathbb A_E)`$. For $`u:V_E^\infty\times(R\times N)\to\mathbb C`$, form the adelic matrix $`Z\in\mathrm{Mat}_{R\times N}(\mathbb A_E)`$ as follows. Each entry has finite component zero and infinite components given by

```math
Z_{ia}(v)=\bigl(2\pi\,\mathrm{Im}(\Phi_v(j))\bigr)^{-1/2}\,\mathbf 1_{\{t(i)=s(a)\}}\,u(v,(i,a)),
```

where the indicator is $`1`$ when the signs agree and $`0`$ otherwise. We write $`\mathsf M_v(u)`$ for the complex $`R\times R`$ matrix obtained by taking the infinite component at $`v`$ of $`ZF`$; the equal-sign coordinate matrix sends $`u`$ to the family $`(\mathsf M_v(u))_{v\in V_E^\infty}`$. With $`F_{ab}(v)`$ denoting the infinite component of $`F_{ab}`$ at $`v`$, its entries for $`i,b\in R`$ are

```math
\bigl(\mathsf M_v(u)\bigr)_{ib}=\sum_{a\in N} Z_{ia}(v)F_{ab}(v),
```

with an empty sum equal to zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/DeterminantVectors.lean#L27-L28)

```lean
/-- The square matrix ζF, where ζ is the real adelic matrix formed from the coordinates of u
that join lines of equal sign. -/
abbrev posCoordMatrix u :=
  atRealPlace (vecToMat (realVec (posProj (realSigns E (homSigns s t)) *ᵥ u)) * F)
```
