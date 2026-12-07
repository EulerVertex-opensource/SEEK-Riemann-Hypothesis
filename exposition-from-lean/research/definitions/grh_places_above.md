---
type: definition
title: "Finite places above a set and its complex conjugates"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "placesAbove"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "111-111"
  statement_hash: "6834e15d2d84"
  proof_hash: "82fe5139bbb3"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type. Here the CM type chooses, for each infinite place of $`E`$, a complex embedding of $`E`$ that induces that place. Let $`E'`$ be a field equipped with an $`E`$-algebra structure $`\iota\colon E\to E'`$, and let $`S\subseteq\Sigma_f(E)`$. For a field $`K`$, $`\Sigma_f(K)`$ is the set of finite places of $`K`$, the height-one spectrum of its ring of integers $`\mathcal O_K`$.

For $`u\in\Sigma_f(E')`$, write $`b(u)`$ for the place of $`E`$ below $`u`$, obtained by contracting its prime ideal along $`\mathcal O_E\to\mathcal O_{E'}`$ induced by $`\iota`$. Let $`c`$ be complex conjugation on $`E`$, and write $`c_*w`$ for the place obtained by taking the inverse image of the prime ideal of $`w`$ under the restriction of $`c`$ to $`\mathcal O_E`$. Then $`S\cup c_*^{-1}(S)`$ is the conjugation closure $`S\cup\overline S`$, and we write

```math
(S\cup\overline S)_{E'}=b^{-1}\bigl(S\cup c_*^{-1}(S)\bigr)
=\{u\in\Sigma_f(E')\mid b(u)\in S\ \text{or}\ c_*b(u)\in S\}.
```

Since $`c_*`$ is an involution, these are exactly the places of $`E'`$ lying above a place in $`S`$ or above its complex conjugate.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L111-L111)

```lean
/-- The set of finite places of E' lying above a place of S or above the complex conjugate of a
place of S. -/
def placesAbove := .below (L := E') E ⁻¹' S.conjClosure
```
