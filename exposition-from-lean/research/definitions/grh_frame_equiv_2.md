---
type: definition
title: "Topological group isomorphism associated with a sign frame"
status: draft
depends_on: [grh_sign_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameEquiv"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "123-123"
  statement_hash: "9c7649c25e97"
  proof_hash: "feaa49d1c0fa"
uses_definitions: [grh_u_sign]
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a sign function, and let $`J\in\mathrm{Mat}_{n\times n}(\mathbb C)`$. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ for the complex diagonal matrix of signs, obtained by viewing each sign as a complex number, and write $`M^*`$ for conjugate transpose. A supplied [sign frame](grh_sign_frame.md) for $`(J,\varepsilon)`$ is an invertible matrix $`p\in\mathrm{GL}_n(\mathbb C)`$ with $`p^*Jp=J_\varepsilon`$.

For a complex matrix $`K`$ indexed by $`n\times n`$, let $`U(K)=\{g\in\mathrm{GL}_n(\mathbb C)\mid g^*Kg=K\}`$ be its unitary group, with the inherited group structure and topology; thus $`U(J_\varepsilon)`$ is the unitary group of the sign vector $`\varepsilon`$. We write $`\Phi=p^{-1}(\cdot)\,p\colon U(J)\to U(J_\varepsilon)`$ for the topological group isomorphism with forward and inverse maps

```math
\Phi(g)=p^{-1}gp,\qquad \Phi^{-1}(h)=php^{-1}.
```

It is the inverse of the conjugation isomorphism $`U(J_\varepsilon)\to U(J)`$, $`h\mapsto php^{-1}`$. Its definition includes the facts that the two maps take values in the indicated subgroups and are mutually inverse, that $`\Phi(g_1g_2)=\Phi(g_1)\Phi(g_2)`$ for all $`g_1,g_2\in U(J)`$, and that both maps are continuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L123-L123)

```lean
/-- The isomorphism of topological groups U(J) → U(diag ε), g ↦ p⁻¹gp, for an invertible p with
p*Jp = diag(ε). -/
def frameEquiv : U J ≃ₜ* USign ε := .mk (U.conj _ p.2).symm
```
