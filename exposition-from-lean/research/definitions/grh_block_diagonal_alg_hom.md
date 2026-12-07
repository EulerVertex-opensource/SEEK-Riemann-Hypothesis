---
type: definition
title: "Block-diagonal algebra homomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "blockDiagonalAlgHom"
  module: "Lib.GaloisRep.Pseudocharacter.SemisimpleReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/Pseudocharacter/SemisimpleReps.lean"
  lines: "24-26"
---

## Statement

Let $`R`$ be a commutative ring, $`o`$ a finite index type with decidable equality, and $`(m_i)_{i \in o}`$ a family of finite index types. The *block-diagonal algebra homomorphism*
```math
\mathrm{blockDiagonalAlgHom} : \prod_{i \in o} M_{m_i}(R) \longrightarrow M_{\bigsqcup_{i \in o} m_i}(R)
```
is the $`R`$-algebra homomorphism sending a tuple $`(A_i)_{i \in o}`$ of square matrices to the block-diagonal matrix with $`i`$-th diagonal block $`A_i`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/Pseudocharacter/SemisimpleReps.lean#L24-L26)

```lean
@[simps!] noncomputable def blockDiagonalAlgHom {R o} {m : o → Type} [CommRing R] [DecidableEq o]
  [Fintype o] [∀ i, Fintype (m i)] : (∀ i, Matrix (m i) (m i) R) →ₐ[R] Matrix (Σ i, m i) (Σ i,
  m i) R := .mk' (by use! blockDiagonal' <;> simp [Pi.mul_def]) (by simp)
```
