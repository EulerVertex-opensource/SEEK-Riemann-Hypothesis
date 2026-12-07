---
type: lemma
title: "Sah’s lemma"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sah"
  module: "Lib.ClassField.Places.DecompositionLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/DecompositionLocal.lean"
  lines: "95-96"
  statement_hash: "081e4895de40"
  proof_hash: "42d4f222b16c"
---

## Statement

Let $`G`$ be a group, $`R`$ a unital ring, and $`M`$ a left $`R`$-module. Suppose $`a\colon G\to R`$ and $`x\colon G\to M`$ satisfy

```math
x(hk)=x(h)+a(h)\cdot x(k)\qquad\text{for all }h,k\in G.
```

Then for every $`\gamma,g\in G`$, if $`x((\gamma g)^{-1}(g\gamma))=0`$, then

```math
(a(\gamma)-1)\cdot x(g)=(a(g)-1)\cdot x(\gamma).
```

## Proof

Since $`(\gamma g)\bigl((\gamma g)^{-1}(g\gamma)\bigr)=g\gamma`$, the cocycle relation and the hypothesis give $`x(g\gamma)=x(\gamma g)`$. Expanding both sides with the cocycle relation gives $`x(g)+a(g)\cdot x(\gamma)=x(\gamma)+a(\gamma)\cdot x(g)`$, which rearranges to the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/DecompositionLocal.lean#L95-L96)

```lean
/-- Sah's lemma: let x : G → M satisfy x(gk) = x(g) + a(g)x(k), with scalars a(g) in R. If x
vanishes at (γg)⁻¹gγ, then (a(γ) − 1)x(g) = (a(g) − 1)x(γ). -/
lemma sah γ g : x ((γ * g)⁻¹ * (g * γ)) = 0 → (a γ - 1) • x g = (a g - 1) • x γ := by
  grind [mul_inv_cancel_left, smul_zero, sub_smul, one_smul]
```
