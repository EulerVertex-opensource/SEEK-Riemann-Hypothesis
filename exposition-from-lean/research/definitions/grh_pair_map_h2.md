---
type: definition
title: "The map on continuous second cohomology induced by a compatible pair"
status: draft
depends_on: [grh_h2, grh_z2, grh_b2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "pairMapH2"
  module: "Lib.ClassField.GaloisCohomology.ContinuousCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean"
  lines: "52-53"
  statement_hash: "4bd1b5a8b8f8"
  proof_hash: "93004a5c70c5"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ and $`H`$ be groups equipped with topologies, and let $`M`$ and $`N`$ be $`R`$-modules with the discrete topology. Let $`\rho`$ and $`\rho'`$ be $`R`$-linear representations of $`G`$ on $`M`$ and of $`H`$ on $`N`$, respectively. Given a continuous group homomorphism $`\varphi\colon H\to G`$ and an $`R`$-linear map $`u\colon M\to N`$, assume that for every $`g\in H`$ and every $`m\in M`$,
```math
u\bigl(\rho(\varphi(g))m\bigr)=\rho'(g)u(m).
```
The map $`u`$ is continuous because $`M`$ is discrete.

Write $`Z^2(\rho)`$ for the $`R`$-submodule [of continuous](grh_z2.md) $`2`$-cocycles, the submodule of continuous functions $`f\colon G\times G\to M`$ satisfying
```math
f(ab,c)=f(a,bc)-f(a,b)+\rho(a)f(b,c)
\qquad(a,b,c\in G).
```
Write $`B^2(\rho)`$ for the [submodule of continuous](grh_b2.md) $`2`$-coboundaries, the submodule of functions of the form $`\delta_\rho d`$ for continuous $`d\colon G\to M`$, where
```math
(\delta_\rho d)(a,b)=\rho(a)d(b)-d(ab)+d(a).
```
Then the [second continuous cohomology](grh_h2.md) is $`H^2(\rho)=Z^2(\rho)/(Z^2(\rho)\cap B^2(\rho))`$, with the analogous definitions for $`\rho'`$ on $`H`$ and $`N`$.

We write $`(\varphi,u)^*\colon H^2(\rho)\to H^2(\rho')`$ for the $`R`$-linear map defined by
```math
[f]\longmapsto [Tf],\qquad (Tf)(x,y)=u\bigl(f(\varphi(x),\varphi(y))\bigr)
\qquad(x,y\in H).
```
The representative $`Tf`$ is continuous by composition and satisfies the $`\rho'`$-cocycle identity by multiplicativity of $`\varphi`$, linearity of $`u`$, and the compatibility equation. The map $`T`$ is pointwise $`R`$-linear. If $`f=\delta_\rho d`$, then $`Tf=\delta_{\rho'}(u\circ d\circ\varphi)`$, with $`u\circ d\circ\varphi`$ continuous. Thus $`T`$ sends the submodule used in the source quotient into the one used in the target quotient, giving the stated map on classes.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean#L52-L53)

```lean
/-- The linear map H²(G,M) → H²(H,N) induced by a compatible pair: continuous φ: H → G and
continuous φ-equivariant linear u: M → N. -/
def pairMapH2 : H2 ρ →ₗ[R] H2 ρ' := mapQ _ _ ⟨⟨fun f ↦ ⟨(u <| f.1 <| ·.map φ φ), f.2.imp (by
  fun_prop) (by aesop)⟩, by bound⟩, by bound⟩ fun f ⟨c, _, _⟩ ↦ ⟨u ∘ c ∘ φ, by fun_prop, by aesop⟩
```
