---
type: lemma
title: "Pointwise inverse of a frame is a frame of the inverse line bundle"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "LineBundle.IsFrame.inv"
  module: "Lib.General.Geometry.ProjectiveSpace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Geometry/ProjectiveSpace.lean"
  lines: "72-72"
---

## Statement

Let $`L`$ be a line bundle on a scheme $`X`$ (given by transition cocycles on an open cover), and let $`u`$ be a nowhere-vanishing global section of $`L`$. Then the pointwise ring inverse $`u^{-1}`$ is a nowhere-vanishing global section of the inverse line bundle $`L^{-1}`$.

## Proof

Write $`(U_i)_i`$ for the chosen open cover, $`u_i`$ for the local representative of $`u`$ on $`U_i`$, and $`g_{ij}`$ for the transition unit from the $`j`$-coordinate to the $`i`$-coordinate on $`U_i\cap U_j`$. Because $`u`$ is a frame of $`L`$, its local values on points landing in the cover opens are units and satisfy the cocycle transition law of $`L`$. For a point $`t:\mathrm{Spec} A\to X`$ landing in $`U_i`$ and a ring map $`\varphi:A\to B`$, put $`t_B=t\circ\mathrm{Spec}(\varphi)`$. Regularity gives $`u_i(t_B)=\varphi(u_i(t))`$. Since $`u_i(t)`$ is a unit, $`\varphi(u_i(t)^{-1})`$ is the inverse of $`u_i(t_B)`$. Thus the inverse values commute with every such ring map, which proves regularity on $`U_i`$, and each inverse is itself a unit. On $`U_i\cap U_j`$ the cocycle identity gives $`g_{ij}g_{ji}=g_{ii}=1`$. Inverting $`u_i=g_{ij}u_j`$ therefore gives $`u_i^{-1}=g_{ji}u_j^{-1}`$, the section law for $`L^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Geometry/ProjectiveSpace.lean#L72-L72)

```lean
lemma inv : L.inv.IsFrame (inverse <| u · · ·) := by simp_all; grind
```
