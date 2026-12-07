---
type: definition
title: "Rational filtration stabilizer for an integer grading"
status: draft
depends_on: [grh_space_2, grh_space_gamma, grh_rat_coord_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratParabolic"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "133-134"
  statement_hash: "3a61d756dd2f"
  proof_hash: "aa06d7527cb8"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Let $`I`$ be a finite index set and let $`\varepsilon'\colon I\to\mathbb Z^\times=\{\pm1\}`$ be a sign function. Given $`d\colon I\to\mathbb Z`$, let $`V=(J,x)`$ be a [space](grh_space_2.md): a matrix $`J\in\mathrm{Mat}_I(E)`$ and an invertible adelic matrix $`x\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A}x=J_{\mathrm{std}}`$. Here $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$, $`J_{\mathrm{std}}`$ is $`\mathrm{diag}(\varepsilon')`$ at every infinite place and the identity at the finite adeles, and $`*`$ denotes conjugate transpose for the relevant involution. The adele ring is $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. The ambient group $`G(E,\varepsilon')`$ consists of invertible adelic matrices preserving $`J_{\mathrm{std}}`$.

Write $`U(J)(E)=\{\gamma\in\mathrm{GL}_I(E):\gamma^*J\gamma=J\}`$ and $`\Gamma_V=\{x^{-1}\gamma_{\mathbb A}x:\gamma\in U(J)(E)\}`$ for the [image of the rational unitary group](grh_space_gamma.md), where $`\gamma_{\mathbb A}`$ is the entrywise diagonal adelic image of $`\gamma`$. Write $`M_V(g)=xgx^{-1}`$ for the [adelic matrix in rational coordinates](grh_rat_coord_matrix.md). Let $`F^k=\mathrm{span}_E\{e_i:d(i)\ge k\}`$ for $`k\in\mathbb Z`$, where $`(e_i)_{i\in I}`$ is the standard basis of $`E^I`$. Write $`P_{V,d}(E)\le G(E,\varepsilon')`$ for the image under $`\gamma\mapsto x^{-1}\gamma_{\mathbb A}x`$ of the subgroup of $`U(J)(E)`$ stabilizing every $`F^k`$. In entries,

```math
P_{V,d}(E)=\{g\in\Gamma_V:\forall i,j\in I,\ d(i)< d(j)\ \Longrightarrow\ M_V(g)_{ij}=0\}.
```

Equivalently, it is the intersection of $`\Gamma_V`$ with the inverse image under $`g\mapsto xgx^{-1}`$ of the block upper triangular subgroup $`P_{-d}`$ of $`\mathrm{GL}_I(\mathbb A_E)`$ for the level function $`i\mapsto -d(i)`$. The entry condition imposes no vanishing within a block of equal degree.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L133-L134)

```lean
/-- The rational points of U(V) whose matrix in rational coordinates lowers no d-grade, that is,
has entry (i, j) zero whenever d(i) < d(j). -/
def Space.ratParabolic (V : Space E _ ε') :=
  V.Γ ⊓ (parabolic (-d ·)).comap V.ratCoordMatrix.toHomUnits
```
