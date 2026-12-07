---
type: definition
title: "Conjugation by a chosen complex conjugation on the Galois group"
status: draft
depends_on: [grh_cm_conj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "conjGal"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "51-52"
  statement_hash: "bf22d52bfa91"
  proof_hash: "10d9f8b6f9b9"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$. Let $`E`$ be a CM number field, with a chosen embedding $`i:E\hookrightarrow\Omega`$. Write $`\mathrm{Gal}(\Omega/E)`$ for the group of field automorphisms of $`\Omega`$ that fix $`i(E)`$ pointwise. Let $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb Q)`$ be the [complex conjugation chosen once and for all](grh_cm_conj.md). Thus there is a field embedding $`j:\Omega\hookrightarrow\mathbb C`$ such that $`j(\mathsf c(x))=\overline{j(x)}`$ for every $`x\in\Omega`$.

We write $`g\mapsto g^{\mathsf c}`$ for the monoid homomorphism $`\mathrm{Gal}(\Omega/E)\to\mathrm{Gal}(\Omega/E)`$ whose value at $`g`$ has underlying automorphism

```math
g^{\mathsf c}=\mathsf c\circ\bigl(g\!\restriction_{\mathbb Q}\bigr)\circ\mathsf c,
```

with composition read from right to left. Restricting scalars to $`\mathbb Q`$ regards $`g`$ as a $`\mathbb Q`$-automorphism of the same field $`\Omega`$, so the value at $`x\in\Omega`$ is $`\mathsf c(g(\mathsf c(x)))`$. The definition includes the pointwise fixing condition $`\mathsf c(g(\mathsf c(i(a))))=i(a)`$ for every $`a\in E`$, and the homomorphism laws $`1^{\mathsf c}=1`$ and $`(gh)^{\mathsf c}=g^{\mathsf c}h^{\mathsf c}`$ for all $`g,h\in\mathrm{Gal}(\Omega/E)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L51-L52)

```lean
/-- The endomorphism g ↦ g^c = cgc of the Galois group of Ω over E, c the chosen complex
conjugation. -/
def conjGal : Gal(Ω/E) →* Gal(Ω/E) :=
  .mk' ({cmConj * ·.restrictScalars ℚ * cmConj with commutes' := by simp}) (by aesop)
```
