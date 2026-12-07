---
type: definition
title: "Rational Bessel subgroup of a graded space"
status: draft
depends_on: [grh_space_gamma, grh_bessel_group, grh_space_2, grh_grading_2, grh_grade_of, grh_rat_coord_matrix, grh_rat_embed]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Grading.ratBessel"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "73-73"
  statement_hash: "33dde28b3237"
  proof_hash: "7d4ef33edba9"
uses_definitions: []
---

## Statement

The rational Bessel subgroup consists of the elements in the image of the rational embedding whose matrices in rational coordinates satisfy the Bessel entry conditions.

Let $`E`$ be a field equipped with a CM type, $`\iota`$ a finite index set, $`\varepsilon\colon\iota\to\mathbb Z^\times`$, $`X`$ a set, $`s\in\mathbb N`$, $`N\in E`$, $`V`$ a [space](grh_space_2.md) over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$, and $`Y`$ a [grading](grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$. Write $`e=e_Y\colon X\sqcup\{0,\ldots,s-1\}\xrightarrow{\sim}\iota`$ for the grading bijection, and identify $`X`$ and $`\{0,\ldots,s-1\}`$ with the two summands. Define integer-valued functions $`d,t`$ by
```math
d(e(x))=0,\qquad d(e(a))=s-1-2a\qquad(x\in X,\ a\in\{0,\ldots,s-1\}),
```
```math
t(e(x))=1,\qquad t(e(a))=0.
```
Thus $`d=\mathrm{gr}_Y`$ is the [integer grade](grh_grade_of.md). The arithmetic defining $`d`$ is in $`\mathbb Z`$, with $`s`$ and $`a`$ viewed as integers; subtraction is not truncated. For $`g\in G(E,\varepsilon)`$, let $`M_V(g)\in\mathrm{Mat}_{\iota\times\iota}(\mathbb A_E)`$ be its [adelic matrix in rational coordinates](grh_rat_coord_matrix.md), and let $`\Gamma_V`$ be the [image of the rational unitary group](grh_space_gamma.md), the image of the [rational embedding](grh_rat_embed.md) $`\gamma\mapsto x_V^{-1}\gamma x_V`$. We write $`B_Y(E)`$ for the rational Bessel subgroup: the subgroup of $`G(E,\varepsilon)`$ given by the intersection of $`\Gamma_V`$ with the [Bessel subgroup](grh_bessel_group.md) $`B_Y`$,
```math
B_Y(E):=\Gamma_V\cap B_Y
=\left\{g\in G(E,\varepsilon):g\in\Gamma_V\ \text{and}\ \forall i,k\in\iota,\ \bigl(t(k)\le d(k)\ \land\ d(i)\le d(k)\bigr)\Longrightarrow M_V(g)_{ik}=\delta_{ik}\right\}.
```
Here $`\delta_{ik}`$ is the corresponding entry of the identity matrix over $`\mathbb A_E`$. The intersection is the intersection of subgroups, with group operations inherited from $`G(E,\varepsilon)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L73-L73)

```lean
abbrev ratBessel := V.Γ ⊓ Y.besselGroup
```
