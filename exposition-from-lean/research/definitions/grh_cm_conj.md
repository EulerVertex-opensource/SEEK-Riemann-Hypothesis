---
type: definition
title: "A fixed complex conjugation in the absolute Galois group of the rationals"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cmConj"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "29-29"
  statement_hash: "692766f2139b"
  proof_hash: "8ddedf9a7dd7"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb{Q}`$. We write $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb{Q})`$ for the automorphism chosen once and for all by applying the existence of a complex conjugation at a real place to the real infinite place of $`\mathbb{Q}`$. Thus $`\mathsf c`$ is a $`\mathbb{Q}`$-automorphism of $`\Omega`$ for which there exists a unital ring embedding $`j\colon\Omega\hookrightarrow\mathbb{C}`$ such that, for every $`x\in\Omega`$,

```math
j\bigl(\mathsf c(x)\bigr)=\overline{j(x)}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L29-L29)

```lean
/-- A complex conjugation in Gal(Ω/ℚ), chosen once and for all. -/
def cmConj := (exists_isComplexConj Gal(Ω/ℚ) Rat.isReal_infinitePlace).choose
```
