---
type: lemma
title: "Roots of the characteristic polynomial are roots of any annihilating polynomial"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isRoot_of_isRoot_charpoly"
  module: "Lib.GaloisRep.Main.AttachedDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Main/AttachedDefs.lean"
  lines: "31-32"
---

## Statement

Let $`K`$ be a field, $`n`$ a finite index type, $`M \in M_n(K)`$ a square matrix, $`P \in K[X]`$ a polynomial with $`P(M) = 0`$, and $`x \in K`$. If $`x`$ is a root of the characteristic polynomial $`\chi_M`$ of $`M`$, then $`x`$ is a root of $`P`$.

## Proof

For any polynomial $`P \in K[X]`$, the characteristic polynomial $`\chi_M`$ divides the composition $`\chi_{P(M)}(P(X))`$. Since $`P(M) = 0`$, $`\chi_{P(M)}(X) = X^{|n|}`$, so $`\chi_M(X)`$ divides $`P(X)^{|n|}`$. Evaluating at any root $`x`$ of $`\chi_M`$ gives $`P(x)^{|n|} = 0`$, and since $`K`$ is a field, $`P(x) = 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Main/AttachedDefs.lean#L31-L32)

```lean
lemma isRoot_of_isRoot_charpoly {K} [Field K] {M : Matrix n n K} {P x} (h : Polynomial.aeval M P =
  0) : M.charpoly.IsRoot x → P.IsRoot x := (by aesop) ∘ (·.dvd (charpoly_dvd_charpoly_aeval_comp P))
```
