---
type: definition
title: "The lower Lie part of a complex matrix"
status: draft
depends_on: [grh_lower_mask, grh_entry_mask]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lowerLiePart"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "27-28"
  statement_hash: "2f25b4ea299e"
  proof_hash: "8d9d7da404db"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon,\varepsilon'\colon n\to\mathbb Z^\times=\{-1,1\}`$, and let $`o\colon n\to\mathbb Z`$. For $`c\in\mathbb C`$, we write $`L_{\varepsilon,\varepsilon',o,c}`$ for the continuous $`\mathbb R`$-linear endomorphism of $`\mathbb C^{n\times n}`$ defined below, and $`L_{\varepsilon,\varepsilon',o}=L_{\varepsilon,\varepsilon',o,1/2}`$ for the default value $`c=\tfrac12`$.

For $`X\in\mathbb C^{n\times n}`$, let $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)_{i\in n}`$ be the diagonal matrix of signs, viewing each sign as a complex number, and define $`N`$ by

```math
N_{ij}=\begin{cases}
cX_{ii}, & i=j,\\
X_{ij}, & o(j)< o(i)\text{ and }\varepsilon'(i)=\varepsilon'(j),\\
0, & \text{otherwise}.
\end{cases}
```

The strict inequality makes the first two cases disjoint. The map is given by

```math
L_{\varepsilon,\varepsilon',o,c}(X)=N-J_\varepsilon N^*J_\varepsilon,
```

where $`N^*`$ is the conjugate transpose and the products with $`J_\varepsilon`$ are matrix products.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean#L27-L28)

```lean
/-- The real-linear map X ↦ N − JN*J on complex matrices, J = diag ε, N = `lowerMask` ε' o X plus c
times the diagonal of X (default c = ½). -/
noncomputable def lowerLiePart (c : ℂ := 2⁻¹) := (1 - mulLeftRight ℝ _ (signMatrix ε) (signMatrix
  ε) * starL' (A := Matrix n n ℂ) ℝ) * (lowerMask ε' o + c • entryMask Eq).restrictScalars ℝ
```
