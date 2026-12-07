---
type: definition
title: "The class lattice of an adelic frame and a torsion subgroup"
status: draft
depends_on: [grh_fin_complex_space, grh_real_vectors, grh_frame_torsion_class, grh_cm_type_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classLattice"
  module: "Lib.Shimura.Uniformisation.ModuliPoint"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/ModuliPoint.lean"
  lines: "80-82"
  statement_hash: "ff7a9a93b613"
  proof_hash: "4b57363c0a56"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](grh_cm_type_2.md), given by a chosen embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v\in V_E^\infty`$. Let $`n`$ be a finite index set and let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md). Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, and $`\widehat{\mathcal O}_E`$ for its subring of adeles integral at every finite place. Let $`(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^n=\mathbb A_{E,f}^n/\widehat{\mathcal O}_E^{\,n}`$ be the adelic torsion module, with its additive quotient structure, and let $`(\mathbb C^{V_E^\infty})^n`$ be the space of [complex vectors indexed by infinite places](grh_real_vectors.md), viewed as a real normed vector space.

Given $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$, an additive subgroup $`S\le(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^n`$, and a continuous real-linear isomorphism $`Q:(\mathbb C^{V_E^\infty})^n\to V`$ with continuous inverse, we write $`\Lambda_Q(g,S)`$ for the class lattice, the $`\mathbb Z`$-submodule of $`V`$ given by

```math
\Lambda_Q(g,S)
=\bigl\{Q\bigl(\Phi_\infty^n(y)\bigr)\;\bigm|\; y=(y_i)_{i\in n}\in E^n,\ [g^{-1}y]\in S\bigr\}.
```

Here $`\Phi_\infty^n(y)=\bigl((\Phi_v(y_i))_{v\in V_E^\infty}\bigr)_{i\in n}`$ is the coordinatewise CM-type embedding, and $`[g^{-1}y]`$ is the [torsion class](grh_frame_torsion_class.md) of $`y`$ in the frame $`g`$: the class in $`(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^n`$ of $`g^{-1}\iota^n(y)`$, where $`\iota:E\to\mathbb A_{E,f}`$ is the diagonal embedding and $`\iota^n`$ acts coordinatewise. The underlying additive subgroup is the image under $`y\mapsto Q(\Phi_\infty^n(y))`$ of the inverse image of $`S`$ under $`y\mapsto[g^{-1}y]`$. Its integer scalar action is inherited from the additive group of $`V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/ModuliPoint.lean#L80-L82)

```lean
/-- The image in V, under the CM embedding followed by Q, of the group of y in Eⁿ such that the
class of g⁻¹y in (𝔸_f/Ô)ⁿ lies in S. -/
noncomputable def classLattice {V} [FinComplexSpace.{0} V] (g : GL n (𝔸f E)) (S :
  AddSubgroup (AdelicTorsion E n)) (Q : RealVectors E n ≃L[ℝ] V) := ((S.comap
  (frameTorsionClass g)).map ((Q : RealVectors E n →+ V).comp toRealVectors)).toIntSubmodule
```
