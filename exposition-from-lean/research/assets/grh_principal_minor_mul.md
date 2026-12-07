---
type: lemma
title: "Multiplicativity of a Principal Minor under Vanishing Cross Terms"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_principal_minor]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "principalMinor_mul"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "158-160"
---

## Statement

Let $`n`$ be a finite index set, let $`x, b \in M_n(\mathbb{C})`$, and let $`p : n \to \mathrm{Prop}`$ be a decidable predicate. Suppose that for all $`i, j, k \in n`$ with $`p(i)`$, $`\neg p(j)`$, and $`p(k)`$, either $`x_{i,j} = 0`$ or $`b_{j,k} = 0`$. Then the [principal minor](../definitions/grh_principal_minor.md) on $`p`$ is multiplicative:

```math
\mathrm{principalMinor}(x b, p) = \mathrm{principalMinor}(x, p)\,\mathrm{principalMinor}(b, p).
```

## Proof

Decomposing the matrix product $`xb`$ into $`2 \times 2`$ blocks according to $`p`$ and $`\neg p`$, the $`(p, p)`$-block of $`xb`$ is $`(x|_{p,p})(b|_{p,p}) + (x|_{p,\neg p})(b|_{\neg p,p})`$. The hypothesis implies that every term $`x_{i,j} b_{j,k}`$ in the $`(p, p)`$-entry of $`(x|_{p,\neg p})(b|_{\neg p,p})`$ vanishes, so the cross term is $`0`$. Taking determinants yields $`\det((xb)|_{p,p}) = \det(x|_{p,p})\det(b|_{p,p})`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L158-L160)

```lean
lemma principalMinor_mul (h : ∀ i j k, p i → ¬p j → p k → x i j = 0 ∨ b j k = 0) :
  principalMinor (x * b) p = principalMinor x p * principalMinor b p := by
  simp [principalMinor, toBlock_mul_eq_add p p, ← det_mul]; congr; aesop (add simp mul_apply)
```
