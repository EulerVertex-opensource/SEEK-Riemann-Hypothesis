---
type: lemma
title: "The finite component of a Bessel group element lies in the finite Bessel subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_group, grh_bessel_fin, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.snd_mem_besselFin"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "169-169"
  statement_hash: "979a38a82d30"
  proof_hash: "75992a5a00f6"
---

## Statement

Let $`\iota'`$ be a finite index set, let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`\iota`$ be a finite index set. Fix $`\varepsilon:\iota\to\mathbb Z^\times`$, $`s\in\mathbb N`$, and $`N\in E`$. Let $`V`$ be a [pointed Hermitian space](../definitions/grh_space_2.md) over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$, and let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,\iota',s)`$. Write $`G(E,\varepsilon)=G_\infty(E,\varepsilon)\times G_f(E,\iota)`$ for the adelic unitary group, where $`G_\infty`$ uses $`\mathrm{diag}(\varepsilon)`$ at every infinite place and $`G_f`$ uses the identity matrix over the finite adeles. Let $`B_Y`$ denote the [Bessel subgroup](../definitions/grh_bessel_group.md) of $`G(E,\varepsilon)`$ and let $`B_{Y,f}`$ be the [finite Bessel subgroup](../definitions/grh_bessel_fin.md), its inverse image under $`u\mapsto(1,u)`$ from $`G_f(E,\iota)`$. For every $`g=(g_\infty,g_f)\in G(E,\varepsilon)`$, if $`g\in B_Y`$, then $`g_f\in B_{Y,f}`$.

## Proof

Membership in $`B_Y`$ requires certain entries of the matrix in rational coordinates to equal those of the identity. The matrix of $`(1,g_f)`$ in rational coordinates has identity archimedean components and the same finite components as that of $`g`$, so these entries agree with the identity whenever they do for $`g`$. Hence $`(1,g_f)\in B_Y`$, that is, $`g_f\in B_{Y,f}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L169-L169)

```lean
lemma snd_mem_besselFin {g} : g ∈ Y₁.besselGroup → g.2 ∈ Y₁.besselFin := by aesop
```
