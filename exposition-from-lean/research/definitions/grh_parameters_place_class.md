---
type: definition
title: "Reduction of the cyclotomic class of an infinite place"
status: draft
depends_on: [grh_parameters_n1, grh_place_mul_equiv, grh_parameters_2, grh_parameters_e, grh_gal_of_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.placeClass"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "139-139"
  statement_hash: "ad45afd46ba2"
  proof_hash: "ec456cc08885"
uses_definitions: []
---

## Statement

For a [parameter record](grh_parameters_2.md) $`P`$ and natural numbers $`s,m`$ with $`m\mid N`$, where $`N=N_1(P,s)`$, let $`E=K(\zeta_N)`$ be the [cyclotomic extension](grh_parameters_e.md) of $`K=\mathbb Q(i\sqrt d)`$ and let $`\Phi=V_E^\infty`$ be its set of infinite places, equipped with the group structure transported from $`\mathrm{Gal}(E/K)`$ by the [isomorphism](grh_gal_of_place.md) $`v\mapsto\sigma_v`$. We write $`\mathrm{cyc}_m`$ for the homomorphism from $`\Phi`$ to the units modulo $`m`$ obtained by composing the [cyclotomic identification](grh_place_mul_equiv.md) $`\mathrm{cyc}`$ with reduction modulo $`m`$:
```math
\begin{aligned}
\mathrm{cyc}_m&:\ \Phi\longrightarrow (\mathbb Z/m\mathbb Z)^\times,\\
v&\longmapsto r^\times\!\left(\mathrm{cyc}(v)\right),\\
\mathrm{cyc}&=
\alpha\circ(v\mapsto\sigma_v).
\end{aligned}
```
Here $`\alpha\colon\mathrm{Gal}(E/K)\xrightarrow{\sim}(\mathbb Z/N\mathbb Z)^\times`$ is the cyclotomic isomorphism $`\sigma_a\mapsto a`$, where $`\sigma_a(\zeta)=\zeta^a`$; it uses the irreducibility of the $`N`$-th cyclotomic polynomial over $`K`$. The map $`r:\mathbb Z/N\mathbb Z\to\mathbb Z/m\mathbb Z`$ is the canonical ring homomorphism supplied by $`m\mid N`$, and $`r^\times`$ is its induced map on unit groups, sending a unit $`u`$ with inverse $`u^{-1}`$ to $`r(u)`$ with inverse $`r(u^{-1})`$. The cyclotomic identification has codomain $`(\mathbb Z/N\mathbb Z)^\times`$. The resulting map preserves identity and multiplication. The convention is $`\mathbb Z/0\mathbb Z=\mathbb Z`$; no additional positivity hypothesis on $`m`$ is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L139-L139)

```lean
def placeClass {s m} (d : m ∣ P.N₁ s) := (ZMod.unitsMap d).comp (P.placeMulEquiv s).toMonoidHom
```
