---
type: definition
title: "Weight minors of a matrix: finite product of threshold principal minors normalized by the determinant"
status: draft
depends_on: [grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "weightMinors"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "33-33"
  statement_hash: "c5e57a2c6357"
  proof_hash: "f29596429ca9"
---

## Statement

For a matrix $`g`$, we write $`m_l(g)`$ for the finite product over integer thresholds $`t`$ of the principal minor of $`g`$ on the indices $`i`$ with $`t\le l_i`$, with the factor for $`t\le 0`$ divided by $`\det g`$.

**Setting.** Let $`n`$ be a finite set (possibly empty), $`l:n\to\mathbb{Z}`$, and $`g\in M_n(\mathbb{C})`$.

For $`t\in\mathbb{Z}`$ put $`S_t=\{i\in n: t\le l_i\}`$ and $`g_{S_t}=(g_{ij})_{i,j\in S_t}`$. Then the [principal minor](grh_principal_minor.md) is $`\Delta_{S_t}(g)=\det g_{S_t}`$, with the empty determinant equal to $`1`$.

```math
m_l(g)=\prod_{t\in\mathbb{Z}}{}^{\mathrm{fin}}\ \frac{\det g_{S_t}}{\delta_t},\qquad \delta_t=\begin{cases}\det g,& t\le 0,\\ 1,& t>0.\end{cases}
```

The division is inside the finite product $`\prod^{\mathrm{fin}}`$.

**Conventions.** The finite product $`\prod^{\mathrm{fin}}_t f(t)`$ is the product over $`\{t: f(t)\ne 1\}`$ if that set is finite, and $`1`$ otherwise. Division uses the convention $`x/0=0`$ for every $`x`$.

- If $`n=\varnothing`$: $`S_t=\varnothing`$ for all $`t`$, $`\det g=1`$, every factor is $`1`$, so $`m_l(g)=1`$.
- If $`n\ne\varnothing`$ and $`\det g\ne0`$: for $`t\le\min(0,\min_i l_i)`$, $`S_t=n`$ and the factor is $`1`$; for $`t>\max(0,\max_i l_i)`$, $`S_t=\varnothing`$ and the factor is $`1`$. So only finitely many factors differ from $`1`$ and the value is the ordinary finite product.
- If $`\det g=0`$ (forcing $`n\ne\varnothing`$): every factor with $`t\le0`$ is $`x/0=0\ne1`$, so the support is infinite and the value is $`1`$.

The index $`t`$ ranges over $`\mathbb{Z}`$, the subset $`S_t`$ is given by the decidable condition $`t\le l_i`$ on $`i\in n`$, and the value lies in $`\mathbb{C}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L33-L33)

```lean
def weightMinors g := ∏ᶠ t, principalMinor g (t ≤ l ·) / ite (t ≤ 0) g.det 1
```
