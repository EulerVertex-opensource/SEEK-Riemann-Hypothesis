---
type: definition
title: "Level space of a representation with respect to a subgroup and a character"
status: draft
source:
  kind: note
  location: "Appendix A, item A.68 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "levelSpace"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "94-95"
---

## Statement

The level space is the $`A`$-submodule of $`W`$ consisting of vectors on which a subgroup $`K`$ acts through a given character $`\chi`$.

**Scope and conventions.** $`A`$ is a commutative semiring, $`G`$ is a group, $`W`$ is an additive commutative monoid with an $`A`$-module structure, $`\pi : G \to \mathrm{End}_A(W)`$ is a representation of $`G`$ over $`A`$, and $`K \le G`$ is a subgroup. The character $`\chi : K \to A`$ is a monoid homomorphism into the multiplicative monoid of $`A`$. Its default value is the trivial character $`\chi = 1`$, so $`\chi(k)=1`$ for all $`k\in K`$. The representation $`\pi`$ and subgroup $`K`$ are fixed in this definition.

**Definition.** For $`\chi \in \mathrm{Hom}_{\mathrm{Mon}}(K, A)`$ define

```math
W^{K,\chi} \;:=\; \{\, v \in W \;:\; \forall k \in K,\ \pi(k)\,v = \chi(k)\cdot v \,\}
```

regarded as a term of type $`\mathrm{Submodule}\ A\ W`$. This set is the carrier. The remaining submodule axioms (closure under addition, zero and scalar multiplication) are satisfied. These axioms hold because each $`\pi(k)`$ is $`A`$-linear and $`A`$ is commutative, so $`\chi(k)\cdot(a v)=a\cdot(\chi(k) v)`$. For $`\chi=1`$ this is the space of $`K`$-fixed vectors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L94-L95)

```lean
def levelSpace (χ : K →* A := 1) : Submodule A W := by
  use! {v | ∀ k, π k.1 v = χ k • v} <;> simp_all [smul_comm (χ _)]
```
