---
type: definition
title: "Matrix conjugation through the distinguished complex embedding"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ratConj"
  module: "Lib.Shimura.Uniformisation.Frames"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/Frames.lean"
  lines: "94-94"
  statement_hash: "b4feeb5c1424"
  proof_hash: "cab11d1e8854"
---

## Statement

Let $`E`$ be a CM number field with at least two infinite places, a distinguished infinite place $`v_0`$, and a chosen complex embedding $`\Phi_v\colon E\to\mathbb C`$ for each infinite place $`v`$, with $`\Phi_v`$ inducing $`v`$. Let $`n`$ be a finite index set. For $`z\in\mathrm{GL}_n(E)`$ and $`J\in\mathrm{Mat}_{n\times n}(\mathbb C)`$, write $`z_{v_0}\in\mathrm{GL}_n(\mathbb C)`$ for the matrix obtained by applying $`\Phi_{v_0}`$ to each entry of $`z`$. The conjugate of $`J`$ by $`z`$ through the distinguished embedding is the matrix
```math
z_{v_0}\,J\,z_{v_0}^{-1}\in\mathrm{Mat}_{n\times n}(\mathbb C).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/Frames.lean#L94-L94)

```lean
/-- The conjugate Φ_{v₀}(z)·J·Φ_{v₀}(z)⁻¹ of the complex matrix J by z in GL_n(E), taken through the
embedding Φ v₀. -/
def ratConj := toConjAct (z.map (Φ v₀)) • J
```
