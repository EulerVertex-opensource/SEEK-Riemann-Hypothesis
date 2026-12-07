---
type: definition
title: "Intersection of Γ with the conjugate of K' by g"
status: draft
source:
  kind: note
  location: "Appendix A, item A.69 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "classAut"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "106-106"
---

## Statement

The subgroup $`H_g`$ of G, given by $`\Gamma\cap gK^{\prime}g^{-1}`$, is the intersection of $`\Gamma`$ with the preimage of K' under conjugation by $`g^{-1}`$.

Scope: G is a group, and $`\Gamma`$, K' (and K) are subgroups of G. The definition takes g in G, so conjugation by $`g^{-1}`$ acts on G.

```math
H_g \;=\; \Gamma \;\cap\; \{\, x \in G \;:\; g^{-1} x\, g \in K' \,\}
```

Here conjugation by $`g^{-1}`$ is the automorphism $`c_{g^{-1}}(x)=g^{-1}xg`$, regarded as a monoid homomorphism $`G\to G`$. The preimage of K' under this automorphism is the subgroup $`c_{g^{-1}}^{-1}(K')`$. The intersection is taken in the lattice of subgroups of G. Equivalently $`H_g=\Gamma\cap gK'g^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L106-L106)

```lean
def classAut g := Γ ⊓ K'.comap (MulAut.conj g⁻¹).toMonoidHom
```
