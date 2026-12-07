---
type: definition
title: "Lowest K-type parameter of a Harish-Chandra parameter"
status: draft
depends_on: [grh_hc_param_2, lib_blattner_parameter]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HCParam.lowestKType"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "97-98"
  statement_hash: "006165b9df4b"
  proof_hash: "4dbf83bfc56c"
---

## Statement

The lowest $`K`$-type weight of a Harish-Chandra parameter $`l`$ has coordinates $`\Lambda_i=\left\lfloor (l_i+2\rho_{\top}(i))/2\right\rfloor-2\rho_{r_\varepsilon}(i)`$, where $`r_\varepsilon`$ relates indices with the same sign.

**Setting.** Let $`n`$ be a finite set and $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment (units of $`\mathbb{Z}`$, i.e. $`\pm1`$). A [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$ is a function $`l\colon n \to \mathbb{Z}`$. For such $`l`$, a relation $`r`$ on $`n`$ and $`i \in n`$, let $`2\rho_r(i)`$ be the signed count

```math
2\rho_r(i) \;=\; \#\{\,j \in n : r(i,j) \wedge l_j < l_i\,\} \;-\; \#\{\,j \in n : r(i,j) \wedge l_i < l_j\,\} \;\in\; \mathbb{Z}.
```

Let $`\top`$ be the always-true relation. The rounded shift $`\lambda+\rho`$ of $`l`$ is

```math
(\lambda+\rho)_i \;=\; \big(l_i + 2\rho_{\top}(i)\big)\,/\,2 \;\in\; \mathbb{Z},
```

where $`/`$ is Euclidean division on $`\mathbb{Z}`$ (for divisor $`2`$ this is $`\lfloor\cdot/2\rfloor`$). The relation is $`r_\varepsilon(i,j) :\iff \varepsilon_i=\varepsilon_j`$.

**Definition.** We write $`\Lambda=\Lambda(l)\colon n\to\mathbb Z`$, again a Harish-Chandra parameter for $`\varepsilon`$, for the lowest $`K`$-type of $`l`$, with coordinates

```math
\Lambda_i \;=\; (\lambda+\rho)_i \;-\; 2\rho_{r_\varepsilon}(i), \qquad i\in n.
```


## Relation to the standard definition

Let $`n=\{1,\dots,N\}`$ with the two blocks $`\{i:\varepsilon_i=1\}`$ and $`\{i:\varepsilon_i=-1\}`$ of sizes $`p`$ and $`q`$, and let $`\lambda`$ be a Harish-Chandra parameter of $`\mathrm U(p,q)`$ as in [Blattner parameter (lowest](../library/knapp_representation_semisimple/definitions/lib_blattner_parameter.md) $`K`$-type) of a discrete series parameter. If $`l_i=2\lambda_i`$ for every $`i`$, then $`2\rho_\top(i)=2\delta_i`$ and $`2\rho_{r_\varepsilon}(i)=2(\delta_K)_i`$, and $`l_i+2\rho_\top(i)`$ is even because both $`2\lambda_i`$ and $`2\delta_i`$ are congruent to $`N-1`$ modulo $`2`$. Hence $`(\lambda+\rho)_i=\lambda_i+\delta_i`$, and $`\Lambda(l)`$ is the Blattner parameter $`\lambda+\delta-2\delta_K`$; for other $`l`$ the definition extends this formula with the stated rounding.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L97-L98)

```lean
def HCParam.lowestKType (l : HCParam ε) : HCParam ε := fun i ↦
  paramAddRho l i - twoRho l (ε · = ε ·) i
```
