---
type: lemma
title: "Change of variables under the sign-frame isomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_equiv_2, grh_haar_u, grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "integral_comp_frameEquiv"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "135-137"
  statement_hash: "fa3e18fd8f2c"
  proof_hash: "c47ccdb63eeb"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times=\{-1,1\}`$, and let $`J`$ be a complex matrix indexed by $`n\times n`$. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$ for the sign matrix, with its entries viewed in $`\mathbb C`$. Fix an invertible complex matrix $`p`$ satisfying $`p^*Jp=J_\varepsilon`$, and assume $`J^*=J`$ and $`J^2=I`$, where $`*`$ denotes conjugate transpose. For a matrix $`K`$, write $`U(K)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Kg=K\}`$. Equip $`U(J)`$ and $`U(J_\varepsilon)`$ with the [Cayley-chart measures](../definitions/grh_haar_u.md) $`\mu_J`$ and $`\mu_{J_\varepsilon}`$, respectively. Let $`E`$ be a real normed vector space. Then every function $`f:U(J_\varepsilon)\to E`$ satisfies
```math
\int_{U(J)} f(p^{-1}gp)\,d\mu_J(g)=\int_{U(J_\varepsilon)} f(g)\,d\mu_{J_\varepsilon}(g).
```
The integrals are Bochner integrals, with the convention that the integral is zero when the integrand is nonintegrable or the target space is incomplete.

## Proof

The map $`g\mapsto p^{-1}gp`$ is the [topological group isomorphism](../definitions/grh_frame_equiv_2.md) $`U(J)\to U(J_\varepsilon)`$. A homeomorphism is a measurable embedding for the Borel structures, and by the project's result that the sign-frame equivalence preserves the Cayley-chart measures it carries $`\mu_J`$ to $`\mu_{J_\varepsilon}`$. The change-of-variables formula for a measure-preserving measurable embedding then holds for every $`f`$, including the convention that nonintegrable integrands have integral zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L135-L137)

```lean
lemma integral_comp_frameEquiv {E} [NormedAddCommGroup E] [NormedSpace ℝ E] (f : USign ε → E) :
    ∫ g, f (frameEquiv g) = ∫ g, f g :=
  measurePreserving_frameEquiv.integral_comp frameEquiv.measurableEmbedding _
```
