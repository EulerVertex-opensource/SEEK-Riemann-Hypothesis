---
type: definition
title: "Squared K-type norm of an integer parameter"
status: draft
depends_on: [grh_hc_param_2, grh_weight_minors, grh_haar_k]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HCParam.kTypeNormSq"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "83-83"
  statement_hash: "e87ab944faf5"
  proof_hash: "e26e3f2910d7"
---

## Statement

For a finite index set $`n`$, signs $`\varepsilon:n\to\mathbb Z^\times=\{\pm1\}`$, and any integer vector $`l\in\mathbb Z^n`$ regarded as a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$, this definition assigns the real integral of the squared absolute value of its [weight-minor function](grh_weight_minors.md) $`m_l`$ over the compact group $`K_\varepsilon=U(J_\varepsilon)\cap U(n)`$.

Let $`dk_\varepsilon`$ be the [Haar measure](grh_haar_k.md) on $`K_\varepsilon`$ normalized to total mass one. For $`t\in\mathbb Z`$, put $`S_t=\{i\in n:t\le l_i\}`$. We write
```math
\|m_l\|^2_{L^2(K_\varepsilon)}
:=\int_{K_\varepsilon} |m_l(k)|^2\,dk_\varepsilon\in\mathbb R,
\qquad
m_l(k):=\prod_{t\in\mathbb Z}^{\mathrm{fin}}
\frac{\det(k|_{S_t\times S_t})}{\begin{cases}\det k,&t\le0,\\1,&t>0.\end{cases}}
```
Here $`k`$ is viewed as its underlying complex matrix, the determinant of the empty matrix is $`1`$, and $`\prod^{\mathrm{fin}}`$ is the product of the factors different from $`1`$ when there are finitely many such factors (and $`1`$ otherwise). On $`K_\varepsilon`$ the matrix is invertible and all sufficiently positive or sufficiently negative indices give factor $`1`$, so this product has finite multiplicative support. The integral is the real Bochner integral, with value $`0`$ by convention if its integrand is not integrable; no integrability hypothesis or restriction on $`l`$ is part of this definition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L83-L83)

```lean
abbrev HCParam.kTypeNormSq (l : HCParam ε) := ∫ k, ‖weightMinors l k‖ ^ 2 ∂haarK ε
```
