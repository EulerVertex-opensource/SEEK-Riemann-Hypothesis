---
type: definition
title: "Reduction homomorphism from the integral general linear group along a ring map"
status: draft
depends_on: [grh_int_gl_2]
uses_definitions: [grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "intGL.map"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "153-154"
  statement_hash: "e301c8fa5ee9"
  proof_hash: "a60f655796ee"
---

## Statement

The reduction homomorphism sends a matrix in the [integral general linear group](grh_int_gl_2.md) to the matrix obtained by applying a ring homomorphism to its entries in the subring.

**Scope and conventions.** Let $`n`$ be a finite index set with decidable equality, let $`R`$ and $`S`$ be commutative rings, and let $`O`$ be a subring of $`R`$ with inclusion $`\iota:O\hookrightarrow R`$. Write $`\mathrm{GL}_n(O;R)`$ for the image in $`\mathrm{GL}_n(R)`$ of the homomorphism $`\mathrm{GL}_n(O)\to\mathrm{GL}_n(R)`$ induced by applying $`\iota`$ entrywise. Let $`f:O\to S`$ be a ring homomorphism.

**Definition.** The reduction homomorphism is

```math
\mathrm{red}_f : \mathrm{GL}_n(O;R) \to \mathrm{GL}_n(S),
```

```math
\mathrm{red}_f = \mathrm{GL}_n(f) \circ \phi,
```

where $`\mathrm{GL}_n(f) : \mathrm{GL}_n(O) \to \mathrm{GL}_n(S)`$ applies $`f`$ entrywise. By the [entrywise characterization of the image of a general linear group over a subring](../assets/grh_mem_int_gl.md), each entry $`k_{ij}`$ of $`k\in\mathrm{GL}_n(O;R)`$ is the image of a unique $`a_{ij}\in O`$ under $`\iota`$. Sending $`k`$ to $`(a_{ij})`$ defines a homomorphism into the multiplicative monoid $`\mathrm{Mat}_n(O)`$. Since its domain is a group, this homomorphism takes values in the units and induces $`\phi : \mathrm{GL}_n(O;R) \to \mathrm{GL}_n(O)`$. Thus the $`(i,j)`$ entry of $`\mathrm{red}_f(k)`$ is $`f(a_{ij})`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L153-L154)

```lean
def intGL.map (f : O →+* S) : intGL n O →* GL n S := (GeneralLinearGroup.map f).comp (.toHomUnits
  (by use! fun k ↦ of (⟨_, (mem_intGL.1 k.2).1 · ·⟩) <;> aesop (add simp mul_apply)))
```
